# serverjack — manual test prompts for other machines

URL: https://<your-host>/  (device must be on the tailnet)

Paste the block for the device into Claude (Claude Code with the Chrome
extension on a desktop, or just follow it by hand on a phone) and send the
results back to the serverjack session. Report each line as PASS / FAIL with a
one-line note; screenshots of anything odd help.

## Desktop (Windows / Linux, Chrome or Firefox)

You are testing a browser-based tmux terminal at https://<your-host>/ .
Open it in Chrome (with the Claude in Chrome extension) or do the steps by hand.
1. Landing page, top to bottom: Sessions (each row with ⋯ and Open), Start a session, Shortcuts with Add a shortcut, Agent servers (one collapsed row per coding tool that still needs something). With no sessions running, Start a session comes first and Sessions sits under the shortcuts. Start a shell with the name of a session that already exists: the page comes back with the error at the top and Start a session (your typed name still in it) right under it, ahead of the sessions.
2. Create a Shell session named "t-desktop" in your home directory. You should land in a terminal with a tab bar on top and "t-desktop" highlighted.
3. Type `echo hello` Enter. Output appears.
4. Type `sleep 30` Enter, then press Ctrl+C with NOTHING selected. The sleep is interrupted (prompt comes back).
5. Type `echo COPYTEST` Enter. Drag-select the word COPYTEST in the output with the mouse. Press Ctrl+C: the highlight goes away. Type `sleep 30` Enter and press Ctrl+C straight away, without clicking first: the sleep is interrupted. Then type `echo ` and press Ctrl+V, then Enter. Expect "COPYTEST" echoed back. (Copy with a selection must NOT interrupt anything.)
6. Copy some text from another app, click the terminal, press Ctrl+V. It pastes. Ctrl+Shift+V also pastes. Select some output and press Ctrl+Shift+C: it copies (paste it to check) and the browser's developer tools do NOT open.
6a. Run `seq 1 300`. Scroll up with the mouse wheel, then, without scrolling back down, type `echo hello world` Enter: the terminal returns to the prompt and prints `hello world` (not `world: command not found`). Scroll up again and press Esc: back at the prompt, nothing typed (also after `tmux set -w mode-keys vi`). Scroll up and press PgUp, then PgDn until the bottom: it pages through the scrollback and leaves it at the bottom, typing nothing. Select a line and turn the wheel: the highlight goes. Hold Ctrl and turn the wheel over the terminal: the page zooms (Ctrl+0 resets it) and nothing appears at the prompt.
6b. Type a few words at the prompt and press Ctrl+W: the browser asks whether to leave the page (Chrome, Edge and Firefox keep Ctrl+W for themselves). Choose to stay: the terminal and the typed words are still there, and Ctrl+W asks again. Alt+Backspace deletes the last word instead. Closing the tab with the mouse, ✕, the logo, switching tabs, and Open on the home page for a session whose pop-out is already open never ask. Neither does a session you end: in a plain shell, press Ctrl+D and keep Ctrl down a moment — the tab goes to the session list (a pop-out closes) without asking.
6c. In a session run `tmux set mouse on`. Drag over some output: tmux highlights it, but Ctrl+C does not copy it. Hold Shift and drag: Ctrl+C copies that. The wheel still scrolls. `tmux set mouse off` and the wheel still scrolls, without typing arrow keys.
7. Click another tab in the bar. The terminal switches; the URL changes to /s/<name>. Click back.
8. Press + in the bar (it lights up while the panel is open), try to create a session with the same name "t-desktop". An inline error appears. Escape closes the panel and you can type in the terminal straight away. Open it again and close it with Cancel, with + again, and by clicking in the terminal: each closes it and typing still reaches the terminal (no new session appears).
9. On the home page, Open pops the session out into a separate small window with only the terminal under a slim strip, and the home page stays. Click the strip: the bar opens OVER the top rows of the terminal (the terminal does not jump or redraw), and you can type straight away without clicking the terminal — the whole line arrives. Escape, a click in the terminal, or the chevron button at the right end of the bar puts it away. In `cat -v`, the Escape that puts the bar away prints nothing; a second one prints `^[`. A right-aligned prompt or clock in the terminal's top-right corner is never covered. Clicking Open again for the same session brings that window forward without reloading it (no CRT power-on, the bar stays as you left it). With the bar shown, both × and the logo close the pop-out. Pick another tab inside the pop-out, then press Open on that session in the home page: the same window comes forward (no second window).
9a. In the ⋯ menu of a session, tap **Rename**. A small text box unfolds in place with the current name in it, selected, and (on a phone) the keyboard up. Change it and Save: the row shows the new name without the page reloading, and `tmux ls` agrees. Try renaming it to the name of another session — refused with the reason right under the field, the menu still open and your text still in it — and to `a.b`, which the box itself refuses before sending. Nothing is renamed. If you had a second tab open on that session, it follows the rename within ~15 seconds (at once when you switch to it): the tab, the address bar and the title show the new name, and the terminal reconnects under the new name (typing still reaches it). Now kill a session you have open in another tab: that tab goes to the session list, which says the session has ended — it never switches you to a different session.
9b. In the ⋯ menu of a session: "Open here" opens it in this tab; "Copy SSH command" copies an `ssh -t ... tmux attach` line that works in a terminal; "SSH app (login only)" launches your SSH client logged in to the server (not attached to the session) if one is installed.
9c. From an in-tab session, ↗ pops it out and this tab goes back to the list (you are not attached twice). Press Back in that tab: you stay on the list (no second attach). Open another session in that tab and click the popped-out session's tab in its bar: the pop-out window comes forward, this tab stays where it was and says the session is open in a pop-out (its *Open here* attaches it here anyway). If you block pop-ups for the site in the browser, ↗ says the browser blocked it, and the home page's Open/Pop out open the session in the tab, saying why.
9d. Leave the list tab open (the one you just clicked Open in) and, from another terminal, `tmux kill-session -t <one>` and `tmux new -d -s t-live`. Within ~15 seconds (at once if you switch away and back) the killed row is gone and t-live is listed, with no reload. A popped-out session's dot turns green ("attached") in the list.
9e. On a laptop with a touchscreen: the home page and the terminal behave as on a desktop (Open pops out, ↗ is in the bar, the soft-key row is off until you turn it on). Run `seq 1 400` and drag a finger down the terminal: it scrolls back through the output (tmux copy mode), as on a phone.
10. Press × in the bar (no confirm). You go back to the session list; the session keeps running.
11. Resize the browser window. The terminal reflows, with no grey `COLSxROWS` box popping up over it while you drag, and no tmux status bar at the bottom (the page hides it while it has the session open).
11a. **Status line for SSH.** With a session open on the page, run `tmux attach -t <name>` in a real terminal (or ⋯ → Copy SSH command): no status line while the page is open — expected, tmux can't hide it for one client only. Close the page's tab: the SSH client's status line comes back within a second, and stays when you detach and attach again. Then in the SSH client run `tmux set-option status 2`, open and close the session on the page once more: the two-line status is back afterwards, not tmux's default.
11b. **Colours.** In a session run `ls -l /usr/bin/passwd /usr/bin/sudo` (setuid: white on red) and `mkdir -p /tmp/st && chmod 1755 /tmp/st && ls -ld /tmp/st` (sticky: white on blue): the names are readable. Type the start of a previous command in zsh or fish: the grey autosuggestion is readable too. `for i in $(seq 0 3 255); do printf '\e[48;2;%d;0;0m ' $i; done; printf '\e[0m\n'` draws a smooth black-to-red ramp, not six flat bands.
12. Reload the page while in a session. You reconnect into the same session with its history intact. Switch tabs twice, then press the browser's Back: you leave the terminal page (the tab bar, the address bar and the terminal never disagree about which session you are in).
13. In the session's terminal run `tmux new-window`. The active tab in the bar grows a small `· 2 ▾` badge. Click the ACTIVE tab (not another one): a compact list of the windows opens, showing tmux's index, name and command, with the current one marked. Pick the other one — the terminal switches and the menu closes. Press Escape with it open: it closes. `tmux kill-window` back to one window; the badge disappears and clicking the active tab does nothing.
14. With more sessions than fit in the bar, the edge with more tabs past it fades out, and the mouse wheel over the tabs scrolls them sideways. Scroll them, wait 20 seconds: they stay where you left them.
15. `systemctl --user restart serverjack serverjack-ttyd` with a session open. Within a few seconds of the units being back the terminal is live again by itself — no Enter, no reload — and typing reaches the same session.
Report PASS/FAIL per step plus browser name and OS.

## Mac (Safari and Chrome)

Same steps as Desktop, but copy/paste uses Cmd+C / Cmd+V (native). Ctrl+C is always interrupt on Mac.
Also check: 16. In Safari, ↗ pop-out gives a window without the address bar.
17. At a bash prompt with a few words typed, Option+← and Option+→ move by word and Option+Backspace deletes a word. Option+B types `∫`: expected, unless `TTYD_EXTRA_ARGS='-t macOptionIsMeta=true'` is set, in which case Option+B moves back a word.

## iPhone (Safari)

You are testing a browser-based tmux terminal at https://<your-host>/ on iPhone Safari. Do each step and report PASS/FAIL with a note.
1. Landing page is readable, buttons are tappable, the directory field and its suggestion list are dark (not white boxes). With sessions running, the first session row is on the first screen without scrolling; Start a session, Shortcuts and Agent servers follow it.
2. Create a Shell session "t-phone". The terminal opens with a tab bar at the top and a row of keys (Esc, Tab, ⇧Tab, Ctrl, ^C, Paste, Copy, then arrows, PgUp, PgDn past the right edge, which fades out) at the bottom. In portrait, Esc through Copy are all on screen.
3. Tap the terminal. The keyboard opens. Is the key row still visible above the keyboard, sitting directly on it (no empty band between the keys and the keyboard), and is the terminal not hidden under the keyboard? (This is the most likely failure — describe exactly what you see.) Close the keyboard: the key row keeps a little space under it for the home indicator.
4. Type `echo hi` and Return. Output appears.
5. Type `sleep 30` Return, tap ^C in the key row. The sleep stops.
6. Tap Esc, ↑, ↓, Tab: no crash; ↑ recalls the previous command in bash.
7. Tap Ctrl, then type `c` on the keyboard: acts like Ctrl+C (interrupts a `sleep 30`). Tap Ctrl then `l`: screen clears.
7b. Run `cat -v`. Swipe the key row sideways starting on ^C, then on Esc: the row scrolls and nothing appears in the terminal (cat keeps running). Tap Ctrl, then type `[`: `^[` appears. Tap Ctrl, then type `\`: cat stops with "Quit" (that is Ctrl+\). Run `cat -v` again, tap Ctrl and press the keyboard's return, then type `x`: `^M` then a plain `x` (Ctrl went with the return and let go; it used to stay armed and send `^X`). At the prompt, type a long line and hold ← for two seconds: the cursor keeps moving, and the keyboard stays up through the hold and after you let go (in rc.2 a hold dropped it). With VoiceOver on, double-tap ↑ once: it is sent once. Tap Esc in the key row, then dictate a word with the keyboard's microphone: the word arrives.
7c. Copy something to the clipboard in another app. Tap **Paste**: it pastes (accept iOS's Paste callout if it appears). Tap **Copy**: the Screen text view opens and the keyboard goes down. Tap a line, then paste it elsewhere: indentation kept. ✕ closes it, and only that: the key row is still there and the keyboard stays down (✕ sits right over the keyboard icon; the tap used to go on to it). With the keyboard down, tap the keyboard icon in the bar: the key row hides and the keyboard stays down.
8. Lock the phone for a minute, unlock, return to Safari. The terminal reconnects to the same session on its own within a few seconds, with no tap and no Return (a brief "reconnecting" or "Press ⏎ to Reconnect" that goes away by itself is fine). Repeat with Wi-Fi off while locked, then on again after unlocking.
9. Switch to another app and back. Same as 8.
10. Rotate to landscape and back. Terminal reflows, no grey `COLSxROWS` box flashes over it (nor when the keyboard opens or closes), and the current tab is still in view in the bar. In landscape, turn the phone both ways (notch on the left, then on the right), in Safari and from the home screen (14): the logo, the + and keyboard buttons, Esc and Copy, the start of every terminal line and the + sheet's fields all stay clear of the notch / Dynamic Island and the rounded corners (the dark background runs under them). Turn the key row off with the keyboard button: the prompt on the last line sits above the home indicator, not on it.
10a. **Blank padding around a smaller window.** Open the same session on the desktop and on the phone. When the phone takes the window (it attaches, rotates, or opens its keyboard), the desktop shows the smaller window in its top-left corner with **blank** space around it — not a screen full of `·` dots.
11. Double-tap and pinch on the terminal: does it zoom the page? (Report; not necessarily a fail.)
12. Long-press in the terminal: can you select and copy text? Long-press then Paste: does it paste?
13. There is no ↗ pop-out button in the bar and no Pop out in a session's ⋯ menu: phones don't do pop-up windows, so Open always stays in the tab.
14. Share → Add to Home Screen. Open it from the home screen. It should open full screen with no Safari bars, and opening a session should stay inside it.
14b. **Scrolling**: run `seq 1 500` in a session, then drag one finger up and down over the terminal (or use the mouse wheel on a desktop). The pane's history scrolls and keeps up with your finger, tmux's copy-mode position shows top right, and scrolling back to the bottom leaves copy mode. A mouse drag on a desktop still selects text. Scroll back up and, without scrolling down, type `echo hi` Return: the terminal returns to the prompt and runs it. Scroll up once more and tap a word from the keyboard's suggestions, or dictate one: it arrives whole at the prompt. Scroll up and tap Esc in the key row: back at the prompt, and with Claude Code running it is not interrupted. Scroll up and tap PgUp, then PgDn: they page through the scrollback without leaving it.
14c. In a session with two windows (`tmux new-window`), tap the active tab: the window list opens as a comfortable, readable sheet with 44px rows, and picking one switches. Nothing overflows sideways.
14d. In the home-screen app, scroll the session list up and down: nothing ever shows under the clock and battery (a solid strip stays behind the status bar). Tap ⋯ → Rename on a session and tap the text box: the page must not zoom in. On a 375px or smaller iPhone (mini, SE) the open menu, with Rename unfolded, fits on screen. Scroll down to the Start card and type in Command while another device starts and kills a session (`tmux new-session -d -s zz; sleep 20; tmux kill-session -t zz` over ssh): the field stays where it is under your finger when the row appears and goes.
14e. Settings → Display & Brightness → Text Size: drag it two steps larger and reopen the home-screen app. The landing page's text is larger (nothing scrolls sideways); at the default size it looks exactly as before. Tapping any text box still doesn't zoom the page. The terminal page is unchanged by the setting.
14f. **Phone and desktop on one session** (needs both): open the same session on a desktop browser and on the iPhone. Both bars show a small screens icon with a 2, and the landing page row says "attached on 2 screens". Open and close the phone keyboard, then click in the desktop's terminal: it is full size again (no small box in the corner) and nothing was typed. Tap the screens icon on the phone: the phone's view fits its screen, not cropped. Scroll back on the phone, lock it, and on the desktop type `echo desk` Enter: it runs as typed.
15. The logo goes back to the list; there is no × on a phone (it only repeated the logo). The session keeps running (kill it from its menu on the landing page). Tap + : the sheet is opaque over the key row, and Cancel, + again or a tap on the terminal closes it.
16. (iPad, if you have one; never tried so far.) Attach a trackpad or a Magic Keyboard, then reload the home page and a session: it still behaves as a tablet — the key row is on by default, Open stays in the same tab, there is no ↗ in the bar, and a finger swipe scrolls the history (14b).
Report PASS/FAIL per step and the iOS version.

Known and accepted, don't report: emoji with a VS16 selector, a skin tone or a ZWJ join (`printf 'A❤️B|A👍🏽B|\n'`) can overlap the next character, or shift the rest of the line by a column, after the screen is redrawn (reopen the session). tmux and xterm.js disagree about their width — see the README's Known limitations.

## Directory picker (iPhone; what emulation can't prove)

`tests/pwdirpick.py` covers the picker in emulated WebKit and Chromium; these
are the parts only a real iPhone settles. Do them in Safari and again in the
Home Screen app.
1. On the landing page tap the directory field. The suggestion list appears under it and pushes Name and Start down (nothing is covered), and the keyboard stays up. Swipe the list up and down: it scrolls and nothing is picked.
2. Type part of a project's name (e.g. `proj`). The top match is highlighted. Press **Go**: the field fills with that folder's `~/...` path, the list closes and the keyboard stays up. Press **Go** again: the session starts in that folder, and no folder named `proj` appears in `~`. Is the list visible above the keyboard while you type, or does it sit behind it? Describe what you see.
3. Back on the list, type a name that matches nothing. The only row is **+ New folder `~/name`**. Tap it, then Start: the session starts in that new folder.
4. Type `~/` and tap the **›** at the end of a row: the field becomes that folder's path with a trailing `/`, the list shows its subfolders, and the keyboard stays up. Tap a row: it is picked.
5. In a session, tap +, then the Directory field. With the keyboard up the sheet stays below the tab bar, the list shows above the keyboard, and its Start button can be reached by scrolling the sheet. Rotate to landscape: the Name field is still reachable by scrolling the sheet.
Report PASS/FAIL per step, the iOS version, and Safari or Home Screen app.

## Directory picker (Windows desktop, classic scrollbars)

Headless browsers only have overlay scrollbars, so these need a real Windows browser.
1. Click the Start card's directory field. Drag the list's scrollbar up and down: the list scrolls, stays open, and the field keeps its focus ring.
2. Type `~/` and, with the list open, press and hold the mouse on **Start** for about a second before letting go: the session starts (nothing below the list moves while the button is held).
Report PASS/FAIL per step, the browser and its version.

## Run a command (any device; step 4 needs a real iPhone)

Commands go in Start a session's command box with **Shell** picked; each step below means "type or paste it there and tap Start".

1. Run `echo RUNBOX; pwd`. A new tmux session opens in the terminal, the output appears, and you are left at a **shell prompt** in that session (it does not disappear).
2. Go back to the list. The session created in step 1 is in the Sessions list. Kill it.
3. Run `ls /nonexistent-path`. You see the error and still land at a prompt.
4. **iPhone**: run `sudo -k true`. The `$ sudo -k true` line is on screen above the prompt (the whole command, even one too long for one line: try `sudo -k systemctl status --no-pager --lines=5 cron.service` too, and check its first word, `sudo`, is visible without scrolling). The `[sudo] password for <user>:` prompt appears in the terminal, tapping the terminal opens the keyboard, and typing the password (characters not echoed) then Return succeeds. Then run `sudo -k apt-get -s install cowsay` and confirm the password prompt behaves the same for a longer-running command. This is the main use case — describe exactly what happens if anything is awkward.
5. Run something long (`sleep 60`), lock the phone, unlock: you are still attached and the command is still running.

## Save as a shortcut

1. In the Start card's command box, enter `df -h /`, open "Save as a shortcut", give it a name (the *Keep this command* box ticks itself), Start.
2. Go back to the list: the shortcut appears in the Shortcuts section. Tap Run: it runs in a new session named after the shortcut and leaves you at a prompt.
3. `cat ~/.config/serverjack/shortcuts.json` in a terminal shows it.
4. Tap the pencil on its row: the shortcut form opens filled in. Tap Cancel: the form goes back to "Add a shortcut", closed. Tap the pencil again, change the command, Save changes: the page comes back at Shortcuts saying "Updated shortcut", the row shows the new command, and there is still only one of it.
5. Delete the shortcut from the page. It disappears from the list and from the JSON file, and the page says so under the Shortcuts heading.

## Agents accordion (any device)

0. **The accordion itself**: every tool is one collapsed row, and the whole Agents section is about as tall as one card. Each row reads without opening it: tool name, state ("Not installed" / "Installed · not logged in" / "Ready" with a green dot), and a pill for any server or daemon ("running" / "exited" / "stopped"). Tap anywhere on a row — the whole row is the target, comfortably tappable on a phone — and it opens while the previously open row closes. The chevron on the right flips. On a phone nothing overflows sideways at any point.

Then test each of the three states. The easiest way to see all three is on a machine where at least one tool is missing and one is installed.

1. **Not installed**: a tool with no binary on the box shows an Install button and the exact install command as text. Tap Install: the command shown is the command that runs, it runs in a visible terminal, and when it finishes you are at a prompt. Reload the landing page: the row has moved on to the next state.
2. **Installed, not logged in**: the row shows a Log in button. Tap Log in: the login flow runs in the terminal and prints a URL or device code that is readable and tappable/selectable on the phone. Complete it, reload: the row is now Ready.
3. **Ready**: the body is one option row per thing the tool can do, with no picker above them. Each option row has its label, a one-line note saying how it differs from the others, and its button(s) on the right (underneath, on a phone). Check the order: any extra actions, then the server (a row per running or exited instance, a row per saved "start at boot" directory with nothing running, then the Start row), then the daemon, then a quiet "Log in / switch account". The agent itself is not started from here: pick it under Start a session. A ready tool with no server, daemon or action (Copilot, Gemini) has no row at all.
4. Only a card with something that reads a directory (starting a server, an action marked `dir`) has a directory picker, labelled **Directory**, in the row whose button uses it. Codex (a daemon and Pair) has none. In Claude's picker, type a path (e.g. `~/projects/app`) and press Enter (Go on the iPhone keyboard), or type a folder name, press Enter to take the highlighted folder, then Enter again: the Remote Control server starts there — Enter never runs a different button on the card.
5. If Node.js is not installed, the Gemini CLI row says so instead of offering an Install button that would fail.
6. `SERVERJACK_TOOLS=claude,codex` in the env file (restart the units) shows only those two rows, in that order. Unset it again afterwards.
7. `~/.config/serverjack/tools.json` containing `[{"id":"gemini","hidden":true}]` hides the Gemini row and leaves the others alone.
8. A tool installed into a private bin dir that only `.bashrc` adds to `PATH` (e.g. OpenCode in `~/.opencode/bin`) still reads as installed — that is the `paths` field doing its job.
9. If an action fails (e.g. Start on a server that is already running in that directory), the page comes back with the error at the top **and that tool's row open**, not collapsed.

## Remote control (needs the tools installed and logged in)

1. **Claude Code**: open the Claude Code row, type or pick a project directory in the Remote Control server row's **Directory** field and tap Start. A tmux session named `claude-remote-<dir>` opens and `claude remote-control` prints a **QR code** in the terminal. On a desktop the QR is scannable from the screen with the Claude app; on a phone check that it renders as a QR and not as broken block characters. Go back to the list: the session is in the Sessions list with a SERVER tag, the Claude Code row's summary reads "Remote Control server: 1 running", and the card has a row for that directory offering Stop and Open. Tap Start again for the same directory: the page says it is already running, and the phone app stays connected (the server was not restarted).
2. **Codex daemon**: on the Codex row, tap Start on the daemon option row. Reload the landing page: the summary pill shows the daemon as running, and `~/.codex/app-server-daemon/app-server.pid` exists with a live pid. Tap Stop, reload: it shows stopped and the pidfile is gone or stale. Start it again and tap "Pair with phone": `codex remote-control pair` runs in a terminal and prints pairing output; pair the ChatGPT app and open a session in a directory from the app.
3. **OpenCode**: tap Start on its server option row. Session `opencode-serve` appears and `opencode serve` stays up; the OpenCode mobile app can reach it over the tailnet.
4. **Copilot CLI** has no server or daemon, so once it is installed and logged in it has no row here; it starts from Start a session like any other agent.
5. Kill any test sessions from their menu on the landing page when done.

## Coding-tool sessions (any device)

1. In Start a session, pick Claude Code, pick a directory and tap Start. Claude Code starts inside the session in that directory.
2. Same for Codex. An agent that isn't installed is not offered there at all; with none installed, the card says so and links to Agent servers.
3. Kill both test sessions from their menus on the landing page when done.

## Identity (needs `SERVERJACK_ALLOW`, and a second tailnet login to be thorough)

1. Add `SERVERJACK_ALLOW=<your own tailnet login>` to `~/.config/serverjack/env`
   (the exact string `tailscale status --json` shows, e.g. `you@github`) and
   `systemctl --user restart serverjack serverjack-ttyd`. Reload the page in a
   browser on any tailnet device: everything still works, sessions open, keys
   arrive. Nothing about the experience changes when you are on the list.
2. Change it to someone else's login and restart. The page is now a 403 that
   reads "This serverjack belongs to another tailnet user. You are signed in as
   …", with your real login — and it must **not** name the allowed login.
   `/healthz` still answers `ok` (health checks carry no identity).
2b. Still with that login set, open `http://127.0.0.1:7680/` on the server
   itself (or over an SSH port-forward). No Tailscale identity reaches it that
   way, so the 403 reads "No Tailscale identity reached this serverjack" and
   points at the `tailscale serve` address -- it must not say "another tailnet
   user".
3. With that wrong login still set, open `https://<host>/term/?arg=<a session
   name>` directly. You get the same 403 page, not a terminal, and no new
   client shows up in `tmux ls` (`session_attached` does not go up). This is
   the point of serving the terminal through serverjack: there is no ttyd URL
   to walk around the 403 with.
4. Put your own login back, restart, and confirm a session opens again.
5. Optional, with a second person on the tailnet: have them open the URL from
   their own device and confirm they get the 403 page, not a shell.
6. With the wrong login from step 2 set, from any tailnet device send the
   header yourself, naming the allowed login:
   `curl -s -o /dev/null -w '%{http_code}\n' -H 'Tailscale-User-Login: <the allowed login>' https://<host>/`.
   It must still be **403**. The allow-list rests on `tailscale serve`
   replacing a `Tailscale-User-Login` the client sent with the real one;
   serverjack cannot tell the two apart, and no automated test runs a real
   `tailscale serve`. Last confirmed against Tailscale 1.104.5 (2026-12-10),
   which also overwrites a client's `X-Forwarded-Host`. Repeat after a major
   Tailscale upgrade.

## Host validation and the terminal proxy

1. `curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: evil.example'
   http://127.0.0.1:7680/` prints **421**, and so does the same probe against
   `/healthz` and `/term/`. With no `-H` at all it is 200. That is the DNS
   rebinding guard: a name someone else controls, pointed at this port and
   loaded in your browser, gets nothing.
2. If you front serverjack with your own proxy on some other domain, set
   `SERVERJACK_HOSTS=that.domain` in the env file and restart, or every request
   is a 421.
3. `systemctl --user stop serverjack-ttyd`, then reload a session page: the
   frame shows a compact **502 "The terminal isn't answering"** page naming
   the socket (with a Retry button), not a blank frame or a hang. The rest of
   the page still works and the tmux session is untouched.
   `systemctl --user start serverjack-ttyd` and do nothing: within about ten
   seconds the frame is a live terminal again on its own.
4. `tailscale serve status` lists **one** mount for your HTTPS port, `/`. If a
   `/term` mount is still there, re-run `bash install.sh` — it takes it down
   and says so.

## Local accounts (needs a second Linux login on the box)

1. Default (`SERVERJACK_LISTEN` unset or `tcp`): from the other account,
   `curl http://127.0.0.1:7680/healthz` prints **"this serverjack belongs to
   another user on this machine"** with status 403, and so does `curl
   http://127.0.0.1:7680/`. From your own account both work normally.
2. From the other account, `curl http://127.0.0.1:7680/term/` is 403 too, and
   `ls $XDG_RUNTIME_DIR/serverjack` (yours) is permission denied — ttyd has no
   port at all any more, only a socket in that 0700 directory.
3. Set `SERVERJACK_TRUST_LOCAL=1`, restart, and repeat step 1: it answers 200.
   That is the escape hatch working — take it back out afterwards.
4. Optional, `SERVERJACK_LISTEN=unix` instead: from the other account
   `ls /run/user/<your uid>/serverjack/` is permission denied and
   `curl --unix-socket /run/user/<your uid>/serverjack/web.sock http://x/healthz`
   fails the same way, while your own account can do both. Remember this mode
   needs the two `sudo tailscale serve … unix:…` lines the installer prints.

## Second account on the same machine

Needs a second Linux login on the box. Run as that account, with the first
account's serverjack up and published on 443.

1. `bash install.sh` with no flags: it refuses before starting anything, names
   the port that is taken, and prints a paste-ready command with free ports,
   a free HTTPS port and a `--title` suggestion. Check with `systemctl --user
   status serverjack` that nothing of this account's was started.
2. Re-run with the printed flags. `~/.config/serverjack/env` now has
   `SERVERJACK_PORT`, `SERVERJACK_HTTPS_PORT` and
   `SERVERJACK_TITLE` set to those values; both units are active, and no sudo
   was needed. From the *first* account, `curl http://127.0.0.1:<new port>/`
   returns 403 — neither account can drive the other's.
3. The "Open:" line ends in `:8443` (or whichever HTTPS port). Open it on a
   phone: the page loads, the tab title is this account's `--title`, and the
   Sessions list shows **only this account's** tmux sessions (`tmux ls` in the
   terminal agrees; the other account's sessions are not listed anywhere).
4. Reload the first account's URL (no port). It still works and still shows the
   first account's sessions — the second install did not steal `/` on 443.
   `tailscale serve status` lists both blocks.
5. Re-run `bash install.sh` in the second account with no flags: same ports
   read back from the env file, no duplicate lines in the env file, no change
   to the 443 mounts.
6. If the second account is not the `tailscale set --operator` user, serve is
   denied: the installer prints the one-time root step and the note that the
   operator grant is a single username per machine, and the local units are
   still running (reachable over their sockets with
   `curl --unix-socket /run/user/<uid>/serverjack/web.sock http://x/healthz`).
7. `bash uninstall.sh` in the second account: it says it is turning off
   `https=<its own port>` only, and `tailscale serve status` still shows the
   first account's 443 block intact and working in a browser.
8. Re-install the second account and check `loginctl show-user <user> -p Linger`
   — linger is per user, so this account needs its own
   `sudo loginctl enable-linger` before its units survive a logout/reboot.

## Start at boot (needs a reboot)

Marked **needs a reboot** — the point of this one is that it survives one.

1. On an agent row, tick **start at boot** next to a server or daemon you can
   afford to have running (Claude Code's Remote Control server in a scratch
   directory is a good one: start it there first, then tick the box on its
   row). `cat ~/.config/serverjack/autostart.json` shows an entry with `tool`,
   `kind` and, for a server, its directory.
2. `systemctl --user restart serverjack`, wait ~20 seconds, then reload the
   page: the pill says running and the tmux session is there.
   `journalctl --user -u serverjack | grep autostart` explains what it did.
3. Start it, then **Stop** it from the page. The entry is gone from
   `autostart.json` — a deliberate stop must not come back.
   Tick it again, then kill the server's session from its ⋯ menu under
   Sessions instead: with no reload, the card keeps a row for that directory,
   "Starts at boot; not running now", with the box ticked — unticking it
   there removes the entry. Rename a running server's session from its ⋯
   menu, then press Stop on its card without reloading: the renamed session
   is the one that stops.
4. Tick the box again, then reboot the machine. After it comes up (give it a
   minute; the unit waits for `network-online.target` and then 15 seconds more),
   the session is running without anyone opening the page. This is the whole
   test — if linger is not enabled for your account
   (`loginctl show-user $USER -p Linger`) nothing starts until you log in, and
   that is the likely failure.
5. Delete `autostart.json` (or untick everything) when you are done, so a test
   server isn't left starting on every boot.

## Update serverjack (any device)

1. In Shortcuts, the first row is **Update serverjack**, marked *built-in*,
   with a Run button and no delete button.
2. Tap Run. It asks "Update serverjack and restart it?" first; OK. A session called `update` opens, `git pull --ff-only` and
   `bash install.sh` scroll past, the units restart — and the terminal
   reconnects to the same session on its own within a few seconds, with the
   installer's summary still on screen and a shell prompt under it.
3. Go back to the list: the `update` session is in Sessions. Kill it.
4. On a copy of serverjack that is not a git checkout (e.g. `rm -rf .git` in a
   scratch clone), the row is not there at all.
