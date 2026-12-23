# How to Set Up a GL.iNet Tailscale Travel Router with a Kill Switch

> Set up a GL.iNet GL-AR300M as a hotel travel router: a slim Tailscale build, exit node routing, a kill switch, captive portal mode and Proton VPN by country.

Source: https://exitcode0.net/posts/gl-inet-ar300m-tailscale-travel-router-kill-switch/
Author: Tom Cocking (https://tomcocking.com)
Published: 2026-12-23
Updated: 2026-12-23
Tags: tailscale, gl-inet, openwrt, travel-router, exit-node, wireguard, proton-vpn, kill-switch, captive-portal


I wanted one box for hotel rooms. Plug it in, join it to the hotel wifi once, and everything I own connects to the router's own network and leaves through a tunnel to my house. If the tunnel drops, my devices get no internet at all.

I'd tried this before with a GL.iNet router. The Tailscale package on offer was ancient, and I couldn't work out how to send the LAN down the tunnel. This time I handed my GL-AR300M to Claude Code on [my dev VM](https://exitcode0.net/posts/dumb-terminal-dev-vm-tailscale-claude-code/) and we got it working. Then I took it to a hotel, where it locked me out.

That's fixed, and it worked really well in the end. Along the way it also picked up a Proton VPN country picker and its own page in GL's admin panel.

**The short version:**

- GL's feed has Tailscale 1.32.3 for this router. The current binaries are 77 MB unpacked, and the router has about 90 MB free. A build with the unused features left out is 17.5 MB.
- GL's multi-WAN rules send LAN traffic to the hotel before Tailscale's routing table is ever read. One `ip rule` fixes it.
- The kill switch is the LAN-to-WAN firewall forwarding, switched off. DNS needs two rules of its own, because the router does the lookups.
- Never let a script wait on `tailscaled` when there's no internet. I think that's what locked me out.
- Tailscale manages about 3.5 Mbit/s on this CPU. Proton over kernel WireGuard got 11 to 12.

![The custom Travel Tunnel page in the GL.iNet admin panel, with the secure mode toggle on, a green tunnel up badge, Tailscale connected and an exit node dropdown set to home-server](https://exitcode0.net/images/gl-inet-ar300m-tailscale-travel-router-kill-switch-panel.jpg)

## What you need

- A GL.iNet router on 4.x firmware. Mine is the NAND version of the GL-AR300M. I set it up on 4.3.18 and then upgraded to 4.3.31, which is OpenWrt 22.03 underneath.
- A Linux machine at home, on your tailnet, to be the exit node.
- A Linux box with Go to build Tailscale on.
- Optionally, a paid Proton VPN plan.

Do all of this at home. Debugging a router over hotel wifi is miserable, and I now have the evidence.

## Two modes: portal and secure

| | Portal | Secure |
|---|---|---|
| Your devices go | straight out through the hotel | through the tunnel only |
| DNS | the hotel's | through the tunnel |
| If the tunnel drops | nothing changes | no internet |
| Use it for | clearing the login page | everything else |

A hotel login page only works if your traffic reaches the hotel's network, and stopping that is the kill switch's whole job. So you need a deliberate way to turn it off, and a quick way to turn it back on.

## Set up the Tailscale exit node

An [exit node](https://tailscale.com/docs/features/exit-nodes) is a machine on your tailnet that other devices send all their internet traffic through. On the home machine:

```bash
printf 'net.ipv4.ip_forward = 1\nnet.ipv6.conf.all.forwarding = 1\n' | sudo tee /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
sudo tailscale set --advertise-exit-node
```

Then approve it in the Tailscale admin console, under the machine's route settings.

If you've replaced the default allow-all policy, the router also needs permission to use exit nodes. Mine said "no exit nodes found" until it had a tag with access. A travel router spends its life on other people's networks, so a narrow tag makes sense:

```jsonc
"tagOwners": {
  "tag:travel": ["you@example.com"],
},
"acls": [
  // Internet through exit nodes only, no access to other tailnet devices
  {"action": "accept", "src": ["tag:travel"], "dst": ["autogroup:internet:*"]},
],
```

## Build a Tailscale small enough for the GL-AR300M

Tailscale's source has build tags for leaving features out, and [its docs cover small builds](https://tailscale.com/docs/how-to/set-up-small-tailscale). This starts from its extra-small set, puts back what an exit node client needs, and builds the CLI and daemon as one file:

```bash
git clone --depth 1 --branch v1.106.6 https://github.com/tailscale/tailscale.git src && cd src
KEEP='ts_omit_useexitnode|ts_omit_useroutes|ts_omit_iptables|ts_omit_portmapper|ts_omit_health|ts_omit_bakedroots|ts_omit_captiveportal|ts_omit_dns|ts_omit_qrcodes'
TAGS=$(GOOS= GOARCH= go run ./cmd/featuretags --extra-small | tr ',' '\n' | grep -vE "^($KEEP)$" | paste -sd,),ts_include_cli
TAGS="$TAGS" GOOS=linux GOARCH=mips GOMIPS=softfloat ./build_dist.sh --strip -o ../tailscaled-mips ./cmd/tailscaled
```

`softfloat` is there because this CPU has no floating point unit. Plenty of other GL models need a different `GOARCH`.

Copy it over. The `-O` makes `scp` use the old protocol, because the router's SSH server doesn't do SFTP:

```bash
scp -O ../tailscaled-mips root@192.168.8.1:/usr/sbin/tailscaled
ssh root@192.168.8.1 'chmod 755 /usr/sbin/tailscaled; ln -sf tailscaled /usr/sbin/tailscale'
```

It used about 22 MB of RAM once it was running. The built-in updater is one of the things left out, so updating means building again.

## Run it as a service

`/etc/init.d/tailscale`:

```sh
#!/bin/sh /etc/rc.common
START=95
STOP=10
USE_PROCD=1

start_service() {
	mkdir -p /etc/tailscale
	procd_open_instance
	procd_set_param command /usr/sbin/tailscaled \
		--state=/etc/tailscale/tailscaled.state \
		--statedir=/etc/tailscale \
		--socket=/var/run/tailscale/tailscaled.sock \
		--tun=tailscale0 --port=41641
	procd_set_param respawn 3600 5 0
	procd_close_instance
}
```

Then the firewall zone and the first login:

```sh
uci set firewall.tailscale=zone
uci set firewall.tailscale.name=tailscale
uci add_list firewall.tailscale.device=tailscale0
uci set firewall.tailscale.input=ACCEPT
uci set firewall.tailscale.output=ACCEPT
uci set firewall.tailscale.forward=REJECT
uci set firewall.tailscale.masq=1
uci set firewall.tailscale.mtu_fix=1
uci set firewall.lan_tailscale=forwarding
uci set firewall.lan_tailscale.src=lan
uci set firewall.lan_tailscale.dest=tailscale
uci commit firewall
/etc/init.d/firewall reload

# GL's fast path can skip firewall changes on connections that are already open
/etc/init.d/shortcut-fe stop; /etc/init.d/shortcut-fe disable

chmod 755 /etc/init.d/tailscale
/etc/init.d/tailscale enable; /etc/init.d/tailscale start
tailscale up --netfilter-mode=off --accept-dns=false --hostname=travel-router
```

`input=ACCEPT` on that zone means you can reach the admin panel and SSH on the router's tailnet address, or by name if you've [turned on MagicDNS](https://exitcode0.net/posts/homeassistant-tls-with-tailscale/), while the hotel side stays closed. Your tailnet policy decides who gets in. Change the router's admin password before it leaves the house.

## Why LAN traffic ignores the Tailscale exit node

I suspect this is what beat me the first time. GL's firmware uses [mwan3](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3) to juggle several uplinks. With Tailscale running, the order is:

```text
2001:  from all fwmark 0x100/0x3f00 lookup 1    <- mwan3, straight to the hotel
5270:  from all lookup 52                       <- Tailscale, never reached
```

Lower numbers win. Tailscale connects, says everything is fine, and your laptop's traffic goes out of the front door. The fix is a rule that gets there first:

```sh
ip rule add pref 1050 iif br-lan lookup 52
```

## The script that switches modes

This is my script with the Proton, locking and status parts taken out. Save it as `/usr/sbin/travelmode`, `chmod 755` it, and set `EXIT_NODE` to your machine's name.

```sh
#!/bin/sh
# travelmode secure|portal|boot|status
export PATH=/usr/sbin:/usr/bin:/sbin:/bin
EXIT_NODE=home-server
STATE=/etc/travelmode.state

# tailscaled can hang when the uplink has no internet. Never wait on it for long.
ts() { timeout 15 tailscale "$@" >/dev/null 2>&1 || logger -t travelmode "tailscale $1 failed or timed out"; }

rules() {  # secure|portal
	for p in 1050 1051 1053 1054 1057 1058; do ip rule del pref $p 2>/dev/null; done
	if [ "$1" = secure ]; then
		ip rule add pref 1050 iif br-lan lookup 52
		ip rule add pref 1057 to 1.1.1.1 unreachable  # no tunnel, no DNS
		ip rule add pref 1058 to 1.0.0.1 unreachable
	fi
	ip rule add pref 1051 to 100.64.0.0/10 lookup 52
	ip rule add pref 1053 to 1.1.1.1 lookup 52
	ip rule add pref 1054 to 1.0.0.1 lookup 52
}

lan_wan() {  # 1 = LAN and guest wifi may use the uplink directly, 0 = blocked
	local i=0
	while uci -q get firewall.@forwarding[$i] >/dev/null; do
		case "$(uci -q get firewall.@forwarding[$i].src)" in
			lan|guest)
				[ "$(uci -q get firewall.@forwarding[$i].dest)" = wan ] &&
					uci set firewall.@forwarding[$i].enabled="$1" ;;
		esac
		i=$((i+1))
	done
	uci commit firewall
	/etc/init.d/firewall reload >/dev/null 2>&1
}

dns() {  # secure = Cloudflare through the tunnel, portal = whatever the hotel hands out
	uci -q delete dhcp.@dnsmasq[0].server
	if [ "$1" = secure ]; then
		uci set dhcp.@dnsmasq[0].noresolv=1
		uci add_list dhcp.@dnsmasq[0].server=1.1.1.1
		uci add_list dhcp.@dnsmasq[0].server=1.0.0.1
	else
		uci set dhcp.@dnsmasq[0].noresolv=0
	fi
	uci commit dhcp
	/etc/init.d/dnsmasq restart >/dev/null 2>&1
}

flush() { echo f > /proc/net/nf_conntrack 2>/dev/null; conntrack -F >/dev/null 2>&1; }

secure() {
	lan_wan 0
	rules secure
	ts set --exit-node="$EXIT_NODE" --exit-node-allow-lan-access=true
	dns secure
	flush
	echo secure > $STATE
}

portal() {  # open everything first, talk to Tailscale last
	rules portal
	dns portal
	lan_wan 1
	flush
	echo portal > $STATE
	ts set --exit-node= --exit-node-allow-lan-access=false
}

case "$1" in
	secure) secure ;;
	portal) portal ;;
	boot)
		# a firmware upgrade turns GL's fast path back on
		/etc/init.d/shortcut-fe stop; /etc/init.d/shortcut-fe disable
		[ "$(cat $STATE 2>/dev/null)" = portal ] && portal || secure ;;
	status) cat $STATE; tailscale status --peers=false; ip rule | grep '^105' ;;
	*) echo "usage: travelmode secure|portal|boot|status"; exit 1 ;;
esac
```

The kill switch is `lan_wan 0`. It disables the firewall forwarding from LAN and guest wifi to WAN, so with the tunnel down there's no permitted way out. That's saved in the firewall config, so if the router was last in secure mode it's already blocking while it boots. It only covers traffic from your devices. The router itself still talks to the hotel network, because it has to.

That leaves a gap for DNS. Your devices ask the router, and the router does the lookup, so the firewall rule never sees it. Stop `tailscaled` and its routing table empties, and those lookups would go out through the hotel. Rules 1057 and 1058 refuse them instead.

> **Note:** I only spotted the DNS gap while checking this post, so rules 1057 and 1058 aren't on my router yet. I've tested them in a Linux network namespace, where lookups went out through the hotel route without them and failed with them.

DNS goes to 1.1.1.1 through the tunnel. Tailscale's own 100.100.100.100 didn't answer in this build with `--accept-dns=false`.

To apply the last mode at boot, add `/etc/init.d/travelmode`, `chmod 755` it, and run `/etc/init.d/travelmode enable`:

```sh
#!/bin/sh /etc/rc.common
START=99

boot() {
	( i=0; while [ $i -lt 30 ] && ! timeout 5 tailscale status >/dev/null 2>&1; do sleep 2; i=$((i+1)); done
	  /usr/sbin/travelmode boot ) &
}
```

The AR300M has a slide switch on the side, and GL lets you attach a script to it. Save this as `/etc/gl-switch.d/tailscale.sh` and `chmod 755` it:

```sh
#!/bin/sh
case "$1" in
	on)  /usr/sbin/travelmode secure ;;   # left
	off) /usr/sbin/travelmode portal ;;   # right
esac
```

Then point the switch at it:

```sh
uci set switch-button.@main[0].func=tailscale; uci commit switch-button
```

## Test the kill switch for leaks

I joined my iPhone to the router's wifi, and we counted its connections in the router's connection table for about 25 seconds in each mode:

| Mode | Through the tunnel | Direct |
|---|---|---|
| Secure | 24 | 0 |
| Portal | 0 | 9 |
| Secure, with `tailscaled` stopped | 0 | 0 |
| Secure again | 8 | 0 |

The third row is the one to repeat on yours. Stop Tailscale, try to load a page, and be pleased when it fails.

That count only covers the phone's own connections. For the router's DNS, run `ip route get 1.1.1.1` over SSH with `tailscaled` stopped. You want "Network unreachable", and if it names your hotel's gateway instead, lookups are leaking.

## Then the hotel captive portal locked me out

![Two phone screenshots: on the left the Travel Tunnel page stuck on Loading with an unknown error message, on the right the router connected to HotelGuest with a warning that the internet can't be accessed](https://exitcode0.net/images/gl-inet-ar300m-tailscale-travel-router-kill-switch-lockout.jpg)

The router joined the hotel wifi, and then nothing. No login page. The Travel Tunnel page wouldn't load, so I couldn't turn the kill switch off there, and I tried the slide switch in both positions with no luck. The 5G in the left-hand screenshot is a separate mistake, because my phone wasn't even on the router's wifi for that one. Getting back on it didn't help.

There were no logs to look at from the middle of it, so this is the explanation that fits. I haven't proved it:

1. The router booted in secure mode, so the hotel login page was blocked.
2. Without the login page there was no internet, so `tailscaled` was stuck.
3. My first version of portal mode asked Tailscale to clear the exit node *before* it opened the firewall. If Tailscale never answers, the firewall never opens.
4. The admin page asks Tailscale for its status too, so it hung in the same place.

So getting online was waiting for me to be online. The way out was SSH, from the router's own wifi:

```sh
/etc/init.d/tailscale stop
killall travelmode tailscale 2>/dev/null
uci set dhcp.@dnsmasq[0].rebind_protection=0
travelmode portal
```

Open `http://neverssl.com`, accept the hotel's terms, then:

```sh
/etc/init.d/tailscale start
sleep 30; tailscale status
travelmode secure
```

The `rebind_protection` line covers a second possible cause. The router's DNS drops answers that point at private addresses, and a hotel's login page may well live on one.

The script above already has the fixes in it. Every `tailscale` call gives up after 15 seconds, and portal mode opens DNS and the firewall first and speaks to Tailscale last.

## Adding Proton VPN over WireGuard with a country picker

An exit node at home gives me a UK address. Sometimes I want a different country, so secure mode can now use Proton as its tunnel instead, behind the same kill switch.

![The Proton VPN card in the router's admin panel, connected to a London server, beside the same card with its country list open showing flags from Togo to the United Kingdom](https://exitcode0.net/images/gl-inet-ar300m-tailscale-travel-router-kill-switch-proton.jpg)

Proton will [generate a WireGuard config](https://protonvpn.com/support/wireguard-configurations) for you at account.protonvpn.com, under Downloads. You only need its `PrivateKey`. The same key worked on both countries I tested, so changing country just means swapping the server's public key and IP address.

```sh
uci set network.pvpn=interface
uci set network.pvpn.proto=wireguard
uci set network.pvpn.private_key='YOUR_PRIVATE_KEY'
uci add_list network.pvpn.addresses=10.2.0.2/32
uci set network.pvpn.auto=0
uci set network.pvpn.mtu=1420
uci set network.pvpn.ip4table=60
uci set network.pvpn_peer=wireguard_pvpn
uci set network.pvpn_peer.public_key='SERVER_PUBLIC_KEY'
uci set network.pvpn_peer.endpoint_host='SERVER_IP'
uci set network.pvpn_peer.endpoint_port=51820
uci add_list network.pvpn_peer.allowed_ips=0.0.0.0/0
uci set network.pvpn_peer.route_allowed_ips=1
uci set network.pvpn_peer.persistent_keepalive=25
uci commit network
/etc/init.d/network reload
```

It needs a firewall zone and a forwarding from `lan`, the same as Tailscale's, but with `network=pvpn` in place of the device and `input=REJECT`.

Connecting is then a different routing table and a different DNS server:

```sh
ifup pvpn
ip rule del pref 1050
ip rule add pref 1050 iif br-lan lookup 60
ip rule add pref 1055 to 10.2.0.1 lookup 60                # Proton's DNS
ip route replace unreachable default metric 4000 table 60  # no tunnel, no route
ip route replace throw 192.168.8.0/24 table 60             # keep the LAN local
```

Point dnsmasq at `10.2.0.1`, and clear the exit node with `tailscale set --exit-node=`. Tailscale stays logged in, so I can still reach the router over the tailnet while it's on Proton.

For the server list, the [gluetun project](https://github.com/qdm12/gluetun-servers) publishes a JSON file with Proton's servers, their IPs and public keys. A small Python script cuts that down to 149 countries with up to eight servers each. The router tries up to three per connection and gives each one 12 seconds to complete a handshake. Switzerland connected on the first try, in nine seconds.

Give the router its own Proton key. Two devices sharing one can knock each other off if they land on the same server.

## How fast is Tailscale on the GL-AR300M?

About 3.5 Mbit/s, so not very. The AR300M has a single 650 MHz core. These are downloads run with `curl` on the router itself, so it was doing the TLS as well:

| Route | Where | Mbit/s |
|---|---|---|
| Direct | Home | 21.9 |
| Tailscale exit node | Home | 3.4 and 3.7 |
| Direct | Hotel | 14.3 |
| Proton, kernel WireGuard | Hotel | 11.0 and 12.2 |

Those are two different networks, so it's not a fair race. The gap is still big, and I'd put most of it down to Tailscale encrypting in userspace while Proton's tunnel runs in the kernel. If you're buying a router for this, get one with a faster CPU.

## Add a custom page to the GL.iNet admin panel

I didn't want to go into OpenWrt's menus or SSH every time I changed hotel. GL's 4.x panel loads its pages from plain files, so you can add your own without a compile step. It takes four:

| File | What it is |
|---|---|
| `/usr/share/oui/menu.d/travel.json` | the menu entry |
| `/www/i18n/gl-sdk4-ui-travel.en.json` | its label |
| `/usr/lib/oui-httpd/rpc/travel` | the backend, in Lua |
| `/www/views/gl-sdk4-ui-travel.common.js.gz` | the page, a gzipped Vue 2 component |

The menu entry, then the label:

```json
{ "index": 15, "view": "travel", "level": 2, "parent": "vpn", "parent_icon": "vpn", "parent_index": 10, "parent_lang_hide": ["zh-cn"], "parent_show_mode": ["router"] }
```

```json
{ "menu_travel": "Travel Tunnel" }
```

The backend is a Lua table of functions. It runs the script in the background, because a mode change can outlast the panel's patience:

```lua
local M = {}

function M.get_status()
    local f = io.open("/etc/travelmode.state", "r")
    local mode = f and f:read("*l") or "unknown"
    if f then f:close() end
    return { mode = mode }
end

function M.set_mode(params)
    local mode = params and params.mode
    if mode ~= "secure" and mode ~= "portal" then
        return { err_code = -1, err_msg = "mode must be secure or portal" }
    end
    os.execute("(/usr/sbin/travelmode " .. mode .. " >/dev/null 2>&1 &)")
    os.execute("sleep 1")
    return M.get_status()
end

return M
```

The panel runs the view through `eval()`, so the file has to evaluate to a component. This is mine boiled down to one toggle:

```js
module.exports = (function () {
  function call(method, params) {
    return window.$request('call', [window.$getCookie('Admin-Token'), 'travel', method, params || {}]);
  }
  return {
    name: 'TravelTunnel',
    data: function () { return { mode: '', busy: false }; },
    created: function () { this.refresh(); },
    methods: {
      refresh: function () {
        var self = this;
        return call('get_status').then(function (r) { self.mode = r.mode; });
      },
      setMode: function (secure) {
        var self = this; self.busy = true;
        function done() { self.busy = false; self.refresh(); }
        call('set_mode', { mode: secure ? 'secure' : 'portal' }).then(done, done);
      }
    },
    render: function (h) {
      var self = this;
      return h('div', [
        h('gl-title', { attrs: { title: 'Travel Tunnel' } }),
        h('p', 'Mode: ' + self.mode),
        h('gl-switch', {
          props: { value: self.mode === 'secure', disabled: self.busy },
          on: { input: self.setMode }
        })
      ]);
    }
  };
})();
```

Pack it with `gzip -9n -c travel.js > gl-sdk4-ui-travel.common.js.gz`, copy it over and reload the panel. The full page adds the badges, the exit node picker and the Proton card.

The backend runs inside nginx with an empty environment, `PATH` included. Commands that work over SSH fail silently from the panel, which is why the script sets its own `PATH` before anything else.

### Showing it on the dashboards

GL's own VPN icon only knows about GL's own VPN clients, so it stayed grey while everything was going through a tunnel. We left it alone and added another one beside it, plus a card on the VPN dashboard.

![The GL.iNet main dashboard with a green Secure padlock icon next to the grey VPN icon, beside the VPN dashboard with a Travel Tunnel card at the top reading Tailscale exit node home-server](https://exitcode0.net/images/gl-inet-ar300m-tailscale-travel-router-kill-switch-dash.jpg)

It has five states: secure, Proton with the country's flag, portal, tunnel down, and changing mode.

![The five states of the dashboard icon and VPN card: green Secure, green Proton with a Thai flag, amber Portal, red Tunnel down and grey Working](https://exitcode0.net/images/gl-inet-ar300m-tailscale-travel-router-kill-switch-states.jpg)

*Secure is live. The other four are faked in the browser for this picture, to avoid cutting my own connection.*

It's one JavaScript file, loaded by a `<script>` tag added to `/www/gl_home.html`. A firmware upgrade replaces that page, so my boot script checks for the tag and puts it back.

## Keep it all through a firmware upgrade

Add your files to `/etc/sysupgrade.conf` and upgrade with **Keep Settings** on:

```text
/etc/tailscale/
/usr/sbin/tailscaled
/usr/sbin/tailscale
/usr/sbin/travelmode
/etc/travelmode.state
/etc/init.d/tailscale
/etc/init.d/travelmode
/etc/gl-switch.d/tailscale.sh
/etc/rc.d/S95tailscale
/etc/rc.d/K10tailscale
/etc/rc.d/S99travelmode
/usr/lib/oui-httpd/rpc/travel
/usr/share/oui/menu.d/travel.json
/www/i18n/gl-sdk4-ui-travel.en.json
/www/views/gl-sdk4-ui-travel.common.js.gz
```

The `rc.d` lines are easy to miss. They're the links that start services at boot, and without them your files come back but nothing runs. `sysupgrade -l` lists what will be kept.

I went from 4.3.18 to 4.3.31 this way. It came back logged in, in secure mode, with the page in place. That was before Proton and the dashboard icon existed, so those haven't been through an upgrade yet.

## In the hotel

1. Power the router up and join its wifi.
2. Switch to portal mode, with the toggle or the slide switch.
3. At `http://192.168.8.1`, join the hotel wifi under **Internet**.
4. Open `http://neverssl.com` and get through the login page.
5. Switch to secure mode and wait for the green badge.

## Troubleshooting

- **No login page appears.** Check you're in portal mode, then turn off DNS rebinding protection.
- **Still no login page.** If the hotel has already accepted your phone, you can try cloning its wifi MAC address on the router. iPhones use a different one per network, shown under the (i) next to the network name. Forget the network on the phone first, so the two don't clash. I haven't tested this one.
- **"no exit nodes found".** Either the exit node isn't approved, or your policy doesn't give the router `autogroup:internet`.
- **Tailscale is connected but your IP is the hotel's.** Run `ip rule` and look for 1050 above mwan3's 2001.
- **The panel says "Unknown error".** Check your phone is still on the router's wifi. After that, look for a backend call that's waiting on something.
- **The new page says "Not Found".** Loading its address directly does that. Open the panel's home page first and use the menu.

Two things are still untested: portal mode with `tailscaled` properly stuck again, and a reboot while connected to Proton. The next hotel gets the first one.

## An hour and twenty minutes to a login page

That's roughly the gap between my first "it's not looking good" screenshot and getting online. The next check-in should be a toggle, a terms and conditions box and the toggle again. My devices only ever join the one network they already know, and when I want to be in another country I pick a flag.

## Or just hand this page to your agent

An agent did most of the typing on mine, so yours can too. Do it while the router is still at home and you can get at it with a cable.

```text
Read https://exitcode0.net/posts/gl-inet-ar300m-tailscale-travel-router-kill-switch/ and set up my GL.iNet router as a Tailscale travel router with a portal mode, a secure mode and a kill switch. First ask me for the router's model, firmware version and address, and which machine on my tailnet should be the exit node. Check the CPU architecture and free flash before you build Tailscale, and don't assume mine matches the post. Back up /etc/config before you change anything, and show me the firewall, ip rule and tailnet policy changes before you apply them. Make sure I can still reach the router over its own wifi at every step. Never print my Tailscale login state or my Proton private key, and ask me to enter the key on the router myself. When it's working, test the kill switch by stopping tailscaled and proving a device on the LAN gets nothing out and the router's own DNS lookups fail too, then test portal mode with tailscaled stopped as well. Ask before you reboot or upgrade the firmware.
```

The page gives your agent the build command, the routing rule, the mode script, the firewall setup and the panel files. Only you know your exit node, your tailnet policy, your Proton key and which router you've got.

Put an SSH app on your phone before you travel, too. It's the way back in when the panel won't load.

Enjoy. ✌️


---
Markdown version of https://exitcode0.net/posts/gl-inet-ar300m-tailscale-travel-router-kill-switch/ for agents and readers who prefer plain text. The HTML page has the comments, cover image and related posts.
