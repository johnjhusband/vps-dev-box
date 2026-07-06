# Setup

Replace `YOURUSER`, `tmux.example.com`, and `YOUR_VPS_IP` throughout. Commands run as root unless noted.

Assumes Ubuntu 22.04/24.04 or Debian 12, a domain you control, and DNS you can edit.

## 1. Base system + swap

```bash
apt update && apt upgrade -y
apt install -y git tmux curl ufw

# swap (recommended if RAM < 8 GB; lets idle sessions page out)
fallocate -l 8G /swapfile && chmod 600 /swapfile
mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

## 2. Coding user (non-root)

Run the terminal as a normal user, not root — the browser session becomes your real working environment.

```bash
useradd -m -s /bin/bash YOURUSER
echo 'YOURUSER ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/YOURUSER
chmod 440 /etc/sudoers.d/YOURUSER
# add your SSH public key so you can still get in over SSH:
install -d -m700 -o YOURUSER -g YOURUSER /home/YOURUSER/.ssh
echo 'ssh-ed25519 AAAA...your-key' >> /home/YOURUSER/.ssh/authorized_keys
chown YOURUSER:YOURUSER /home/YOURUSER/.ssh/authorized_keys
chmod 600 /home/YOURUSER/.ssh/authorized_keys
```

## 3. DNS

Point an `A` record at the box (any DNS provider):

```
tmux.example.com.  A  YOUR_VPS_IP
```

Wait for it to resolve (`dig +short tmux.example.com`) before Caddy tries to get a cert.

## 4. webtmux

```bash
# prebuilt binary from the webtmux repo (pick your arch)
curl -fsSL https://raw.githubusercontent.com/chrismccord/webtmux/main/builds/webtmux-linux-amd64 \
  -o /usr/local/bin/webtmux
chmod +x /usr/local/bin/webtmux
```

Create `/etc/webtmux.env` from [`config/webtmux.env.example`](config/webtmux.env.example) and set a **strong** credential:

```bash
# generate a strong password
openssl rand -hex 16
```

`chmod 600 /etc/webtmux.env`. Install [`config/webtmux.service`](config/webtmux.service) to `/etc/systemd/system/`, then:

```bash
systemctl daemon-reload
systemctl enable --now webtmux
```

webtmux now listens on `127.0.0.1:8080` (not exposed directly — Caddy fronts it).

## 5. Caddy (TLS + reverse proxy)

```bash
apt install -y debian-keyring debian-archive-keyring apt-transport-https curl gnupg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' > /etc/apt/sources.list.d/caddy-stable.list
apt update && apt install -y caddy
```

Put [`config/Caddyfile`](config/Caddyfile) at `/etc/caddy/Caddyfile` (edit the domain), then `systemctl restart caddy`. Caddy fetches a Let's Encrypt cert automatically and renews it.

## 6. Firewall

```bash
ufw allow OpenSSH
ufw allow 80/tcp     # ACME http-01 challenge
ufw allow 443/tcp
ufw enable
```

## 7. Verify

```bash
curl -so /dev/null -w '%{http_code}\n' https://tmux.example.com/                 # 401 (auth required)
curl -so /dev/null -w '%{http_code}\n' -u YOURUSER:PASS https://tmux.example.com/ # 200
```

Open `https://tmux.example.com` in a browser, log in, and you're in tmux `main`.

## Using it

- **New session:** the on-screen buttons, or `Ctrl+b` then `:new -s NAME`.
- **Switch sessions:** `Ctrl+b` then `s`.
- **Scroll:** just wheel/swipe up (webtmux handles it — **do not** enable tmux `mouse on`; see [LESSONS.md](LESSONS.md)).
- **Detach:** close the tab; the session keeps running.
