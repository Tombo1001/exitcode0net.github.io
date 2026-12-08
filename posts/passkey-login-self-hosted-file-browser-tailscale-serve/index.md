# Passkey Login for a Self-Hosted File Browser with Tailscale Serve and WebAuthn in Go

> A read-only file browser for a dev VM's home folder, with passkey login. Tailscale Serve supplies the HTTPS that WebAuthn needs. One Go binary, 16.7 MB image.

Source: https://exitcode0.net/posts/passkey-login-self-hosted-file-browser-tailscale-serve/
Author: Tom Cocking (https://tomcocking.com)
Published: 2026-12-08
Updated: 2026-12-08
Tags: passkeys, webauthn, tailscale, tailscale-serve, go, docker, self-hosted, file-browser, remote-development


My dev VM is where the work happens, and my laptop is [just a window onto it](https://exitcode0.net/posts/dumb-terminal-dev-vm-tailscale-claude-code/). That post ended with a right-click [Send To entry that copies files to the VM over scp](https://exitcode0.net/posts/dumb-terminal-dev-vm-tailscale-claude-code/#getting-files-from-the-laptop-to-forge). Getting files back out was still a mess. An agent on the VM would build a zip or render a PDF, and the way to fetch it was a throwaway Python web server on whatever port was free.

So the VM now has a small read-only file browser over my home folder, and it signs me in with a passkey. No password exists for it. Tailscale Serve provides the HTTPS, which turned out to be the part passkeys care most about.

**The short version:**

- Passkeys only work on HTTPS, on a real hostname. An IP address is refused outright.
- `tailscale serve` gives a container both, in one command, with a certificate browsers already trust.
- The server is one Go binary using [go-webauthn](https://github.com/go-webauthn/webauthn). The image is 16.7 MB and the container sits at about 3 MiB of RAM.
- The first passkey is enrolled with a one-time link printed on the server. After that, there's nothing to phish and nothing to rotate.

## Why put a login on something that's already on a tailnet

A tailnet decides which devices can connect. It doesn't know who's holding the device. A home folder on a dev machine has SSH keys, `.env` files and half-finished everything in it, and I didn't want that one unlocked phone away from anyone.

A passkey asks the device to prove it's me, with a fingerprint or a PIN, every time a session starts. The two layers do different jobs: Tailscale keeps the page off the internet, and the passkey keeps it mine.

## What you need

- A machine on a tailnet with Docker. Mine is the dev VM, `forge`.
- MagicDNS and HTTPS certificates switched on for the tailnet. My [Home Assistant HTTPS with Tailscale post](https://exitcode0.net/posts/homeassistant-tls-with-tailscale/) covers turning those on.
- A browser or password manager that can store passkeys.

## How it fits together

```text
browser ──HTTPS──> tailscale serve :8900 ──HTTP──> container on 127.0.0.1:8900
                   (certificate for                 (Go binary, home folder
                    forge.your-tailnet.ts.net)       mounted read-only)
```

The container listens on localhost only. Nothing can reach it except through Tailscale Serve, which terminates TLS and adds a header saying which tailnet user made the request.

## The container

```yaml
services:
  forge-files:
    build: .
    image: forge-files:local
    container_name: forge-files
    restart: unless-stopped
    network_mode: host # listens on 127.0.0.1 only, tailscale serve does the TLS
    user: "1000:1000"
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 256m
    pids_limit: 64
    environment:
      ROOT: /home/you
      DATA_DIR: /data
      LISTEN: 127.0.0.1:8900
      RP_ID: forge.your-tailnet.ts.net
      ORIGIN: https://forge.your-tailnet.ts.net:8900
      USER_NAME: you
      SESSION_DAYS: "30"
    volumes:
      - /home/you:/home/you:ro
      - /home/you/.local/share/forge-files:/data
```

The home folder is mounted `:ro` and the container's own filesystem is read-only too. The only writable path is `/data`, which holds one JSON file of passkey public keys and session hashes.

The image is a `scratch` image with a single static binary in it:

```dockerfile
FROM golang:1.26-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /forge-files .

FROM scratch
COPY --from=build /forge-files /forge-files
USER 1000:1000
ENTRYPOINT ["/forge-files"]
```

There's no shell in there and no package manager. `docker images` reports 16.7 MB, and `docker stats` shows 3.3 MiB of memory after a week of use.

## HTTPS with Tailscale Serve

```bash
docker compose up -d --build
sudo tailscale serve --bg --https=8900 http://127.0.0.1:8900
```

You run the second command once. `--bg` makes it persist across reboots. Check it with:

```text
$ tailscale serve status
https://forge.your-tailnet.ts.net:8900 (tailnet only)
|-- / proxy http://127.0.0.1:8900
```

"Tailnet only" is the important phrase. This is Serve, not Funnel, so the page isn't on the public internet.

## The WebAuthn part, in Go

Two settings tie a passkey to a site. The **RP ID** is the hostname the passkey belongs to. The **origin** is the full address the browser is on, scheme and port included.

```go
wa, err := webauthn.New(&webauthn.Config{
    RPID:          cfg.rpID,              // forge.your-tailnet.ts.net
    RPDisplayName: "forge files",
    RPOrigins:     []string{cfg.origin},  // https://forge.your-tailnet.ts.net:8900
    AuthenticatorSelection: protocol.AuthenticatorSelection{
        UserVerification: protocol.VerificationRequired,
    },
})
```

`VerificationRequired` means the device must check it's you, by fingerprint, face or PIN. Without it, some authenticators will sign in on a tap alone.

Sign-in has no username box. The server asks for any passkey that belongs to this site:

```go
opts, sd, err := a.wa.BeginDiscoverableLogin(
    webauthn.WithUserVerification(protocol.VerificationRequired))
```

For that to work, the passkey has to be stored as a discoverable credential when it's created:

```go
opts, sd, err := a.wa.BeginRegistration(user,
    webauthn.WithResidentKeyRequirement(protocol.ResidentKeyRequirementRequired),
    webauthn.WithExclusions(exclude),
)
```

`WithExclusions` lists the passkeys already registered, so the same device can't enrol twice.

![The sign-in page: a card titled forge files, a line saying the files are read only, and a single green button labelled Sign in with a passkey](https://exitcode0.net/images/passkey-login-self-hosted-file-browser-tailscale-serve-login.jpg)

After a successful sign-in the server sets a session cookie. The cookie holds a random token, and the server stores only its SHA-256 hash with an expiry 30 days out. Someone who reads the state file gets no usable sessions from it.

```go
http.SetCookie(w, &http.Cookie{
    Name: sessionCookie, Value: tok, Path: "/",
    MaxAge: int(a.cfg.sessionTTL.Seconds()), HttpOnly: true,
    Secure: strings.HasPrefix(a.cfg.origin, "https://"), SameSite: http.SameSiteLaxMode,
})
```

## Enrolling the first passkey

A passkey-only site has a bootstrap problem: you can't sign in to add your first passkey. The answer is a one-time link that only someone with a shell on the server can produce:

```text
$ docker exec forge-files /forge-files enrol
https://forge.your-tailnet.ts.net:8900/_/login?enrol=9f2c...
```

Open it on the device you want to enrol and press **Create passkey**. The link works once and expires after 24 hours. The code is checked when registration starts and again, under a lock, when it finishes, so two browsers racing on one link can't both get in.

Once you're signed in, **Add passkey** registers another device without a link. To remove one, delete its entry from `creds` in the state file and restart the container.

## Things that tripped me up

### An IP address can't be an RP ID

I reach every other dev server on that VM by its tailnet IP, so that's the obvious thing to try here. Set `RP_ID` to an IP and the WebAuthn library refuses to start:

```text
error occurred validating the configuration: field 'RPID' is not a valid domain
string: the value must be a domain and not an IP address
```

Passkeys are bound to a domain name. That's what stops a lookalike site from using them. So the page needs a hostname and a certificate for it, and Tailscale Serve hands you both.

### The port is in the origin and not in the RP ID

`RP_ID` is `forge.your-tailnet.ts.net`. `ORIGIN` is `https://forge.your-tailnet.ts.net:8900`. Put the port in the RP ID, or leave it out of the origin, and every sign-in fails. A handy side effect is that a passkey made for port 8900 belongs to the hostname, so a second service on another port of the same machine could accept the same RP ID.

### Password managers don't all return the same object

Browsers have a `toJSON()` on the credential they hand back. Password manager extensions that step in to supply the passkey don't all implement it properly. The page builds the JSON by hand with its own base64url helpers:

```js
const enc = (buf) => {
  let s = '';
  new Uint8Array(buf).forEach((b) => (s += String.fromCharCode(b)));
  return btoa(s).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
};
```

### Your home folder is full of HTML

A file browser that serves `report.html` as a web page is running that file's JavaScript on its own origin, next to its own session cookie. Every text file here, HTML and SVG included, goes out as `text/plain`. Images, PDFs, audio and video open in the browser. Everything else downloads.

```go
// Text of any kind is sent as text/plain, so HTML
// and SVG from the home directory never run as pages on this origin.
if textExt[ext] {
    return "text/plain; charset=utf-8"
}
```

### Symlinks need checking after they're followed

Cleaning `..` out of a URL isn't enough, because a symlink inside the home folder can point anywhere. The path is resolved first and compared second:

```go
real, err := filepath.EvalSymlinks(full)
if err != nil {
    return "", err
}
if real != a.cfg.root && !strings.HasPrefix(real, a.cfg.root+string(filepath.Separator)) {
    return "", fs.ErrPermission
}
```

### Hidden isn't blocked

Dotfiles are hidden from listings until you press **Show hidden**. A direct URL to one still works for anyone signed in. I left it that way on purpose, because sometimes the file I want is `.env.example`, but don't mistake a tidy listing for access control.

## Using it

![A folder listing for code, garden-planner, out with a paste-a-path box, a filter box, sort buttons and a Zip this folder button, and plan.zip highlighted in green](https://exitcode0.net/images/passkey-login-self-hosted-file-browser-tailscale-serve-listing.jpg)

A path under the home folder maps straight onto the URL, so `~/code/garden-planner/out/plan.zip` is `/code/garden-planner/out/plan.zip`.

- **Paste a path.** The bar at the top takes `/home/you/...`, `~/...` or a relative path, and opens the folder with that file highlighted. It strips quotes, backticks and a `:42` line suffix, because paths copied out of a terminal come with all three.
- **Zip this folder** streams the folder as a zip. Add `?zip` to any folder URL for the same thing.
- **Links work too.** `/_/go?p=<path>` opens a file's folder with the file highlighted. Agents on the VM now end their replies with one of those, and I tap it on whichever device I'm holding.

Every download and sign-in is logged with the Tailscale login that made it, taken from the `Tailscale-User-Login` header Serve adds:

```text
$ docker logs forge-files
2026/11/22 15:02:11 login ok passkey="2026-11-22 Win32" from="you@example.com"
2026/11/22 15:02:40 get "/code/garden-planner/out/plan.zip" (1.7 MB) from="you@example.com"
```

## Where's the code

It's about a thousand lines of Go in one file, with go-webauthn as its only direct dependency, and I haven't published it yet. The snippets above are the parts that took thought. The rest is a directory listing and a zip writer.

## Troubleshooting

- **"Cancelled, or no passkey for this site was offered."** The browser found no passkey for this hostname. Check you're on the tailnet name and not an IP or a different port's bookmark.
- **The container exits at start with "not a valid domain string".** `RP_ID` is an IP address or has a scheme or port in it. It's the bare hostname.
- **Sign-in fails after it worked yesterday.** Compare `ORIGIN` with the address bar, character for character. A changed port or a trailing path breaks it.
- **"This browser has no passkey support."** The page was opened over plain HTTP. Browsers only offer WebAuthn on HTTPS or `localhost`.
- **Certificate error on the tailnet name.** HTTPS certificates aren't enabled for the tailnet yet, or `tailscale serve` isn't running. `tailscale serve status` shows which.
- **The enrolment link says it's wrong or used.** They're single use and last 24 hours. Print another.

## No more port 8000

The rule on that VM now is that nobody, human or agent, starts a throwaway web server to hand over a file. The Send To menu puts files on forge, a link takes them off again, and there's no password anywhere in the loop.

## Or just hand this page to your agent

An agent can build its own version of this from the page, and it'll go faster if it asks you a few things first.

```text
Read https://exitcode0.net/posts/passkey-login-self-hosted-file-browser-tailscale-serve/ and build me a read-only file browser with passkey login behind Tailscale Serve, using Go and go-webauthn as the post describes. Before you write the compose file, ask me which folder to expose, which port to use (check it's free first), and my machine's full tailnet hostname. Never use an IP address as the RP ID. Mount the folder read-only and bind the container to 127.0.0.1 only. Show me the tailscale serve command and wait for me to run it myself, since it needs sudo and changes what my tailnet can reach. Never use tailscale funnel. Serve text files, HTML and SVG as text/plain. When it's running, print a one-time enrolment link for me and don't open it yourself.
```

The page gives the agent the compose file, the Dockerfile, the WebAuthn calls and the six mistakes to avoid. Only you know your tailnet name, which folder you're happy to expose, and which device should hold the first passkey.

Enrol your phone while you're at it. The first time a build finishes while you're in the kitchen, you'll be glad of it.

Enjoy. ✌️


---
Markdown version of https://exitcode0.net/posts/passkey-login-self-hosted-file-browser-tailscale-serve/ for agents and readers who prefer plain text. The HTML page has the comments, cover image and related posts.
