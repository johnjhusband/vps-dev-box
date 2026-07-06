# VPS Dev Box — Project Brief

**Created:** 2026-07-05
**Location:** `/home/john/vps-dev-box`
**Status:** Not started — waiting on VPS connection details before any commands run against the box.

---

## Goal

Take an existing **Hetzner VPS** and turn it into John's always-on development box. Run **multiple parallel instances of tmux + Claude Code** on it, so that from *any* device (Linux laptop, Windows laptop, phone) John reaches the same files, folders, and context. Kill the current mess of "some files on the Linux box, some on Windows, some on GitHub."

**Mental model:** tmux is the always-on brain on the server. SSH is how laptops reach it. Remote Control is how the phone reaches it. If any connection drops, the work never stops — just reconnect.

---

## Open Questions (ANSWER THESE FIRST — nothing was answered yet)

1. **VPS connection** — IP address and SSH username (e.g. `john@1.2.3.4`). Can `/home/john` (this box) already SSH into it, or does a key/password need setting up first?
2. **VPS specs** — how much RAM? Decides whether we add 4 GB swap (recommended under 8 GB).
3. **Repos** — which GitHub repo(s) to clone onto it first? Candidates from existing work: DOPA (`johnjhusband/dopa`), re-crm, others.
4. **Execution model** — should Claude drive setup by SSHing into the VPS from here, or does John run commands on the VPS himself while Claude produces the runbook/scripts?

## Known account facts (from memory)

- GitHub username: **johnjhusband**. SSH key is **read-only** — must use **HTTPS + PAT** for git push. `gh` CLI is authenticated.
- Anthropic plan: assume **Pro/Max** (needed for Remote Control). Auth via subscription login, **NOT** `ANTHROPIC_API_KEY` (API key breaks Remote Control).
- Existing projects on the local box: DOPA (`/home/john/dopa`), re-crm (`/home/john/re-crm`), price-scanner-app, Hyper-Vibe, minecraft-macros.

---

## The Runbook (source material John provided)

Start-to-finish setup for Claude Code on an always-on VPS, reachable from laptops (SSH) and phone (Remote Control), supporting multiple parallel instances.

### Assumptions
- VPS runs Ubuntu 20.04+ or Debian 10+.
- Can SSH in as a non-root user with sudo. Replace `youruser` / `YOUR_VPS_IP`.
- Claude Pro or Max plan.
- Project in a GitHub repo.
- Sizing: 4 GB RAM = one instance. For 3–4 parallel instances + build/test, use 8 GB+ and add swap.

### Step 1 — Prepare the box
```bash
ssh youruser@YOUR_VPS_IP
sudo apt update && sudo apt upgrade -y
sudo apt install -y git tmux
```
Add 4 GB swap (recommended under 8 GB RAM):
```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### Step 2 — Install Claude Code (native installer, no Node.js)
```bash
curl -fsSL https://claude.ai/install.sh | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
claude --version     # need 2.1.52+ for Remote Control
claude doctor
```
Binary lands at `~/.local/bin/claude`.

### Step 3 — Authenticate (Pro sub, no browser on server)
Run `claude` once; it prints a URL. Paste that URL into a browser on a laptop, complete sign-in, credentials save back to the server. If URL expires, run `claude` again.
- Do NOT use `ANTHROPIC_API_KEY` (bills per-token, breaks Remote Control).
- Alternative: on a laptop with Claude Code, run `claude setup-token`, complete browser login, copy token, then on VPS `export CLAUDE_CODE_OAUTH_TOKEN="<token>"` and add to `~/.bashrc`.

### Step 4 — Get repo onto the server
Private repo needs GitHub access (PAT or SSH deploy key). Token method:
```bash
git clone https://github.com/youruser/yourrepo.git
# password prompt = paste GitHub PAT, not GitHub password
cd ~/yourrepo
ls CLAUDE.md   # if missing, start claude and run /init, then commit it
```

### Step 5 — Start Claude in a persistent tmux session
```bash
tmux new -s claude
cd ~/yourrepo
claude
```
Detach: **Ctrl+B**, release, then **D**. Session keeps running.
Reattach: `tmux attach -t claude`. Survives dropped connections, closed laptops, laptop reboots. Only a VPS reboot or killing the session ends it.

### Step 6 — Reach it from any laptop
```bash
ssh youruser@YOUR_VPS_IP
tmux attach -t claude
```
Same live session, same state. Detach with Ctrl+B then D, pick up on next machine. Nothing to sync.

### Step 7 — Reach it from phone (Remote Control)
Requires Claude Code v2.1.52+ and Pro/Max. While attached to tmux, inside Claude type `/remote-control`. It prints a URL + QR code. Scan with Claude app or open URL in browser. Steer same session from phone.
- Make automatic: `/config` → *Enable Remote Control for all sessions* = true.
- Only outbound HTTPS (443) — no inbound ports opened.
- One remote connection per Claude process. Each parallel instance gets its own Remote Control session.
- ~10-min network timeout drops the Remote Control link (tmux untouched). Reconnect: `tmux attach`, then `/remote-control` again.
- Permission prompts still need approval. `--dangerously-skip-permissions` reportedly does NOT work with Remote Control yet.

### Step 8 — Multiple parallel instances (git worktrees)
**Rule:** never point two Claude instances at the same directory — they corrupt each other. Each gets its own git worktree (separate dir, separate branch) and its own tmux session.
```bash
cd ~/yourrepo
git worktree add ../yourrepo-auth -b auth
git worktree add ../yourrepo-api  -b api
tmux new -d -s auth -c ~/yourrepo-auth   # -d = create detached
tmux new -d -s api  -c ~/yourrepo-api
tmux attach -t auth   # inside: run claude, give task, Ctrl+B D
tmux attach -t api
tmux ls               # list all sessions
git worktree remove ../yourrepo-auth   # cleanup after merge
```
- Parallel runs share the same account rate limits — consume faster. 2–5 at once comfortable on 8 GB.
- Tools like Claude Squad or workmux automate create/launch/merge/cleanup.

### Step 9 — Harden the server
SSH keys instead of passwords (per laptop):
```bash
ssh-keygen -t ed25519          # only if laptop has no key
ssh-copy-id youruser@YOUR_VPS_IP
```
Once ALL laptops use keys, disable password login:
```bash
sudo sed -i 's/^#*PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```
(Confirm key login from a second terminal BEFORE closing session.)
Firewall (only SSH inbound; Remote Control is outbound-only):
```bash
sudo ufw allow OpenSSH
sudo ufw enable
```
Secrets — off GitHub, readable only by you:
```bash
chmod 600 ~/yourrepo/.env
grep -qxF '.env' ~/yourrepo/.gitignore || echo '.env' >> ~/yourrepo/.gitignore
```
Block Claude from reading them in `~/yourrepo/.claude/settings.json`:
```json
{ "permissions": { "deny": ["Read(./.env)"] } }
```

### Daily cheat sheet
```bash
# Connect from any laptop
ssh youruser@YOUR_VPS_IP
tmux attach -t claude          # or: tmux ls

# Inside a session
/remote-control                # URL/QR for phone
Ctrl+B then D                  # detach, leaves it running

# New parallel task
git worktree add ../yourrepo-<name> -b <name>
tmux new -d -s <name> -c ~/yourrepo-<name>
tmux attach -t <name>          # then run: claude

# Housekeeping
tmux ls
claude doctor
git worktree list
```

---

## Session note

This session (PID 805525, started Jul 04) was launched **without** `--dangerously-skip-permissions`, which is why Bash calls hit approval prompts. John is restarting Claude with the danger flag and pointing it at this file.

## Next action on restart

1. Read this file.
2. Get answers to the four Open Questions above (VPS IP/user, RAM, repos, execution model).
3. Then work Steps 1–9 of the runbook against the VPS.
