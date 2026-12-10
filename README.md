# serverjack

**Jack into your server.**

Your coding agents, from your phone. Lightweight, private, self-hosted.

[![CI](https://github.com/jackgillette006/serverjack/actions/workflows/ci.yml/badge.svg)](https://github.com/jackgillette006/serverjack/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/jackgillette006/serverjack)](https://github.com/jackgillette006/serverjack/releases)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/)

[Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md) · [FAQ](docs/FAQ.md) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)

![Demo: picking OpenCode and a project directory, starting a session, and landing in a live terminal, on a phone](docs/shots/demo.gif)

| Desktop | iPhone — landing | iPhone — terminal |
|---|---|---|
| ![Landing page on a desktop](docs/shots/desktop.png) | ![Landing page on iPhone](docs/shots/iphone-landing.png) | ![Terminal on iPhone](docs/shots/iphone-term.png) |

- One stdlib Python file — the app itself; the installer also fetches a
  prebuilt ttyd binary and fzf.
- Runs as your own account: no Node runtime, no root in daily use. The
  installer prints (or, on the guided path, offers to run) at most two or
  three one-time root commands — enable linger for boot start, the
  Tailscale operator grant for serve without sudo, and on a shared machine
  the one `sudo tailscale serve` a Unix socket needs — only when they're
  actually needed.
- Reachable only over Tailscale by default (`tailscale serve`); an unset
  allow-list admits anyone who can reach that route, a shared tailnet or a
  shared device included — set `SERVERJACK_ALLOW` to restrict it.
- Never phones home: serverjack itself has no telemetry, analytics or
  update checks (the installer/bootstrap does check GitHub for the latest
  release on `serverjack-ctl update`; Tailscale and any coding agent you
  install are each their own vendor's software, with their own behavior).
- Installs with one command.

## Quick start

Project page, with screenshots and what the guided setup asks:
**<https://jackgillette.com/serverjack/>**. The one-command install below is the same
thing the page serves as `curl -fsSL https://jackgillette.com/serverjack/install.sh | bash`
(a thin launcher, `bootstrap/launcher.sh` here, that fetches the release bootstrap).

Requirements: Linux, systemd, tmux, curl, and Python 3.10 or newer
recommended (3.9 still works but is end-of-life upstream). Tailscale is
optional but recommended.

```sh
curl -fsSL https://github.com/jackgillette006/serverjack/releases/latest/download/serverjack-bootstrap.sh | bash
```

That downloads one specific released version — checksummed, with the digest
embedded in the bootstrap script itself, not fetched separately — into
`~/.local/share/serverjack/`, points a `current` symlink at it, then hands off
to a short guided setup (`bin/serverjack-setup`) that asks, on your terminal,
whatever install.sh itself never does:

- missing prerequisites (tmux, curl, python3, iproute2, ...) — one
  `sudo apt-get install` you approve
- install/sign in to Tailscale, or skip `tailscale serve` for your own proxy
- who may reach it (an allow-list, if your tailnet has more than you on it)
- whether other Linux accounts share this machine (`--unix` instead of a port)
- the one-time root steps (`loginctl enable-linger`, `tailscale set
  --operator`) — offered and run for you, not just printed

It never guesses: if there's no terminal to ask on (this is what a plain
`curl | bash` with no answers waiting looks like), or sudo is refused, it
prints exactly what's left to do and stops — nothing is silently switched to
a broad-access default. Answer everything up front instead with the same
flags `install.sh` takes (`--no-serve`, `--tcp`/`--unix`, `--port N`,
`--https-port N`, `--title NAME`) appended to the command above, and it skips
straight past the matching questions. No checkout, no directory to remember.
**Who can reach it.** Single-user tailnet: nothing to set. Shared tailnet, or
devices shared with people outside your tailnet: set `SERVERJACK_ALLOW` to
the login(s) you want in (the guided setup proposes exactly this) — identity
headers come from `tailscale serve` and aren't set for tagged devices, and a
shared device can put someone else on the route. Machine shared with other
local accounts: `--unix`. See the [security model](#security-model-read-this-first).

Prefer to look before you run it?

```sh
curl -fsSLO https://github.com/jackgillette006/serverjack/releases/latest/download/serverjack-bootstrap.sh
less serverjack-bootstrap.sh          # it's short; read it
bash serverjack-bootstrap.sh
```

Update, roll back or uninstall afterwards with the lifecycle helper it also
installs, `~/.local/bin/serverjack-ctl` — it works from the terminal even if
the web UI is unhealthy:

```sh
serverjack-ctl status                 # channel, current/previous version, health
serverjack-ctl update                 # stage + activate the latest release, or --version X.Y.Z
serverjack-ctl rollback               # back to the previous version
serverjack-ctl uninstall              # remove the managed install; config and tmux stay
```

> The command above installs the latest published release (v1.4.0 and later
> ship the bootstrap asset; earlier tags predate it). If you're developing
> serverjack itself, clone the repository instead: see
> [Install (no sudo)](#install-no-sudo) below, which covers both paths side
> by side.

serverjack has no password of its own. Anyone who can reach it gets a shell as
the account running it. Keep it behind `tailscale serve` (what `install.sh`
sets up) or a reverse proxy with real authentication, never `tailscale
funnel`. On a shared machine, use `install.sh --unix`; set `SERVERJACK_ALLOW`
when the tailnet has other users. Read the full
[security model](#security-model-read-this-first) or the
[FAQ](docs/FAQ.md) before exposing the service.

## Why serverjack

Start Claude Code in the right project directory, paste the `sudo` command an
agent asked you to run, or kill the tmux sessions you're done with, from
your phone. serverjack is a web front door to a home server, reached over
Tailscale, your private network, from a phone or a laptop. Open a URL and you
get:

- **A real terminal.** [ttyd](https://github.com/tsl0922/ttyd) in an iframe,
  with session tabs, a tmux window picker, a phone [key row](#the-key-row)
  (Esc, Tab, Shift-Tab, Ctrl, ^C, Paste, Copy, arrows, PgUp/PgDn), and "Add
  to Home Screen" on iOS for a full-screen app with no browser chrome.
- **A paste-and-run box.** An agent tells you to run something it can't
  (`sudo apt install ...`, a service restart, a disk check); paste it into
  Shell and you land in that terminal watching it run.
- **Start a session.** Pick Shell or an installed agent (Claude Code, Codex,
  OpenCode, GitHub Copilot CLI, Gemini CLI) and a directory (defaults to
  `~`), and tap Start. A directory that doesn't exist yet is created as the
  session starts, so a shell or an agent in a new project is one step.
- **Sessions.** Every tmux session (tmux is the tool that keeps a terminal
  alive after you close the laptop) is a row at the top of the page. Open
  it, rename it, kill it, pop it out into its own window on a desktop, or
  hand it off to a real SSH client.
- **Agent servers.** A collapsed row per coding CLI that still needs
  something: install, log in, or start the background server the phone app
  connects to (Claude's remote-control server, Codex's daemon and pairing,
  OpenCode's server). A tool that's ready with nothing else to configure has
  no row here — it starts from Start a session.
- A CRT toggle skins the whole UI (off under `prefers-reduced-motion`); the
  full effect budget is documented in
  [docs/design/DESIGN.md](docs/design/DESIGN.md#crt-effects).

See [Why this and not X](#why-this-and-not-x) for how this compares to Claude
Code Remote Control, VibeTunnel, plain ttyd, and Zellij's web client, and the
[FAQ](docs/FAQ.md) for the rest: why not plain ttyd, why not the vendors' own
remote control, why Tailscale and not a password, and whether it phones home.

## Contents

- [Start a session](#start-a-session)
  - [Update serverjack](#update-serverjack)
- [Sessions](#sessions)
  - [tmux windows](#tmux-windows)
  - [The key row](#the-key-row)
  - [Scrolling, copying and keys](#scrolling-copying-and-keys)
- [Agent servers](#agent-servers)
  - [Start at boot](#start-at-boot)
- [Why this and not X](#why-this-and-not-x)
- [Security model, read this first](#security-model-read-this-first)
  - [Residual risk](#residual-risk)
- [FAQ](docs/FAQ.md)
- [Install (no sudo)](#install-no-sudo)
  - [Managed install (recommended)](#managed-install-recommended)
  - [Development install (git checkout)](#development-install-git-checkout)
  - [Two accounts on one machine](#two-accounts-on-one-machine)
  - [Updating and rolling back](#updating-and-rolling-back)
  - [Updating a git checkout](#updating-a-git-checkout)
  - [WSL](#wsl)
- [Configure](#configure)
  - [Tools](#tools)
- [Status line and /api/status](#status-line-and-apistatus)
- [Architecture](#architecture)
- [Tests](#tests)
- [Known limitations](#known-limitations)
- [Changelog](#changelog)
- [License](#license)

## Start a session

This is the reason serverjack exists. Coding agents can do almost everything
now except the things that need a password, a device, or a human at the
machine. When one stops and says "run this yourself", you are usually away
from the server with a phone in your hand.

Pick **Shell** or an installed agent, a directory (defaults to your chosen
default directory, `~` until you set one), and tap **Start**. With no
sessions running this card leads the landing page; once something is
running, the [Sessions](#sessions) list comes first and this card follows
it.

The directory field is a combobox, not a dropdown: start typing part of a
folder's name (anywhere it's nested, not just top-level) and a matching list
drops in below, ranked **least nested first** — a shallow match always beats
a deeper one, however exact the deeper one is; only at the same depth does
exact beat prefix beat substring. Children of a matching folder (found only
because the query is in their *parent's* name) always sort after every
direct name match, however shallow those children are, so drilling into a
folder never buries a real match under its own contents.

A typed name is a search. As you type, the folder with exactly that name is
highlighted (the shallowest, if there are several), or else the top match.
Enter (Go on a phone) fills the field with the highlighted folder and closes
the list, and a second Enter starts the session; tapping **Start** while the
list shows a highlight starts in that folder straight away. Arrow keys (or
the mouse) move the highlight. If nothing matches, the list's only row is **+
New folder `~/name`**, and that is what Start creates. With the list
dismissed (Escape), Start uses a name only when exactly one folder has that
name; anything less certain (a partial name, several folders of that name, or
only a new one) shows the list again instead, so a folder you haven't seen is
never used. To make a new folder, pick that row or type a path (anything with
a `/` or a leading `~`, DIR_ROOTS or not, and `.`), which is used exactly as
typed. The folder is created when the session actually starts, never before:
a start refused for its name leaves nothing behind. **Tab** fills the
highlighted (or first) match with a trailing `/` and shows *its* children, so
you can drill down the way shell completion works, but only once you've typed
or arrowed; Tab and Shift+Tab out of an untouched field just move on. The
**›** at the end of a row does the same drill-down with a tap or click (on a
touch screen it's a full-height target), clicking or tapping the row picks
it, and the list scrolls with a swipe. The list sits in the page under the
field, on a phone and a desktop alike, pushing what's below it down rather
than covering it, so the next field or button is always where you aim.

Leave the field empty and a session starts in your **default directory**,
shown at the start of the placeholder: "`~ · folder name or path`", or
"`~/projects · folder name or path`" once you have set one. It starts out as
`~`, but the muted line at the bottom of the card, under Start — "Starts in
`~` · change" — expands an inline picker of its own to set a different one;
save it there and every picker on the page (every tool card, Add a shortcut,
the terminal's own new-session panel) picks it up immediately, a relative
path you type resolves against it instead of `~`, and the empty-query
suggestion list leads with it and its own children before falling into `~`
and the rest. It's stored in `prefs.json`, and `SERVERJACK_DEFAULT_DIR` — see
[Configure](#configure) below — sets a fallback for when nobody's chosen one
yet.

- **Shell** opens a plain login shell, or — type a command first — runs it
  **in front of** that login shell: an interactive `sudo` prompt works,
  anything that asks a question (apt, a login flow, a confirmation) works,
  and when the command finishes the session stays open at a prompt so you can
  see the output instead of watching it vanish. The command waits (at most
  5 seconds) for your terminal to open before it starts, so its echoed
  `$ <command>` line is laid out for your screen and stays in view above a
  password prompt, whatever the width.
- An **agent** just runs its plain command (`claude`, `codex`, ...) in the
  directory you picked. There's no separate "remote control" or "server"
  choice here — those are background processes the phone apps connect to,
  and live in [Agent servers](#agent-servers) below.

Naming the session is optional — leave it blank and it is named for the type
and directory instead (a shell in `~/projects/3d-lab` becomes `shell-3d-lab`,
`claude` in `~/projects/game` becomes `claude-game`; a command names it after
what it runs, skipping `sudo`/`env`/`nice` and their options, so
`sudo -u postgres psql` becomes `psql`). The **+** in a terminal's bar opens
the same choice as a small panel (a bottom sheet on a phone), with the same
rules; Escape, Cancel, **+** again or a tap in the terminal closes it.

A multi-line command runs line by line, as it would in a terminal. If
something is refused — a name already taken, a folder that isn't one — the
card comes back first on the page, right under the error, with everything you
typed still in it, the directory included; a taken name also gets an **Open**
button for the session that has it. One tap is one submit: while the page
waits, Start reads *Starting…* and a second tap does nothing.

Open "Save as a shortcut" (Shell only, and it needs a command) and give the
shortcut a name — that ticks *Keep this command in Shortcuts* for you; the
tick is what counts, so untick it to not keep it — and the command becomes a
one-tap button in the Shortcuts list for next time. Running it opens
a session named after the shortcut ("Disk usage" runs as `disk-usage`, then
`disk-usage-2`). The pencil on a shortcut's row opens it in the shortcut form
to change its name, command or directory; it keeps its place in the list, and
*Cancel* leaves it as it was.
Shortcuts live in `~/.config/serverjack/shortcuts.json`. **Add a shortcut**
(and the default directory) only take a folder that already exists — a typo
there is an error, not a new empty folder.

### Update serverjack

The Shortcuts list has one row you did not add: **Update serverjack**, marked
*built-in* and with no delete button. What it runs depends on how this copy
was installed:

- **Managed install** (the one-command bootstrap — see
  [Install (no sudo)](#install-no-sudo)): `serverjack-ctl update`. It resolves
  the latest release, stages and checksum-verifies it *without* touching the
  running one, backs up the current units and env, activates the new release,
  and waits for `/healthz` to answer before calling it done — rolling back
  automatically, with the prior units and env restored, if it doesn't.
- **Git checkout**: `cd <the checkout> && git pull --ff-only && bash
  install.sh`, exactly as before.

Either way it asks first (it restarts serverjack, so every open terminal
reconnects), then runs in an ordinary command session called `update`, so you
watch it scroll past and are left at a prompt with the result. The row shows
the exact command, with your home directory written as `~`. The row only
appears when serverjack recognizes this as one of the two — a bare tarball
extracted by hand has neither `serverjack-ctl` nor `git pull` to run.

The unit restart either path ends in is fine from inside the browser: the
unit is `KillMode=process`, so the tmux server and this session outlive the
restart, and the page reconnects to the same session on its own a few
seconds after the new process is listening — no tap, no Enter. (The same
happens for any restart of serverjack or ttyd, for a phone that wakes
before its network is back, and for a tab tapped while serverjack is
unreachable: the page retries with a short backoff until serverjack and
ttyd both answer, then reloads the terminal, and says *reconnecting…* over
it meanwhile instead of ttyd's "Press ⏎ to Reconnect".) A page left open
from 1.5.0 doesn't do this: once an update has restarted serverjack it
waits on "Press ⏎ to Reconnect" and keeps its 1.5.0 script until it is
reloaded — see the [changelog](CHANGELOG.md).

## Sessions

Whenever anything is running, this list is the first thing on the landing
page, above Start a session, Shortcuts and Agent servers; with nothing
running (or when the page comes back with an error to fix in one of its
forms), Start a session leads instead.

Every tmux session on the box is a row: a status dot and its name, then the
short facts first -- **attached** (in words, when any terminal is on it), the
window count when there is more than one, and how long it has been up (`up
5m`, `up 3h`, `up 2d`: its age, not its last activity) -- and after them the
command and directory, which are what a narrow phone row cuts short. A long
name ends in `…`; hover it on a desktop for the whole thing. **Open**
attaches (a pop-out window on a desktop, the same tab on a phone). The ⋯ menu
has *Open here*, *Pop out* (desktop only), the two SSH hand-offs (*Copy SSH
command*, which attaches this session, and *SSH app (login only)*, an
`ssh://` link that can only log in to the server -- the scheme has no way to
carry a command), **Rename**, and *Kill session*. Whether **Open** pops out
or stays in the tab follows the device's main pointer, so a laptop with a
touchscreen is still a desktop (a finger swipe on its terminal still scrolls
the history), while an iPad stays a tablet even with a trackpad attached. An
SSH client gets plain tmux, status line included, except while a page has the
same session open: the page hides the status line, and tmux can only do that
for every client of the session at once (`SERVERJACK_TMUX_STATUS=on` keeps
it; see [Configure](#configure)).

In a session, the bar across the top holds the logo, which takes you back to
this list (leaving never stops a session; it keeps running until you kill
it from its ⋯ menu), a tab per session, **+** to start another one (the
Start card's choices as a small panel, a bottom sheet on a phone), the
keyboard button for the [key row](#the-key-row), and on a desktop ↗ to pop
the session out and × to go back to the list. Phones and tablets have
neither: the logo is the way back. Switching tabs adds no history entries,
so the browser's Back leaves the terminal page instead of stepping through
them.

A pop-out window is just the terminal under a slim strip: click the strip to
show the bar, which opens over the terminal's top rows (so the session is
never resized by it) and goes away again with Escape (that Escape only
puts the bar away; the next one goes to the program), a click in the
terminal, or picking a tab or window. The window is named after the session
it shows, so **Open** on that session — or the terminal bar's pop-out button —
brings the window forward without reloading it. Picking a popped-out
session's tab in another tab's bar does not attach it there too: it focuses
its window (or says it is open in one, with *Open here* to attach anyway),
and **Back** in the tab you popped it out of goes to the list. Loading its
`/s/` address afresh in a tab still attaches it a second time (a reload, a
typed or bookmarked URL, or Back to an entry from before the pop-out), and
the two windows then share the session's size. If the browser blocks
pop-ups for the site, the session opens in the tab instead and the page
says why.

A session serverjack started as an agent's background server (see
[Agent servers](#agent-servers)) carries a small **server** tag.

The list keeps itself current without a reload: it re-reads the sessions
every 15 seconds while the page is on screen and again whenever you come back
to it (switching tabs, reopening the home-screen app), so the attached dots,
the ages, and sessions started or ended somewhere else stay right -- which
matters most on a desktop, where the list tab stays open while sessions pop
out. The agent servers' cards and the load/memory line under the title are
read again too, at most once a minute and whenever you come back to the
page. Rows that come or go never move what you are looking at, such as the
Start card you are typing in. Opening a session that has ended in the
meantime says so in its row's place instead of loading an error page; `/s/<name>` for a name that is gone sends you back to
the list with a one-line note (or, in a pop-out window, shows a small
"session ended" page with a Close button).

Rename unfolds a small text box in place, focused, with the old name
selected; the same rules as a new session apply, so tmux's forbidden
characters (`:` and `.`), a leading `$` (tmux reads that as a session id) and
a name something else already has are refused, with the reason right under
the field. Renaming a server's session is fine: its agent card still finds
it. Kill and Rename both happen in place — the row goes or changes, the
agent card of a server whose session it was is redrawn to match, and
nothing else on the page (a half-typed Start card, the scroll position)
moves. A browser that has the session open
somewhere else follows the rename: within 15 seconds (at once when you switch
back to it) its tab, URL and title show the new name, and its terminal
reconnects under that name, so a dropped connection later still finds it. A
tab picked for a session that has ended since the strip was last read (it
can be 15 seconds old) leaves you on the session you were on, with a note
that it ended.

When the session you are looking at ends — you typed `exit`, or it was
killed elsewhere — the page notices straight away and takes you to the
session list, which says “… has ended”; a pop-out window just closes. It
never moves you to some other session on its own, so nothing you type next
can land somewhere you did not pick.

### tmux windows

The bar's tabs are *sessions*. Windows live inside a session, and when the one
you are looking at has more than one the active tab gains a small badge with
the window count and a caret (`pwtest · 3 ▾`). Tapping the active tab opens a
compact list of the windows — tmux's own index, the name, and the command
running in each, with the current one marked — and tapping one selects it.
The list is fetched fresh when it opens, so a window switched or made from
another device or with a tmux key shows up correctly. With a single window
the active tab does nothing, as before.

Tabs that don't fit scroll sideways — a swipe on a phone, the mouse wheel on
a desktop — and the edge with more tabs past it fades out. A long session
name is cut short with an ellipsis; the full name is in the tab's tooltip.

Selecting a window is a tmux operation, not a browser one, so **every client
attached to that session moves with you** — the phone and the desktop are
looking at the same session. That is tmux, not serverjack.

### The key row

Phones get a row of the keys a touch keyboard doesn't send, under the
terminal (the keyboard icon in the bar shows or hides it, on any device):
Esc, Tab, Shift-Tab, Ctrl, ^C, Paste, Copy, the four arrows, PgUp and PgDn.
On a phone in portrait the row is wider than the screen, so the most-needed
keys come first and the rest are a sideways swipe away; the edge with more
keys past it fades out.

- A key fires when you lift your finger, and only for a tap: a swipe across
  the row just scrolls it. The arrows and PgUp/PgDn repeat while held.
  Tapping or holding a key never opens or closes the phone's keyboard.
- **Ctrl** applies to the next key you type, then lets go: Ctrl then `c` is
  ^C, and punctuation works too (Ctrl then `\` is ^\, `[` is Esc, `_` is
  ^_). A character with no Ctrl form is typed as is.
- **Paste** pastes the clipboard. Where the browser won't give the page
  clipboard access, a hint says how to paste instead (touch-and-hold the
  terminal on a phone).
- **Copy** opens the screen as selectable text: tap a line to copy it,
  *Copy all* for everything, line breaks included. Esc or ✕ closes it;
  while it is open nothing you type reaches the terminal.

### Scrolling, copying and keys

**Scrolling.** A finger swipe or a mouse wheel over the terminal scrolls the
tmux pane's history, one line per row of travel: the page asks serverjack,
which puts the pane into copy mode and moves it, leaving copy mode again at
the bottom. Nothing in your tmux config is touched, and a mouse drag still
selects text (a selection is dropped when the pane scrolls, since the text
moves under it). **Typing returns to the live prompt**, as in any terminal:
whatever you type, paste or tap on the key row while scrolled back leaves
copy mode first and then arrives exactly as typed. Another screen with the
session open does the same once it knows about the scroll: it checks at
once when you click or tap in it, and every 2 seconds while it has focus.
Esc (the key row's too, and Ctrl+[) only leaves the scrollback; it isn't
sent on, so it can't interrupt an agent. PgUp and PgDn page through the
scrollback instead of leaving it. Copy mode you enter yourself (prefix `[`)
is left alone. Ctrl+wheel and a trackpad pinch zoom the page and never
reach the session. Because tmux keeps the history, the terminal's own
(xterm.js) scrollback is set to 0 (unless you set one with `-t scrollback=`
in `TTYD_EXTRA_ARGS`) and its scrollbar hidden: there is never anything for
it to scroll, and the grid gets the full width of the window.

If a session has `mouse on`, tmux gets the wheel directly instead, and the
copy mode it scrolls into is tmux's own: keys go to copy mode as they always
do in tmux. The page follows the session's current setting, even if it
changes while the page is open. With `mouse on` a plain drag selects in
tmux, into tmux's own buffer and not the system clipboard: hold Shift while
dragging to get a selection the browser can copy. On a Mac that takes
Option, and only with `-t macOptionClickForcesSelection=true` in
`TTYD_EXTRA_ARGS`; otherwise use the Copy key.

**Copy and paste** (Windows and Linux keyboards). Ctrl+C copies when text is
selected and drops the selection, so the next Ctrl+C interrupts as usual;
with nothing selected it is a plain Ctrl+C. Ctrl+Shift+C copies too (it
never opens the browser's developer tools). Ctrl+V and Ctrl+Shift+V paste,
bracketed when the program asked for it. Copied lines lose the trailing
spaces tmux pads them with. On a Mac, Cmd+C and Cmd+V copy and paste, and
Ctrl+C always interrupts.

**Keys the browser keeps.** On Windows and Linux, a browser tab or pop-out
window never passes Ctrl+W, Ctrl+Shift+W, Ctrl+T, Ctrl+N, Ctrl+Tab or
Ctrl+PgUp/PgDn to the page. Ctrl+W (delete the previous word in bash and
readline) would close the terminal, so the page asks before a close made
while Ctrl is held down, which is what Ctrl+W and Ctrl+Shift+W are. Closing
the tab with the mouse, serverjack's own ✕, logo and pop-out buttons, leaving
for the list when the session ends (Ctrl+D with Ctrl still down included),
and switching session tabs don't ask. The session keeps running either way. In
bash, Alt+Backspace also deletes the previous word.

**Mac and iPad keyboards.** Option types characters (Option+B is `∫`), not
readline's word moves; Option+← / Option+→ and Option+Backspace move and
delete by word as they are. On a US layout you can make Option act as Meta
(Option+B/F/D/.) with `TTYD_EXTRA_ARGS='-t macOptionIsMeta=true'` in
`~/.config/serverjack/env`, then `systemctl --user restart serverjack-ttyd`.
That costs the characters Option types, which on many non-US layouts are
`# @ [ ] |`.

**Two screens, one session.** tmux sizes a session's window to the screen
that used it last, so a phone and a desktop on the same session take turns.
The screen you're using takes the size back as soon as you click or tap in
its terminal or come back to the page, without sending a key. While a
session is open on more than one screen, the bar shows a small screens
count; tap it to fit the session to this screen. The landing page's row
says "attached on 2 screens".

## Agent servers

Interactive agent sessions start from [Start a session](#start-a-session)
above. This section is for everything else a coding CLI needs: installing
it, logging in, and starting the background server the phone apps connect to
(Claude's remote-control server, Codex's daemon and pairing, OpenCode's
server).

It's an **accordion**: one collapsed row per tool that still needs something,
so it doesn't grow past what's actually unfinished. The row itself is the
summary — tool name, state, and one pill per server or daemon, which for a
per-directory server counts its instances ("Remote Control server: 2 running ·
1 exited"; the open row lists each with its directory) — and tapping it opens
the body while closing whichever row was open (native
`<details name="agent">`, no JavaScript). serverjack never parses the tool's
output; every button just launches a command in a tmux session and shows you
the terminal.

A row is in one of three states:

1. **Not installed** — an Install button. It shows the exact command first,
   then runs the vendor's official installer in a visible terminal.
2. **Installed, not logged in** — a Log in button. These flows print a URL or
   a device code, which is fine to read and tap in a phone browser.
3. **Ready, with something to run in the background** — one **option row**
   per server, daemon or extra action: its label, a one-line note on how it
   differs from the others, and the button. A row whose button needs a
   directory — starting a server, an action with `"dir": true` — has a
   **Directory** picker of its own, and Enter in it presses that row's button
   and nothing else; a card where nothing needs one (Codex) has no picker.
   They end with a quiet "Log in / switch account". A tool that's ready with
   nothing else to configure (Gemini CLI, by default) has no row here at all.

The state on a card is current: installed is checked on every page load, and
right after a Log in or Install finishes the card says so — no waiting for a
cache. The logged-in check is otherwise remembered for a minute and refreshed
in the background, so a slow or hung CLI (`claude auth status` with no
network) never holds up the page; such a check gives up after 5 seconds.

Background servers, per tool:

| Tool | Server / daemon |
|---|---|
| Claude Code | **Remote Control server**: `claude remote-control`, started in the directory you pick, in a tmux session named `claude-remote-<dir>` (`-2`, `-3`… when another directory has the same name). No local chat — the Claude app starts sessions here on demand, several at once. One server per project directory, so the card lists every one with its directory and Start adds another — or, for a directory that already has one running, says so and leaves it alone; prints a QR code, gives up after ~10 minutes without network |
| Codex | **Pair with phone**: `codex remote-control pair`, prints a short-lived pairing code, plus a **Remote control daemon**: `codex remote-control start` / `stop` (status from `~/.codex/app-server-daemon/app-server.pid`). The ChatGPT app connects to the daemon and opens Codex sessions in any directory on this machine |
| OpenCode | **Server for the mobile app**: `opencode serve` in tmux session `opencode-serve`. Binds 127.0.0.1:4096 by default; override `cmd` in `tools.json` to reach it over Tailscale |
| GitHub Copilot CLI | — |
| Gemini CLI | — |

Install and login commands: Claude Code
`curl -fsSL https://claude.ai/install.sh | bash` / `claude auth login`; Codex
`curl -fsSL https://chatgpt.com/codex/install.sh | sh` / `codex login`;
OpenCode `curl -fsSL https://opencode.ai/install | bash` /
`opencode auth login`; Copilot `curl -fsSL https://gh.io/copilot-install | bash`
then `/login` at its prompt; Gemini `npm install -g @google/gemini-cli`, which
signs you in on first run.

Claude Code and Codex install as single binaries and do not need Node. Gemini
CLI does; if Node isn't on the box, its row says so instead of offering a
button that would fail.

Coding CLIs like to install into a private bin directory that only your
`.bashrc` adds to `PATH`, which a systemd unit never reads. Each built-in tool
therefore lists the directories it might live in (`paths`); the ones that
exist are added to the `PATH` used for the installed/logged-in checks, the
daemon commands, and every session serverjack starts.

### Start at boot

Every server and daemon option row has a small **start at boot** checkbox. For
a per-directory server (Claude's) that means the row of each server you have
started, since the entry is for that directory; the Start row has none. Tick
it (the page comes back to that card, open, saying so) and the thing is
recorded in `~/.config/serverjack/autostart.json` (a server's directory has to
exist already, as for a shortcut, and a folder name in the card's picker means
the folder its Start would use). Untick it to forget the entry:

```json
[
  {"tool": "claude", "kind": "server", "dir": "/home/you/projects/app"},
  {"tool": "codex", "kind": "daemon"}
]
```

An entry means "make sure this is running when serverjack starts". Fifteen
seconds after startup (the unit waits for `network-online.target`, and these
commands all want the network; override with `SERVERJACK_AUTOSTART_DELAY`) a
background thread walks the list: a daemon whose pidfile names no live process
is started, and a server whose session is missing — or is sitting at a dead
shell — is created in its directory. Anything already up is left alone, and
every decision is logged to `journalctl --user -u serverjack`.

Stopping something from the page **removes** its entry, so a deliberate stop
does not come back after the next restart. Starting something does not add one
unless you tick the box, and ticking one does not start anything now.

A saved directory with nothing running in it keeps a row of its own on the
card, "Starts at boot; not running now", with the box ticked — untick it there
to forget the entry, or press Start. If the directory has gone (deleted, a
drive not mounted) the row says so and offers only the box; unticking never
re-creates the directory. A server that only runs once (OpenCode's) has one
entry at most, and its row says which directory it starts in, running or not.

## Why this and not X

**Claude Code Remote Control, Codex remote control in the ChatGPT app, GitHub
Copilot CLI remote control, OpenCode's server plus mobile app** — use them.
They are better at driving an agent from a phone than a web terminal will ever
be, and serverjack deliberately does not compete: no agent status, no
notifications, no chat UI. They handle the agent; serverjack handles the
server. It gets those daemons installed, logged in and running in the first
place, and gives you a real terminal for everything that isn't an agent —
docker, systemd, logs, disks, the `sudo` prompt the agent can't answer.

**[VibeTunnel](https://github.com/amantus-ai/vibetunnel), Agentboard,
[Codeman](https://github.com/Ark0N/Codeman)** — genuinely good, and worth a
look. VibeTunnel ships prebuilt binaries (an npm package or a macOS app);
Codeman's Linux installer documents installing Node.js and a build
toolchain, because `node-pty` ships no Linux prebuilds and compiles from
source. serverjack needs neither: no Node runtime, and nothing to compile —
a Python file and a downloaded binary.

**Plain ttyd** — serverjack is ttyd plus the parts ttyd doesn't have: a
session list, a launcher, phone keys, and a page that survives a screen lock.

**Zellij's built-in web client** — nice, but only for Zellij. tmux has no
equivalent, and most servers already have tmux sessions in them.

## Security model, read this first

serverjack has **no password of its own**. Anyone who can reach it gets a
shell as the user it runs as. It is meant to be published by something that
authenticates:

- **`tailscale serve`** (what `install.sh` sets up): only devices on your
  tailnet, subject to your ACLs. Never `tailscale funnel` it.
- Or a reverse proxy with real auth in front (VPN-only, mTLS, SSO). See
  [`examples/nginx.conf`](examples/nginx.conf).

See the [FAQ](docs/FAQ.md) for why Tailscale rather than a password, and
whether serverjack phones home (no).

Treat the URL exactly like SSH access. The app refuses cross-site POSTs and
ttyd rejects WebSockets from other origins, so a malicious web page can't
drive it from a logged-in browser, but that's hardening, not auth.

**There is one listener, and the terminal is behind it.** serverjack serves
`/term/` itself: it reverse-proxies that path — WebSocket upgrade and all — to
ttyd on `$XDG_RUNTIME_DIR/serverjack/ttyd.sock`, a socket inside a `0700`
directory that no other account and no tailnet device can open. ttyd has no
notion of a user and cannot tell who is on the other end of its socket, so it
is never exposed; every check below runs before a single byte reaches it. The
runtime directory itself is verified at startup (a real directory, not a
symlink, owned by you, mode `0700`) and serverjack refuses to start otherwise —
the `/tmp/serverjack-$UID` fallback used when there is no `$XDG_RUNTIME_DIR`
lives in a world-writable place, so its parent is checked the same way.

**Other accounts on the same machine can't reach it.** A localhost TCP port
has no owner: on a box with two logins, `curl http://127.0.0.1:7680/run` would
otherwise hand the *other* account a shell as you. So serverjack looks every
connection up in `/proc/net/tcp` and answers only root (that's `tailscaled`
proxying for `tailscale serve`) and its own user — anyone else gets a plain
403, before routing, before `/healthz`, before `/term/`. A reverse proxy running
as its own user needs its worker uid in `SERVERJACK_TRUST_UIDS`;
`SERVERJACK_TRUST_LOCAL=1` turns the check off entirely, which hands every local
account a shell, so don't. (Only the exact words `1`, `yes`, `true` or `on`
count as on — a typo, or `false`, leaves the check running.)

`SERVERJACK_LISTEN=unix` is the alternative: serverjack binds a socket in
`$XDG_RUNTIME_DIR/serverjack` too, mode `0600` inside that `0700` directory,
and the kernel does the same job with no uid list to maintain. The catch is
that `tailscale serve` will not proxy to a Unix socket for an unprivileged
caller, so that mode costs a one-time `sudo`. tcp is the default because the
no-sudo install matters more — see the residual risk at the end of this
section.

**`SERVERJACK_ALLOW` restricts an instance to named tailnet logins.**
`tailscale serve` authenticates the tailnet *device*, not the person, so on a
shared tailnet every device that can reach the port gets that account's shell.
Set `SERVERJACK_ALLOW=alice@github` (comma-separated for more) and every
request — the terminal included, because serverjack serves that too — must
carry a matching `Tailscale-User-Login` header or it gets a 403 page. The page
deliberately does *not* name the allowed logins; it says only that this
serverjack belongs to someone else and who you are signed in as -- or, when no
identity reached it at all (`127.0.0.1`, an SSH port-forward, a proxy that
isn't trusted for identity), that it has to be opened through its
`tailscale serve` address. Leave `ALLOW`
unset and there is no identity check: the tailnet is the trust boundary.

**That header is only believed from a peer that could have authenticated it.**
`Tailscale-User-Login` is read when the connection's owner is root (that is
`tailscaled`, and it is what `tailscale serve` sets the header from), or a uid
you list in `SERVERJACK_TRUST_IDENTITY_UIDS`. For every other allowed peer —
your own account, a proxy uid from `SERVERJACK_TRUST_UIDS` — the header is
treated as absent, because such a peer could simply have written it. Only add a
uid to `SERVERJACK_TRUST_IDENTITY_UIDS` for a proxy that authenticates the user
itself *and* strips any copy the client sent; [`examples/nginx.conf`](examples/nginx.conf) shows both
halves.

**Only known `Host:` values are answered.** A domain someone else controls can
be pointed at `127.0.0.1` and then loaded in your browser — DNS rebinding — and
the page would be same-origin with *their* name, free to read responses and
POST back. Nothing above stops that: the connection really does come from a
browser on this machine. So every request must name a host serverjack knows:
`127.0.0.1`, `localhost`, `[::1]` (any port), this machine's hostname, its
tailnet DNS name, and anything you add in `SERVERJACK_HOSTS`. Anything else
gets `421 unknown Host` before routing. Put your own domain in
`SERVERJACK_HOSTS` if you front this with a reverse proxy.

**Cross-site POSTs are refused**, by `Sec-Fetch-Site` when the browser sends it
and by comparing `Origin` to `Host` when it doesn't. A POST carrying *neither*
is refused as well — every browser sends one of them, so its absence means the
request did not come from a page on this site. A script that means it (curl, the
test suite) says `Sec-Fetch-Site: same-origin`.

Identity comes from Tailscale, never from a password serverjack made up. If
you front it with your own proxy instead, that proxy must set
`Tailscale-User-Login` itself and strip any copy the client sent.

### Residual risk

In **tcp mode**, `tailscale serve` proxies to `127.0.0.1:7680`, and that port
belongs to whoever binds it first. While serverjack is *not* running — a crash,
a restart, the gap after `systemctl --user stop` — another local account can
bind 7680 and receive everything `tailscale serve` sends to it, including the
terminal traffic and your `Tailscale-User-Login` header. The peer-uid check
cannot help: it protects the port serverjack holds, not a port it has lost.
`Restart=on-failure` keeps retrying, so in practice the window is `RestartSec`
(3 seconds) after a crash — but it is unbounded while the unit is deliberately
stopped.

**`SERVERJACK_LISTEN=unix` is immune to this**: the socket lives in a `0700`
directory, so no other account can create it in serverjack's place. On a
machine you share with anyone, the guided flow (`bin/serverjack-setup` /
`serverjack-ctl setup`) offers to run the one `sudo tailscale serve` line
itself (default no, same as every other root step) once it knows this is a
shared machine; running `install.sh --unix` directly still just prints that
line for you to paste, since install.sh itself never touches sudo. On a
single-user box, tcp is fine.

Every button on the page runs a command as your user. The Agent rows run
vendor install scripts from the internet; the exact command is shown before
it runs, and it is the same one the vendor's own docs tell you to paste.

## Install (no sudo)

Requirements: Linux, systemd, tmux, curl, and Python 3.10 or newer
recommended (3.9 still works but is end-of-life upstream). Tailscale optional.

**The real floor for the one-command install** (the launcher and the
bootstrap both check this, before downloading or staging anything): `bash`,
`curl`, `python3`, `tar`, `sha256sum` (coreutils), a working `systemd --user`
session, `flock` (util-linux) and CA certificates. `tmux` is deliberately
*not* on that list — finding and offering to install actually-missing
prerequisites, tmux included, is what the guided flow (`bin/serverjack-setup`)
does next, and a hard requirement in the launcher/bootstrap would make that
step unreachable on a fresh machine that doesn't have tmux yet. Anything
missing from the floor prints the exact `apt`/`dnf` command and, with a
terminal, offers to run it with `sudo` (default no); without one, it prints
the command and exits 2 rather than hanging or guessing.

Two paths, same result underneath — the same `install.sh`, env file and
units — pick whichever fits:

### Managed install (recommended)

```
curl -fsSL https://github.com/jackgillette006/serverjack/releases/latest/download/serverjack-bootstrap.sh | bash
```

(needs a published release with these assets — v1.4.0 is the first; see
[Quick start](#quick-start) for the download-and-inspect alternative). The
project page also serves a thin physical launcher at
`https://jackgillette.com/serverjack/install.sh` for
`curl -fsSL https://jackgillette.com/serverjack/install.sh | bash` — it does
nothing but download this exact bootstrap asset to a private temp file,
sanity-check it is not truncated or an HTML error page, then hand off with
your arguments, terminal and exit status intact. Its canonical source is
`bootstrap/launcher.sh` in this repo (`scripts/export-launcher.sh` produces
the website copy; edit the source, not the exported file). The bootstrap
downloads one specific version — sha256-verified against a digest
embedded in the bootstrap script itself, not fetched separately — extracts it
to `~/.local/share/serverjack/releases/<version>/`, points a `current` symlink
at it, writes `~/.local/share/serverjack/install.json` recording the channel
and version, then hands off to that release's own `bin/serverjack-setup` with
your arguments and terminal intact. It refuses outright, with instructions,
rather than silently take over an existing git-checkout or managed install;
refuses as root.

**`serverjack-setup` is the guided part** — everything `install.sh` itself
never asks. In order: refuses root (with the same account-to-use-instead
instructions) and detects being run through `sudo -u` by mistake; confirms
this is a supported OS (Debian 12/13, Ubuntu 22.04/24.04, x86_64/aarch64)
with a working `systemd --user`; finds actually-missing prerequisites (not
just what the README lists) and offers one `sudo apt-get install`; refuses to
silently take over an unrecognized existing install or another account's
serverjack on the same port; offers to install/sign in to Tailscale or skip
`tailscale serve` entirely for your own reverse proxy; if publishing, asks
who may reach it (`SERVERJACK_ALLOW`) — a detected single tailnet login by
default, a typed comma-separated list, or an explicit "yes" to leave it open
to the whole tailnet, never a silent default; asks whether other Linux
accounts share this machine (`--unix`); runs the one-time root steps
(`loginctl enable-linger`, `tailscale set --operator`) inline, with your yes
each time, instead of only printing them; then runs `install.sh` itself and
checks units, the loopback health check, and — when publishing — that the
tailnet URL answers, before printing the private address to open on your
phone. That last check only confirms **the app answers locally** — it is
not proof a phone can get in, and setup never claims it is: this process's
own request carries no phone identity for tailscale to check (identity
headers are only ever attached for traffic from another device), so a
correctly `SERVERJACK_ALLOW`-restricted install can legitimately 403 itself.
The real check is opening the printed URL on your own phone.

Every question above has a matching flag, the same ones `install.sh` takes
(`--no-serve`, `--tcp`/`--unix`, `--port N`, `--https-port N`, `--title
NAME`) appended after the bootstrap command (or `--version X.Y.Z` to install
a specific released version instead of the latest one — see the flags table
below for what each does once installed). A flag answers its question
instead of asking it; whatever is left unanswered is still asked on
`/dev/tty` — **never your terminal's `curl | bash` stdin**, which is why a
plain, unflagged `curl | bash` still works even though its own stdin is the
download pipe. If there is no controlling terminal to ask a still-unanswered
question on, or sudo is refused, it prints exactly what's left to do and
stops — it never falls back to a broad-access default. Re-run it any time,
by hand (`bash bin/serverjack-setup`, from a checkout) or via
`serverjack-ctl setup`: on an already-installed account it shows the current
state (version, publish status, allow-list) and offers update /
change-allow-list / change-publish-settings / leave-it-alone, rather than
refusing outright.

Managing it afterwards — updates, rollback, uninstall — is `serverjack-ctl`
(installed to `~/.local/bin/serverjack-ctl`): see
[Updating and rolling back](#updating-and-rolling-back) below.

**Already running serverjack from a git checkout?** The bootstrap refuses
outright rather than silently take over an existing install of either kind
(managed or a git checkout it recognizes) — it is not how you update one.
To move from a git checkout to a managed install: `cd` into the checkout and
run `bash uninstall.sh` (this keeps `~/.config/serverjack` — your env file,
shortcuts, tool overrides — and every tmux session; it only removes the
units and this checkout's own serve route), then run the one-liner above.
Afterwards, update with `serverjack-ctl update` or the page's own Update
row — never the one-liner again, which only ever performs a fresh install.

### Development install (git checkout)

```
git clone https://github.com/jackgillette006/serverjack
bash serverjack/install.sh
```

Clone it anywhere you keep code. The installer records that path in the user
units, and the built-in "Update serverjack" shortcut runs `git pull` there, so
leave the checkout where it is; move it and re-run `install.sh` if you must.
Use this path to develop serverjack itself or run an unreleased commit;
`serverjack-ctl` installs here too and works for `status`/`update`, but the
other subcommands (`rollback`, `uninstall`, `prune`) are managed-install-only
— a git checkout's "uninstall" is just `bash uninstall.sh` in the checkout,
same as always.

Afterwards, `bin/serverjack --check` (alias `--doctor`) runs a read-only
diagnosis, one `ok`/`warn`/`fail` line per item (Python, tmux and ttyd
versions, runtime and config directory modes, env-file permissions, Tailscale,
whether the listen address is free), and exits non-zero on any `fail`. It is
the first thing to run after a reboot that left the page unreachable.
`bin/serverjack --version` and `install.sh --version` print the version.

The installer downloads ttyd and fzf binaries into `~/.local/bin` — HTTPS
only, and verified against sha256 hashes **pinned in `install.sh` itself**, not
just against a checksum file fetched from the same host as the binary — writes
`~/.config/serverjack/env`, installs two **user** systemd units, starts them,
and publishes serverjack with `tailscale serve` on
`https://<machine>.<tailnet>.ts.net/`. That is a single mount, `/`: ttyd is not
published at all, because serverjack proxies the terminal to it.

**Tested on:** the maintainer's Debian 13 server (x86_64), with iPhone Safari
(Add to Home Screen) and a Windows desktop browser; one independent user's
server, with a Mac browser and iPhone; a clean Debian 13 systemd container
(the same image `tests/managed-install.sh`/`tests/guided-install.sh` run the
bootstrap/guided-setup path against); and CI on Ubuntu 24.04 with Chromium,
Firefox and WebKit emulation.

Flags (all optional):

| Flag | Effect |
|---|---|
| `--no-serve` | skip the `tailscale serve` step entirely (persisted — see `SERVERJACK_SERVE` below) |
| `--serve` | explicitly re-enable it (undoes a persisted `--no-serve`) |
| `--tcp` | listen on `127.0.0.1` ports (the default) |
| `--unix` | listen on private Unix sockets instead — needs one `sudo tailscale serve` |
| `--port N` | serverjack's port (default `7680`); implies `--tcp` |
| `--https-port N` | HTTPS port `tailscale serve` publishes on: `443`, `8443` or `10000` (default `443`) |
| `--title NAME` | page / tab / PWA name (default the hostname) |
| `--allow LIST` | set `SERVERJACK_ALLOW` (comma-separated tailnet logins), written to the env file *before* anything is started or published — mainly for `serverjack-setup`, which resolves this from its own prompts |

The value flags write into `~/.config/serverjack/env` — they set the
initial value when the file is created, and rewrite just that line if you pass
one later. Everything else in the file is left alone, so editing the file by
hand and passing flags are interchangeable.

Two things need root **once per machine**. The installer detects and prints
them rather than prompting for a password:

```
sudo loginctl enable-linger $USER     # user units start at boot
sudo tailscale set --operator=$USER   # tailscale serve without sudo
```

`--unix` adds a third, which is why it is not the default: tailscale will not
proxy to a Unix socket for an unprivileged caller, even the operator —

```
401 Unauthorized: must be root, or be an operator and able to run
'sudo tailscale' to serve a path or Unix socket
```

— so in that mode the installer prints two `sudo tailscale serve … unix:…`
lines for you to paste. Serve config is persistent, so it is still once per
machine. The guided flow (`bin/serverjack-setup`) completes this step for
you, with the same consent prompt as the other two; declining it, or
running `install.sh --unix` directly, just leaves it printed for you to
paste — the install stays local-only until either happens.

Then re-run `install.sh`. From here on, nothing needs sudo:

```
systemctl --user restart serverjack serverjack-ttyd   # after editing bin/ or the env file
journalctl --user -u serverjack -f
bash install.sh                                       # re-run after git pull (idempotent)
bash uninstall.sh
```

### Two accounts on one machine

serverjack is per-user by design: user systemd units, your own tmux server,
your own config, and each account sees **only its own** tmux sessions. Nothing
here needs sudo beyond the operator grant, and that is only for whoever
publishes. The second account installs with its own ports, HTTPS port and name:

```
bash install.sh --port 7690 --https-port 8443 --title serverjack-alice
```

- **Ports.** Both accounts default to 7680 (ttyd needs none — it is on a Unix
  socket in each account's own runtime dir, so those never collide). The first
  one to start wins, so the installer checks first, refuses, and prints a
  ready-to-paste command with a free port. The other account can't *use* your
  port anyway — the peer-uid check refuses it — but two processes still can't
  bind one port.
- **`tailscale serve` is machine-wide, not per-user.** Whoever runs it owns
  that (HTTPS port, path) pair for the whole machine. Each account needs one
  mount: the first takes `/` on 443; the second uses `--https-port 8443` and is reached at
  `https://<machine>.<tailnet>.ts.net:8443/` (10000 is the third and last port
  tailscale will terminate TLS on). The installer will not overwrite a mount
  that points at someone else's backend — it prints the remedy and skips serve.
  `uninstall.sh` only turns off the HTTPS port recorded in *its own*
  `SERVERJACK_HTTPS_PORT`, so it can't unpublish the other account.
- **The operator grant is *not* per user.** `tailscale set --operator=` takes a
  single Unix username for the whole machine, so only one account can run
  `tailscale serve` without sudo. Either that account runs the serve commands
  for both (the other installs with `--no-serve`), or the second account's
  install has sudo available; the installer says which case it hit.
- **`--title`.** Both accounts default the title to the hostname, so on a phone
  the two pages, tab titles and home-screen icons are indistinguishable. Give
  each account its own (`--title serverjack-alice`).
- `loginctl enable-linger` **is** per user: each account needs its own, or its
  units only run while it is logged in.

**Set `SERVERJACK_ALLOW` in each account's env file to that account's own
tailnet login.** Without it, `tailscale serve` will happily hand *any* tailnet
device that opens `:8443` a shell as alice — serve authenticates devices, not
people. With it, bob gets a 403 page — the terminal included, since serverjack
serves that itself. Per-port tailnet ACLs are worth adding on top, but they are
defense in depth, not the mechanism.

The test harness chooses unused loopback ports and an isolated tmux socket, so
concurrent runs do not share sessions or listeners.

### Updating and rolling back

**Managed install:** use `serverjack-ctl` instead of re-running the bootstrap
(the bootstrap refuses to touch an existing install on purpose — see
[Install (no sudo)](#install-no-sudo)). A git checkout updates with `git`
instead: see [Updating a git checkout](#updating-a-git-checkout).

```
serverjack-ctl status              # channel, current/previous version, health
serverjack-ctl versions            # every staged release, which is current
serverjack-ctl update [--version X.Y.Z]
serverjack-ctl rollback            # swap back to the previous version
serverjack-ctl uninstall [--yes]   # keeps ~/.config/serverjack and tmux
serverjack-ctl prune [--yes]       # delete releases other than current/previous
```

`update` resolves the latest release (or the named `--version`), downloads
and verifies it, stages it into a scratch directory under
`~/.local/share/serverjack/releases/` (only renamed into place once fully
extracted and verified) without touching the running install, backs up the
current systemd units, env file and `serverjack-ctl` itself, activates the
new release, and waits up to 30s for `/healthz` and both units being active.
If that fails, it restores the prior units, env, `serverjack-ctl` and
`current` symlink and reports it — automatically, no second command needed.
Any install flags the original bootstrap was given (most importantly
`--no-serve`) are replayed on every later `update`/`rollback`, so they don't
silently stop applying. tmux is never restarted by any of this; the units
are `KillMode=process`, so sessions (and a browser attached to one) survive
an update, a failed update's rollback, or an explicit `rollback`. Every
subcommand that changes anything asks for confirmation on `/dev/tty` unless
you pass `--yes`, and they serialize against each other with a lock file, so
a concurrent run waits rather than races.

### Updating a git checkout

`main` is the release channel: every merge is CI-tested, and tags mark
versions with a matching [CHANGELOG.md](CHANGELOG.md) entry.
`git pull --ff-only && bash install.sh` — what the built-in **Update
serverjack** shortcut runs — updates in place: it preserves
`~/.config/serverjack/env`, and tmux sessions survive the restart.

Re-running `install.sh` after a pull is always safe, and it also **removes
the old `/term` `tailscale serve` mount** if your machine still has one from
before 1.0: the terminal goes through serverjack, so a mount pointing
straight at ttyd's port would be a way around every check. The installer
says so when it takes one down. `uninstall.sh` turns off the `/` mount (and
that old `/term` one, for installs that predate the change).

To roll back, check out a tag and reinstall:

```
git checkout vX.Y.Z
bash install.sh
```

The built-in Update shortcut then refuses to run again until you
`git checkout main` — it only pulls on a branch, not a detached tag.

If the web UI is down after an update, `journalctl --user -u serverjack -e`
is the first thing to check, then `bin/serverjack --check` (alias
`--doctor`) for a read-only diagnosis.

### WSL

Works, with four things to know first:

- **Enable systemd first**: add `[boot]` / `systemd=true` to `/etc/wsl.conf`,
  then `wsl --shutdown` from Windows and reopen the terminal. serverjack's
  units are `systemd --user` units, and WSL does not turn that on by
  default — without it, `serverjack-setup` stops at "systemd is not running
  as PID 1" before it ever gets to installing anything.
- **Port 7680 (the default) collides with Windows Delivery Optimization**,
  which already listens on it on the *Windows* side — serverjack itself
  comes up fine on `127.0.0.1:7680` inside the VM (its own health check
  says so), but WSL2's localhost relay can't bind a port Windows already
  holds, so a Windows browser can never reach it there. The guided install
  detects WSL and offers `--port 7690` instead (default yes); a plain
  `bash install.sh`/one-line install prints the same warning in its final
  summary if the port is still 7680. Passing `--port 7690` (or any other
  port) yourself skips the prompt entirely.
- **Reach it from Windows at `http://127.0.0.1:<port>/`, not
  `localhost`** — Windows resolves `localhost` to `::1` (IPv6) first, which
  WSL2's localhost relay does not answer on.
- **The units stop when the last WSL terminal window closes**, unless
  linger is enabled — the same one-time `sudo loginctl enable-linger
  $USER` every install needs for boot persistence (see above); WSL has no
  "boot" of its own, but a closed terminal is its equivalent.

## Configure

`~/.config/serverjack/env`:

| Variable | Default | Meaning |
|---|---|---|
| `SERVERJACK_LISTEN` | `tcp` | How **serverjack** listens; ttyd is always on `$XDG_RUNTIME_DIR/serverjack/ttyd.sock` behind it. `tcp`: the port below on `127.0.0.1`, with connections from other local accounts refused by the peer-uid check. `unix`: `web.sock` in that same `0700` directory, mode `0600` — needs one `sudo tailscale serve`, and is immune to the port-stealing risk above |
| `SERVERJACK_TRUST_UIDS` | unset | extra uids allowed to connect in `tcp` mode, comma-separated. A reverse proxy running as its own user needs its **worker** uid here (101 on `nginx:alpine`, 33 for Debian `www-data`) |
| `SERVERJACK_TRUST_LOCAL` | unset | `1` (or `yes`/`true`/`on`; nothing else) disables the peer-uid check. Only if you know why — it gives every local account a shell as you |
| `SERVERJACK_TRUST_IDENTITY_UIDS` | unset (root only) | extra uids whose `Tailscale-User-Login` header is believed. root (tailscaled) always is; every other peer's copy of that header is ignored. Only for a proxy that authenticates the user itself and strips the client's copy |
| `SERVERJACK_ALLOW` | unset | comma-separated tailnet logins (`alice@github`) allowed in. Unset = no identity check. Set = 403 for anyone else, terminal included |
| `SERVERJACK_HOSTS` | unset | extra `Host:` values to answer to, comma-separated (`term.example.com`). `127.0.0.1`, `localhost`, `[::1]`, the hostname and the tailnet DNS name are always accepted; anything else gets `421` |
| `SERVERJACK_PORT` | `7680` | serverjack's port (localhost) — `tcp` mode only |
| `SERVERJACK_HTTPS_PORT` | `443` | HTTPS port `tailscale serve` publishes on, and the only one `uninstall.sh` turns off — `443`, `8443` or `10000`. Give a second account on the machine its own |
| `SERVERJACK_SERVE` | `on` | `off` skips the `tailscale serve` step (what `--no-serve` sets; `--serve` sets it back). Only written by install.sh when `--no-serve`/`--serve` is actually passed, so a plain re-run with neither flag keeps whatever this already says — a git checkout's own update path (`git pull --ff-only && bash install.sh`) is exactly that plain invocation, so this is what keeps an earlier `--no-serve` choice from being silently forgotten on the next update |
| `SERVERJACK_TITLE` | hostname | page title, tab title, PWA name |
| `SERVERJACK_DIRS` | `~/projects:~/src:~/code:~` | directories offered when starting a session |
| `SERVERJACK_DIR_DEPTH` | `5` | how many levels deep the directory picker's search index walks under each `SERVERJACK_DIRS` root |
| `SERVERJACK_DEFAULT_DIR` | unset (`HOME`) | fallback for the picker's empty-value default when `prefs.json` has no `default_dir` of its own (set from the Start card's "change" link) |
| `SERVERJACK_TOOLS` | unset (all) | optional comma-separated tool ids: restricts and orders the agent choices, both the Start a session radios and the Agent servers rows, e.g. `claude,codex` |
| `SERVERJACK_TERM` | `/term/` | URL path serverjack serves the terminal on (proxying it to ttyd's socket) |
| `TTYD_EXTRA_ARGS` | unset | optional ttyd client options, shell-parsed as data with no expansion (e.g. `-t macOptionIsMeta=true`, see [Mac and iPad keyboards](#scrolling-copying-and-keys)). Allowed flags: `-t`/`--client-option`, `-T`/`--terminal-type`, `-m`/`--max-clients`, and `-P`/`--ping-interval`. Listener, auth, command, base-path, origin and write-access flags are refused. A JSON value (e.g. `-t theme={"background":"#123456"}`) needs its inner `"` escaped as `\"` -- the shell-style parsing that keeps this safe also treats a bare `"..."` as quoting syntax and strips it, corrupting the JSON otherwise. serverjack's own client options come first, so a `-t` of yours for the same key wins: it passes `disableResizeOverlay=true` (no `COLSxROWS` pill over the terminal on every resize), `fontFamily=Consolas,Liberation Mono,Menlo,monospace` (ttyd's default minus `Courier`, which Android draws as a serif typewriter face) and, with the default theme only, `minimumContrastRatio=4.5` |
| `SERVERJACK_TERM_THEME` | unset (on) | `off` (or `0`/`no`/`false`) skips the default terminal color theme (built from the app's own tokens and passed to ttyd as a `-t theme=...` server option, with `-t minimumContrastRatio=4.5` so text stays readable on any background a program picks -- see [DESIGN.md](docs/design/DESIGN.md#terminal-theme)), leaving ttyd's stock xterm.js look. A `-t theme=...` (or `--client-option[=]theme=...`) of your own in `TTYD_EXTRA_ARGS` is detected automatically and also skips it, so your theme is what applies -- no need to set this too |
| `SERVERJACK_TMUX_STATUS` | `off` | while a page has a session open, tmux's status line is turned off (the bar shows tabs and window count instead). tmux has no per-client status line, so an SSH client attached at the same time loses it too; when the last page leaves the session it goes back to what it was, including a `status` you set on that session yourself. `on` leaves the status line alone; the blank padding around a smaller client's window (`fill-character`, see [Architecture](#architecture)) comes and goes either way |
| `SERVERJACK_SSH` | `auto` | `user@host` for the SSH menu items (tailnet DNS name if Tailscale is up, else hostname); `off` hides them |
| `SERVERJACK_FX` | unset (on) | `off` (or `0`/`no`/`false`) turns the CRT effects off by default; each browser can still flip them with the **CRT fx** toggle in the landing page's footer |
| `SERVERJACK_CONFIG` | `~/.config/serverjack` | config directory override |
| `SERVERJACK_AUTOSTART_DELAY` | `15` | seconds after startup before `autostart.json` is acted on |

### Tools

The Agent rows come from a registry: the built-ins above, plus
`~/.config/serverjack/tools.json` if it exists. That file is a JSON **list of
objects**, merged over the built-ins by `id` — a partial object overrides just
the fields it names, `"hidden": true` removes a built-in row, and an
unrecognized `id` is appended as a new tool.

| Field | Meaning |
|---|---|
| `id` | key used for merging and for `SERVERJACK_TOOLS` |
| `label` | name shown in the row |
| `bin` | executable to look for; missing means "not installed" |
| `docs` | URL shown at the end of the row |
| `install` | shell command run by the Install button |
| `install_note` | text shown next to it |
| `needs` | `"node"` — the row explains the prerequisite if it's missing |
| `login` | shell command run by the Log in button |
| `login_note` | text shown next to it |
| `login_check` | command whose exit status 0 means "logged in" |
| `run` | interactive command; having one is what makes the tool a radio in Start a session (missing means the tool can only be installed/logged in below) |
| `run_note` | unused now, kept for compatibility with an existing `tools.json` — Start a session doesn't show a per-tool note |
| `paths` | extra directories (may use `~`) to look for `bin` in, on top of `PATH` |
| `server` | `{label, cmd, session, note, per_dir}` — long-running command kept in a named tmux session; `per_dir: true` means one per project directory, sessions named `<session>-<dir>` (`-2` when the name is taken), each listed with its directory. serverjack marks the sessions it starts (tmux session options `@sj_server`/`@sj_dir`/`@sj_pane`) and finds them by that, not by name: a renamed server is still yours, an interactive session that happens to share the prefix is never taken for one, and a window you open beside a server doesn't make it read as exited |
| `daemon` | `{label, start, stop, pidfile, note}` — self-daemonizing command with start/stop and a pidfile for status |
| `actions` | list of `{label, cmd, note, dir}` extra option rows; `note` is the one-liner beside it, `"dir": true` gives it the directory picker |

Example — point OpenCode's server at a different port and hide the Gemini row:

```json
[
  {
    "id": "opencode",
    "server": {
      "label": "OpenCode server",
      "cmd": "opencode serve --port 4096",
      "session": "opencode-serve",
      "note": "Pair the OpenCode mobile app with this machine's tailnet name, port 4096."
    }
  },
  { "id": "gemini", "hidden": true }
]
```

A tool session runs the tool in front of a login shell, so if it isn't
installed or isn't logged in you land on its error message and a prompt
instead of a session that vanished. Shells with a start command, the Start a
session card, and shortcuts all work the same way: the command runs, then you
get a prompt.

## Status line and /api/status

Under the tagline is one quiet line of machine state:

```
load 0.42 · mem 61% · 1.2 TB free · up 12d 4h
```

straight from `os.getloadavg()`, `/proc/meminfo`, `shutil.disk_usage($HOME)`
and `/proc/uptime`. No caching, no background thread; anything the platform
doesn't answer is simply left out.

The same numbers, plus what the agents are doing, come out of `GET
/api/status` as JSON:

```json
{
  "sessions": 6, "attached": 1,
  "agents": [{"id": "claude", "installed": true,
              "servers_running": 1, "daemon_running": false}],
  "agents_summary": "1 server · 1 daemon",
  "load": [0.42, 0.5, 0.6], "mem_used_pct": 61,
  "disk_free_gb": 1204.3, "uptime_s": 1051200, "version": "1.6.0",
  "channel": "release"
}
```

`"channel"` is `"release"` for a managed (bootstrap-installed) copy, `"git"`
for a checkout, or `"unknown"` for anything else (a bare tarball extracted by
hand). It's the same detection that decides what the "Update serverjack"
shortcut runs — see [Update serverjack](#update-serverjack).

**Counts only.** No session names, no directories, not even the agents'
labels: a dashboard should say how busy the box is, not what you called things
or where they run. This is the one route `SERVERJACK_ALLOW` cannot check an
identity on, so it is kept to numbers.

`/api/status` is exempt from `SERVERJACK_ALLOW`, for the same reason
`/healthz` is: a dashboard tile polling it is a machine, not a tailnet user, so
there is no `Tailscale-User-Login` header to match and the check could only
ever 403 it. It is **not** exempt from the peer-uid check — only root
(tailscaled), you, and any uid in `SERVERJACK_TRUST_UIDS` can open the socket
at all.

A [Homepage](https://gethomepage.dev) tile, for example — the widget's `url`
must be one the dashboard's container can reach, so use the tailnet name if
that is how it is published:

```yaml
- serverjack:
    icon: mdi-console
    href: https://myhost.my-tailnet.ts.net/
    # Quoted: an unquoted colon in a value breaks Homepage's YAML.
    description: "Jack into your server: tmux sessions, a paste-and-run box, coding agents"
    widget:
      type: customapi
      url: https://myhost.my-tailnet.ts.net/api/status
      refreshInterval: 30000
      mappings:
        - field: sessions
          label: Sessions
          format: number
        - field: attached
          label: Attached
          format: number
        - field: agents_summary
          label: Agents
          format: text
```

## Architecture

serverjack is one Python process (`bin/serverjack`) that serves the landing
page and JSON API, and reverse-proxies the terminal to a ttyd instance it
manages on a private Unix socket. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
is the full design write-up — request flow, process model, and the reasoning
behind each boundary; this section is the short version.

```
browser ──HTTPS──▶ tailscale serve ── / ──▶ 127.0.0.1:7680  bin/serverjack
                                              │   the page, the JSON API, and
                                              │   /term/ reverse-proxied to:
                                              └─▶ $XDG_RUNTIME_DIR/serverjack/ttyd.sock  ttyd
                                                    └─▶ bin/tmux-attach.sh <session> ──▶ tmux attach
```

**One `tailscale serve` mount, `/`.** ttyd is never published: it listens only
on that Unix socket, inside a `0700` directory, and serverjack forwards
everything under `SERVERJACK_TERM` to it — request line with the prefix
stripped, headers verbatim (so ttyd's own origin check still sees the real
`Host` and `Origin`), then raw bytes in both directions once the WebSocket
upgrade succeeds. If ttyd is down you get a 502 page saying so, in the frame,
and the page keeps retrying and puts the terminal back once ttyd answers.

(In `SERVERJACK_LISTEN=unix` mode serverjack's own backend is
`$XDG_RUNTIME_DIR/serverjack/web.sock` instead of the port.)

Both services run as you and talk to your normal tmux server, so the sessions
shown are the same ones `tmux ls` shows in any other login — including the
ones an Install button or the Start a session card started. Opening a
session loads `/s/<name>`,
whose bar sits over an iframe of `/term/?arg=<name>`; ttyd passes that one
argument to `tmux-attach.sh`, which attaches. There is no no-argument fallback,
so `bin/tmux-picker.sh` is only for use from a real terminal. The browser
attaches as a 24-bit colour client (tmux 3.2 or newer; an older tmux gives it
the 256-colour palette), and sessions started from the page get
`COLORTERM=truecolor` so programs know they may use it. While any page has a
session open, its tmux status line is off and a smaller client's window is
padded with blanks rather than `·` dots; both go back to exactly what they
were when the last page leaves, a value you set on that session or window
yourself included.

The units use `KillMode=process` on purpose: if the browser is the first thing
to create a tmux session after boot, the tmux server is a child of the unit,
and a default restart would take every session down with it.

## Tests

`tests/run.sh` runs real browsers (Chromium, Firefox, WebKit with iPhone
emulation) in a Playwright container straight against serverjack — no proxy in
the middle, since serverjack serves the terminal itself — and reads the tmux
pane from the host to prove keystrokes arrived. Before any browser starts it
runs the unit tests (`python3 tests/test_unit.py`, the pure functions) and
`tests/attach_restore.py` (what `tmux-attach.sh` changes on a session and
puts back). It then starts five instances on scratch ports — an ordinary
one, one with `SERVERJACK_ALLOW` set, one with a `TTYD_EXTRA_ARGS` theme of
its own, one with an `autostart.json`, and one `tests/restartable.sh` can
restart on request — each with its own scratch runtime dir (and so its own
`ttyd.sock`) and a private tmux server, so a real install is never touched.
The instances run on the host: besides docker (which supplies the browsers)
the run needs `tmux`, `python3`, `curl` and a `ttyd` on `PATH`
(`bash scripts/fetch-ttyd.sh ~/.local/bin/ttyd` installs the pinned one CI
uses).

The suites, one file each: `pwtest` (typing and the tab bar), `pwclip` (copy
and paste), `pwmobile` and `pwinput` (the key row, scrolling, the clipboard
keys, the leave prompt, two screens on one session), `pwpop` and `pwchrome`
(pop-out windows, reconnecting after a restart, the tab strip, the **+**
panel, safe areas, touchscreen laptops), `pwwin` (tmux windows), `pwland`,
`pwflows` and `pwlayout` (the landing page: starting, shortcuts, errors that
keep what you typed, Kill and Rename in place, the live session list, the
layout from 320px up), `pwdirpick` (the directory picker), `pwagents` (agent
cards, against instances of its own with fake servers), `pwtmux` (colours,
truecolor, the status line and fill handed back, a started command's first
line) and `pwauth`, which plays the part of `tailscale serve` by sending the
identity header and proves the terminal is behind that check — both a page
fetch and a raw WebSocket handshake to `/term/ws` are refused without it.
`bash tests/run.sh pwdirpick` runs one suite. Host-side checks prove the
peer-uid rule by curling from containers running as uid 65534, 0 and 101
(including `/term/`), that an unknown `Host:` gets 421, that the terminal's
WebSocket accepts a same-origin and refuses a foreign origin through the
proxy, and that the autostart instance brings its fake server up on its own.
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#test-strategy) has the full list
of what each suite checks. `docs/MANUAL-TESTS.md` is a checklist for real
devices; iOS Safari's soft-keyboard behavior is only verifiable there.

`tests/managed-install.sh` covers the release/bootstrap/`serverjack-ctl` path
separately: a privileged, throwaway Debian 13 systemd container with **no
git** and no GitHub reachable for the serverjack release itself (a
`python3 -m http.server` on a private docker network stands in). It proves a
piped bootstrap install, that a rerun preserves the env file and a shortcut,
that `serverjack-ctl update` activates a second release while a live tmux
session survives, that updating to a deliberately broken release is refused
and auto-rolled-back, that a no-`--yes` update with no controlling terminal
refuses cleanly instead of hanging, that `rollback` works, that a truncated
download and a corrupted archive are both refused with nothing staged, that
`uninstall --yes` keeps config and tmux, and that running as root is refused.
`tests/guided-install.sh` does the same for the guided setup
(`bin/serverjack-setup`), answering its questions through a real pty against
a fake `tailscale`. Both are optional and host-side — they need docker able
to run `--privileged` containers with real systemd, and skip themselves with
a message otherwise. `bash tests/run.sh` runs them as part of the full suite
(a CI run skips them unless `SERVERJACK_TEST_MANAGED=1`); `bash tests/run.sh
managed-install` or `bash tests/run.sh guided-install` runs just one.

## Known limitations

- Copying with Ctrl+C or Ctrl+Shift+C is proven in Chromium and Firefox.
  Linux WebKit browsers (Epiphany) are untested there (the test suite's
  WebKit reports itself as a Mac); the Copy key works everywhere.
- serverjack leaves the copy mode it entered before a page's next input,
  with three gaps. A page shares its session's copy mode with every other
  screen on it, and only learns of their scrolls by looking: while another
  screen has the session open, it looks again before the first key after a
  pause in typing (a round trip on that key), so only keys in a run that
  was already going when the other screen scrolled can land in copy mode.
  A session with
  `mouse on` scrolls in tmux's own copy mode, which keeps tmux's behaviour.
  And a plain `tmux attach` client (ssh) on the same session gets tmux's
  own behaviour: while scrolled back, its keys go to copy mode until it
  scrolls to the bottom or presses Esc/`q` (if you leave serverjack's copy
  mode that way and enter your own with prefix `[` before any page has
  looked, a page's next key can leave yours).
- tmux sizes a window to whichever client was most recently active, and a
  resize counts: a phone attaching, rotating, or opening and closing its
  keyboard shrinks the window on the desktop, which then shows it in its
  top-left corner with blank space around it. A page takes the size back
  when you use it (see [Scrolling, copying and keys](#scrolling-copying-and-keys)),
  but a phone that rotates or reconnects in the background, or an ssh
  client that types, still takes it until then. That's tmux
  (`window-size latest`).
- Emoji built from several code points -- the ones with a VS16 selector
  (❤️ ⚠️ ✔️), skin tones, ZWJ families -- are two cells wide to tmux (3.5a)
  but one, or one per part, to the xterm.js in ttyd 1.7.7. After a redraw
  (reopening a session, switching tabs, a resize) the next character can
  overlap the emoji or the rest of the line sits a column off until it is
  rewritten. Plain emoji (✅ 😀) and bare ✔ ⚠ are fine. Neither tmux nor ttyd
  has a setting for it yet.
- Installer and units are Linux + systemd only.
- On an iPhone the landing page's text follows Settings → Display & Brightness
  → Text Size (Larger Text); the terminal page's bar and keys don't, and the
  terminal itself is ttyd's fixed 13px. Pinch to zoom there.
- Text fields and the Shell/agent choices are outlined in the `--border`
  token (#2f3f36), about 1.6:1 against their card: under the 3:1 that WCAG
  asks of a control's outline. A lighter token for fields is a design
  decision still to be made (#5e7166 would give 3.1:1 or better on every
  surface they sit on).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for released and unreleased changes.

## License

MIT. See [LICENSE](LICENSE).
