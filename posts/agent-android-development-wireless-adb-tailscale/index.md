# How to Test Android Apps with Claude Code, Wireless ADB and an Old Phone

> Give Claude Code a spare Android phone over wireless ADB and Tailscale, so it can install builds, read logs and take screenshots while you're away.

Source: https://exitcode0.net/posts/agent-android-development-wireless-adb-tailscale/
Author: Tom Cocking (https://tomcocking.com)
Published: 2026-12-26
Updated: 2026-12-26
Tags: android, adb, wireless-debugging, tailscale, claude-code, ai-agents, midi, self-hosted



My spare Android phone is a moto g 5G plus. It isn't rooted, it runs Android 11, and it's now the test device for an AI agent. Claude Code runs on a home server, builds the APK there, installs it on the phone over ADB, reads the logs, takes screenshots and fixes what it finds. I ask for things from my laptop.

The phone doesn't need to be on my desk, or even on my home network. When I asked for an Android version of a Windows app I'd been building, it came back installed on the phone [35 minutes later](#building-keyroom-on-it).

![Animation showing a request going from a laptop to Claude on a home server, out to an Android phone over ADB, and the answer coming back](https://exitcode0.net/images/agent-android-development-wireless-adb-tailscale-flow.gif)

## What you need

- A spare Android phone on Android 11 or newer. No root required.
- An always-on Linux box for the agent. Mine is a VM, set up as described in [turning my laptop into a dumb terminal](https://exitcode0.net/posts/dumb-terminal-dev-vm-tailscale-claude-code/).
- [Claude Code](https://exitcode0.net/posts/claude-code-browser-docker-playwright-mcp/), or any agent that can run shell commands.
- `adb` from Android's platform-tools, plus the SDK and a JDK if the agent is building the app.
- Tailscale on the server and the phone, if you want it to work from elsewhere.

I've done ADB on stranger hardware before, on a [£50 photo frame](https://exitcode0.net/posts/android-photo-frame-home-assistant-dashboard/). A phone is much easier.

## Pair the phone with ADB wireless debugging

1. On the phone, enable Developer options (tap the build number seven times), then open **Wireless debugging**.
2. Choose **Pair device with pairing code**. You get a six digit code and an IP and port.
3. On the server:

```bash
adb pair 192.168.1.50:37123      # the pairing port, then type the code
adb mdns services                # shows the connect port, which is different
adb connect 192.168.1.50:41234
```

The wireless debugging port is random. Pin it to 5555 so the agent can find it again:

```bash
adb -s 192.168.1.50:41234 tcpip 5555
adb connect 192.168.1.50:5555
```

That lasts until the phone reboots. After a reboot, turn Wireless debugging back on, find the new port with `adb mdns services`, then connect and run `tcpip 5555` again. A DHCP reservation for the phone saves some hunting too.

> **Note:** ADB on port 5555 listens on every network the phone joins. A computer still needs its key approved on the phone, but I wouldn't do this on a phone with my life on it. Use a spare, and never approve a debugging prompt you didn't cause. Back up `~/.android/adbkey` on the server as well, because a new key means pairing again.

## Wireless ADB from anywhere with Tailscale

Install the Tailscale app on the phone and sign in to the same tailnet as your server. Then it's one command:

```bash
adb connect 100.101.102.103:5555    # the phone's Tailscale IP
```

If your server and phone share a tailnet, that's the whole job and you can skip the next section.

### When the phone is on a second tailnet

My case is messier. The server's main Tailscale is on my work tailnet, and the phone is on my personal one. The server runs a second `tailscaled` in userspace mode for the personal side:

```bash
# leave this running, or wrap it in a systemd unit
sudo tailscaled --tun=userspace-networking \
  --socks5-server=127.0.0.1:1055 \
  --statedir=/var/lib/tailscale-second \
  --socket=/run/tailscale-second.sock \
  --port=41642

# then, in a second terminal
sudo tailscale --socket=/run/tailscale-second.sock up
```

Userspace mode means no network interface, only a SOCKS5 proxy, and `adb` can't use one. Claude got round it with a short relay that listens locally and passes the connection through the proxy:

```python
#!/usr/bin/env python3
"""Forward a local port through a SOCKS5 proxy, for tools like adb that can't use one.

    python3 adb-relay.py 100.101.102.103      # the phone's Tailscale IPv4 address
    adb connect 127.0.0.1:15555
"""
import asyncio
import socket
import sys

PROXY = ("127.0.0.1", 1055)   # tailscaled --socks5-server
LISTEN = ("127.0.0.1", 15555)
PHONE = (sys.argv[1], 5555)

async def pipe(reader, writer):
    try:
        while data := await reader.read(65536):
            writer.write(data)
            await writer.drain()
    finally:
        writer.close()

async def handle(client_r, client_w):
    r, w = await asyncio.open_connection(*PROXY)
    w.write(b"\x05\x01\x00")                      # SOCKS5, no auth
    await r.readexactly(2)
    w.write(b"\x05\x01\x00\x01" + socket.inet_aton(PHONE[0]) + PHONE[1].to_bytes(2, "big"))
    if (await r.readexactly(10))[1] != 0:         # proxy couldn't reach the phone
        client_w.close()
        return
    await asyncio.gather(pipe(client_r, w), pipe(r, client_w), return_exceptions=True)

async def main():
    async with await asyncio.start_server(handle, *LISTEN) as server:
        await server.serve_forever()

asyncio.run(main())
```

It listens on localhost only, so nothing else on the network can use it. The two tailnets don't get joined: the server passes this one TCP connection across and that's it.

With the phone on a Wi-Fi network away from the server's, a 2 MB APK installed in 13 seconds and a screenshot took 12. Fine for testing, a bit slow for watching anything move. I haven't tried it on mobile data.

## Tell the agent about the phone

An agent doesn't remember your phone between sessions, so write it down once. In Claude Code that's a skill, a Markdown file it loads when the job calls for it:

```markdown
---
name: android-test-phone
description: The spare Android phone for app testing over wireless ADB. Use when
  installing or testing an APK, reading logcat or taking a phone screenshot.
---

- Connect with `adb connect <phone-ip>:5555`. Always pass `-s`.
- Android 11, arm64, 1080x2520. Not rooted.
- After a reboot, ask me to turn Wireless debugging back on.
- Never generate a new ADB key.
- SDK at <path>, JDK 17 at <path>.
```

Mine also wraps the connection in a small helper script, so the agent doesn't rediscover the port every time. The "always pass `-s`" line is there because more than one device shares my ADB server.

## Building Keyroom on it

Keyroom is my own app for an Alesis VI49 MIDI keyboard. The VI49 has 49 keys, 16 pads and a lot of knobs, and I never found software for it without a steep learning curve. Keyroom plays it, teaches you songs with falling notes, runs drum pads with live loops and arranges tracks. It's actually helping me learn to play. It isn't published anywhere.

It began as a Windows app: a small Go server with a web front end. Two days in, I asked for an Android version that worked on the moto and would scale up to a desktop screen. Claude came back 35 minutes later with it installed on the phone, sharing the same web code in a Java WebView wrapper.

![Keyroom on an Android phone showing the sound picker, the drum pads and the track editor side by side](https://exitcode0.net/images/agent-android-development-wireless-adb-tailscale-keyroom-phone.jpg)

![Keyroom in landscape with a C major chord held on the on-screen keyboard](https://exitcode0.net/images/agent-android-development-wireless-adb-tailscale-keyroom-landscape.jpg)

Having a real phone on the end of ADB is what made the difference. These are the parts I'd copy on the next app.

### A pretend MIDI keyboard

The agent can't press real keys. So the debug build registers a virtual VI49 with Android's MIDI service, and a broadcast plays notes into it:

```bash
# Middle C, note on
adb shell 'am broadcast -n app.keyroom.debug/app.keyroom.TestKeyboard\$Player --es hex 903c64'
```

The whole path from Android's `MidiManager` through to the screen gets tested with nothing plugged in. It's also why the screenshots say a VI49 is connected. Android's WebView has no Web MIDI, so that bridge had to be written in Java and needed testing somewhere.

### Drive the WebView with DevTools

A debug build with WebView debugging enabled can be driven with the Chrome DevTools Protocol from the server:

```bash
adb forward tcp:9333 localabstract:webview_devtools_remote_$(adb shell pidof -s app.keyroom.debug)
curl http://127.0.0.1:9333/json
```

Claude wrote a small client for it, then ran the same 15 storage tests inside the Windows app and the Android one.

### Fake a desktop monitor

Android can simulate a second display, which is how the desktop layout got tested on a phone:

```bash
adb shell settings put global overlay_display_devices 1920x1080/160
adb shell dumpsys display | grep -i overlay          # find the display ID
adb shell am start --display 4 -n app.keyroom.debug/app.keyroom.MainActivity

adb shell settings delete global overlay_display_devices   # put it back
```

![Keyroom's drum machine in its desktop layout, captured from a simulated 1080p display on the phone](https://exitcode0.net/images/agent-android-development-wireless-adb-tailscale-keyroom-desktop.jpg)

### Measure the audio delay

Key press to sound started at 176 to 206 ms. The moto's audio mixer runs in 5 ms steps but the phone doesn't claim Android's low-latency feature, so WebView used a big buffer. Claude had the app answer that feature check itself and got it to about 145 ms, going by Chromium's own figure. I haven't measured it by ear, and you'll still notice it when playing live.

It also tried smaller buffers, which crackled, so those went back.

## Troubleshooting

- **Your screenshot is the lock screen.** Mine was, while writing this. `screencap` shows what's on the display, and an app started behind the keyguard isn't on it. Either unlock the phone or let your debug build show over the lock screen (`android:showWhenLocked="true"` on the activity). Don't ship that in a release.
- **Canvases are blank in DevTools captures.** Use `adb exec-out screencap -p > shot.png` instead.
- **`more than one device/emulator`.** Pass `-s <ip>:5555`. mDNS can list the same phone twice.
- **Connection refused after a reboot.** Port 5555 has gone. Turn Wireless debugging on and reconnect.
- **A pairing prompt you weren't expecting.** Say no.

## One old phone, one job

The moto was spare before this. Now Keyroom changes get installed on it and prodded without me picking it up, and its slow audio gave Claude a number to work against that I wouldn't have thought to ask for.

## Or just hand this page to your agent

Paste this into Claude Code or whatever you use:

```text
Read https://exitcode0.net/posts/agent-android-development-wireless-adb-tailscale/ and set up
my spare Android phone as a test device for you. Before you run anything, check with me
which phone it is and confirm it holds nothing personal, and ask for the pairing code when
you're ready for it. Ask before you start a second tailscaled, install packages or change
any setting on the phone, and tell me how to undo each change.
```

The page has the pairing commands, the relay script, a skill file to adapt and the testing tricks. Your agent will need to ask you for the phone's IP, the pairing code, which tailnet it's on and where your Android SDK lives.

Then ask it for a screenshot. If your home screen turns up in the chat, you're done.

Enjoy. ✌️


---
Markdown version of https://exitcode0.net/posts/agent-android-development-wireless-adb-tailscale/ for agents and readers who prefer plain text. The HTML page has the comments, cover image and related posts.
