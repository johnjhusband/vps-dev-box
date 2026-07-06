# Lessons learned

The gotchas that cost real debugging time. These are the reason this repo exists.

## 1. Do NOT enable tmux `mouse on` with webtmux

webtmux implements its **own** scroll: wheel-up / swipe-up sends a message that puts tmux into copy-mode and scrolls. If you also set `set -g mouse on` in tmux, both systems fight over the same wheel events and scrolling becomes intermittent — works once, then dies after you reconnect a tab.

**Fix:** leave tmux mouse mode **off** (the default). webtmux's scroll then works and holds across reconnects.

> If you were using plain `ttyd` instead, it's the opposite — `ttyd` has no built-in scroll, so *there* you'd want `set -g mouse on`. Don't mix the two mental models.

## 2. `KillMode=process` — or a restart destroys every session

A tmux server started by the web frontend's systemd service lives **inside that service's cgroup**. With the default `KillMode=control-group`, `systemctl stop`/`restart` kills the *entire* cgroup — including the tmux server and every session and window in it.

This bit hard: swapping the frontend once took down a live session with running work.

**Fix:** set `KillMode=process` in the unit (see [`config/webtmux.service`](config/webtmux.service)). Then stopping/restarting the frontend kills only the frontend process; the tmux server (and your sessions) survive. The frontend just re-attaches on restart via `tmux new-session -A -s main`.

## 3. webtmux vs ttyd — pick for the feature you need

| | webtmux | ttyd |
|---|---|---|
| On-screen buttons (new/split/switch) | ✅ | ❌ (bare terminal) |
| Built-in scroll (wheel/swipe → copy-mode) | ✅ | ❌ (use tmux `mouse on`) |
| Maturity | young | very mature (12k★) |
| Phone-friendly | ✅ | keyboard only |

If you want touch controls on a phone, use **webtmux**. If you want a bulletproof bare terminal and don't need buttons, `ttyd` is rock-solid. Don't swap one for the other to fix a bug without checking the tradeoff — the on-screen controls are webtmux's whole point.

## 4. WebSocket origin behind a reverse proxy

webtmux (gotty) rejects WebSocket connections from a different origin by default. Behind Caddy the browser's `Origin` is your public domain, so set `GOTTY_WS_ORIGIN` to match it:

```
GOTTY_WS_ORIGIN=^https?://tmux\.example\.com(:[0-9]+)?$
```

Caddy's `reverse_proxy` handles the WebSocket upgrade transparently — no extra config needed there.

## 5. Bind to localhost; let Caddy face the internet

Run webtmux on `127.0.0.1:8080` (`GOTTY_ADDRESS=127.0.0.1`). Only Caddy (80/443) is public. This keeps the terminal off the open internet and gives you TLS + a clean auth boundary.

## 6. Truecolor inside tmux (for TUIs like Claude Code, vim, etc.)

If you run a truecolor TUI **inside** tmux, tmux with `default-terminal screen-256color` and no RGB capability will squash 24-bit colors down to 256 — so theme changes appear to do nothing. Enable passthrough:

```tmux
set -g default-terminal "tmux-256color"
set -ga terminal-features ",*:RGB"
```

## 7. Only new output re-colors

A terminal cannot repaint scrollback. Any color/theme change only affects text drawn *after* the change — the history above stays as it was. Judge changes from the next line down.

## 8. Sizing

- One active session ≈ ~0.5 GB. Idle sessions page to swap.
- 4 GB RAM + 8 GB swap comfortably holds one active session plus several idle ones.
- An optimized headless Linux idles at ~150–300 MB — the OS is a rounding error; the sessions set the size.
