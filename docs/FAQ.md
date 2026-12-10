# FAQ

Questions this project gets asked first. See the [README](../README.md) for
the full picture, and the
[security model](../README.md#security-model-read-this-first) for the part
that matters most.

## Why not plain ttyd?

serverjack is ttyd plus the parts ttyd doesn't have: a session list, a
launcher for shells and coding agents, and a phone soft-key row for keys a touch
keyboard doesn't send (Esc, Tab, Ctrl, arrows). It runs ttyd behind its own reverse proxy on a private Unix
socket rather than publishing it directly, so every request passes
serverjack's checks — the peer-uid check, the identity check, the `Host:`
check — before a single byte reaches the terminal. If you already have a
ttyd setup you like, keep it; serverjack is for when you also want the
launcher and the session list.

## Why not Claude's own remote control, or Codex's?

Use them. Claude Code's Remote Control and Codex's remote pairing cover
starting and driving *their* agent from *their* app — Claude's server mode
can open several new sessions in a directory you pick, not just follow one
already running — and serverjack doesn't try to compete: no agent status,
no notifications, no chat UI. serverjack is a small private front door for
everything around that: a shell, the `sudo` prompt an agent can't answer for
itself, an existing tmux session, a coding CLI that has no remote-control
feature of its own, and the vendor tools' own install/login/server steps —
doing those from a phone screen is the painful part. In practice most of
what you open with it is a shell or a paste-and-run command.

## Why Tailscale and not a password?

A password serverjack made up would be one more secret to store, rotate, and
leak. Tailscale already knows which of your devices are yours, so publishing
through `tailscale serve` means only devices on your Tailscale network,
subject to your own access rules, can even open a connection — everyone else
gets no listener to talk to, not a login page to guess at. The tradeoff is
real and it's stated plainly, not hidden: serverjack has no password of its
own, so anyone who can reach it gets a shell as the account running it, and
identity comes entirely from Tailscale, or from your own reverse proxy, never
from serverjack itself.

## Does it phone home?

No. serverjack sends no telemetry, no analytics, no crash reports, and it
never checks for updates on its own — the running app (`bin/serverjack`
itself) has no code path that makes an outbound request. The outbound
requests that do exist are the ones you trigger yourself, all over HTTPS
with pinned/checksum-verified downloads:

- the installer (`install.sh`, run once by `curl | bash` or a git checkout)
  downloading the ttyd and fzf binaries from GitHub, checked against sha256
  hashes pinned in the install script itself, not fetched from the same
  host as the binaries;
- `serverjack-ctl update`/`rollback`, when you run them, downloading a
  release archive from GitHub (or a mirror you configured);
- the "Update serverjack" shortcut on a git checkout running `git pull`,
  same as running it yourself.

Beyond that, the only network traffic is what you generate: your browser
talking to serverjack over your Tailscale network, and whatever the coding
agents you start do on their own.

## Does it work without Tailscale?

Yes. Tailscale is optional but recommended, because it handles
authentication for you with no extra setup. Without it, put serverjack
behind a reverse proxy that authenticates on its own — a VPN-only interface,
mTLS, or an SSO proxy like oauth2-proxy or Authelia — and never expose the
plain port to the internet. `examples/nginx.conf` is a working starting
point: one backend, the WebSocket upgrade passed through, and the identity
header stripped from the client and set only by a proxy that has actually
verified the user.

## What does the installer ask, and what needs root?

The one-command install (`curl | bash` the bootstrap) hands off to
`bin/serverjack-setup`, which asks, on your terminal, everything
`install.sh` itself never does: missing prerequisites (tmux, curl, python3,
`ss`, tar, `sha256sum`, `flock`, ca-certificates); whether to install/sign in
to Tailscale, or skip `tailscale serve` for your own reverse proxy; if
publishing, who may reach it (`SERVERJACK_ALLOW`); whether other Linux
accounts share the machine (`--unix` instead of a shared port); and the
two one-time root steps below, which it runs for you instead of only
printing.

Root is needed for a short, fixed list of things, every one of them offered with the
exact command shown first and run only on your explicit yes:

- **Missing packages**, via `sudo apt-get install -y <names>` — never
  `apt-get upgrade`, and only the packages actually missing.
- **`sudo tailscale up`**, if Tailscale needs installing or isn't signed in —
  prints the login URL and waits (up to 10 minutes) for it to become active.
- **`sudo loginctl enable-linger $USER`** (so the systemd user units start at
  boot, not just at login) and **`sudo tailscale set --operator=$USER`** (so
  `tailscale serve` doesn't need sudo afterward) — both one-time per machine.
  `--unix` mode needs one more, `sudo tailscale serve ...`, because
  Tailscale won't proxy to a Unix socket for anyone but root.

serverjack itself never runs as root and refuses outright if you try — every
file it installs, the tmux server, the units, all belong to your ordinary
account. If there's no terminal to ask a still-unanswered question on (a
`curl | bash` with no answers appended looks like this from the inside — its
own stdin is the download, which is exactly why prompts read `/dev/tty`
instead), or a sudo step is refused, setup prints precisely what's left to do
and stops — it never falls back to a broader-access configuration to avoid
asking. Answer everything up front instead by appending the same flags
`install.sh` takes (`--no-serve`, `--tcp`/`--unix`, `--port N`,
`--https-port N`, `--title NAME`) to the bootstrap command; each one skips
its matching question.
