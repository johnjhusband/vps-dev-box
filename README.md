# vps-dev-box

Turn a cheap, always-on VPS into a **browser-accessible tmux dev box** you can reach from any device — laptop or phone — with no SSH client or native app. Open a URL, log in, and you're dropped into a persistent tmux session with on-screen controls to create, switch, and split sessions.

Built and validated on a Hetzner **cx23** (2 vCPU / 4 GB RAM + 8 GB swap, ~$6.50/mo).

## What you get

- **Browser terminal** at `https://tmux.example.com` — works on laptop and phone.
- **Persistent tmux** — sessions survive dropped connections, closed tabs, laptop sleep, and service restarts.
- **On-screen controls** — buttons for new / split / switch, so you never have to type `Ctrl+b` on a phone.
- **Auth + TLS** — HTTP basic auth behind Caddy with automatic Let's Encrypt certificates.
- **Runs as a non-root user** — the browser terminal *is* your real coding environment.

## Architecture

```
Browser ──HTTPS──▶ Caddy (:443, auto Let's Encrypt)
                     └─reverse_proxy─▶ webtmux (127.0.0.1:8080, HTTP basic auth)
                                          └─attaches─▶ tmux session "main"  (runs as your user)
```

- **[webtmux](https://github.com/chrismccord/webtmux)** — a gotty-based web terminal with tmux-specific UI: a session picker, pane/window buttons, and mobile touch controls. Chosen over plain `ttyd` specifically for those on-screen controls (see [LESSONS.md](LESSONS.md)).
- **[Caddy](https://caddyserver.com)** — TLS termination and reverse proxy with auto-renewing certs.
- **tmux** — the persistent session server. The web frontend only *attaches*; it never owns the sessions.

## Requirements this satisfies

1. Any-device browser access — no SSH client or app.
2. Pick an existing session or start a new one, from the browser.
3. On-screen controls (buttons), usable on a phone.
4. Reliable scrolling that holds across reconnects.
5. Sessions never die on a restart.
6. Auth + TLS.
7. Runs as a non-root coding user.

## Get started

- **[SETUP.md](SETUP.md)** — step-by-step build.
- **[LESSONS.md](LESSONS.md)** — the gotchas that cost real debugging time. Read these; they're the reason this repo exists.
- **[PROJECT.md](PROJECT.md)** — the original project brief / mental model.

## Configuration files

- [`config/webtmux.service`](config/webtmux.service) — systemd unit for webtmux
- [`config/webtmux.env.example`](config/webtmux.env.example) — environment (copy to `/etc/webtmux.env`, fill in real credential)
- [`config/Caddyfile`](config/Caddyfile) — reverse proxy + TLS
