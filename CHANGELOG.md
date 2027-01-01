# Changelog

All notable changes to Zeo are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

A package is `app-editors/zeo-<X.Y.Z>_p<YYYYMMDD>[-rN]`: `X.Y.Z` is Zeo's own
version, the one this file records; `_pYYYYMMDD` names the Zed snapshot it is
built from, and moves on every snapshot bump without an entry here; `-rN` is a
packaging-only change. How a version is chosen and a release is cut:
[`docs/RELEASING.md`](docs/RELEASING.md).

A change that comes from a downstream patch names its number. The patch's
header — `zed-patches/patches/<PF>/NNNN-*.patch`, above the `---` — carries the
reasoning.

## [Unreleased]

## [0.69.0] — 2027-01-01

Built on Zed `f8d55a03`, as 0.68.0.

**After updating:**

- **A thread left in bypass mode, which never asks for permission, opens again asking.** It comes back in
  bypass only when its agent runs in the jail. Outside it, choose the mode again in the thread. Nothing is
  lost: the thread remembers its bypass until you choose another mode.

### Security

- **Bypass does not come back outside the jail,** for Claude, Codex and Gemini: not when a thread is
  opened again, and not from a default in the settings when a thread is new. The project's Start in Bypass
  is followed inside the jail, where it was sometimes lost (patches 0324, 0680).
- **Three published advisories of the D-Bus library are closed:** a message on the desktop's bus could end
  Zeo or fill its memory (RUSTSEC-2026-0724, RUSTSEC-2026-0740 and RUSTSEC-2026-0741, patch 0682).

### Changed

- **One question for all your projects.** When several open projects ask for secrets at the same time,
  for instance after you change a server in your settings, one window lists the projects and the
  secrets, each with a tick. Untick a project and it gets nothing. Before, each project had a window
  of its own: nine projects with the same five servers were nine windows. Your answer is still kept
  for each project apart. It needs azukari 0.5.0; with 0.4.0 it is as before. After Zeo starts, a
  project still asks when you first go into it, because that is when its servers start; a secret set
  to be asked for *once per project* does not ask again (patch 0679).

### Fixed

- **The first message of a thread waits until the agent has its mode and options.** A message sent at once
  could run in another mode or with another model. If the agent does not answer, the message goes after ten
  seconds. Stop it while it waits and it is never sent (patch 0681).
- **A new value for a secret reaches the MCP servers that are running.** When you change a key in azukari, each
  server that uses it starts again with the new one, in every open project. Before, it went on with the old key
  until the project was opened again, and nothing said so (patch 0684).
- **A sub-thread uses Zeo's MCP servers and skills only, like any other thread.** The agent of a thread forked from
  another one also started the servers of Claude Code's plugins by itself, and did not have Zeo's skills. A
  sub-thread that is already open needs to be opened again (patch 0683).

## [0.68.0] — 2026-12-27

Built on Zed `f8d55a03`, as 0.67.0.

**After updating:**

- **Your secrets are azukari's now, in encrypted files that KeePassXC opens too.** Zeo no longer reads or
  writes KWallet, GNOME Keyring or another keyring. A server whose settings still say `secret://` does not
  start and says what to do: run `azukari import --apply FILE` on that file. The Secrets page names the files.
  It needs azukari 0.4.0, which does not work with an older Zeo: update both together.
- The first secret something needs asks for azukari's password, in azukari's own window. Zeo never sees it.
- Releasing some of a jail's secrets and not others needs `kekkai` 3.10.2-r1.
- With `USE="kekkai -containers"`, Zeo 0.66.0 and 0.67.0 had no denied files, no private hosts and no
  review of exposed projects: the ebuild left those patches out and said nothing. They are back.
- A link to a file opens it in Zeo and never in another program. A folder outside the project, and a page
  on your disk that a language server names, no longer open in the file manager or the browser. "Open Docs"
  of Rust takes the page on the web first.

### Security

- **What asks for a secret is shown before it gets one,** in a window of Zeo's: which secrets, for which
  command and folder, for how long, and what is unusual about it. For an agent in a jail it says what runs
  inside and to which hosts the jail sends the value. You can release some and refuse others. Silence is a no
  (patches 0675–0677).
- **Zeo asks before a secret is pasted into a message.** It can go to azukari, with only its reference in
  the message, and from there to the project's agent in its jail. Zeo knows the usual beginnings of tokens, and
  a line with a name like `API_KEY` and a value. It does not recognise every secret (patch 0675).
- **Zeo reads no secret any more.** azukari gives each one to the program that needs it. An agent in a jail
  gets a stand-in, as before (patches 0676, 0677).
- **A link never hands a file to a program of the system.** Only addresses of the web, of mail and the
  like go out; a file opens in Zeo, a folder of the project shows in the project panel, and for the rest a
  notice says that no file was found. A link in the text of a commit could open a file with whatever program
  the desktop has for it, and on Windows start it (patch 0666).
- **Three more addresses can never be named as private hosts of the jail** (patch 0667).

### Added

- **The Secrets page has a form for a new secret:** name, variable, value, service, description, the hosts a
  jail may send it to, the last day it works, for this project or for all, and how often azukari asks. A
  secret can be changed there too. The value never comes back to the screen (patch 0677).
- **A bar in the thread says when the agent needs a restart to get its secrets,** with the names that are
  new, that changed or that left, and the button that restarts it (patch 0677).
- **A double click opens a PDF, a document or another binary file in the system's app.** One click still shows the
  notice with its button, and a program is never started this way. Off by default: Settings > Panels > Project Panel
  (patch 0672).
- **The prompt Claude suggests next, in grey in the empty message box.** Tab puts it there; nothing is sent until you
  send it. Off by default, because Claude may need one more request per turn for it, which counts in your usage. It
  shows nothing until a Claude Agent Plus that sends suggestions is out (patch 0673).
- **Your agent threads from a terminal.** `zeo --threads` lists them, `zeo --thread <ID>` follows one, and
  `--send "<message>"` sends to it and prints the reply. Zeo asks once whether the terminal may. A permission an agent
  asks for is still answered only in Zeo (patch 0674).

### Changed

- **The containers card leaves while the column of containers is open,** and comes back as it was. Both
  show the same (patch 0663).
- **Some 540 texts more are said in the interface's language,** in all sixteen: menus, settings, tooltips,
  the texts of the status bar, the dates of the blame. "Pinned", "Don't Save" and "Thinking" were English in
  every language. The editor of key bindings names an action in your language and finds it by both names
  (patches 0668, 0669, 0671).
- **A key in plain text moves into azukari,** which asks about it first. After a no it stays where it is and
  nothing asks again until it changes or Zeo starts anew (patch 0678).

### Fixed

- **An MCP server that did not get its secret says which one and why,** with a button to try again. All it
  said was "cancelled" (patches 0676, 0677).
- **Start All and Stop All work for containers that `podman-compose` made** (patch 0664).
- **A container that falls and is started again and again reads "restarting",** with the mark of one that
  needs a look. With Podman it read "running", in green (patch 0665).
- **A notebook's kernel no longer fails to start now and then.** Two of its five ports could be the same
  one, about once in 700 starts (patch 0670).

### Removed

- The system keyring as a place for Zeo's secrets, and `secret://` references (patches 0676, 0677).

## [0.67.0] — 2026-12-23

Built on Zed `f8d55a03`, as 0.66.0.

**After updating:**

- A link that a program prints in the terminal opens with Ctrl+click only, like every other link
  there.
- In a thread, Shift+Alt+A in the message box approves what the agent asks for. It toggled a comment.
- A port of the jail for a host of your network needs `kekkai` 3.10.0-r1.

### Added

- **The project's containers beside the conversation.** The header of the agent panel says how many
  run, `3/4`, and opens a column with their state, ports, logs, restart and stop. A card under the
  tasks card shows the same in short, open, as a pill or as a bar, and has its settings in Settings >
  AI. Both are there only in a project with containers. The Containers panel stays as it was. Nothing
  can be deleted from them, and no agent reaches Docker (patches 0570–0574).
- **The Git panel has a section for each repository of the project,** with its branch, its changes,
  its push and pull and a commit message of its own. A project with one repository looks as before.
  Which sections are open is remembered, and the arrow keys go through them (patches 0592–0595,
  from Zed's #66590).
- **A project can list its first 5, 10 or 20 threads only,** and the rest with "Show More". Off by
  default, in Settings > AI. Threads that run, wait for you or were not looked at yet are listed past
  the limit, and the search finds all of them (patches 0607–0609).
- **A notebook runs the cells above one, or a cell and those below it,** with two buttons and a menu
  on each cell (patch 0639).
- **A figure of a notebook can be copied as an image or saved to a file,** and the text of an output
  can be selected with the mouse and copied (patches 0640, 0641, 0643).
- **A private host of the jail can be a local port too,** for a database client and other programs
  that do not use the jail's proxy. A switch for each host on the Agent Sandbox page, off at first
  (patch 0646).
- **A heading of a Markdown file folds its section** (patch 0620, from Zed's #59746).
- **A quote or a backtick typed on a dead key surrounds the selection,** as it does on a keyboard
  without dead keys (patch 0613).
- **A new worktree can start from commits of `main` that you did not push** (patch 0589).

### Security

- **An exposed project shows what the agent left behind, and holds it until you review it.** After an
  agent ran outside the jail the alert lists the files that changed and run something: package
  scripts, `.envrc`, git hooks, tasks, build files. "Review Changes" shows them as diffs. Until you
  mark the project as reviewed Zeo asks before it runs a task, a notebook, `docker compose up` or a dev
  container there, and starts none of the project's MCP servers, language servers, formatters, Python
  kernels, git hooks, `.envrc` or `.claude` hooks. What was already running goes on. If an agent changes
  one of those files after your review, the project waits again. It says what to look at first, not that
  the rest is clean (patches 0632–0638, 0648, 0649, 0662).
- **A link printed by a program no longer opens on a plain click,** and a `file:` address opens in the
  editor or not at all. It went to the system, which opens a file with any program (patch 0614).
- **Text pasted into a terminal loses its hidden control characters.** A `^C` in text copied from a
  page could stop a program and have the next line run (patch 0625).
- **A jailed agent can no longer have a file from outside the project copied into `.git`** with a link
  in place of the index, for the moment it takes git to finish (patch 0590).
- **The approve keys no longer answer for a sub-agent behind your back.** From the main thread they
  approved its request with its card out of view, and with the warning about look-alike letters in a
  host's name still unanswered. The first press now shows the card and the next one approves, and no key
  goes past that warning (patch 0597).
- **A click on an image that failed to load opens only a web address,** and never hands a path of the
  document to the system (patch 0617).
- **The metadata addresses of Oracle Cloud and Akamai are refused as private hosts too** (patch 0647).

### Changed

- **Allow and Deny are in reach from anywhere in a tall card.** The row above the message box repeats
  them while the card's own buttons are below the view (patch 0598).
- **A changed block of up to 50 lines shows which words changed.** The limit was five (patch 0588).
- **Ctrl+P in a side panel opens the file finder,** with the VS Code keymap (patch 0616). While a commit
  message is written it does so with every keymap on Linux and Windows (patch 0583).
- **A link to a heading puts it near the top of the Markdown preview** (patch 0619).
- **An image whose file is not found says so,** and names the path (patch 0617).
- **The header of the queued messages says when they are paused** (patch 0605).

### Fixed

- **Your own names are never translated.** In every language but English a folder `trash`, a branch
  `client`, a commit "Delete old files" or the title of a thread could be shown translated, since the
  interface is (patches 0652–0658).
- **A shortcut right after an accent typed with a dead key works again.** `é` and then Ctrl+S did not
  save: the first shortcut after the accent was lost, since 0.48.0 (patch 0660).
- **A file with an accent in its name shows how many lines changed** (patch 0580).
- **An open diff of a file follows the file while an agent edits it** (patch 0581).
- **Staging one block keeps the line endings of the whole file.** Every line of a file with Windows line
  endings went into the commit (patches 0585, 0586).
- **"Stage and Next" no longer jumps back to the top while the diff is loading** (patch 0584).
- **A long model name no longer cuts off the commit button** (patch 0582).
- **The base side of a conflict no longer has the colour of the incoming side** (patch 0587).
- **A message that starts with a path is sent,** not refused as an unknown command (patch 0599).
- **The message box has the keyboard again after Reload Agent** (patch 0604).
- **A thread archived from History while it is open is listed again once you use it** (patch 0610).
- **Archiving a thread of a remote project goes on to its neighbour on the same host** (patch 0602).
- **The cursor no longer flashes in the search field when a thread is clicked** (patch 0601), and the row
  above the queued messages wraps in a narrow panel (patch 0600).
- **A password prompt for ssh or git still opens after Zeo is updated while it runs** (patch 0603).
- **"workspace: reload" after an update starts the new version.** On Linux Zeo closed and did not come
  back (patch 0606).
- **A closing quote typed on a dead key, or after an accent, is not doubled:** `"não` gave two (patch
  0612).
- **Ctrl+Shift+Enter inserts a line above where there is no kernel to run the code** (patch 0615).
- **Enter in a comment that is indented with tabs no longer moves it one tab to the right** (patch 0626).
- **The run button beside a code block of a Markdown file no longer runs the file itself** (patch 0627).
- **The tab of a file that was deleted while Zeo was closed does not come back empty** (patch 0628).
- **The text of a full terminal does not jump when it is scrolled** (patch 0629).
- **Text selected in a chat starts and ends where the pointer is** (patch 0630).
- **A click on a tab of a pane without the focus is never lost** (patch 0621).
- **An HTML tag that starts a paragraph is hidden in the Markdown preview,** as one after text is (patch
  0618).
- **The buttons under the list of recent projects stay inside its window** (patch 0622), and a window
  tiled to a quarter of the screen has no round corner (patch 0623).
- **A new SSH server accepts a command with a port forward** (`-L`) (patch 0624).
- **A notification on the Linux desktop has Zeo's icon and its own group** (patch 0631).
- **A long line of a notebook's output goes on in the next row** instead of being cut (patch 0642).
- **The kernel picker checks the kernel in use,** and says which one a notebook is missing (patch 0644). A
  notebook finds its environment after its Python was updated (patch 0645).
- **A cell of a notebook that failed has an error mark,** not a check (patch 0651). Ctrl+P in a notebook
  opens the file finder and Ctrl+N a new file (patch 0650).
- **The buttons of a diff's toolbar no longer run over each other** in a language with longer words
  (patch 0661).

## [0.66.0] — 2026-12-23

Built on Zed `f8d55a03`, which changes nothing in the editor since 0.65.0's `424843ec`.

**After updating:**

- In a project whose jail is on, an agent Zeo cannot jail, such as Codex, now asks once before it
  starts.
- If you set limits for the automatic account swap in Settings, they now go to the active account
  and replace a policy typed in a terminal for `~/.claude`. Without that setting nothing changes.

### Added

- **Tabs left unused can close by themselves.** Off by default: Settings > Window & Layout has the
  switch, the time (5 minutes) and how many tabs always stay (5). Tabs with unsaved changes or
  with something running in them stay, and so do pinned ones. "Never Close Automatically" in a
  tab's menu keeps one open, and idle terminals have a switch of their own (patches 0490–0495).
- **Files copied in the file manager can be pasted, on Linux.** The project panel copies them in,
  the message box mentions them and attaches the images, and a terminal gets their paths. Files
  that were cut are copied, not moved (patch 0522).
- **Messages queued for the agent survive a restart.** They come back paused, in their order, and
  go out with Send Now or after the next message you send (patch 0531).
- **A ready-made hook wakes the agent when its GitHub Actions end.** The Hooks view offers it.
  After a push, a pull request, a release or a workflow a Claude agent started, it waits without
  using tokens and hands the agent the result, with the log of what failed. It needs `gh`, signed
  in, and `jq`, and is not offered on Windows (patches 0562–0564).
- **A project's jail can reach addresses of your network that you choose, and hide files from the
  agent.** Two lists on the Agent Sandbox page, for each project and empty at first. An address
  such as `192.168.0.20:8080` works for programs that use the jail's proxy (HTTP), not for a
  database client. Files, such as `*.pem` or `config/production/**`, are looked up when the agent
  starts (patches 0550, 0551).

### Security

- **An agent Zeo cannot jail asks before it starts in a project whose jail is on.** Codex is one:
  it ran outside the jail, and a faint lock was the only sign. Your yes counts for that agent in
  that project alone, and the project then shows EXPOSED PROJECT, with the agent and the time it
  ran, until you mark it as reviewed (patches 0548, 0549).
- **A jailed agent can no longer have Zeo act outside its jail.** The agents' protocol lets one
  ask the editor to read a file, write one or run a command. Zeo did all three on the host,
  without asking, so `.env` files and the whole machine were in reach of any program in the jail.
  It now refuses them to an agent in a jail. None was seen to do it (patch 0552).
- **A `.env` file is hidden from the jail in a folder like `apps/[tenant]` too,** whose name was
  read as a pattern (patch 0553).
- **A file name can no longer run a command in the terminal it is dropped on.** A path with
  control characters in it is left out, and the log says so (patch 0526).

### Changed

- **Archiving a thread always asks first,** in the sidebar and in History, by button, menu or
  shortcut. "Ask Before Archiving" in Settings > AI > General goes back to asking only while work
  is running. An empty draft never asks (patches 0538, 0539).
- **Right only moves the caret.** Tab and Ctrl+Right (Alt+Right on macOS) take the predicted word,
  in every field that shows one, and Esc dismisses it and does nothing else (patches 0540, 0541).
- **The active Claude account is easy to see.** The AI Accounts page shows it first and marked,
  with who uses it, and only the others have "Make Active". The agent menu says "Follow the Active
  Account" and marks it in its list (patches 0542, 0543).
- **"Discard Tracked Changes" and "Restore All Changes" also discard what is not staged,** after
  the same question, which names the files. New files and files with an unresolved conflict are
  left alone (patch 0501).
- **When memory runs out, what Zeo started goes before the editor does.** Terminals, agents and
  language servers are the first to be ended, and systemd no longer stops all of Zeo because one
  of them was. On Linux (patches 0514, 0566).
- **Packaging:** `app-editors/zeo` always brings git, has the USE flags `spell` (on, installs
  hunspell for the message box's spell check) and `jupyter` (off, installs a Python kernel), and
  tells you when `direnv` or `uv` is missing. "Licenses" opens the list it was built with.

### Fixed

- **Discarding, unstaging or stashing `[id].txt` no longer reaches `i.txt`.** Git reads the
  brackets as a pattern, and the edits of the other file were lost (patch 0496).
- **Opening an old thread opens none of the files its calls named.** A long one took gigabytes,
  and on a remote project it could end the connection (patch 0528).
- **A new thread opens after the agent's process has ended,** without Reload Agent (patch 0529).
- **An empty thread whose agent died starts again and keeps its text,** and New Thread no longer
  stays on a thread that failed (patches 0530, 0532).
- **The automatic swap's limits reach the active account.** Projects that follow it handed them to
  a folder kyomei does not swap, so nothing used what Settings said (patches 0544, 0545).
- **The search in Settings finds a setting by its name in your language,** besides the English
  one, without regard to capitals or accents. Three labels of the thread's menus that were half in
  English, or said something else, are right in every language (patches 0568, 0569).
- **A notebook's new outputs are unsaved work,** and so are cells you moved and a kernel you
  picked. Autosave writes them when the cell ends, and opening a notebook no longer changes it
  (patches 0556, 0557, 0561).
- **A notebook changed on disk is shown again,** or is a conflict when you have unsaved work. No
  save writes over the other change without asking (patch 0558).
- **Saving a notebook changes only what you changed.** Attachments, keys Zeo does not know, the
  format's version and the layout of the file stay as they were (patch 0559).
- **A notebook starts the kernel it was made for, or says that it is missing.** It started another
  one without a word (patch 0560).
- **A `git add` or `git commit` in a terminal no longer fails because Zeo is reading the
  repository** (patch 0497).
- **The Git panel shows the changes of a repository whose folder the outer one ignores,** without
  opening that folder first, as in a workspace with a clone in each folder (patch 0503).
- **A repository inside another one is left in peace.** Its open files keep their diff when the
  outer one changes, and the project keeps its named worktrees (patches 0498, 0502).
- **Many repositories no longer start dozens of git processes at once.** They are scanned four at
  a time, and what you ask for does not wait for the scans of the others (patch 0499).
- **The expanded commit editor stays open** when an error message or another window takes the
  focus (patch 0500).
- **Settings and open files keep reloading on Linux** after a program replaced the file by a
  rename, as `sed -i` and most editors do. Later changes went unseen until a restart (patch 0506).
- **A deleted `.zed/settings.json` stops applying at once** (patches 0507, 0508).
- **A login shell or `direnv` that never ends no longer holds the project.** Each has 30 seconds;
  then terminals, agents and language servers start without it, and the status bar says so (patch
  0509).
- **A new file saved outside the open folder does not become part of the project,** and its folder
  is not given to agents (patch 0510).
- **Closing a dock gives the keyboard to the project on screen,** in a window with several (patch
  0511).
- **What you type while a language server answers is kept.** A late code action or import deleted
  it, and a late formatting answer could change the wrong line (patches 0512, 0513).
- **A window does not stay blank after the graphics memory was full for a moment** (patch 0520).
- **On Wayland, a key pressed before the keyboard layout arrives no longer closes Zeo** (patch
  0521), and a new window has its name and icon from the first moment (patch 0524).
- **After a graphics reset, images follow the limits of the new device** (patch 0523).
- **A flick in a thread or another list loses no distance** (patch 0525).
- **A big file pasted into the message box is not read whole** to find out if it is an image
  (patch 0527).

## [0.65.0] — 2026-12-22

Built on Zed `424843ec`, as 0.64.1.

### Added

- **A Containers panel.** The open project's Docker Compose containers as cards: state, logs,
  start, stop, restart, and ports that open in your browser. It uses the Docker or Podman already
  installed. Nothing is deleted from it, and agents cannot reach it (patch 0489).
- **Hooks that only the native agent runs.** Write them in `hooks.json`, beside Zeo's
  `settings.json`, in Claude Code's format; `agent: open hooks file` opens or creates it. A file
  with a mistake is reported at start and at every save (patches 0482, 0483).
- **The native agent can leave Claude Code's hooks out.** Turn off the new switch in
  Settings > AI > Agent Configuration, or set `agent.claude_code_hooks` to `false`
  (patches 0482, 0484).

### Changed

- **`disableAllHooks` stops only the hooks of the side it is written in** in the native agent:
  Claude Code's files or `hooks.json` (patch 0482).

### Fixed

- **Claude Agent and Codex open a thread when an MCP server is named by a bare program,** such as
  `npx` or `uvx`. One such server refused the whole session. A server whose program is not found
  is left out, and the session starts (patch 0487).
- **An external agent gets the key, not the text `secret://`, in an MCP server it starts.** The
  server goes through azukari, as Zeo's own copy does (patch 0488).

## [0.64.1] — 2026-12-21

Anyone who runs agents in a jail should move to this release. It requires kekkai 3.10.0 and
kyomei 0.10.1 where they are used, and is built on Zed `424843ec`.

**After updating:**

- Look once at your projects' Claude folders. The first start records the entries that are there
  as the folder's own (skills, agents, `CLAUDE.md`).
- A `.git` you trusted may ask once more, if it has linked hooks or a worktree configuration.
- A project with a read-only folder two or more levels inside the project, or inside a writable
  folder, does not start until that folder is changed. The message names both.

### Added

- **Choose the browser that opens web links from a list.** Settings > General shows the system's
  default, the browsers installed, and Custom for a command of your own. A switch below it opens
  links in a private window. On Linux and Windows (patch 0485).

### Security

- **In a repository a jailed agent can write, Zeo's git runs no program the repository names.**
  That covers hooks, editors, password prompts and signing programs, and it also goes for a
  `.git` you have not trusted in a jailed project. Only Fetch, Pull and Push reach a remote, and
  they stay out of submodules. A `.git` you trusted keeps its hooks, Git LFS and credential
  helper (patch 0465).
- **Trust This .git covers more, and says when it cannot check everything.** Linked hooks,
  included configuration and worktrees are part of what you trust. The trust takes effect once no
  jail can write the folder (patch 0467).
- **Initialize Repository asks first when a jailed project has a `.git` you have not trusted.**
  It starts no hook, in any project (patch 0467).
- **What a jail adds to the Claude folder is moved aside at the next start.** This is about
  entries beside the ones you share, such as a new skill or agent. A notification offers Put Back
  (patch 0464).
- **Zeo reads and writes a project's Claude folder only through regular files,** never through
  links (patches 0463, 0223, 0239, 0298, 0391, 0413).
- **Project configuration reached through a link is judged by the file it leads to** (patch 0277).
- **A read-only folder the jail would not keep read-only is refused,** on the settings page and
  at the start (patch 0466).
- **`.env` files are hidden in a jail's extra folders too.** The project's own come first, and
  the lock says when some may still be visible (patch 0473).
- **A jailed agent's login runs in the jail it was started in,** or asks for a restart
  (patch 0471).
- **Moving a key to the vault reads only regular files of up to 1 MiB and never replaces another
  key.** The `.mcp.json` as it was, with the key in it, is kept in Zeo's own folder, and the
  message names it (patch 0480).
- **The dev server of a project a jailed agent can write starts after a question that shows its
  command.** An untrusted project starts none (patch 0476).
- **The card of a blocked host says which names Allow opens** (patch 0472).
- **The Claude Code integration serves only clients that showed its token in time** (patch 0477).
- **`serde_json` 1.0.157 and `wasmtime` 48.0.12** carry the fixes of their published advisories
  (patch 0481).

### Changed

- **kekkai 3.10.0 and kyomei 0.10.1 or newer are required,** where each is used (patch 0398).
- **Stop Agent asks the same question everywhere, in your language, with Cancel first.** Enter
  now cancels (patch 0474).
- **From Zed:** `search.focus_results_on_confirm` decides whether Enter in a project search moves
  the focus to the results. Its row in Settings > Search is translated (patch 0486).
- **The automatic account swap says when it is not applied,** and that it needs a project with an
  account of its own (patch 0478).

### Fixed

- **An agent does not start on the wrong account.** The start stops, and says why, when kyomei
  did not say which account the project uses, or when the login of the account the project left
  is still in its folder. If an agent is holding that folder, the message says to end it first
  (patches 0478, 0479).
- **Removing an account says when its login stayed in a folder.** The settings are cleaned even if
  their window was closed meanwhile, and the text says that a setup token stays valid until it is
  revoked (patch 0478).
- **Claude in a remote project uses the remote machine's own Claude folder.** Zeo sent it the path
  of a folder on this machine, and did the same with the folders of Zeo's skills (patches 0237,
  0147).
- **Zeo starts in the first language the system lists.** With English listed before another
  language, it started in the other one. What a translation leaves out now shows in English, not
  in a neighbouring language (patch 0177).
- **On Windows, a `zeo://` link works with Zeo already open.** It was taken for a file path. The
  Open URL prompt, on every system, opens `zeo://` links too (patch 0022).
- **In an AppImage, the `zeo` command that "Install CLI" adds keeps working after Zeo closes.** It
  links to the AppImage itself, and choosing the item again replaces a link that broke. With no
  Zeo running, the command opens files, folders and links, but not options such as `--wait`
  (patch 0098).
- **Stop Agent does not wait for the jails' ssh-agent** (patch 0471).
- **The lock's longer lines stay inside their tooltip** (patch 0473).
- **The Claude Code integration keeps accepting connections after one fails** (patch 0477).
- **The Secrets page finds references in the settings of extension servers** (patch 0475).
- **The jail's disk limit counts folders that cannot be measured,** however deep (patch 0221).
- **Checking a kernel's ipykernel, or a repository's hooks folder, ends after five seconds**
  (patches 0415, 0467).
- **The Git panel updates when a jailed kernel starts** (patch 0467).

## [0.64.0] — 2026-12-19

### Security

- **The usual Python kernels never load a module planted in the project.** A kernelspec made by
  `python -m ipykernel install` passes an option before `-m`, and such a kernel still looked for
  its modules in the project folder first. It now starts with the safe module path too, on this
  machine, over SSH and in WSL (patches 0401, 0411).

### Added

- **Editing a sent message takes the conversation back to it.** With a Claude Agent (Plus) that
  offers `session/rewind`, a sent message opens for editing. Sending it asks one question:
  "Conversation and Files" (focused, so Enter takes it) also undoes the edits the agent made
  since; "Conversation Only" leaves the files. The message and everything after it are then
  replaced by the edited one. Cancel keeps your edit in its box, and if the files cannot be
  restored nothing is cut (patches 0450, 0451, 0453).
- **Where the agent cannot go back, the edited message starts a sub-thread.** An agent that does
  not rewind in place, or cannot rewind to that one message but can fork right before it, opens
  the turns before the message as a sub-thread that begins with the edited text; the thread you
  were in stays as it was. The first message of a thread cannot be edited, and neither can one
  the agent names no point to start from, such as a message from before a compaction in a
  reopened Claude Agent (Plus) thread (patches 0452, 0453, 0456).
- **Grey text completes the word you are typing.** It comes from your own sent messages (the
  word you sent most), from two letters on, or else from the dictionaries of the spell check
  languages, from four. Tab or Right takes it, any other key dismisses it, and a word just
  completed is not completed again until its letters change. A word being completed shows no red
  underline. Two switches in Settings › AI › Agent Configuration: "Word Completion"
  (`agent.spell_check_word_completion`, on by default) and "Next-Word Prediction"
  (`agent.spell_check_prediction`, off by default). With word completion on, Zeo counts the
  words of your sent messages, on this machine only (patches 0422-0424, 0428-0430).
- **The spell checker works in five more fields**: the free-text answer of a question card
  ("Other"), the follow-up field of the `/btw` card, the thread description, and the thread
  title, edited in its header or with the sidebar's Rename. Each has the underline, the
  corrections on a right click and the grey text. In these fields only Right takes the grey
  text, so Tab still moves to the next one. What you send or save there teaches the word
  history, under the same switches. A terminal's title is left alone (patches 0425, 0431).
- **A right click on the `/btw` card takes the side conversation further.** "Return Conversation
  to Composer" and "Return Last Answer to Composer" put it in the composer as a quote, after any
  draft, without sending. "Open in a New Sub-thread" and "Fork Session to a Sub-thread" start a
  sub-thread with it in the composer (patches 0426, 0427).
- **The git panel sorts by the size of each file's change.** "Sort By" in the panel's view menu
  gains Lines Changed (added plus removed), Lines Added and Lines Removed, largest first. Files
  with the same count stay in path order, and a file git gives no counts for goes last. The
  setting is `git_panel.sort_by`; `path` stays the default. Flat list only: the tree view has no
  sort, and the project diff keeps path order (Zed discussion #68292; patches 0440, 0443).
- **A browser of your choice for links.** `open_links_with` names a program and its arguments,
  for example `["firefox", "--private-window"]`. Web links then open with it, with no shell in
  between; other links, and an unset key, keep the system's default. If the program does not
  start, the system's browser opens the link. Read from your own settings only: a project cannot
  set it (Zed discussion #24435; patch 0441).
- **Themes can colour tab borders**, with two new tokens, `tab.active_border` and
  `tab.inactive_border`, in a theme file or in `theme_overrides`. Unset, as in every theme Zeo
  ships, a tab's border is the theme's `border`, as before (Zed discussion #46803; patch 0442).
- **Settings that lived only in settings.json have a row in the Settings window**, each on the
  page of its subject:
  - General: `open_links_with`. Window & Layout: `drop_folder_behavior`.
  - AI: the default agent, where a question card appears, Zeo's terminals and extras, the
    dictionaries folder, the Tasks card's three settings (patch 0445), the browser devtools'
    four (patch 0446) and voice input's seven (patch 0447).
  - Agent Sandbox (kekkai): the kekkai program, the jails' separate ssh-agent, with the
    `ssh-add` command that loads a key into it, and the Claude folder older jails used. The
    address of ai-memory is on the Agent Memory page too. An invalid path or address is refused
    under its field instead of being saved (patch 0449).
  - The kyomei program, on AI › Agent Configuration while kyomei is not found, so that it can be
    pointed at, and on the AI Accounts page from then on (patch 0454).
- **A "Zeo edit" badge** (dashed outline) marks settings and pages that are Zed's but do
  something more in Zeo, and its tooltip says what. The "Zeo" badge now also marks the navigation
  entries and page titles that are wholly Zeo's. "Only Zeo" lists both kinds (patch 0444).

### Changed

- **Rebased onto Zed 82c2690b**; GPUI stays at ae352876. Zed now reads a Jupyter kernel's
  environment from the project's local Python environment (#67002). In Zeo that probe gets the
  project's own environment variables, never picks up a module planted in the project folder, and
  in a jailed project runs inside the jail, never on the host (patches 0330, 0401, 0415).
- **"Rewind to Here" puts "Conversation and Files" first and focused**, as the question for an
  edited message does: Enter now takes the files back too. Where the agent has no copy of the
  files at that turn, the answer is left out and the dialog says so. Its explanation is now
  translated (patch 0455).
- **Sub-threads are one level deep.** A fork or a sub-thread opened inside a sub-thread stands
  beside it, under the same parent. Deeper ones made by earlier versions move once, at the first
  start, under their family's first thread; nothing is deleted, and `agent: restore sub thread
  parents` in the command palette puts them back (patches 0432, 0433, 0436).
- **Sub-threads follow a pinned thread** into the Pinned section, nested under it. A sub-thread
  pinned on its own stays in sight even where sub-threads are hidden (patch 0434).
- **In the sidebar's Drill In mode a click opens the parent thread; a double click, or Right,
  lists its sub-threads.** Escape or Left goes back. That list is now the standard one: the same
  rows, hover actions and menu, and the search field stays and searches the sub-threads (patches
  0419, 0420, 0435).
- **Up in the composer moves the caret first.** The Message History card opens on Up only with
  the caret at the very start of the draft. Ctrl-Up (`agent::OpenMessageHistory`) opens it from
  anywhere; in the composer it takes the place of the editor's scroll by one line, or on macOS
  of its jump to the start of the paragraph (patches 0418, 0420).
- **On an empty thread the `/btw` card floats over the draft** and no longer pushes the text and
  the toolbar down. From the first message on it sits above the composer, as before (patch 0448).
- **Spelling corrections are the last section of the composer's right-click menu**, so Cut, Copy
  and Paste stay where they are on any other word (patch 0421).
- **In a jailed project, choosing a Python without ipykernel no longer installs it from outside
  the jail.** Zeo shows the command to run inside it (patch 0415).
- **The packages require Claude Agent (Plus) 0.45.0**, the first version with `session/rewind`.
  With an older one Zeo works, but editing a message cannot take its own thread back.

### Removed

- **The suggestion card and the suggestion strip above the composer**, with their Ctrl-Alt-1 to 3
  keys. Corrections are in the right-click menu and predictions in the grey text.
  `agent.spell_check_suggestion_strip` is still accepted in settings.json and does nothing
  (patches 0421, 0424).

### Fixed

- **A text field in the Settings window, cleared right after Enter saved it, stays clear.** The
  saved text used to come back, and only a second clear worked. Zed's own defect, in every text
  row (patch 0457).
- **Misspelled words are no longer underlined in a message already sent.** It happened where
  messages can be edited in place, as with Zeo's own agent. The underline shows only while the
  message is being edited (patch 0458).
- **Python notebooks start in a jailed project.** Every ipykernel inside kekkai aborted as it
  started, and the notebook said "Connect timed out after 30s". In a jail, what a forked Python
  child prints (`os.fork`, `multiprocessing` with fork) does not reach the cell; the output of
  `!command` and `subprocess` does. A failed start leaves no folder behind, and an interpreter
  whose check failed in the jail reads "ipykernel not checked" instead of "not installed"
  (patch 0415).
- **A kernel that dies as it starts says why at once**, with the last line of its error output,
  instead of a timeout 30 seconds later, with or without a jail (patch 0415).
- **Closing a notebook's tab ends its kernel** and the programs its cells started. They used to run
  until Zeo quit. Zed's own defect, with or without a jail. In the inline REPL a session still
  outlives its editor, until you shut it down (patch 0459).
- **Fork and Rewind show only where Zeo knows the point to cut at.** In a reopened Claude Agent
  (Plus) thread, the turns before a compaction had both buttons, and the conversation could be
  cut at the wrong turn. Those turns no longer have them, and the two actions refuse there too.
  The last turn before the compaction and the turns after it keep theirs (patch 0461).
- **Escape cancels a question in every language.** With the interface in any language but
  English, Escape did nothing in many confirmation prompts. Their question and explanation are
  now translated too; only the buttons were (patch 0460).

## [0.63.0] — 2026-12-18

### Security

- **A jailed agent can no longer get its hooks run by the native agent on the host.** The
  native agent ("Zed Agent (Plus)") runs Claude Code hooks outside the jail. It used to read
  them from two places a jailed agent can write: the project's own Claude folder, whose
  `settings.json` link the jail could replace with a file of its own, and the project's
  `.claude/settings.json` and `settings.local.json`. It now reads user hooks only through the
  link to `~/.claude/settings.json`, and holds back a jailed project's own `.claude` hooks
  (patches 0402, 0403). Every start also puts that link back when a jail replaced it, moving
  the jail's file aside to `settings.json.jail-<stamp>` and saying so once in a toast (patches
  0413, 0417).
- **Opening a notebook no longer runs code from the project before you trust it.** A notebook's
  kernel, a REPL session's kernel ("Run", "Run Cell") and the probe that lists the project's
  Python interpreters wait until the worktree is trusted, and a `python -m` kernel never picks
  up a module planted in the project folder -- locally, over SSH and in WSL (patches 0401, 0411,
  0412). In a jailed project, once trusted, the kernels and the probe run inside the project's
  jail, never on the host, and are handed no kyomei account (patches 0415, 0416).
- **A jailed agent's repository can no longer run its programs through Zeo's git.** Status and
  diff in a screened repository leave its submodules' working trees alone, so a driver a
  submodule names never runs (patch 0404). A project `.git` the jailed agent created, in a
  project jailed before it had one, is now treated as writable by the agent, not trusted
  (patch 0405).
- **ai-memory's port is no longer forwarded into a jail.** Its server answers without
  authentication, so any jailed agent could read and write every project's memory. The jail
  no longer reaches it; Zeo's log says so once per jailed start
  (`event=ai_memory_forward_off`) (patches 0414, 0417).

### Added

- **Trust This .git.** When the jail screens a project's `.git` because it was created after
  the jail started, the git panel shows "Untrusted Repository" and Settings › Agent Sandbox
  (kekkai) › This Project shows a "Project Repository" block; both open one confirmation, with
  Cancel first so a stray Enter trusts nothing. The trust is pinned to what decides which
  programs git runs (config, hooks, includes): a commit keeps it, a changed hook drops it and
  the warning comes back. Zeo's own Initialize Repository trusts the `.git` it creates
  (patches 0407, 0408).
- **An old companion says it is old.** Zeo knows the oldest kyomei, kekkai, Claude Agent (Plus)
  and Claude Agent TUI it needs. When Plus or the TUI is older and fails to start, the agent
  panel shows the upgrade panel ("Upgrade claude-agent-acp-plus to work with Zeo", with both
  versions); an old kekkai is named on the Agent Sandbox page and in the lock's tooltip
  ("kekkai 3.6.0 found, 3.7.1 needed"); a failing command of an old kyomei says the same
  instead of an exit code. A companion that works is never refused for its age. Matters most
  outside Portage -- the portable tarball, the Flatpak, Windows -- where nothing updates the
  companions with Zeo (patches 0398-0400, 0406).
- **A moved project keeps its history.** A project folder renamed or moved while Zeo watches
  it asks, through the existing prompt, to bring its threads and settings along: its Claude
  folder, Claude Code's history keys, Zeo's own records (threads, the workspace database, the
  colour), its jail settings, state folder and kekkai policy, and its kyomei account. A move
  that cannot finish says what it left behind (patches 0391-0393, 0396). Moving kyomei's own
  records needs kyomei 0.10.0 (`move-dir`); an older one is named in that summary and the rest
  moves anyway (patch 0394).
- **Switch Account on a project that uses `~/.claude`.** The usage-limit card's "Switch
  Account" now also works for a project that runs on the host's Claude login: after asking, Zeo
  stops its own agents on `~/.claude`, waits up to five seconds for them to exit, switches
  kyomei's active account and reconnects them. While kyomei holds the host's own login, the
  menu offers "Give ~/.claude Its Own Login Back", which needs kyomei 0.10.0
  (`restore --host`) (patches 0394, 0395, 0397). The kyomei floor, in the ebuilds and in the
  version table Zeo compiles in, rises from 0.9.0 to 0.10.0 for these two commands.

### Changed

- **`app-editors/zeo` requires USE `claude-agent-acp-plus`.** Zeo is built around the Claude
  Agent (Plus) adapter, and a build without it was never shipped; the ebuild now says so in
  `REQUIRED_USE`.

### Fixed

- **A long settings breadcrumb no longer runs under the header's button.** Its segments
  shorten with an ellipsis, earlier ones first, the page's name stays visible, and the Zeo
  badge stays beside it (patches 0409, 0410).
- **Builds with fewer USE flags compile again.** Building without the devtools bridge, or
  without epic, voice, the browser extension and the devtools panel, or (for the series
  itself) without Claude Agent (Plus), stopped on code one patch borrowed from another patch's
  flag. Each patch now carries what it uses; the default build is byte-for-byte the same
  (patches 0024, 0040, 0049, 0052, 0058, 0063, 0067, 0103, 0337, 0389).

## [0.62.0] — 2026-12-17

### Security

- **A jailed agent can no longer plant a hook that runs on your next commit.** The jail already
  kept a repository's `.git` read-only, but the hooks a repository keeps in its own tree were
  writable: a `core.hooksPath` folder inside the project, `.pre-commit-config.yaml`, `.husky/`
  and lefthook's configs. They are now read-only inside the jail, for the project's root and
  for every extra writable folder that is a repository. A writable folder whose `.git` the jail
  cannot protect is named in Zeo's log at every start (`event=hooks_unsealed`), and the start
  goes ahead (patch 0380).
- **A malicious extension has fourteen fewer ways to misuse its WebAssembly sandbox.** Zed
  7de85334 builds with wasmtime 48.0.11, which fixes RUSTSEC-2026-0633 to -0643 and -0646 to
  -0648. Known advisories in the shipped dependency set drop from 74 to 60.

### Added

- **Only Zeo's settings, at one click.** The "Zeo" badge beside the settings search is a
  toggle: on, the window lists only the pages and settings Zeo adds, and it works together with
  the search. It stays on across restarts (`settings_ui.zeo_only`) (patch 0381).
- **A page for the spell check languages.** Agent Configuration shows which languages the
  composer checks and opens a page to add them from the installed Hunspell dictionaries, remove
  them, and choose the primary one, whose words come first in the right-click suggestions.
  Changes apply without a restart (patches 0382, 0383).
- **Message History card.** Up on the composer's first line opens a card above it with this
  thread's earlier messages, newest first, and a search field. Enter puts the chosen message in
  the composer in place of the draft, Ctrl+Z right after brings the draft back, and Escape
  closes the card and leaves the draft as it was (patches 0384, 0386).
- **Ask on the Side.** Right-clicking a selection in an agent's message offers "Ask on the
  Side", under "Open to a new sub-thread": a card opens with the selection quoted and an input
  for the question. While a turn runs, the chevron beside the send button offers Queue and
  Send, Send Immediately and Ask on the Side, and Alt-Enter in the composer asks on the side
  directly: the draft moves into the card, the composer empties, and the turn keeps running.
  Only agents that take side questions (`_claude/btw`, Claude Agent (Plus)) show these entries
  (patches 0387, 0388).
- **Sub-threads panel.** A thread with sub-threads gets a button in the agent panel's header
  (a list icon and the count); it, or Ctrl-Alt-Shift-T, opens a column beside the conversation
  with the parent's title and one row per sub-thread, with its status and time, newest first.
  A click opens that sub-thread and the panel stays (patches 0389, 0390).
- **How the Threads Sidebar shows sub-threads** (Settings › AI › General,
  `agent.threads_sidebar.sub_threads`): nested under their parent with a guide line (the
  default), hidden with a badge on the parent that opens the panel, or listed in the sidebar
  when a parent is clicked, with a way back (the arrow or Escape) (patches 0389, 0390).

### Changed

- **Rebased onto Zed 7de85334 and GPUI ae352876.** Upstream now rewinds an ACP v2 session in
  place (#68307); Zeo's own rewind-to-a-new-session hook was renamed so the two do not
  collide. The X11 file-drop fix Zeo carried as 0286 is now in GPUI itself, so the patch is
  gone. The Threads Sidebar's full-title tooltip from upstream now also shows on rows that are
  running in the background or waiting for an answer (patches 0029, 0030).
- **Fork and rewind from a turn use the agent's session cursors.** With a Claude Agent (Plus)
  that announces cursors (0.44.0 or newer), a fork from a turn and "Rewind to Here"
  cut the conversation at the point the agent itself marked, and a rewind restores files
  through the agent before it opens the sub-thread. A rewound copy that fails to open is closed
  in the agent instead of staying alive until it exits. With an older Plus, both work as before
  (patches 0112, 0113).
- **Composer suggestions no longer move the text.** With the suggestion strip on, spelling
  corrections and completions show in a card above the composer (Ctrl-Alt-1 to 3 or a click
  takes one) instead of a row inside it, so the composer keeps its height. With next-word
  prediction on, the predicted word shows in grey after the cursor; Tab or Right takes
  it, and any other key dismisses it. Both settings stay off by default (patches 0385, 0386).
- **The /btw card is a conversation.** It shows every question asked on the side and its
  answer, with "Ask a follow-up…" under them; each follow-up carries the questions and answers
  above it (and the quoted selection), so the agent answers in context, and none of it is added
  to the conversation. Copy copies the whole card (patches 0387, 0388).
- **Up no longer overwrites the draft**, and Down no longer walks the sent messages: the
  Message History card replaces that (patch 0384).
- **The Windows updater and the Explorer menu say Zeo.** The three messages upstream's new
  Windows updater shows ("Open with Zeo", "No staged Zeo update" and its error dialog) name
  Zeo, in every language Zeo ships (patches 0025, 0256, 0365).

### Fixed

- **Edits you make in a Claude Code diff tab reach Claude Code.** With the Claude Code IDE
  integration (`/ide` in Zeo's terminal) and `claude` 2.1.349 or newer, closing a diff after
  changing its proposed side hands your edited text back, as VS Code's extension 2.1.351 does;
  a diff the CLI closes before its tab opened is no longer opened afterwards, where it waited
  for an answer nobody would give; and closing all diff tabs leaves the ones still waiting
  for a choice alone (patch 0002).

## [0.61.0] — 2026-12-16

Needs kyomei 0.9.0 or newer for everything below; with an older kyomei, Zeo behaves as 0.60.0.

### Changed

- **kyomei decides which account each project uses.** Zeo kept its own copy of that choice in
  its settings, and the copy went stale when an account was removed with the kyomei CLI: on
  2026-12-15 a project still asked for an account the keyring no longer had, and the agent
  would not start. The choice now lives in kyomei, and Zeo reads it from there (patches 0373,
  0375, 0376).
- **Your account choices move into kyomei once.** The default account and each project's and
  jail's account are carried from Zeo's settings into kyomei the first time Zeo starts with
  kyomei 0.9.0 (patches 0375, 0376).
- **The default account is the active one**: the account Claude Code on this computer is logged
  in as. A project that has no account of its own uses it (patch 0375).
- **The agent menu, the usage-limit card and the jail's account picker choose through kyomei**
  (patches 0378, 0379).

### Added

- **The AI Accounts page shows the active account** and can make another account active
  (patch 0377).
- **Disable and Enable.** A disabled account is left out of the automatic swap but keeps its
  login, and you can still choose it by hand (patch 0377).
- **A project tied to an account that is gone is flagged on the page**, with a button for the
  account that has the same e-mail address, or one to follow the active account (patch 0377).
- **A change made with the kyomei CLI shows in Zeo within two seconds**, with no refresh
  (patch 0373).

## [0.60.0] — 2026-12-15

### Fixed

- **One warning when no account has room, not one per folder.** When every kyomei account
  passed its threshold, Zeo showed a notification for each project folder on that account: 34
  at once on 2026-12-15. The folders that run out together now share one notification per
  account and window, which lists three project names and counts the rest (patch 0372).
- **The warning names the project, not its Claude folder.** A project that had not started
  since Zeo opened was shown as `~/.local/share/zeo/projects/<name>-<hash>/claude`. It is now
  shown by its folder name (patch 0372).
- **Restarting Zeo no longer repeats the warning.** What has already been announced is kept
  on disk, so only a new episode is announced (patch 0372).

### Added

- **The warning says when an account has room again**: the account whose window resets
  first, and at what time (patch 0372).

## [0.59.2] — 2026-12-15

### Fixed

- **A hook sees the path a tool really touches.** For the native agent, `..` in a path is
  resolved before the hook sees it, so `project/../../etc/passwd` no longer slips past a guard
  that checks where a file lives. A `~/` path points to the home folder. A list of edits the
  model sent as text reaches the hook as the list. A terminal command's folder becomes the
  hook's `cwd` (patch 0370).
- **`Stop` hooks no longer fire when a subagent finishes.** A subagent's turn runs
  `SubagentStop` hooks, as in Claude Code, so a `Stop` hook runs once, when the agent you talk
  to is done (patch 0370).
- **A hook's "deny" holds even when the hook leaves a process running.** A hook that started
  something in the background and then refused the call was taken as timed out, and the call
  went through. A timeout or Stop now also ends everything the hook started. A hook's output
  is capped at 1 MiB, and a hook listed in two settings files runs once (patch 0370).
- **No settings file is read on the UI thread for every tool call** to find a project's hooks
  (patch 0370).
- **The question a hook's "ask" raises can be translated.** Its text was missing from Zeo's
  string catalog. It shows in English until a translation is added (patch 0371).

## [0.59.1] — 2026-12-14

### Fixed

- **A hook's "ask" now asks for every tool.** A `PreToolUse` hook that answered `ask` only
  reached the tools that prompt on their own, so a read, a search or an edit inside the project
  ran without the question. The native agent now asks before running any tool a hook asks
  about; a deny rule in the settings still refuses it first (patch 0369).
- **An `always_confirm` rule now outranks a hook's "allow".** A hook that allowed a call
  skipped the question even for a command the settings say must always be confirmed; it now
  skips only the default question, as in Claude Code (patch 0369).
- **Stop now interrupts a hook still running** and a hook's pending question, instead of
  waiting for the hook's timeout (patch 0369).
- **Hooks are off on a remote project**, where they ran on this machine against the other
  machine's paths; Zeo logs a warning once (patch 0369).

## [0.59.0] — 2026-12-14

### Added

- **Claude Code's hooks run for the native agent too:** the hooks in Claude Code's own settings
  files now apply to Zed's built-in agent -- `PreToolUse` can refuse a tool call, let it through
  without asking, or force the question; `PostToolUse` sees the tool's output; `Stop` runs when
  the agent finishes. Hooks see Zed's tools under Claude Code's names (`Bash`, `Edit`…), a deny
  rule in the settings still wins, and a project's own hooks run only in a trusted project
  (patches 0342, 0343).
- The native agent is shown as **"Zed Agent (Plus)"** while Zeo's extras for it -- so far,
  the hooks above -- are on; `"agent": {"zeo_extras": false}` turns them off, and the agent
  behaves as upstream's and is shown as "Zed Agent" again. Translated into the sixteen languages
  (patches 0342, 0344).
- **A kyomei team member's accounts on the AI Accounts page and in the agent menu:** the
  accounts a team coordinator gives this machine (kyomei 0.8.0) are listed after the machine's
  own, as `t1`, `t2`…, and a project can be put on one. A machine that keeps only the team's
  accounts no longer sees an empty page. The coordinator renews and removes them, so the page
  offers neither (patches 0366, 0367).

### Fixed

- Zeo builds again with the `kyomei` USE flag and without `kekkai`: since 0.50.0 the AI Accounts
  page needed two things only the jail's patches bring (patch 0368).

## [0.58.1] — 2026-12-14

### Fixed

- Zeo builds again without the jail (USE `-kekkai`, and the Windows build): the Hooks view
  from 0.58.0 needed it to find the project and its Claude folder. It now finds them as an
  agent outside the jail does; a jailed agent still uses the folder the jail chose (patch 0341).

## [0.58.0] — 2026-12-14

### Added

- **Jupyter notebooks open in the notebook editor:** an `.ipynb` opens as cells, not JSON, for
  everyone; `"feature_flags": {"notebooks": "off"}` turns it off (patch 0331).
- Rich outputs (images, HTML) are kept when a notebook is saved (patch 0326, Zed PR #63064).
- An image output shrinks to fit a narrow notebook or editor (patch 0327, Zed PR #64349).
- SVG outputs render as images (patch 0328, Zed PR #62889).
- The notebook's cell list has a vertical scrollbar (patch 0329, Zed PR #65469).
- A local kernel starts with the project's environment (patch 0330, Zed PR #62422).
- The new strings in sixteen languages, drafted without native review (patch 0332).
- **A tool call a Claude Code hook refused names the hook:** "Blocked by hook" and the hook's
  event under the card (patches 0333, 0334; needs a Claude Agent (Plus) that stamps the refusal).
- **Hooks view:** "Hooks…" in the agent menu lists the Claude Code hooks that apply to the
  thread's session, by event, with their source; Add, Edit and Remove write through
  `claude edit-hook`, never through the agent; managed policy locks the controls (patches
  0335–0337; needs a Claude Agent (Plus) that offers `_claude/hooks/listing`).
- Every change the Hooks view makes is recorded in Zeo's own history; **History** lists the
  versions and **Restore** puts a settings file back (patch 0339).
- A thread warns when its project brings hooks you never reviewed, with **Review Hooks…** and
  **Mark Reviewed**; nothing is blocked (patches 0335, 0339).
- The new strings in sixteen languages, drafted without native review (patches 0338, 0340).

- **Spell check in the agent composer:** a misspelled word gets a wavy underline, and a right
  click offers corrections, Add to Dictionary and Ignore in This Message. Offline, with the
  Hunspell dictionaries the system already installs; on by default, a switch on the agent page
  (patches 0350–0352).
- **Automatic accents:** a word typed without its one accented spelling gets it when it ends
  (`nao ` → `não `), and Backspace takes it back; on by default (patches 0354–0356).
- **Autocorrection**, off by default: a word with exactly one correction one edit away is fixed
  when it ends (patches 0358, 0359).
- **Suggestion strip and next-word prediction**, both off by default: up to three words above
  the composer, taken with Ctrl+Alt+1…3, learned only from the messages you send
  (patches 0360–0362).
- With the strip or prediction on, accents and autocorrection choose by the same learned
  history (`isto e ` → `isto é `; patches 0363–0365).
- The spell check strings in sixteen languages, drafted without native review (patches 0353,
  0357, 0359, 0362, 0365).

### Known issues

- A notebook shows as modified as soon as it opens, and closing it asks to save. This comes
  from upstream Zed; removing the false mark alone would let new kernel outputs go unsaved
  without a prompt (Zed PR #65758, closed), so it stays until real change tracking exists.

## [0.57.0] — 2026-12-12

### Added

- **Copy part of a thread, or all of it, as Markdown:** each message's menu offers "Copy From
  Here", then "Copy Through Here" on another message, and copies everything between them; the
  options menu gains "Copy Thread as Markdown" beside "Open Thread as Markdown" (patch 0321).
- **Shift-click picks the default agent:** in the + menu, Shift-click on an agent makes it the
  one new panels start with, marked by a pin (patch 0322).
- **Compressed text files open read-only:** a `.gz`, `.zst` or `.bz2` file opens as its text,
  read-only, up to 2 GiB; archives (`.tar.gz`, `.tgz`, `.zip`) are refused with a notice. Plain
  files load as before, measured (patch 0323).
- **Start in Bypass, inside the jail only:** a project running in kekkai (ai-jail) can start its
  agent in bypass mode from its jail page; outside the jail the setting is never used, not even
  as a default (patch 0324, USE `kekkai`).
- The new strings in sixteen languages, drafted without native review (patch 0325).

## [0.56.0] — 2026-12-12

### Changed

- **One fork of the whole thread, the one that works:** where Zeo's fork from a turn is offered,
  upstream's "Fork Thread" entry in the options menu is hidden; agents without a cut point keep it
  (patch 0319). With Plus up to 0.42.3 that entry produced an empty copy; Zeo's fork from a turn
  and Summarize Session → new thread cover its cases.

### Added

- **A forked sub-thread shows what it inherited:** the "Inherited N messages" band opens the
  parent's messages up to the fork, read-only and closed by default (patch 0320). Nothing more is
  sent to the agent.

## [0.55.0] — 2026-12-11

Zed snapshot `3eac46f5` (was `1ca4abb3`), seventeen upstream commits, and the first pieces of
Zeo for macOS. On Linux nothing of Zeo's changes on screen; the macOS work builds into the Linux
package but stays inert there.

### Added

- **Groundwork for Zeo on macOS** (no macOS build is published yet): the zeo channel is packaged
  as `Zeo.app` and `Zeo-<arch>.dmg`, with the `zeo` command and Install CLI linking
  `/usr/local/bin/zeo` (patch 0315); off Linux, a jail default kekkai cannot apply there (the
  limits, the host view) is skipped and named in the lock's popover instead of refusing the
  start, while a project's own explicit choice still refuses (patches 0316, 0317); and a task
  that ends out of view raises the Dock badge and a notification from Zeo itself, since
  zeo-systray is Linux-only (patch 0318). Linux behaves exactly as before.

### Changed

- **From Zed, among others:** opening a project in a dev container now asks for worktree trust
  first; git refuses commit references, branch names and revisions that begin with a dash; a
  panic when soft wrap split a fold placeholder is fixed; the debugger's session menu shows when
  the panel is docked to the side; C++ functional casts highlight builtin types; commit links
  decode the revision; the agent connects with ACP SDK 5.8.0.
- **Forking a thread.** Zed can now fork an external agent's thread at the end of the
  conversation (behind its ACP beta flag, for agents that fork with a cursor). Zeo's own fork
  from a turn and to a sub-thread work as before; where both exist, the agent menu lists Zed's
  "Fork Thread" after Zeo's entries (patches 0070, 0073).
- **MCP servers reached over ACP** answer a missing server or a failed backend with the codes
  ACP SDK 5.8.0 now uses (patch 0149); the Claude Agent (Plus) adapter does not depend on them.
- **Translations follow the snapshot.** One phrase Zed no longer shows left the catalogs; four new
  ones (Fork Thread, the context window's size, and two lines of the trust dialog for dev
  containers) are drafted in the fifteen languages and wait for a native review like the rest.

### Removed

- **Patch 0283** (a file dragged in from another application after a key press was ignored):
  the fix is in GPUI itself since this snapshot (zed-industries/zed#67928), so Zeo no longer
  carries it. The behaviour stays.

## [0.54.0] — 2026-12-10

Zed snapshot `1ca4abb3` (was `344bcda0`), forty-five upstream commits. Nothing new of Zeo's own:
this release follows Zed, and Zed changed two things you will notice. It removed the Inline
Assistant, and it moved GPUI, the toolkit that draws the window, into a repository of its own.

### Changed

- **From Zed, among others:** every family of Mermaid diagram is drawn with the editor's theme;
  the active part of a text being composed with an input method is highlighted on Wayland;
  language servers can preselect a completion; pasted blocks that begin with an empty line keep
  their indentation; the agent connects with ACP SDK 5.7.0; a crash on Linux processors without
  the instructions `chacha20` assumed is fixed.
- **The composer's controls keep their places.** Zed now puts the effort after the model itself,
  as Zeo did (patch 0135); Zeo still keeps effort on the right, out of the response controls on
  the left.
- **"Share with Agent" in a terminal's menu needs no selection**, as before. Zed now shows its
  own agent entries there only when text is selected; Zeo's entry is kept apart from that rule
  (patch 0214).
- **Translations follow the snapshot.** 367 phrases Zed no longer shows left the sixteen
  catalogs; the five new ones, all from Zeo's settings pages, are drafted in the fifteen
  languages and wait for a native review like the rest.
- **Packaging:** GPUI is a second source archive, unpacked inside the Zed tree before the patch
  series is applied, because six patches change it (smooth and kinetic scrolling, the floating
  controls, three fixes carried from open Zed pull requests). Patch 0314 makes the build read it
  from there. Nothing is fetched at build time.

### Removed

- **The Inline Assistant**, removed by Zed (zed-industries/zed#68032): the prompt that rewrote a
  selection in the editor or in a terminal. Threads in the agent panel are not affected.

### Fixed

- **A build without the `kekkai` USE flag and with `voice` applies again.** The snapshot removed
  a line that separated two patches' additions in `main.rs`; voice input now starts a few lines
  further down, next to nothing another flag adds (patch 0067).

## [0.53.0] — 2026-12-09

The project colour has a place in the settings window, a secret is saved with two fields, and
updating Zeo now brings its companion packages along.

### Added

- **Project Colours in the settings window.** Settings › Appearance › Project Colours lists the
  projects of the window you opened the settings from, and every other project that has a colour,
  each with the eight colours and "None". Searching the settings for "project color" finds it. A
  colour outside the palette is still written in `settings.json` as `#rrggbb` (the page links to
  it) and is shown as "Custom". The sidebar's project menu, the command palette and the title
  bar's right click keep working and write the same setting (patch 0312).

### Changed

- **The secret form opens with two fields.** Settings › Secrets (and "Add a Secret" on the Agent
  Sandbox page) asks for a name and a value; "Add Field" adds a pair of a key and a value for
  anything more. The key says what the pair is: `account` for the second half of the reference
  (`secret://NAME/ACCOUNT`; without it the account is `default`, and a name typed
  `github/token` carries it already), `variable` and `hosts` for a secret a jail may use, and any
  other key for one more secret under the same name -- `user` beside a password becomes
  `secret://NAME/user`, a keyring item of its own. With hosts and no variable, the variable is
  made from the name (`github/token` gives `GITHUB_TOKEN`); hosts are never guessed. Secrets
  already saved are untouched: to replace one, type its name as `service/account` (patch 0313).
- **`app-editors/zeo` and `zeo-bin` require their companion packages at the versions this release
  needs**, so updating Zeo updates them too instead of leaving a feature failing at run time:
  `claude-agent-acp-plus` 0.41.0 (was 0.26.0), `claude-agent-acp-tui` 0.17.9, `kekkai` 3.7.1-r1
  and, for the source package, `zeo-browser` 0.3.0 (all three were accepted at any version);
  `kyomei` stays at 0.7.0. A check in the patch repository now fails when either ebuild asks for
  less than the series needs.

## [0.52.0] — 2026-12-09

Translations can be imported as files, a crashed MCP server comes back by itself, and a window no
longer keeps a hidden set of MCP servers for every project opened into it.

### Added

- **Import a translation file.** Settings › Language › Translation Files imports a `.ftl`
  translation into `~/.local/share/zeo/translations/<language>/`, exports the English template a
  translator starts from, and removes an imported language. A file for a language Zeo ships
  changes only the phrases it contains; a language Zeo does not ship becomes available, falling
  back to English where the file says nothing. Saving the file applies it within two seconds with
  no restart, and a save that does not parse keeps the last good text and lists the file, with the
  line, under Files Left Out. The language picker marks such a language "(user file)", since a
  translation file can change what any button says. Packages can ship languages in
  `/usr/share/zeo/translations/`; the user's copy of a language wins (patches 0308, 0309).

### Fixed

- **A window no longer keeps a hidden copy of every MCP server.** With "On New Window: Launchpad",
  opening a project into the launchpad's window from the command line (`zeo -e <folder>`) kept the
  empty launchpad alive and unreachable, with a full set of local MCP servers started in your home
  folder: one more set for every project opened that way (measured: 9 sets, about 2 GiB, after a
  day). The launchpad is now closed with its servers when a project takes the window; one with an
  unsaved tab is kept (patch 0305).
- **A local MCP server whose process dies is restarted.** It used to stay "running" with every tool
  call failing after a 30 or 60 second wait, until Zeo was restarted. Now Zeo restarts it once; if
  it dies again within a minute, it is shown in error with the reason instead of being restarted in
  a loop, and turning it off and on tries again (patch 0306).
- **An MCP server entry already wrapped in azukari by hand starts.** An entry whose command was
  `azukari --env NAME -- <server>`, as the Secrets page used to suggest, was wrapped a second time
  and refused to start; it now starts as written, and a reference its own `--env` list leaves out is
  reported in the log (patch 0307).

### Changed

- **Zeo's reasons for an MCP server not running are translated** on the MCP Servers page: the
  crash-loop stop (now with "Turn it off and on to try again"), "azukari is not installed" and "a
  variable name azukari cannot use". The log keeps them in English (patches 0310, 0311).

## [0.51.0] — 2026-12-08

The project colour can be chosen from anywhere, an extension's MCP server can keep its key in the
vault, and a key already in plain text when Zeo starts is moved without waiting.

### Added

- **Choose a project's colour from the command palette or the title bar.** `workspace: set
  project color` opens a picker with the eight colours and None, the current one checked; a right
  click on the project's name in the title bar opens the same picker (the left click still opens
  Recent Projects, and its tooltip now says so). 0.50.0 offered it only in the sidebar's project
  menu (patch 0301).
- **Secrets in an extension's MCP server settings.** A value written as `secret://SERVICE/ACCOUNT`
  in `context_servers.<id>.settings` is resolved from the vault by Zeo before the extension reads
  it, so a key the extension passes as an argument no longer has to sit in `settings.json`. Only
  the extension's own servers get it: one extension cannot read the secrets of another's server.
  A reference the vault cannot answer reaches the extension as written (patch 0303).

### Changed

- **A key left in plain text in an extension server's settings moves to the vault**, as an MCP
  server's `env` key has since 0.50.0, and without needing azukari (patch 0304; with azukari and
  kekkai).
- **The move to the vault also runs once when Zeo starts.** 0.50.0 already reached such keys in
  practice, through another part of start-up; now it does not depend on it (patch 0302; with
  azukari and kekkai).

## [0.50.0] — 2026-12-07

A colour per project; Zeo becomes the one place your MCP servers are set, with their keys in the
vault; a jail no longer sees a project's `.env` files; and a project can run on a one-year setup
token from Claude Code, as an opt-in with its costs spelled out. It needs kyomei 0.7.0.

### Added

- **A colour per project.** "Project Colour" in a project's menu in the threads sidebar tints
  its window's title bar and status bar and puts a dot beside its name in the sidebar, so a window
  says which project it is at a glance. Eight colours or None; any `#rrggbb` in `project_colors`
  in your settings. It lives in your settings only, never in the project, so it recolours nobody
  else's editor, and the bars' text stays readable on any colour, light theme or dark (patch
  0300).
- **The Secrets page says where each secret is used** -- an MCP server, every jail, or one
  project's jail -- and lists the keyring items azukari can resolve that Zeo did not create (made
  with `secret-tool`, say), read-only: Zeo never reads their value or deletes them. Three examples
  instead of one (patch 0296).

- **One-year setup tokens, opt-in.** The AI Accounts page gains a "Setup Tokens" section, off by
  default, whose warning stays on screen: a setup token cannot be renewed (a year, then a new one),
  its usage cannot be read so the automatic swap never picks it, whoever holds it keeps access
  until it is revoked at claude.ai/settings/claude-code, and kyomei cannot tell whose account it
  is. With the option on, "Add a Setup Token…" asks for a name, then opens a terminal running
  `kyomei add --setup-token --alias <name>`, where you paste the token from `claude setup-token`
  with echo off; the token never passes through Zeo. Such an account's row says it is a setup
  token and when it expires, its usage reads as not available, and Renew is off. Choose it for a
  project like any account: it reaches the running agent in place (patches 0292, 0293).

### Changed

- **Zeo is the one source of your Claude sessions' MCP servers.** At the first start of this
  version the servers of `~/.claude.json` and of your enabled plugins (figma, resend, cloudflare
  here) are copied into Zeo's settings -- a name Zeo already has keeps Zeo's entry -- and from then
  on every Claude session loads only the servers Zeo hands it, jailed or not: the list Zeo shows is
  the list that runs. Each project folder's old copy of the host's list moves to its backups at the
  project's next start. A server added later with `claude mcp add` is ignored; add it in Zeo
  (patch 0298).
- **A key typed in plain text in an MCP server's `env` goes to the vault at once**, when azukari is
  installed: the value is stored in the system keyring and the variable then holds its
  `secret://` reference, which Zeo resolves when it starts the server (patch 0299).
- **A jail sees the project's `.env` files as empty files** (`.env`, `.envrc`, `.env.local`...),
  so a key kept in one stays out of the agent's reach. Templates such as `.env.example` stay
  readable. On by default; "Hide the .env Files" on the Agent Sandbox page turns it off per
  project (patch 0297).
- **The context ring's five-hour arc stays current during a long turn** on a kyomei account: it
  takes kyomei's own reading when that is newer than the agent's (patch 0294).
- **The "Zeo" badge marks the interface language and the smooth-scrolling settings**, which were
  Zeo's without saying so (patch 0295).
- **Zeo with the kyomei flag needs kyomei 0.7.0** or later. **The browser-extension flag now needs
  the kekkai flag**: without it the extension's patch did not apply.

## [0.49.0] — 2026-12-07

Changing a project's kyomei account no longer restarts its agent, and Zeo names the account the
project really runs on.

### Changed

- **A new kyomei account reaches the running agent in place.** Choosing another account for a
  project -- "Account for This Project" in the agent menu, "Switch Account" beside a usage-limit
  error, the AI Accounts page, or `settings.json` -- writes the new account's badge into the Claude
  folder the agent already uses, and its next request goes out on it. The thread is not reloaded
  and nothing restarts, inside a jail too. Beside a usage-limit error the stopped turn is retried
  when the agent can retry one; otherwise your next message goes out on the new account. The agent
  still restarts when the project goes to its own login, when kyomei refuses the account (the new
  start says why), or for a session started before this version (patches 0290, 0291).

### Fixed

- **The agent menu named the account the settings asked for, not the one in use.** After
  kyomei's automatic swap moved a project to another account, the menu and the usage-limit switch
  still named the old one. Zeo now reads back every minute which account kyomei put in each
  project's folder -- its swap, or a `kyomei deliver` typed by hand -- and names that one
  (patch 0290).

## [0.48.0] — 2026-12-06

Zed snapshot `344bcda0` (was `c486b4eb`). A thread's row shows one tag, the one you choose; what
one thread sends to another arrives as a quotation; an SVG can open as the picture it is; more
files have an icon. Five fixes besides: drops that were ignored, shortcuts on dead keys, unsent
prompts lost at a restart, and MCP servers that could not find `npx`. Four of them are Zed pull
requests still open upstream, carried until they land.

### Added

- **A thread's primary tag.** A tagged thread's row in the sidebar shows one tag, its primary
  one, and a "+" when the thread has more, instead of up to three chips and "+N" in the space of
  the title; the tooltip still names every tag, primary first. Choose it in the Tags picker with
  Ctrl+Enter or the star at the end of a row; choosing the same tag again gives the choice back.
  Until you choose, it is the first tag in key order, the one the row already drew first. The
  `#tag` filter still matches every tag of a thread (patch 0282).
- **An SVG can open straight in its preview.** `"svg_preview": { "open_svg_files_in_preview":
  true }` (off by default; on the Miscellaneous settings page, beside Markdown's) opens an `.svg`
  file as its picture. "Open Source", a button in the preview's corner and a command, opens the
  text in the same pane, and the file keeps opening as text until its last tab is closed. An SVG
  with unsaved changes keeps its editor and gets the preview beside it (patches 0281, 0288).
- **More files have an icon.** The default icon theme now knows more of the files Zeo opens:
  more C++, Python, Kotlin, Ruby, shell and template suffixes, `.patch` and `.rej`, settings
  files (`.env`, `.cfg`, `.properties`, desktop entries, systemd units), `.proto` and GLSL, and
  archives, packages and checksum files. No new drawings; an icon theme extension still covers
  the languages that have none (patch 0280).
- **From Zed: the terminal's menu opens its text in an editor.** "Open Output in Editor" and
  "Open Selection in Editor" in the terminal's context menu, in all sixteen languages
  (patch 0278).

### Changed

- **What another thread said arrives as a quotation.** The reply or summary that Send to Parent
  puts in the parent's composer, and the summary that Summarize Session's New Thread opens with,
  are Markdown quotations now, as a sub-thread's opening text already was, so the other
  thread's words and yours stay apart once sent. Copy still gives plain text (patch 0279).
- The six new strings of the SVG preview and the primary tag are in the catalog,
  machine-translated in the fifteen other languages (patch 0289).

### Fixed

- **A file dropped right after typing is no longer ignored.** A drop from another application
  made just after a key press found nothing under it and did nothing (patch 0283, Zed PR
  #67928).
- **Shortcuts on a dead key work.** On layouts where the key is a dead key — the grave accent
  on Brazilian ABNT2 and US-International — Ctrl+` and its like never reached the keymap, on
  Wayland and X11 alike (patch 0284, Zed PR #66837).
- **An external agent's thread keeps its unsent prompt across a restart.** Text typed and not
  sent in a Claude Agent (Plus) or TUI thread that already had messages was lost when Zeo
  closed; it is saved and comes back, and a sent message does not (patch 0285, Zed PR #67745).
- **A file dropped from Nautilus lands on X11.** Nautilus 50 offers plain text before the file
  list, so its drop arrived as a path in text and not as a file (patch 0286, Zed PR #66544).
- **A local MCP server finds `npx` and `uvx` when Zeo is opened from the desktop.** Started from
  the launcher, Zeo lacks the login shell's `PATH`, so a server configured as `npx -y …` never
  started and timed out. A local server now inherits `PATH` and the version managers' homes
  (nvm, fnm, Volta, asdf, mise, pnpm, Bun, Deno, pyenv, pipx, rbenv, rustup/cargo, Go, the JDK,
  SDKMAN) from the project's shell, and nothing else: no other variable, never a `secret://`
  reference, and the server's own `env` wins. Anything else it needs goes in its `env`
  (patch 0287).

## [0.47.0] — 2026-12-05

Zed snapshot `c486b4eb` (was `2ef6b6b4`). Fixes from a security audit of the series against
Zed's thirteen published advisories — none of which the series had undone — plus smooth and
kinetic scrolling and screen-reader support. Pair it with zeo-browser 0.3.1 and zeo-devtools
0.3.1 to see a call's parameters, and keep Always allow, outside Zeo's own window.

### Security

- **A jailed agent can no longer reach Zeo through nested project settings.** Only a project's
  root `.zed` is read-only inside the jail, so an agent could write `sub/.zed/settings.json` or
  `.vscode/tasks.json` and Zeo, outside the jail, would apply it — an external formatter run on
  save, for example. For a jailed project Zeo now treats every such file the jail can write as
  absent and logs it once (patch 0277).
- **Approving from the browser or the devtools panel shows what you approve.** A permission
  request reaches them with the call's kind and parameters, as Zeo's own card shows them; a
  client that is not sent them (zeo-browser or zeo-devtools 0.3.0, the dev server) is no longer
  offered Always allow, and Zeo refuses it if one sends it anyway (patches 0276, 0063).
- **A git command Zeo refuses for a jailed agent stays refused** whatever `GIT_DIR` the project's
  environment names (patch 0190).
- **A secret's variable name is checked before azukari starts an MCP server**: a name azukari
  would read as an option refuses the start instead (patch 0270).

### Added

- **Smooth scrolling.** A wheel notch glides for 120 ms instead of jumping, and a touchpad fling
  keeps coasting on Linux; touching the pad again (Wayland) or pressing a key stops it.
  `"smooth_scroll": { "wheel": true, "duration_ms": 120, "kinetic": true }` turns either off;
  reduce motion turns both off (patches 0274, 0275).
- **Screen readers.** `accessible_mode` (off by default) now also turns on the accessibility
  tree, so Orca and other screen readers can read Zeo's interface after a restart; the
  `ZED_EXPERIMENTAL_A11Y` variable still forces it on or off. The editor and the terminal are
  not readable yet (patch 0272).

### Changed

- 42 new interface strings of this Zed snapshot are in the catalog, machine-translated in the
  fifteen other languages (patch 0273); three of its new messages say Zeo (patch 0025).

## [0.46.0] — 2026-12-04

Zed snapshot `2ef6b6b4` (was `a95b361b`). Seven more interface languages and most of the agent
panel translated at last; MCP servers read their keys from the keyring through azukari, and the
Secrets page finds keys left in plain text and moves them there; the plan card hides what is
done. `USE=azukari` (on by default) pulls `app-crypt/azukari`.

### Added

- **The plan card hides its completed items.** An eye in the plan card's header, beside
  minimize, hides the steps already done, so a long plan shrinks as it finishes; the count in
  the header still reads every step, and a plan that is all done says "All items completed"
  instead of going blank (patch 0260).
- **Seven more interface languages:** 한국어 (Korean), 繁體中文 (Traditional Chinese), Polski,
  Türkçe, Čeština, Українська and Português (Portugal), chosen in the Language page. Zeo's own
  screens are translated and revised; Zed's own text is a machine translation, and the page
  says so (patches 0263–0269).
- **Much more of the agent panel is translated.** About 400 of its labels, buttons and messages
  ("Review Changes", "Clear All", "Connection lost"…) never reached the catalog, and now speak
  the nine earlier languages too; so do modal and alert titles and the text of callouts
  (patches 0261, 0262).
- **MCP servers read their keys from the keyring, with no wrapper to write.** A server whose
  `env` holds a `secret://` reference is started through azukari, which reads the key from the
  system keyring at start; without azukari installed the server is not started and Zeo says
  which variables need it (patch 0270, `USE=azukari`).
- **Keys left in plain text are found and moved.** The Secrets page lists MCP variables that hold
  a key as written text — in Zeo's settings, an open project's `.mcp.json` or Claude Code's
  `~/.claude.json` — and moves each to the keyring: Zeo's settings and `.mcp.json` are rewritten
  (the old `.mcp.json` kept beside it), while for `~/.claude.json`, which Claude Code rewrites
  while it runs, the value is stored and the entry to paste is copied (patch 0271,
  `USE=azukari` with `USE=kekkai`).

### Changed

- Two messages Zed added for renaming a thread now say Zeo: "Title saved in Zeo. …" (patch 0025).

## [0.45.0] — 2026-12-04

Zed snapshot `a95b361b` (unchanged). The automatic account swap is set from the panel and from
the agent menu, reaches jailed projects too, and the accounts page names kyomei's accounts
without assuming one provider. Needs kyomei 0.5.0 or later for the swap, as 0.44.0 did.

### Added

- **The automatic swap on the accounts page.** An "Automatic Swap" section switches it on and
  off, sets the 5-hour, weekly and per-model thresholds with − and +, and chooses which accounts
  may receive a project; a project's own thresholds are listed under the default. A change
  reaches kyomei at once, for every folder whose policy it moved, without waiting for the next
  start (patch 0257).
- **"Automatic Swap for This Project" in the agent menu.** Use the Default, Off, or Own
  Thresholds…, which copies the default into the project's own entry and opens the page to edit it
  (patch 0258).
- **Jailed projects swap too.** A jailed start hands kyomei the project's swap policy for the
  jail's own Claude folder, and that folder follows later changes in the panel like any other;
  0.44.0 swapped unjailed projects only (patch 0259).

### Changed

- **"Claude Accounts" is now "AI Accounts (kyomei)".** kyomei holds accounts of more than one
  provider, so the page, the agent menu's entry and their texts no longer say Claude where the
  subject is kyomei; the accounts are listed under a provider header ("Claude"), and the settings
  keys stay `claude_accounts.*` (patch 0256).

## [0.44.0] — 2026-12-03

Zed snapshot `a95b361b` (unchanged). kyomei accounts move to another account by themselves when a
project's quota threshold is reached, the accounts page shows each account's usage, the agent
menu reaches the accounts and picks a project's own, and reopening Zeo no longer refuses Claude
starts with "blocked". Needs kyomei 0.5.0 for the usage and the swap; an older kyomei keeps
working without them.

### Added

- **The automatic account swap.** `claude_accounts.swap` (`five_hour`, `weekly`, `models`,
  `pool`) sets when a project on a kyomei account moves to the account with the most room, and
  `claude_accounts.projects_swap` gives a project its own thresholds. kyomei 0.5.0 does the swap
  in place: a running thread goes on under the new account at its next request, with no error and
  no restart. When no account has room the project stays where it is and Zeo shows a
  notification, once per episode (patch 0255).
- **Usage on the Claude Accounts page.** Each account shows its plan, extra usage, and a bar per
  window -- 5 hours, the week, each model's week -- with when it starts over, how far it runs
  ahead of its time and when it fills at that pace; Refresh reads the accounts that are due
  (patch 0254).
- **The agent menu reaches the accounts.** For Claude Agent (Plus) and the TUI, "Claude
  Accounts…" opens the page and "Account for This Project" binds the project to one of kyomei's
  accounts, the default, or its own login; the agent reloads on it (patch 0253).

### Fixed

- **Reopening Zeo refused Claude starts with "kyomei could not hand over the account
  (blocked)".** Several threads restored at once ran several kyomei into the same project folder,
  and one dropped was killed inside Claude Code's credential locks, which then blocked every start
  into that folder for a minute. A folder now gets one delivery at a time, kyomei is never killed
  mid-write, and a blocked delivery is tried once more (patch 0252; kyomei 0.5.0 also takes a lock
  whose kyomei died at once).

## [0.43.0] — 2026-12-02

Zed snapshot `a95b361b` (was `e09d1f01`; Zed 1.33.0). A jailed project's agent loads only the MCP
servers the jail chose again, and a reopened thread's context ring no longer depends on the
account's quota report.

### Fixed

- **A jailed agent started MCP servers its project never chose.** Since 0.42.0 every project's
  Claude folder shares the host's `settings.json`, with its enabled plugins, and a copy of the
  host's MCP servers. Inside a jail the Claude CLI started all of them by itself (figma,
  cloudflare, resend, chrome-devtools, and the ones run through `npx`/`uvx`), although the jail's
  Capabilities page listed none. The egress allowlist refused every connection, but the processes
  ran. A jailed session now asks the CLI to load only the servers Zeo hands it, which are the ones
  the jail chose, plus Zeo's own (patch 0251).
- **A reopened thread's context ring could stay empty.** The occupancy of a reopened thread only
  travelled with the account's quota bars, and the quota request of a kyomei account shared by
  every project could be refused (HTTP 429), so no bar and no occupancy arrived. Claude Agent
  (Plus) now shares one quota sample per account instead of one per project folder, and sends the
  occupancy on its own when no bar comes back. Fixed in Claude Agent (Plus); Zeo needs no change
  for it.

## [0.42.2] — 2026-12-02

Same Zed snapshot (`e09d1f01`). A change of kyomei account now reaches the project's next thread
without restarting Zeo, and an exhausted account offers a way to another one.

### Fixed

- **A new default account did not reach a project whose agent was already running.** The account
  is handed over when the agent starts, and one agent serves every thread of the project. After
  the default moved from account 2 to account 3, a new thread could still run, and stop, on account
  2's exhausted weekly limit until Zeo restarted. A new thread now gets a fresh agent whenever the
  project's account changed: a new default, the project's own choice, or its own login. Threads
  already open keep theirs. The same holds with the jail on (patches 0248, 0250).
- **The delivery log names the project.** `event=account_delivered` now carries the project root
  and its Claude folder (patch 0248).

### Added

- **"Switch Account" on a usage-limit error.** When Plus or the TUI stops on the account's usage
  limit, the error's tooltip names the account in use, and its menu offers the other kyomei
  accounts (quarantined ones left out) and "Claude Accounts…". The choice becomes the project's
  account, and the agent restarts and resumes the thread on it (patch 0249).

## [0.42.1] — 2026-12-02

Same Zed snapshot (`e09d1f01`). A kyomei account that cannot be delivered no longer stops every
Claude agent: only Zeo's adapters are refused, the reason is the real one, and the thread offers a
way out.

### Fixed

- **A removed or failing kyomei account stopped every Claude agent of every project.** Removing an
  account that was still the default left `claude_accounts.default` pointing at it, and every start
  -- Claude Agent (Plus), the TUI and the registry's Claude Agent alike -- was refused with a bare
  "(failed)". Only Plus and the TUI are handed an account now; the registry's Claude Agent keeps its
  own login and is never refused for one (patches 0246, 0247).
- **The refusal says why.** An account kyomei no longer holds is reported as `unknown-account`
  instead of `failed`, and every refusal is logged (`event=account_refused`), jailed or not
  (patches 0246, 0247).

### Added

- **A way out of a refused start.** The thread's error offers "Log In to Another Account…" (runs
  `kyomei add` in a terminal), "Claude Accounts…", and -- only without the jail, where kyomei is
  optional -- "Use ~/.claude Login", which moves the project to `~/.claude` and starts the agent
  again with Claude Code's own login (patches 0246, 0247).
- **Removing an account cleans up after it.** The Claude Accounts page lists every setting that
  still names the account (the default, projects' own entries, the jail's older fields) and clears
  them once kyomei has removed it (patches 0246, 0247).

### Changed

- **An account no longer blocks `~/.claude` without the jail.** kyomei is a tool, not a mode: the
  jail requires it, an unjailed project may still choose `~/.claude` in the Claude folder question,
  and its account then stands aside (patch 0246).

## [0.42.0] — 2026-12-02

Zed snapshot `e09d1f01` (was `9a112823`). The Claude folder question is asked of every project, offers
to migrate only what exists, and lets you jail the project before its first start; the project's
folder shares one set of instructions, skills, agents and plugins with `~/.claude` instead of copies.

### Added

- **Every project is asked once, before its first agent starts.** 0.41.0 asked only a project in the
  sandbox or on a kyomei account, and the agent could start before any answer -- a project meant to
  run jailed ran its first thread outside the jail. The start now waits for the answer (patch 0242).
- **"Run in a jail" in the question.** The switch starts where the project stands and is saved
  before the first start, so a project switched on is jailed from its very first thread; a save
  that does not land refuses the start instead of running unjailed (patches 0243, 0244).
- **Older folders in Claude Folder...** The view lists the folders Zeo used before (including the
  old shared `~/.claude-jailed` backups) with how many of their files exist nowhere else, and offers
  Move to backups, or Delete after a second confirmation, only when nothing would be lost
  (patches 0242, 0243).

### Changed

- **A simpler question.** Title "Claude folder for this project", the folder as one grey line, and
  buttons that are just the verb: Continue, Start, Migrate. Migrate appears only when `~/.claude`
  holds this project's sessions or memory, and is then the main button; otherwise Start is.
  Each button explains itself in a tooltip (patch 0243).
- **Migration finds the project by where its sessions ran.** Zeo reads the working directory Claude
  Code records in each transcript, so sessions started in a subfolder or a worktree come along,
  as do long and non-ASCII paths; `/rewind` checkpoints and the project's prompt history are
  copied too. Copies run on threads of their own and backups are private (0700) (patch 0242).
- **One shared source.** A project's Claude folder links `CLAUDE.md`, `rules`, `skills`, `agents`,
  `commands` and `settings.json` to `~/.claude`, and every start points Claude Code at the host's
  plugins folder, so instructions are no longer loaded twice and an edit in `~/.claude` reaches
  every project. Old copies are replaced only when unedited, and moved to backups (patch 0242).
- **A kyomei account's folder is no longer seeded with copies** (patch 0245).

### Fixed

- **Custom agents and plugins load again outside the sandbox.** Since 0.41.0 a project's folder
  pointed at a plugins cache that was never created, so no plugin -- and none of their agents --
  loaded, and user agents reached only jailed projects (patch 0242).
- **The sandbox reads the shared config read-only** and never the host's login, so a jailed agent
  cannot plant a hook or an MCP command that would run once the jail is off (patch 0244).
- **Tests no longer open the real channel databases** under `~/.local/share/zeo/db` (patch 0241).

## [0.41.0] — 2026-12-01

Same Zed snapshot `9a112823`. Each project gets one Claude folder, used with and without the
sandbox, so a conversation is found again whichever way the agent starts.

### Added

- **One Claude folder per project.** A project that runs in the sandbox or uses a kyomei account
  keeps its Claude history, memory, login and instructions in one folder of its own,
  `~/.local/share/zeo/projects/<name>-<hash>/claude`, used whether the sandbox is on or off. Turning
  the sandbox on or off, or adding or removing the account, no longer loses the thread: it resumes
  where it was (patches 0237, 0239, 0240).
- **Zeo asks where the history lives, once per project.** The first time such a project starts a
  Claude agent, a question offers: copy the project's sessions, memory, CLAUDE.md, rules, settings
  and MCP servers from `~/.claude` into the folder (`~/.claude` is left as it is); start fresh; or,
  for a project with neither the sandbox nor an account, keep using `~/.claude`. Closing the
  question starts nothing and asks again next time. The folders Zeo made for the project before
  -- the sandbox's and the account's -- are taken in whatever the answer (patches 0237, 0238).
- **Diverged copies wait for you.** Nothing is ever overwritten: of two copies of one session the
  one that continues the other is kept. Copies that were continued in two places are listed with
  their sizes, and you keep the one in place, use the other, or keep both -- the other becomes a
  conversation of its own. What you discard goes to `~/.local/share/zeo/backups/claude-home/`
  (patches 0237, 0238).
- **Claude Folder...** (`agent: open claude folder` in the command palette) shows where the active
  project's history lives and how it got there, and offers Copy from ~/.claude again, Revert to
  ~/.claude (copies the folder's history back and uses `~/.claude` again -- not while the project
  is in the sandbox or on an account), Open Folder, and the diverged copies (patch 0238).

### Changed

- **The sandbox runs with the project's Claude folder.** It is passed to kekkai as its Claude
  directory with or without the per-project state folder, which keeps only the jail's home and
  `/tmp`. A login made from the sandbox is the project's login outside it too (patch 0239).
- **A kyomei account is delivered into the project's Claude folder**, not into a folder of the
  account's (patch 0240).

### Removed

- **`agent_sandbox.claude_config_dir` no longer decides anything.** The sandbox uses the project's
  Claude folder; the setting is still read to take its old contents in (patch 0239).

### Upgrading

- On the first start, `~/.claude-jailed` -- the shared folder every jail used before the
  per-project state folder -- is moved to `~/.local/share/zeo/backups/claude-jailed-<time>`; each
  project takes its sessions from there when it is asked.
- Projects with the sandbox or a kyomei account show the question at their next agent start.
  Answer "Migrate from ~/.claude" to keep the conversations you had before.

## [0.40.0] — 2026-12-01

New Zed snapshot `9a112823` (was `0f009536`): the sandbox is kekkai, hides more of the host by
default, and takes secrets and custom agents from its own page.

### Added

- **A secret is added from the Agent Sandbox page.** The Secrets block has "Add a Secret", which
  opens the Secrets page's own form in place; a saved secret's switch shows at once, off. An
  example -- `secret://github/token → GH_TOKEN → api.github.com, github.com` -- shows what the
  fields ask for, and "Open Secrets Page" leads to the full list, where secrets are deleted
  (patch 0230).
- **Custom agents in a jail.** A project's jail can get your custom agents (`~/.claude/agents`,
  the ones Claude Agent (Plus)'s Agent option lists), read-only: Custom Agents, under Skills.
  Off by default (`capabilities.agents`) (patch 0229).
- **A GPU per project.** Give the GPU lets a project's jail use the GPU's render devices, for GPU
  work inside the jail. Off unless a project turns it on (`agent_sandbox.projects.<key>.gpu`)
  (patch 0228).
- **A fixed kernel release.** `agent_sandbox.kernel_release` sets the release a jail that hides
  the kernel reports, with kekkai 3.7.1 or later. Unset by default (patch 0235).

### Changed

- **The sandbox is kekkai.** The ai-jail fork is now kekkai: Zeo runs `kekkai`, and still finds
  `ai-jail` for one release. Everything Zeo shows says kekkai, in all nine languages: the
  settings page is "Agent Sandbox (kekkai)" (a search for "ai-jail" still finds it), its texts and
  errors, and the settings' descriptions. The setting `agent_sandbox.ai_jail_path` is now
  `agent_sandbox.kekkai_path`; the old key is still read, and the new one wins when both are set.
  The package's USE flag is `kekkai` (patch 0235).
- **Hide the Kernel and Hide the System Config are on by default.** A jail that hides the host
  also answers `uname`/`sysinfo` itself and shows only the parts of `/etc` its tools need. An
  older sandbox without them skips the default; a project that turned one on itself is still
  refused there. A running jail shows the restart notice (patch 0228).
- **Agent notifications are native desktop notifications.** Upstream Zed replaced its own pop-up
  windows with the system's notifications. `agent.notify_when_agent_waiting` is now `always` or
  `never`; the old `primary_screen` and `all_screens` still read as `always`. The jail's
  blocked-connection notice uses the same notification, still only while the thread is out of view
  (patch 0225).
- **The database-failure notice names Zeo.** When a newer version has changed the database, the
  workspace now says "A newer version of Zeo changed the database" and "Update Zeo to restore
  your workspace" (patch 0025).

### Fixed

- **A click on the Agent Sandbox or Agent Memory page no longer scrolls it to the top.** A click
  on blank space moved focus to the page's first switch, and the page scrolled to show it
  (patch 0227).
- **A project's read-only folders reach its jail with Skills off.** Since 0.37.0 a project that
  turned Skills off also lost every folder added under Read-Only Folders: listed on the page,
  but missing inside the jail, with no notice. They are mapped whatever Skills says; turning
  Skills off still leaves out only the skills (patch 0236).

### Upgrading

- **USE `ai-jail` is now USE `kekkai`**, for `app-editors/zeo` and `app-editors/zeo-bin`. If your
  `package.use` sets `ai-jail` (or `-ai-jail`) for either, write `kekkai` (or `-kekkai`). It is on
  by default, as before. It pulls in `sys-apps/kekkai`, which replaces `sys-apps/ai-jail`; an
  `ai-jail` already installed still satisfies it, and Zeo runs it when kekkai is not there.
- **`agent_sandbox.ai_jail_path` is now `agent_sandbox.kekkai_path`.** Nothing breaks: the old key
  is still read. Rename it when convenient; with both set, `kekkai_path` wins.

## [0.39.0] — 2026-11-30

Same Zed snapshot `0f009536`: the jail keeps a log, and says what it blocked.

### Added

- **A jail log per project.** Zeo keeps a journal of each project's jails in
  `~/.local/state/zeo/jail-log/`, outside every jail -- starts, stops, pauses and their cause,
  limit steps, restarts, and every sandbox setting written, by its key and never its value --
  and asks ai-jail for its egress log and run summary at each start. Files are kept 30 days. The
  Agent Sandbox page has a Jail Log section: the switch, how long to keep the files, and Open Log
  File (`agent_sandbox.log`) (patch 0224).
- **"Blocked example.com:443", with Allow.** When the jail refuses a connection, a card beside the
  thread's lock names the host, with Allow for This Project -- which adds it to the project's
  allowed hosts, with its port when that is not 443 or 80, and offers the restart -- and Ignore.
  Refusals are grouped by host and minute, so a client retrying in a loop raises one notice. While
  the thread is out of view, the same notice reaches zeo-systray (0.6.0 or later) and the
  desktop. Each channel has its switch under `agent_sandbox.notify` (patch 0225).
- **"Probably blocked by the jail".** A jailed agent's tool call that failed with "Permission
  denied" or "Read-only file system" gets this line under its card, with what the jail lets the
  agent write and read. Only probable: nothing tells a jail's refusal from any other
  (`agent_sandbox.notify.file_heuristic`) (patch 0226).

## [0.38.0] — 2026-11-30

Same Zed snapshot `0f009536`: a kyomei account for every project, jailed or not, and a task tag that
follows the task.

### Added

- **Claude accounts without the sandbox.** A kyomei account now reaches every project, not only
  the jailed ones: the default account set on the Claude Accounts page applies to all of them, and
  a project can choose its own or keep its own login. An unjailed project's agent then runs from
  a Claude folder of its own, which Zeo seeds with your `CLAUDE.md`, `settings.json` and `rules/`
  and refreshes at every start -- except a file you edited inside it. Settings live under
  `claude_accounts`; `USE=kyomei` no longer needs `USE=ai-jail` (patches 0223, 0219, 0218).
- **A task's tag follows the task.** A background task's tag -- now CI, Deploy, Watch, Test, Lint,
  Format, Build or Install -- sits right after its kind in the tasks card, shows in the Agent Tasks
  panel too, and the history keeps the last one. With Claude Agent (Plus) 0.41.0 the tag also
  changes while the task runs: `npm ci && npm test` reads Install, then Test (patch 0222).

### Changed

- **The agent menu names the kyomei account** a project logs in with, where two accounts of one
  plan used to read the same "max · .claude" (patch 0223).
- **Account choices are stored under `claude_accounts`.** The Claude Accounts page and the Agent
  Sandbox page write there; the older `agent_sandbox.account` and `agent_sandbox.kyomei_path` are
  still read until `claude_accounts` says something for the project (patches 0219, 0218).

## [0.37.0] — 2026-11-30

Same Zed snapshot `0f009536`: the jail's limits protect you by default, and can grow instead of
stopping the agent.

### Added

- **The jail can grow past its limits.** Turn on "Grow Past the Limits" on the Agent Sandbox page
  and a jail that passes its disk quota gets 10 GB more instead of being paused, and one that
  runs short of memory gets 4 GB more, up to 50 GB and 32 GB; past those it pauses. A notice
  beside the lock says each time (patch 0221).
- **Read-only folders.** The Agent Sandbox page has a Read-only Folders list, chosen with the
  folder picker: the agent can read them but not write them (`agent_sandbox.ro_maps`, patch 0221).
- **Change the state folder with the picker.** Beside the State Folder, Change Folder picks where
  every project's jail state lives (`agent_sandbox.state_root`) (patch 0221).

### Changed

- **A disk quota is on by default: 10 GB.** It counts everything the jail can write -- the
  project and every writable folder -- where it used to count only the first of them, and past it
  the agent is paused, not stopped. `"0"` turns it off (patch 0221).
- **At its memory limit the jail is paused, not killed** -- the same as at the disk quota: nothing
  is lost, and Resume lets it go on with 4 GB more. Only 32 GB (or the limit, when set higher) is
  a hard stop (patch 0221).

## [0.36.0] — 2026-11-29

Same Zed snapshot `0f009536` as 0.35.0: a story you run now runs on the model it was planned for.

### Added

- **A story runs on the model it chose.** Epico records, when a story is planned, which model
  should run it (`run-model:` in the story's `tasks.md`). When a new thread's first message runs
  that story -- the Run button on a recommended `/epico:epico stories run NNN`, or the command
  typed -- Zeo switches that thread to the model before sending, and a notice says so. It never
  switches mid-thread, where the change would throw away the prompt cache; a model you picked in
  the thread before sending wins; and the switch is for that thread only, never saved as the
  default. A value Epico never writes keeps the default and the notice says why (patch 0220).

## [0.35.0] — 2026-11-29

A small round on Zed snapshot `0f009536`, the same as 0.34.0: the Claude Accounts page reads on
your clock and is marked as Zeo's, and nine more strings are translated.

### Fixed

- **Claude Accounts shows when a token expires in your own time zone.** kyomei records the time
  in UTC, and the page showed it as written, so in Brasília a token due at 17:00 read 20:00
  (patch 0219).
- **The Claude Accounts page carries the "Zeo" badge,** like the other pages Zeo adds to the
  settings window (patch 0219).

### Changed

- **Translations:** the Claude Accounts page's title and description, Share with Agent and Stop
  Sharing with Agent in the terminal, the input-latency report's labels and three git config
  messages now read in all eight languages. Thirty-five entries that were never on screen (test
  text and lint notes Zed's source carries) left the catalogs (patches 0195–0202).
- **Packaging:** the message `app-editors/zeo` prints after install no longer mentions Firefox or
  `www-plugins/zeo-browser`. The browser sidebar is Chrome and Chromium only since zeo-browser
  0.3.0, and that package is masked for removal.

## [0.34.0] — 2026-11-28

kyomei's Claude accounts get a settings page of their own (patch 0219), and the Language page
works again (patch 0194). Built on Zed snapshot `0f009536` (was `46375fbf`), which changes
nothing Zeo shows. A new USE flag, `kyomei`, on by default, installs `app-crypt/kyomei`.

### Added

- **Settings → AI → Claude Accounts (kyomei)** lists the accounts kyomei keeps, with each one's
  status, when its token expires and how many project folders use it. From there you connect a
  new account, renew one now, remove one (it asks first: only a new login brings it back), and
  choose the default account every jailed project logs in with. The page appears only when
  kyomei is installed (patch 0219).

### Changed

- **The Agent Sandbox page only chooses the account for the project.** Its "Connect a new
  account…" button is now "Manage Accounts…", which opens the new page (patch 0219).
- **Packaging:** the kyomei integration has its own USE flag, `kyomei`, on by default in
  `app-editors/zeo` and `app-editors/zeo-bin`. It pulls in `app-crypt/kyomei` and needs
  `ai-jail`, since accounts reach jailed projects only. With it off, Zeo builds without patches
  0218 and 0219.

### Fixed

- **Clicking Language or Interface in Settings opens the Language page.** It used to bounce back
  to General on a real desktop (patch 0194).

## [0.33.0] — 2026-11-28

A jailed project can log in with a Claude account kept by kyomei (patch 0218), same Zed snapshot
`46375fbf`. Nothing changes until you choose an account: by default each project still logs in
by itself. Needs `app-crypt/kyomei` (0.1.0, in bentoo) only if you use it.

### Added

- **A jailed project can log in with a Claude account kept by kyomei, instead of logging in by
  itself.** Choose the account on the Agent Sandbox page (Claude account), or set
  `agent_sandbox.account` for every project. Before each start Zeo asks kyomei to write only an
  access token into the project's Claude folder; the refresh token stays in kyomei's vault, so a
  new project needs no login and the jail cannot renew, leak or break the account. "Connect a new
  account…" runs `kyomei add` in a terminal: a fresh login in the browser. If kyomei cannot hand
  the account over, the agent does not start and says why (patch 0218).

## [0.32.0] — 2026-11-27

Fixes from a security review of 0.31.0 (patch 0217), and two defects (patch 0216). Two settings
change meaning, which is why this is a minor version: see *Changed* for what to do. Pair it with
`sys-apps/ai-jail-3.7.1-r2`.

### Security

- **A jailed agent can no longer choose what Zeo runs when you log it in.** The login now runs
  Zeo's own Claude Agent program with fixed arguments, in an empty private folder, and only the
  resulting credentials are moved into the jail; nothing the agent advertised or wrote in its
  folder runs on your machine (patch 0217).
- **ai-jail puts a secret's real value only into the `Authorization` and `x-api-key` headers**
  (and the query parameters a secret names), and refuses a request that carries the placeholder
  anywhere else or names another host, so a server that echoes the request cannot hand the value
  back to the agent (ai-jail 3.7.1-r2).
- **Stop really stops**: if the jail is still running two seconds after Stop, it is killed; the
  log says whether the jail's ssh-agent was actually emptied (patch 0217).
- **Turning `zeo-terminals` off takes effect at once**, also for a session already running
  (patch 0217).
- A vault secret can no longer be handed over as a variable the jail's supervisor itself reads
  (`LD_*`, `AI_JAIL*`, `SSL_*`, `*_PROXY`) (patch 0217).

### Changed

- **Jails keep their state under `~/.local/state/zeo/jail`**, no longer in the shared
  `/var/tmp/zeo-jail`, and a state folder that is a link or open to other users stops the start.
  **What to do:** each jailed project asks you to log in again once. A `state_root` you set
  yourself is kept (patch 0217).
- **Zeo now starts the jails' ssh-agent itself.** `agent_sandbox.ssh_agent_socket` stops a jailed
  start, because nothing can tell an agent you named from your desktop's. **What to do:** remove
  it, set `agent_sandbox.ssh_agent` to `true`, and load your key with
  `SSH_AUTH_SOCK=/tmp/zeo-ssh-$UID/agent.sock ssh-add -c -t 1h -h github.com <key>` (patch 0217).
- The Agent Sandbox page no longer suggests logging in by running `claude` on the jail's folder
  by hand; use the thread's Log In button (patch 0217).

### Fixed

- **A list name keeps every letter you type.** Typed key by key, "Release work" became the list
  "elease": the capital R and the space were taken as sidebar shortcuts (patch 0216).
- **The minimized question bar counts questions**: one question card with two questions now reads
  "Question pending · 2 questions" (patch 0216).

## [0.31.0] — 2026-11-27

Zed snapshot `46375fbf` (from `6ba65ce3`). The new jail features need `sys-apps/ai-jail-3.7.1-r1`
or later; with an older ai-jail a project that uses them does not start, and says which version to
install. Everything else works as before.

### Added

- **A jail can use secrets from Zeo's vault without ever seeing them.** On the Agent Sandbox page,
  a new Secrets block lists every vault secret that declares a variable and hosts (set on the
  Secrets page); switch one on for the project. The agent sees the variable set to a placeholder,
  and ai-jail's egress proxy puts the real value only into requests to those hosts — HTTPS
  included, through a certificate authority made for that launch and valid for those hosts alone.
  A chosen secret that cannot be read stops the start, with a sentence saying why (patches 0207,
  0208).
- **Stop the jailed agent from the command palette**: `agent: stop jailed agent` asks first, like
  the lock's Stop, then ends everything in the jail and its network with it (patch 0209).
- **A jail can push over SSH.** An allowed host may now name one port — `github.com:22` — and
  ai-jail tunnels `ssh` through its egress proxy, checking host keys against your own
  `known_hosts`, filtered to those hosts. `agent_sandbox.ssh_agent_socket` points jails at an
  ssh-agent you start for them alone (its folder mapped read-only, `SSH_AUTH_SOCK` set); never
  your desktop agent or `~/.ssh`. Stop also empties that agent (patch 0211).
- **Share a terminal with the agent.** "Share with Agent" in a terminal's context menu marks its
  tab with the agent's icon, and Claude Agent (Plus) can then list it and read its last lines
  through the `zeo-terminals` MCP server — read-only, and only the terminals you shared. A jail
  gets it only when chosen in its Capabilities; `agent.zeo_terminals` turns it off (patches 0214,
  0215).

### Changed

- **A remote project's lock warns** in warning colour that its agent runs unjailed on the remote
  machine, with everything your account there can reach (patch 0210).

### Fixed

- **A repository an agent can write can no longer hang Zeo** with a FIFO as its git config: the
  checks before a worktree and before each git command now give up after 5 s and refuse,
  instead of waiting forever (patches 0212, 0213).

## [0.30.0] — 2026-11-26

The same Zed snapshot as 0.29.0 (`6ba65ce3`).

### Added

- **Cards fade out when you close them**, the way they fade in: the /btw answer, a row of the
  tasks card when you dismiss it or use "Clear finished", and the whole tasks card when its last
  rows go. The "N new" label beside the floating thread controls fades in. With reduced motion
  (the `reduce_motion` setting) everything still appears and goes at once. The question card
  still closes at once: by the time it closes, the agent has already taken the answer
  (patch 0204).
- **The floating thread controls scroll instead of jumping.** Previous and next message, top and
  end move the conversation over 200 ms and stop exactly where they used to; a jump longer than
  a screen starts one screen before its target. Scrolling the wheel or dragging the scrollbar
  stops it, the end is still reached at once while the agent is writing, and reduced motion
  turns it off (patch 0205).

## [0.29.0] — 2026-11-26

The same Zed snapshot as 0.28.1 (`6ba65ce3`). Nothing new is needed to install it: the
translations are built into Zeo.

### Added

- **Zeo speaks nine languages, Zed's own interface included.** A new **Language** page in Settings
  picks the interface language: System (follow the desktop's languages), English, Português
  (Brasil), Español, Français, Italiano, Deutsch, Русский, 日本語 or 简体中文, each listed by its
  own name, plus the en-XA pseudo-locale for checking layouts. The choice applies at once, with no
  restart. Until now only Zeo's own screens were translated; labels, buttons, tooltips, menus,
  placeholders, dropdown values and the command palette now follow too, and the palette finds an
  action by its English name or by its translated one. A screen not translated yet stays in
  English (patches 0194, 0195).
- **Spanish, French, Italian, German, Russian, Japanese and Simplified Chinese are machine
  translations.** They were drafted with a translation service and revised, but no native speaker
  has reviewed them yet, so the Language page says so after the name: "Deutsch (machine
  translation)". Corrections are welcome. Chinese and Japanese text needs a CJK font, such as
  Noto CJK, installed (patches 0196–0203).
- **The agent panel's cards fade in** instead of popping up: the tasks card (expanded, as the pill
  or as the bar at the bottom), the /btw answer, the question card and its minimized bar. With
  reduced motion (the `reduce_motion` setting) they appear at once. `dev: dump input latency
  histogram` now also reports how long the window takes to draw a frame, which is how the fades
  were measured: they add their own frames and cost nothing per frame (patch 0193).

## [0.28.1] — 2026-11-26

A security release on the same Zed snapshot as 0.28.0 (`6ba65ce3`). It fixes the three findings of
the security audit of 2026-11-21 that Zeo could reproduce. The first needs USE `ai-jail`.

### Security

- A jailed agent can no longer make Zeo run a program on your machine through git. The jail lets the
  agent write the project, so it could create a repository inside it (or a `.git` at its root when
  there was none) whose config named a filter, and Zeo's own `git status` then ran that filter
  outside the jail, with no click. In a jailed project, Zeo now runs git with every filter and diff
  driver the repository's own config defines switched off, and a repository the agent can write
  runs as untrusted: no hooks, no custom ssh, credential or signing program. A file such a driver
  converts, like a git-crypt file or an LFS file defined in the repository's own config, shows as
  modified in Zeo's git views while the jail is on. Filters from your global git config, such as
  Git LFS, still run (patch 0190; security audit of 2026-11-21).
- Creating a worktree refuses a repository whose per-worktree config names a filter driver, whatever
  spelling turns that config on. Before, `extensions.worktreeConfig = 2` (or `01`, `1k`, `-1`), which
  git reads as true, let the filter through, and `git worktree add` ran it (patch 0062; security
  audit of 2026-11-21).
- The two default agents, Claude Agent (Plus) and Claude Agent TUI, can no longer be replaced by an
  entry in the public ACP registry that uses the same id. Such an entry used to decide what the
  default agent ran, and with which arguments and environment, even when the adapter came from
  `/usr/bin`. It is now dropped and logged (patch 0033).

## [0.28.0] — 2026-11-25

Zed `6ba65ce3` (2026-11-25), 54 upstream commits past 0.27.0's `c31063a0`. The translation needs
nothing installed; the jail changes need USE `ai-jail`, and the agent's summary needs Claude
Agent (Plus) with side questions (0.38.0 or later).

### Added

- **Summarize Session**, in the agent panel's options menu: a card with an ordered account of
  the session -- what was asked, the last answer, the files changed, the commands run, what
  failed, the plan and what is still open -- built from the thread with no tokens spent. With
  Claude Agent (Plus), "By the agent" asks the agent for its own summary as a side question,
  which never enters the conversation. Copy it, or open it as a new thread or as a sub-thread
  of this one, with the summary in the composer, unsent (patch 0189).
- The groundwork for translating Zeo's own screens: a `ui_language` setting (a language tag
  such as `pt-BR`; null follows the system's languages, falling back to English) applied
  without a restart, and `en-XA`, a pseudo-locale of accented, lengthened English for
  checking layouts. Nothing is translated yet, so nothing on screen changes; Zed's own
  strings stay English. (0177)
- The Agent Sandbox settings page in Brazilian Portuguese, the first translated screen: with
  `ui_language` set to `pt-BR`, or a system in Portuguese, its switches, notes, lists, limits,
  capabilities and Memory section read in Portuguese ("jail", "sandbox" and "thread" stay as
  they are). (0178)
- The rest of the Agent Sandbox in Brazilian Portuguese: why a start or an entry was refused,
  the Turn Off, Forget and Allow dialogs, the lock's tooltip, Pause/Resume/Stop, the quick
  modal and the MCP notice in the thread. A log line that quotes one of these errors now
  follows the interface language; its field names stay English. (0179)
- The Secrets page, the tasks card and the /btw card in Brazilian Portuguese. The question card,
  the tool cards' menu and the BTW button sit inside Zed's own interface and stay English with
  it. (0180, 0181)
- The Agent Tasks panel and the Epico panel in Brazilian Portuguese. (0182, 0183)
- The devtools panel's notices and voice input in Brazilian Portuguese. (0184, 0185)

### Changed

- **The lock's small modal opens right under the lock**, not in the middle of the window, and
  **turning the jail on there asks once and restarts the agent inside the jail**, instead of
  leaving an amber lock to click again (patch 0188).
- **Stop Generation on a thread's row in the sidebar asks first**, as the agent panel's
  button already did (patch 0186).
- **A paused jail shows "Paused" and Resume only.** The worded Stop beside them repeated the
  lock's own Stop icon (patch 0187).
- **Choosing a model, profile or thinking effort sets the default only with Shift**, now in the
  native agent's profile picker too, which saved every pick as the default. Zed's new
  Ctrl-Enter for "this thread only" makes a plain pick in Zeo, which keeps its Shift gesture
  (patch 0010).
- Five new Zed strings say Zeo: the Bedrock provider's setup notes and two Windows sandbox
  errors (patch 0025).
- Windows builds start a little faster: they no longer load AMD GPU Services
  (`amd_ags_x64.dll`), which Zed used only to word the driver version in crash reports.
  AMD graphics cards work as before (patch 0127).

### Fixed

- Turning the jail off from the lock's small modal asked up to three times for one click
  (patch 0188).

## [0.27.0] — 2026-11-24

Zed `c31063a0` (2026-11-23), as in 0.26.0. The jail changes need USE `ai-jail`; a host name per project needs `sys-apps/ai-jail` 3.5.0-r6, and an older one starts the jail as before.

### Added

- **A Copy button on the `/btw` answer**, beside its close button (patch 0169).
- **A host name of its own for each project's jail.** A jail that hides the host is named `desktop-` and six letters or digits, the same on every start of the project and different across projects, instead of `ai-sandbox` for all. The name is a hash of a secret kept on this machine and the project's path, so it says nothing about the path. ai-jail 3.5.0-r6 gives it to `hostname`, `/etc/hosts`, `/etc/hostname` and, under Hide the Kernel, `uname`; with an older ai-jail the jail keeps `ai-sandbox` (patch 0175).
- **A "Zeo" badge** beside each setting Zeo added to Zed's own pages, and on the link and the title of a page that is Zeo's alone (Panel Button Order, Agent Sandbox, Agent Memory, Secrets), so a setting looked up in Zed's documentation is known to be Zeo's (patches 0172, 0173).
- **Restart Agent on the Agent Sandbox page.** The "Restart the agent to apply." notice now has the button that does it: the project's agents running on older settings restart, and a thread in the middle of a turn asks first (patch 0171).

### Changed

- **The lock of an agent outside the jail opens a small modal** -- this project's jail switch and "Advanced…" for the full page -- instead of the whole Agent Sandbox page. A jail already on keeps opening the page, and a pending change keeps restarting the agent (patch 0174).
- **Writable folders are added with the folder picker only.** The text field is gone from Writable Folders; the picker can only return a folder that exists. Allowed Hosts keep their field (patch 0170).

### Fixed

- **The `/btw` answer is drawn at the thread's text size.** It inherited a larger size and read 8/7 bigger than the same text in the thread (patch 0176).

## [0.26.0] — 2026-11-24

Zed `c31063a0` (2026-11-23), up from `f126950f`. The jail changes need USE `ai-jail` and now `sys-apps/ai-jail` 3.5.0-r5 or later.

### Added

- **Pause the agent without losing anything.** A Pause button sits beside the lock of a running jail. It freezes the jail -- every process keeps its memory and connections -- and Resume goes on where it stopped. The paused label says "Paused" for your pause and "Paused: disk quota" for the disk watchdog's (patch 0165).
- **"Hide the System Config"** on the Agent Sandbox page (`agent_sandbox.minimal_etc`, off by default): under Hide the Host, the jail's `/etc` holds only what its tools need -- accounts, DNS, certificates, time zone, the library loader, the shell's startup -- instead of all of this machine's configuration. `/usr` and `/opt` stay, since the toolchains live there. It needs ai-jail's `--minimal-etc` (3.5.0-r5); a jailed start that asks for it from an older ai-jail is refused and says how to turn it off (patch 0168).

### Changed

- **Stopping asks first.** Stop Generation -- the button, Escape in the composer and Cancel -- and Stop Subagent, on its card and its title bar, ask in a modal before they interrupt; "Keep Going" leaves the work running. The jail's Stop asks too, and names Pause as the way to keep the work (patches 0165, 0166).
- **Archiving a thread with work running asks instead of refusing.** The modal says what still runs (the turn, subagents or background tasks); Archive stops the turn and archives the thread, Keep It leaves both. Work the agent started in the background may keep running until the agent ends it (patch 0167).
- **The "Subagents Awaiting Permission" bar opens the subagent's thread**, where its permission prompt is, instead of only scrolling to the subagent's card (patch 0164).
- A notice upstream added for unconfirmed messages says Zeo, not Zed (patch 0025).

## [0.25.0] — 2026-11-23

Zed `f126950f` (2026-11-22), as in 0.22.x–0.24.0. The jail changes need USE `ai-jail` and `sys-apps/ai-jail` 3.5.0-r4 or later, as in 0.24.0.

### Added

- **Secrets in the settings window** (AI → Agent Configuration → Secrets). Tokens and API keys go to the system keyring, never to `settings.json`. The page lists them by their last three characters only. The value is readable while it is typed and cleared on Save. Each secret has a reference, `secret://SERVICE/ACCOUNT`, which an MCP server reads through azukari (`azukari --env NAME -- <server>`, with `NAME` set to the reference in the server's `env`). Saving the same service and account again replaces the item instead of adding a second one, which azukari would refuse (patch 0162).

### Changed

- **Hide the Disks is on by default.** A cargo build inside a jail measured no cost from it. With an ai-jail that lacks `--overlay-system`, the default is skipped and the jail still starts; a project that turned Hide the Disks on itself is still refused there (patch 0163).
## [0.24.0] — 2026-11-23

Zed `f126950f` (2026-11-22), as in 0.22.x and 0.23.0. The jail changes need USE `ai-jail` and now `sys-apps/ai-jail` 3.5.0-r4 or later.

### Added

- "Hide the Kernel" on the Agent Sandbox page (`agent_sandbox.syscall_view`, off by default): under Hide the Host, `uname` and `sysinfo` are answered by ai-jail instead of the kernel, so `uname -r`, Python's `platform` and `getconf _PHYS_PAGES` report the same kernel version, memory and uptime as the jail's files instead of this machine's. Each of those calls makes a round trip to ai-jail; it needs ai-jail's `--syscall-view` (3.5.0-r4), and a jailed start that asks for it from an older ai-jail is refused and says how to turn it off (patch 0161).
## [0.23.0] — 2026-11-23

Zed `f126950f` (2026-11-22), as in 0.22.x. The jail changes need USE `ai-jail` and now `sys-apps/ai-jail` 3.5.0-r3 or later.

### Added

- "Hide the Disks" on the Agent Sandbox page (`agent_sandbox.overlay_system`, off by default): under Hide the Host, `/usr`, `/etc` and `/opt` reach the jail through read-only overlays, so the jail's mount table names no disk of this machine for them. File walks over those folders get slower; it needs ai-jail's `--overlay-system` (3.5.0-r3), and a jailed start that asks for it from an older ai-jail is refused and says how to turn it off (patch 0160).

### Changed

- **Hide the Host hides more, through ai-jail 3.5.0-r3.** A jailed agent now also reads a kernel version without the distribution suffix, builder or build date, a generic OS name (`ID=linux`), no swap, a boot id of its own, an uptime and boot clock counted from the jail's start, and CPU topology that `lscpu` reads correctly. Hide the Host's note says what stays visible: the writable folders' disk and size, the CPU numbers, `cpuid` and the toolchains' own version strings (patch 0160).
## [0.22.1] — 2026-11-23

Zed `f126950f` (2026-11-22), as in 0.22.0. Needs USE `ai-jail`.

### Fixed

- A jailed agent could still read the names of the machine's encrypted volumes (`/etc/crypttab` is world-readable), its swap and disk sizes, every host CPU through the interrupt and scheduler tables, its NUMA and memory layout, and the kernel's exact build. Every jail now hides these too, Hide the Host on or off. What stays visible: the project's own disk and subvolume names and size (hiding them needs root on the host), the sources of `/usr`, `/etc` and `/opt`, and the kernel version that `uname` reports (patch 0159).

## [0.22.0] — 2026-11-23

Zed `f126950f` (2026-11-22). The jail changes need USE `ai-jail` (on by default on Linux) and now `sys-apps/ai-jail` 3.5.0-r2 or later.

### Changed

- **A jailed agent no longer sees the machine's hardware by default.** "Hide the Host" (`agent_sandbox.mask_host`) is now on: the agent sees only the CPUs and memory its limits allow, its own cgroup and a machine id of its own. It also pins the jail to cores of its own. This hides; it does not isolate. It needs ai-jail's `--mask-host` (3.5.0-r2); with an older ai-jail a jailed start is refused and says how to turn it off (patch 0158).
- "Reserve CPUs" moved from beside the thread's lock to the Agent Sandbox settings page, next to a new "Hide the Host" switch. Beside the lock only "Shares CPUs" remains, when a jail's cores are shared (patch 0158).
- A `>` quote continues when you break the line or paste several lines into it, in the agent composer and in Markdown files; an empty quote line ends one level of the quote, as an empty list item ends a list (patch 0154).

### Added

- A fence of four or more backticks in the composer closes with as many backticks, so a code block can hold ``` (patch 0153).
- Markdown files in the editor get the composer's look: fenced code and quotes read as blocks, text in quotation marks is highlighted, and a typed fence closes itself (patch 0155).
- On the tasks card, "Open Thread at This Task" turns into "Back to the Main Thread" while that task's thread is on screen (patch 0156).
- The jailed thread's "MCP servers not enabled" notice has a Restart Session button beside Open Capabilities, since a choice made there reaches the agent on its next start (patch 0157).

### Fixed

- What the eye ("Watch This Task") shows on the tasks card sits on the agent panel's background, not the editor's (patch 0156).

## [0.21.0] — 2026-11-22

Zed `2f808b3c` (2026-11-21), as in 0.20.0. MCP over ACP needs Claude Agent (Plus) 0.40.0 or later; with an older Plus, MCP servers reach it as before. The jail changes need USE `ai-jail` (on by default on Linux).

### Changed

- **A jail now receives only the MCP servers chosen for it, and none by default — `zeo-lsp` included.** Until 0.20.0 a jailed agent got every MCP server the jail could start, as its command line, secrets included. After upgrading, a jailed project's agent has no MCP servers until you turn them on in its Capabilities (see below), or list them in `agent_sandbox.capabilities.mcp_servers` for every project (patches 0150, 0152).

### Added

- Zeo's MCP servers reach Claude Agent (Plus) over ACP: Zeo runs each server once and answers the agent's requests for it, so nothing of the server — its process, its command line, its keys — is in the agent's process or its jail. Agents that cannot do this get the servers as before. On by default; `agent.mcp_servers_over_acp` turns it off (patches 0148, 0149).
- `zeo-lsp`: Claude Agent (Plus) can ask Zeo's language servers for a file's diagnostics, a symbol's definition, references and hover, and a file's symbols. Read-only, local projects only; `agent.zeo_lsp` turns it off (patch 0151).
- Both settings have rows in the Settings UI: "MCP Servers Over ACP" (`agent.mcp_servers_over_acp`) and "Zeo LSP For Agents" (`agent.zeo_lsp`) (patches 0149, 0151).
- A jail's Capabilities, on the Agent Sandbox settings page: per project, which MCP servers (with `zeo-lsp`) it gets, whether Zeo's skills reach it, and claude.ai connectors. The defaults for every project are `agent_sandbox.capabilities` in `settings.json`; the page shows whether a value is the default or the project's own, and resets it. A change applies to the next thread, with no restart (patch 0152).
- A server whose configuration carries a secret (an API key, a token, a password…) is listed with where the secret sits, never its value, and asks before it is turned on for a jail. It is never handed to a jail as configured: only proxied over ACP, and skipped, with the reason, for an agent that cannot proxy it (patch 0152).
- A jailed thread says once which MCP servers are not enabled for its jail, and why, with an Open Capabilities button that opens the page at that block. It says it again only when that list changes, not on every reopen (patch 0152).

## [0.20.0] — 2026-11-22

Zed `2f808b3c` (2026-11-21), as in 0.19.2. The sandbox changes need USE `ai-jail` (on by default on Linux).

### Added

- The composer shows a vertical scrollbar while a draft is taller than the box (patch 0142).
- The pinned message opens with a short fade and a growing height instead of jumping open; with reduce motion on it opens at once, and closing is always instant (patch 0142).
- A jail can reserve CPUs of its own: `agent_sandbox.limits.reserve_cpus` (global or per project, off by default), or the Pin button beside the thread's sandbox lock, gives it as many cores as its CPU quota, apart from every other reserving jail. When too few cores are free it shares the least-used ones and the lock says "Shares CPUs" (patch 0146).
- Every jail hides the files that name the machine: `/etc/hostname`, `/etc/fstab`, `/etc/machine-id`, `/proc/cmdline`, the network interfaces and the DMI hardware data (patch 0146).
- `agent_sandbox.mask_host` (per project, off by default) also gives the jail a host view sized to its limits: its CPUs and memory only, its own cgroup, a machine id of its own. It needs `sys-apps/ai-jail-3.5.0-r2`, and sandboxes nested inside the jail do not work with it (patch 0146).
- Skills in `~/.agents/skills` and in a project's `.agents/skills` reach Claude Agent (Plus) as plugins, so they are managed from Zeo rather than through Claude Code; in a jail those folders are visible read-only (patches 0146, 0147).
- Claude Agent (Plus) shows Claude's icon in the sidebar and on its threads, instead of a terminal (patch 0145).

### Changed

- The jail limits on the Agent Sandbox settings page are - / + steppers: sizes in their largest unit, CPU in steps of 100 %, processes in steps of 256, one save after you stop clicking (patch 0144).
- The buttons on tool, terminal and edit cards say what they do in each state, the card steps from maximized to minimized instead of round in a ring, and the tasks pill ends in Maximize (patch 0143).
- claude.ai connectors are off inside a jail; a project turns them back on with `agent_sandbox.claude_ai_connectors` (patch 0146).
- With `agent_sandbox.mask_host`, `uptime` inside the jail reports the jail's own age, not the machine's (patch 0146, with `sys-apps/ai-jail-3.5.0-r2`).

### Fixed

- The pinned message's avatar no longer moves when the card expands (patch 0134).
- A sidebar row whose turn ended while one of the agent's tasks still runs shows the background spinner again, instead of an idle icon (patch 0145).
- In a jail, an MCP server whose program the jail cannot see is left out of the session with a notice in the thread, instead of being handed to an agent that cannot start it (patch 0146).

## [0.19.2] — 2026-11-22

Zed `2f808b3c` (2026-11-21), as in 0.19.1.

### Changed

- The agent sandbox ships in every Linux build: USE `ai-jail` is on by default for `app-editors/zeo`, and zeo-bin, the packages and the tarball include it (zeo-bin's USE `ai-jail`, on by default, pulls in `sys-apps/ai-jail`). It turns nothing on by itself: each project's lock does. Windows leaves it out; ai-jail is Linux-only (patches 0057, 0141).
- Without ai-jail installed, the thread's sandbox lock is disabled and its tooltip says what to install, and the Agent Sandbox settings cannot switch the sandbox on (they can still switch it off) (patch 0141).

### Fixed

- Turning the sandbox on or off and restarting the agent from the lock icon no longer fails with "Resource not found": the conversation is carried into the Claude config directory the restarted agent uses, so it continues where it was, and a thread with nothing to continue yet starts a new session (patch 0141).

## [0.19.1] — 2026-11-22

Zed `2f808b3c` (2026-11-21), as in 0.19.0. Only the agent sandbox changes (USE `ai-jail`); the prebuilt builds behave as before.

### Fixed

- Logging in to a jailed agent from Zeo works: the login, which runs outside the jail so the browser can complete it, now writes to the project's own Claude config directory, where the jailed agent reads it. Before, the login went to `~/.claude` and the agent kept answering "Authentication required" (patch 0141).

## [0.19.0] — 2026-11-21

Zed `2f808b3c` (2026-11-21), as in 0.18.0. Every change is the agent sandbox: it needs USE `ai-jail` on `app-editors/zeo`. The prebuilt builds (zeo-bin, the packages, Windows) leave that feature off, so they behave as 0.18.0.

### Added

- Resource limits for the agent sandbox: memory, CPU and processes for the whole jail (by default 8 GB, four CPUs, 4096 processes), set in `agent_sandbox.limits` and per project; `0` turns one off. If the installed ai-jail cannot apply them the agent does not start, and says what to install (patch 0141).
- Each jailed project keeps its own home, `/tmp` and Claude login on disk, under `agent_sandbox.state_root` (`/var/tmp/zeo-jail`), instead of sharing `~/.claude-jailed` (patch 0141). A project logs in once: `CLAUDE_CONFIG_DIR=<its folder>/claude claude`.
- A disk quota for the jail (`agent_sandbox.limits.disk_quota`, off by default): past it the agent is paused, not stopped (its whole jail is frozen), and the thread shows "Paused: disk quota" with Resume and Stop (patch 0141).
- A Stop button beside the sandbox icon ends a jailed agent and everything it started (patch 0141).
- The Agent Sandbox settings page sets the limits per project, picks writable folders with Choose Folder…, shows the project's state folder with its login command, and its generated command carries the limits and the state folder (patch 0141).

### Changed

- Needs `sys-apps/ai-jail-3.5.0-r1` or later when the `ai-jail` USE flag is on: the limits and the state folder are its options.

## [0.18.0] — 2026-11-21

Zed `2f808b3c` (2026-11-21).

### Changed

- The Agent Tasks panel lists only the tasks of the window's project, as the sidebar lists threads. "Delete All Archived" counts and deletes only those; a task whose thread was deleted is no longer listed (patch 0138).
- A collapsed terminal card is one row: the command where the working directory was, and the directory in the command's tooltip. Minimized and expanded cards keep two rows (patch 0139).
- The Welcome page offers "Open Recent File" under Get Started, after "Open Project" (patch 0140).
- The default pin in the agent's mode, model and effort menus is Claude Agent (Plus)'s only, and sits beside the check and, on hover, the star at one size; hovering a row no longer hides the pin and the check. Zed Agent's menus no longer show it (patch 0137).

### Fixed

- A ``` code block keeps its look in a sent message and in the composer after the first message; it used to come and go. A line such as ```` ```text``` ```` no longer opens a block, and no closing fence is inserted in the middle of a dead-key or input-method composition (patch 0107).
- With the Claude Code IDE integration (`/ide` in Zeo's terminal), Claude Code is told again which errors an edit introduced: `getDiagnostics` now answers in the shape the CLI reads, one entry per file, and takes `minSeverity` to leave out milder diagnostics (patch 0002).

## [0.17.1] — 2026-11-21

Zed `0a514d7e` (2026-11-20), unchanged from 0.17.0.

### Changed

- Agent Options no longer shows a Thinking switch for a model that always thinks: there is nothing to choose. When it was the only option, the options button is gone too (patch 0136).

## [0.17.0] — 2026-11-20

Zed `0a514d7e` (2026-11-20): Zed now shows an external agent's authentication status in the agent menu; Zeo's question-placement and terminal toggles sit above it.

### Changed

- The row under the agent composer reads mode, model, effort, then the Agent Options button, beside Send. Effort moved there from the left-hand group, which is otherwise unchanged (patch 0135).
- In Agent Options, Fast mode, Ultracode and Thinking are switches on their own row: a click on the switch or the name flips it, the menu stays open on the new state, and hovering the name shows its description. Thinking no longer opens a second menu (patch 0135).

### Fixed

- The avatar on the card that pins your last message at the top of the conversation is vertically centred (patch 0134).
- Pressing Enter in a field of a question card no longer sends the whole card with the other questions skipped. The card goes out from Submit only, by click or by Tab then Enter; Shift-Enter still breaks a line (patch 0133).

## [0.16.0] — 2026-11-20

Zed `7279c76e` (2026-11-19): `agent-client-protocol` 5.4.0 with schema 1.19, and Zed's reorganised composer options (a fixed Mode/Model row, speed and effort beside Add Context, everything else under a new Agent Options menu).

### Changed

- Zeo's rules for agent options carry over to Zed's new layout: picking a value moves only this thread unless Shift is held, now also in the Agent Options menu's lists; a switch such as Fast mode applies to this session only, whether it is clicked, toggled from the Agent Options menu or with its key; Claude Agent (Plus)'s ToDo option stays in the agent menu and is not repeated under Agent Options (patches 0010, 0059, 0073).

### Removed

- Message times and turn durations on Zed Agent threads and on agents that use ACP v2, added in 0.15.0. Zeo's agent-side additions are for Claude Agent (Plus) and Claude Agent TUI, which keep their times (patch 0131 retired).
- Zeo's own ordering of the composer's agent options (patch 0086 retired): Zed now draws Mode, then Model, whatever order the agent sends, which is what the patch was for, so nothing changes on screen.

## [0.15.0] — 2026-11-19

Same Zed `96362135`.

### Added

- Zeo for Windows (x86-64, unsigned): a portable `.zip` and an installer, built from the same series (patch 0127). The installer installs per user with no elevation, registers `zeo://`, and puts `zeo` on the PATH; Windows SmartScreen asks once ("More info → Run anyway"). The 0.14.0 build is attached to its release.

### Changed

- 76 more strings say Zeo where they name the application you are running: the extension catalogue's "… support is built-in to Zeo!", "restart Zeo", "not compatible with this version of Zeo", Settings descriptions such as "Optimize Zeo's interface…" and "when opening Zeo", and log and error messages. What names Zed Industries' service, plan or models still says Zed (patch 0025; the rules: `docs/STRINGS.md`).
- On Windows, the devtools panel's isolated window opens in Chromium or, failing that, Microsoft Edge, with the element picker's extension loaded; Google Chrome is still never used, since it ignores `--load-extension` (patch 0063).

### Fixed

- The thread's floating Previous and Next stop at a question you answered, as Zed's own navigation does, and its floating Copy shows "Copied!" (patch 0128).
- A collapsed project in the sidebar counts a thread waiting for your answer again (patch 0129).
- History lists an archived thread of a linked worktree under its repository, and a thread with no folder no longer disappears from it (patch 0130).
- Message times and turn durations appear on Zed Agent threads and on agents that use ACP v2, not only on the others (patch 0131).
- A subagent waiting for your permission shows the request inside its card, and opening it full screen goes to its latest entries (patch 0132).

## [0.14.0] — 2026-11-18

Zed `96362135` (2026-11-18): `agent-client-protocol` 5.3.0 with schema 1.18.

### Added

- Settings → Agent Configuration → Ask Questions In Cards (`agent.ask_questions_in_cards`, on by default). Claude Agent (Plus) 0.39.0 and later asks the questions it needs answered through the question card instead of leaving them in its reply; turning this off keeps them in the reply. It applies to threads started or reopened afterwards. Other agents are unaffected (patch 0126).

## [0.13.0] — 2026-11-16

Same Zed `f0fa51bb`. BTW on a queued message needs Claude Agent (Plus) 0.38.0 or later; with an older adapter the button stays hidden.

### Added

- File → Open Recent File… (also `projects: open recent file` in the command palette) lists the files you opened lately, in any window, most recent first, including files outside any project. Each shows the project that holds it, or "No project"; typing filters the list, and a pick opens the file in the current window. Files that no longer exist drop out of the list. The menu's "Open Recent…" is now "Open Recent Project…" (patch 0117).
- zeo-bin carries its own remote server: opening a project over SSH (or in a container) on a Linux x86-64 host that has no Zeo server uploads the one installed beside the editor, so a remote project works with nothing set up on the other side. `ZEO_REMOTE_SERVER` points at another build. The server is built for x86-64-v3; on an older CPU Zeo says so instead of failing silently. The source-built `zeo` package carries none and is unchanged (patch 0124).
- Text in quotation marks — `"…"`, `“…”`, `„…“`, `«…»`, `‹…›`, `「…」`, `『…』`, and `‘…’` after a space — gets a coloured background in the composer and in the sent message, marks included. Apostrophes (`don't`, `d'água`), quotes inside code and an inch mark like `6'2"` stay plain. Only the look changes; the agent receives the same text (patch 0122).
- Thread lists belong to a project or are global, as pins do. With a project in front, its lists come first under "This Project", then the global ones under "Global"; another project's lists stay hidden until that project is in front. "New List" makes a list of the project in front and "New Global List" a global one; a list's menu has "Make Global" and "Move to This Project", and "Move to List" offers only the thread's project's lists and the global ones. Lists you already had stay global (patch 0123).
- Tool, terminal and edit cards have three states — collapsed (one line, cut with `…`), minimized (the whole command or title) and maximized (with the output, diff or input) — and the card's chevron steps through them. Each kind starts the way you choose under Terminal Cards, Tool Cards and Edit Cards in the agent menu, or in Settings (`agent.terminal_card_default`, `agent.tool_card_default`, `agent.edit_card_default`); until you choose, each keeps the look it had (patch 0125).
- Each question of the question card has Clear while it has an answer, taking it — and its "Other" box — back to unanswered (patch 0119).
- A queued message has BTW beside Steer: it leaves the queue and is asked on the side, answered in the "By the way" card and kept out of the conversation. A message with a mention or an image keeps it disabled, and the tooltip says why (patch 0121).

### Changed

- The agent menu's "Terminals Minimized by Default" is replaced by the Terminal Cards, Tool Cards and Edit Cards submenus; a terminal set to Maximized there is the old "expanded" (patch 0125).
- The plan card's minimize button sits on the right, just before its close button, as the other cards have it (patch 0118).
- "Open Thread at This Task" is offered only for a subagent running in the background that has a thread or output, in the tasks card and in the Agent Tasks panel (patch 0120).
- The pinned message keeps the card's own background; only the text area inside it is dark (patch 0109).

### Fixed

- A sent message keeps the code-block and quote look the composer gave it (patch 0107).
- In the native agent's model menu, hovering the default model no longer hides its pin: the pin and the check stay beside the star (patch 0010).
- Turning the agent sandbox on no longer leaves the lock looking closed while the agent still runs outside it: the lock shows the change as pending, in the warning colour, and a click restarts the agent inside the sandbox, resuming the thread; with a turn running it asks first (patch 0057).

## [0.12.0] — 2026-11-15

Same Zed `f0fa51bb`. The agent features below need Claude Agent (Plus) 0.38.0 or later; with an older adapter they stay hidden and Zeo behaves as before.

### Added

- Fork from any turn: every finished turn's controls have a fork button that opens a sub-thread carrying the conversation up to that turn (patch 0112).
- Rewind to a turn: "Rewind to Here", beside the fork button, asks whether to rewind the conversation only or the files too, then opens the rewound conversation as a sub-thread and keeps the original (patch 0113).
- A click on the context ring opens a "Context Usage" card above the composer: how full the context window is, a bar split by category and one row per category. "View Report" opens the full breakdown — tools, MCP servers, memory files, skills, subagents — as a Markdown document with its preview beside it. The hover tooltip is unchanged (patch 0114).
- `/btw <question>` asks the agent a side question at once, even while a turn runs. The answer shows in a card above the composer that you can close, and never enters the conversation, so the agent does not see it on the next turn (patch 0115).
- Steer now works with Claude Agent (Plus): the queue's Steer button and `Ctrl-Alt-S` send the queued message into the running turn without stopping it, and the message joins the thread where the agent took it. If the turn already ended, or the steer fails, the message goes back to its place in the queue (patch 0116).
- A status bar button that opens the remote projects dialog, hidden with `status_bar.remote_projects_button` (patch 0110).
- The order of the status bar's panel buttons can be set in Settings → Status Bar → Panel Button Order (patch 0111).

### Changed

- The pinned user message, when expanded, scrolls with a visible scrollbar; its expand/collapse toggle shows only when the minimized line hides something, and it sits on the panel's background (patch 0109).

## [0.11.0] — 2026-11-14

Zed `f0fa51bb` (2026-11-14): `agent-client-protocol` 5.2.0 with schema 1.17, and Zed 1.30.0.

### Added

- Code blocks and quotes in the agent composer look like blocks: every line of a ``` fenced block and of a `>` quote gets a background and a stripe on its left edge. Typing ``` on a line of its own closes the block below and leaves the cursor where the language name goes; one undo takes the closing fence back (patch 0107).

### Fixed

- On an agent panel wider than the conversation's column (`agent.max_content_width`, 850 px by default), the pinned user message, the question card and its bar, the tasks card -- floating, previewing or docked at the bottom -- and the floating navigation controls no longer span the whole panel: they keep to the same centred column as the messages and the composer (patch 0108).

## [0.10.3] — 2026-11-13

A correction to the project pins, from the operator's session on 0.10.2. Same Zed snapshot (`f0d896f2`).

### Fixed

- With two projects in a window, a project that is not the active one no longer lists its pinned threads among its ordinary rows: its group shows only its unpinned threads, and its pins come back, in the "Pinned" section, when you switch to it. In 0.10.1 and 0.10.2 they reappeared as rows of that project's group (patch 0106).

## [0.10.2] — 2026-11-13

Two corrections from the operator's session on 0.10.1. Same Zed snapshot (`f0d896f2`).

### Fixed

- The tasks card no longer covers the pinned message at the top of a thread: it sits below it, and moves down when the message is expanded (patch 0104).

### Changed

- In an agent message's menu, "Sub-thread with context" is now "Fork to a sub-thread" and "Clean sub-thread" is now "Open to a new sub-thread". They do what they did (patch 0105).

## [0.10.1] — 2026-11-13

A correction to 0.10.0's project pins, from the operator's first session on it. Same Zed snapshot (`f0d896f2`).

### Changed

- Pinning a thread now pins it to its project: the pin button on a row, the keyboard action and "Pin Thread" all do. The other scope is one entry away in the thread's menu, "Pin Globally", and a pinned thread can change scope there without being unpinned ("Pin Globally" or "Pin to Project") (patch 0103).
- The active project's pins have a section of their own, "Pinned", after the project groups, and the pins of every project follow it under "Pinned Globally". Each section collapses on its own. In 0.10.0 a project pin only moved to the top of its group. A thread pinned to a project that is not the active one stays a row of that project's group until you switch to it (patch 0103).
- Threads pinned before 0.10.0, and with "Pin Thread" on 0.10.0, are global pins and stay where they were, now under "Pinned Globally".

## [0.10.0] — 2026-11-13

Wave 3 of the Zeo next proposal. Same Zed snapshot as 0.9.1_p20261110 (`f0d896f2`: ACP 5.1.0, Claude Fable 5.2 in the native Anthropic provider).

### Added

- Message times. Each of your messages shows when you sent it, and each finished turn shows, under its last reply, when it ended and how long it took ("09:16 · 1m 30s"). Hover for the full date. Always on, whatever `show_turn_stats` says. Times come from Claude Agent (Plus) 0.37.0 or later, also for threads reopened from history; with another agent they show for live turns only (patch 0087).
- The context ring's tooltip says what its quota rows are: "Refreshing…" while they are being read, "Updated at 09:16:05" once they arrive, or "Refreshes when the turn ends" while a turn runs. A click on the ring refreshes them at once, for a pointer that cannot hover (patch 0089).
- The tasks card can move to the bottom of the conversation: the "v" in its header turns it into a full-width bar above the message editor, as the question card's is, and "^" brings it back. The bar takes its own space instead of covering the conversation (patch 0092).
- A thread can carry a description, a line saying what it is for: "Edit Description…" in the agent menu and in the thread's menu in the sidebar. It shows as an ⓘ beside the thread's title, in the agent panel and in the sidebar, with the text in its tooltip (patch 0096).
- The tasks card's eye previews the task: what it printed, kept current while it runs, in a block that scrolls, and the card widens to read it. The chevron keeps the details (tokens, tools, summary). A watched task still notifies when it ends (patch 0094).
- Agent Tasks panel rows carry the card's buttons: ↑ opens the thread at the task, ↓ sends a foreground task to the background, and the eye watches a running task and previews it in a pane under the list (patch 0095).
- The Agent Tasks panel lists its tasks in pages: 10 per page by default, with ‹ and › and "11–20 of 134" under the list, and a menu for 25, 50 or 100 per page, remembered. A filter change returns to the first page (patch 0093).
- "Terminals Minimized by Default" in the agent menu, under Conversation: inline terminals start collapsed, so a long run of commands takes less of the scroll. It sets Zed's `agent.expand_terminal_card`; terminals already on screen keep their state (patch 0090).
- The About window titles Zeo's stage, "Zeo (αlpha)", shows the packaged Zed commit on the Zed row ("1.29.0+f0d896f"), and links to the Zeo and Zed repositories on GitHub (patch 0091; the ebuild passes the commit as `ZEO_UPSTREAM_COMMIT`).
- Task tags. A background shell task in the tasks card carries a chip saying what it is for: CI (`gh run watch`, `act`), Test (`cargo test`, `npm test`, `pytest`…), Build (`cargo build`, `make`, `emerge`…) or Watch (`--watch`, `watchexec`…), beside its Foreground/Background chip. Claude Agent (Plus) 0.37.0 or later reads the command and sends only the tag, so the command itself never reaches Zeo; a task it cannot classify gets no chip (patch 0097).
- "Install CLI" on Linux links `~/.local/bin/zeo` to the command shipped beside the editor, with no root, instead of a prompt saying the CLI should already be installed. A file already there is left alone unless it is that same link (patch 0098).
- The context ring carries the 5-hour limit as a thin outer arc, in the warning colour when the agent flags it, so it shows without a hover. It appears only when the agent reports that window: a plan whose usage report has no 5-hour window keeps the ring as it was (patch 0099).
- "Follow Log" on a running task's row in the Agent Tasks panel opens its log in a tab of the panel. The list stays the first tab, "Tasks"; one tab per task, with an X. The log keeps to its end as lines arrive, pauses when you scroll up to read, and "Follow" resumes; when the task ends the tab says so and stops reading. It reads only what is new each second with Claude Agent (Plus) 0.37.0 or later, and keeps the last 10,000 lines (patch 0100).
- An expanded shell row in the tasks card keeps its last line of output once the task ends — "Finished release", "2 tests failed" — where before everything under its details went away. A subagent row on the subagents protocol shows what the subagent last said or ran (patch 0101).
- The message you sent stays pinned at the top of the thread, minimized to its first line, while the reply scrolls under it. Scrolling back into an earlier turn pins that turn's message; it hides while the message itself is on screen. A click goes to the message; the chevron shows it whole (patch 0102).
- A thread can be pinned to its project: "Pin to Project" in the thread's menu in the sidebar, above "Pin Thread". A project pin stays at the top of its project's group; the Pinned section keeps the threads pinned for every project. "Unpin Thread" undoes either, and both survive a restart (patch 0103).

### Fixed

- "Install CLI" no longer shows in the main menu once the `zeo` command is reachable: on the PATH, as a package installs it at `/usr/bin/zeo`, or in `~/.local/bin`, including a symlink you made yourself. It goes from the menu as soon as it installs (patch 0098).
- In a background task's thread, the tasks card no longer covers the Stop Subagent and Minimize Subagent buttons; it now starts below that thread's titlebar (patch 0088).
- Hovering the context ring refreshes the 5-hour and Weekly rows every second instead of every five, so they no longer look late (patch 0089).
- A reopened thread's context ring shows how much of the context the thread had used, instead of an empty circle until the next message. The fix is in Claude Agent (Plus) 0.37.0.

## [0.9.1] — 2026-11-09

Fixes to Wave 2, from the operator's first session on 0.9.0. Same Zed snapshot as
0.9.0_p20261109 (`483b746b`).

### Fixed

- The composer's selectors are back in the agent's order, Mode first: Zed `483b746b` had reversed the row, so Claude Agent's Mode sat last, beside Send (patch 0086).
- The tasks card hides once its last row is removed, instead of staying on screen empty. Minimized with nothing running, it no longer shows a spinning "0": it counts what it holds under a still icon. A running subagent thread now counts as running (patch 0080).
- The question card's minimize button sits inside the card, in its header after "Waiting for input", instead of over the card's corner, outside its border (patch 0082).

## [0.9.0] — 2026-11-09

Wave 2 of the Zeo next proposal: cards you can trust. Same Zed snapshot as 0.8.0_p20261108
(`d2a4fb6d`). Claude Agent (Plus) 0.36.0 and zeo-systray 0.5.0 are the companion releases.

### Added

- Pause and Resume auto-scroll, a toggle among the conversation's floating controls. Paused, the view stays where you are even at the bottom, and a "N new" label counts what arrived since. Resume jumps to the end and follows again. Per thread (patch 0078).
- The pending question card minimizes to one line above the composer — "Question pending · 2 questions" — and comes back with its chevron, or with `agent: toggle question card` from the keyboard. It opens again by itself once nothing is pending, so the next question never arrives hidden (patch 0082).
- The tasks card: an "×" removes a finished row, or one whose state is Unknown, and "Clear finished" in its header removes them all. Running rows keep Stop. Only the card forgets them; the Agent Tasks panel keeps every record (patch 0080).
- `"agent": { "tasks_card": { "start_minimized": true } }` starts the tasks card as its pill. Default `false`, today's open card (patch 0083).

### Changed

- The microphone moved to the end of the composer's left-hand group, next to Add Context, Preview, Follow, Fast and Thinking, instead of sitting beside Send (patch 0085).
- The Pinned section remembers whether you collapsed it, across restarts (patch 0077).
- The five-hour quota bar reads "5-hour limit", as `claude` and plus's `/usage` call it, instead of "Session (5h)" (patch 0074).
- Copying your own message shows the green check and "Copied!" for two seconds, like every other copy button in the panel (patch 0075).
- The tasks card and the expanded plan always draw their scrollbar when the list is longer than the card, instead of scrolling with no sign that there is more (patches 0080, 0081).

### Fixed

- A foreground task still reported running when its turn ends — cancelled, finished or failed — ends as interrupted, instead of staying "running" in the tasks card, the Agent Tasks panel and the tray until the session closed. A task moved to the background is left running (patch 0079).
- With USE `browser-extension`, the browser sidebar's Stop is answered only once the turn actually stopped; a cancel the agent refuses now says so instead of reading as done (patch 0084).
- An agent that reports its tasks over ACP v2 now fills the tasks card and the sidebar's Background status too; only v1 updates were read (patch 0076).

## [0.8.0] — 2026-11-03

Zeo sees the subagents an agent starts: they appear in the tasks card, the Agent Tasks panel and
Zed's own subagent surfaces the moment the agent announces them, each one stoppable on its own.
`claude` running in a terminal now follows your editor selection, the agent menu gains a "ToDo"
switch, and the Epic Stories panel follows the plugin's rename to Epico. Same Zed snapshot as
0.7.1 (`a4b39c38`). zeo-browser 0.2.0 is the companion release: it shows a thread's subagents,
and 0.1.x drops a sidebar snapshot that carries them.

### Added

- `claude` running in a terminal now sees your editor selection as you make it, so "this function" means what you selected. Switching to a terminal or panel keeps it; an editor with no file clears it (patch 0002).
- "Mention Selection in Claude Code" (editor context menu, command palette, `ctrl-alt-shift-m`, `cmd-alt-shift-m` on macOS) puts the selected lines into `claude`'s prompt as `@file#L1-3`. With no `claude` connected to the workspace it says so. Hidden when AI is disabled (patch 0002).
- Subagents an agent reports through ACP now appear in Zeo's tasks card, the moment the agent announces them: one row per subagent, labelled with its title, showing Running, Waiting (it needs you), Done, Failed, Canceled or Unknown. A subagent that was replayed when a thread loaded reads Unknown and offers no Stop (patch 0034).
- Stop on a subagent's row cancels that subagent only; the parent thread and its other subagents keep running. When the agent does not allow it, Stop is disabled and says why; a cancel that fails says so on the row. Open shows the subagent's own thread (patch 0071).
- The Agent Tasks panel lists live subagents under their parent thread and keeps them in its history, so they are still listed after a restart and can be archived and deleted like any task. Opening a subagent the parent's conversation no longer holds opens the parent at its card, with a notice. The task history gains a column, `child_session_id` (migration step 7); existing records are unchanged (patch 0071).
- A subagent that needs you reads "Waiting for you" on its tasks-card row and in the Agent Tasks panel, where both used to say Running. Nothing new is stored: the history still records it as running until it ends (patch 0071).
- An agent's task feed can now name the subagent an entry describes (`childSessionId`, task contract version 3). When the same subagent arrives through the feed and through ACP, the two become one row, matched by the subagent's session and never by the title, so two subagents with the same title stay two rows; a malformed value is ignored (patch 0056).
- zeo-systray is told once when a subagent ends out of view, like any task. A reopened thread whose subagents had already finished announces nothing (patch 0038).
- Zed's own subagent surfaces cover ACP subagents: a subagent waiting for you reads "Waiting for you" and keeps its Stop, the bar listing subagents awaiting a permission includes them, and a subagent the parent never wrote to still gets its card, exactly one. The agent sidebar shows a thread as Background while one of its subagents runs and as waiting while one needs you, and refusing to archive it now says why: "This thread has running subagents", or "This thread has running tasks" (patch 0072).
- With USE `browser-extension`, the browser sidebar's thread snapshot lists the thread's subagents with their status; zeo-browser 0.2.0 shows them, while 0.1.x drops a snapshot that carries them (patch 0058).
- `"feature_flags": { "acp-beta": "off" }` in your settings now turns the experimental ACP path off, in any build, from the next connection on; Zeo then speaks ACP v1 and offers no subagents. It stays on by default (patch 0001).

- The agent menu (the "…" button at the top of the agent panel) has a "ToDo" switch under Current Thread: it turns the agent's todo list on or off for this thread, and works before the first message too. It replaces the "Plan updates" switch that sat beside the model picker (patch 0073).

### Changed

- The Epic Stories panel follows the plugin's rename to Epico: it reads `.epico/` and offers "Open EPICO.md", is titled "Epico Stories", and still reads `.epic/` in a project the plugin has not moved yet. Keyboard shortcuts and the panel's dock position are kept (patch 0066).
- Opening a subagent goes through its parent thread, since a subagent is not a thread of its own in the sidebar (patch 0041).
- Test helpers only: the Agent Tasks panel's test task carries the new subagent field (patch 0053).

### Fixed

- Closing a `claude` diff tab without choosing Keep or Reject no longer tells `claude` you rejected the change; it keeps the edit unsaved, as with VS Code. An open diff also no longer holds back the other messages on that connection (patch 0002).

## [0.7.1] — 2026-11-01

Zeo moves to the Zed 1.28.0 snapshot (`a4b39c38`). Every Zeo feature is carried over unchanged;
what is new comes from Zed itself.

### Changed

- Agent checkpoints are gone, as in Zed 1.28.0: a message you sent to Zed's own agent no longer
  offers "Restore Checkpoint". Zeo's message copy button and composer history never used them and
  behave as before (patches 0014, 0044).
- Zed's own agent now reports its subagents the way ACP subagents are reported, and a message
  passed between a thread and its subagents is drawn as a linked card. Zeo's tasks card, Agent
  Tasks panel and slash-command run button work as before next to them (patches 0029, 0034, 0045,
  0056).
- Zed's own agent compacts a long conversation more reliably: again later in the same turn when
  needed, and with the summary placed before a prompt that was not answered yet.
- The agent protocol library moves to agent-client-protocol 3.6.0. Claude Agent (Plus) keeps
  working unchanged (patch 0001).

### Security

- Two vulnerable libraries bundled in the editor are updated by Zed 1.28.0: zip 0.6.6 (GHSA-8hxf-qr8p-62x4,
  GHSA-m665-v7pm-7grj, RUSTSEC-2026-0367, -0368, -0369) and zstd-safe 5.0.2 (nine RUSTSEC-2026
  advisories). Known advisories in the shipped dependency set drop from 48 to 43.

## [0.7.0] — 2026-10-25

Zeo learns to organize and branch threads: tags with a `#tag` filter, thread lists in a third
sidebar view, sub-threads opened from a selection in an agent's reply, and Send to Parent to
bring a sub-thread's answer back, with sub-threads listed in the Agent Tasks panel and the tasks
card. Built on the same Zed snapshot as 0.6.1. No `zeo-bin` 0.6.1 was built, so `zeo-bin` 0.7.0
also carries 0.6.1's changes.

### Added

- Thread tags. Right-click a thread in the agent sidebar, or in its Pinned section, and choose "Tags…" (right after "Pin Thread"). A picker lists every tag you already use, with this thread's own tags checked: type to narrow it, press Enter to add or remove the selected tag, or pick "Add tag “…”" for a new one. The picker stays open so you can set several tags in one go, keeps the tag you just confirmed selected, and closes on Escape. A leading `#` in what you type is ignored. A tag is 1 to 32 characters with no space, `#` or `,`; tags are case-insensitive and keep the spelling first used (patch 0068).
- Tag chips on thread rows: up to three tags in small labeled chips after the title, then "+N" for the rest; hovering them lists every tag. A long title ends in an ellipsis so the chips stay visible. Chips update in every window and survive a restart (patch 0068).
- The `#tag` filter. Type `#php` in the sidebar's search box to see only the threads tagged php, across every project and in the Pinned section; `#php login` also requires the title, worktree name or project label to match "login", as plain search always has; several `#` terms must all match. A project shows only when one of its threads matches. A `#` term hides terminal and draft rows, and like any search text it turns off dragging. Hidden threads keep their unread mark and their place in the thread switcher. The same `#tag` filter works in the History view, under All or Archived. A `#` term that is not a valid tag is searched as plain text, so a title such as "Fix #123" is found by typing `123` (patch 0068).
- Thread lists, a third sidebar view beside the thread list and History. The new "Thread Lists" button in the sidebar footer, next to the History clock, opens it (also bindable as `agents_sidebar: toggle thread lists`); it is remembered across restarts. Each list is a collapsible group showing its thread count, and each row shows the thread's title and project. Click a row to open the thread where it lives — in this window, in the window that has its project, or by opening the project here — and the Lists view stays open. Archived threads and drafts are hidden without leaving their list. The thread list itself is never rearranged by lists (patch 0069).
- "Move to List" in a thread's context menu, after "Tags…": file a thread into a list (a thread is in at most one), take it out with "Remove from List", or choose "New List…" to name a new list and file the thread into it in one go (patch 0069).
- Lists are managed inside the Lists view: "New List" creates one; right-click a list's header to rename it, delete it (its threads simply leave the list) or move it up or down. A list name is 1 to 64 characters and unique ignoring case; a refused name is explained under the field, and Escape cancels (patch 0069).
- Sub-threads from a selection. Select text in an agent's reply and right-click it: "Clean sub-thread" opens a new thread with the selection quoted in its message box, unsent, and nothing else from the conversation; "Sub-thread with context" opens a new thread that continues from the parent's conversation, with the same quote ready to send. Neither entry appears without a selection, on a thinking block or inside a subagent's view, and "Sub-thread with context" appears only when the agent supports forking a session (Claude Agent (Plus) does; it uses ACP `session/fork`, which is still unstable). A sub-thread with context keeps the parent's mode and model. A sub-thread shows "Sub-thread of: <parent>" at the top — click the title to go back to the parent — and the one with context says how much it inherited. Its row in the sidebar carries a "↳" marker whose tooltip names the parent. A sub-thread with context that was never used cannot be reopened after a restart, and says so instead of showing a load error (patch 0070).
- Send to Parent. A sub-thread's message box gets a "Send to Parent" menu with two choices. "Send Last Reply" puts the sub-thread's last reply, under a line naming the sub-thread (`From sub-thread "<title>":`), at the end of the parent thread's message box — after anything you had typed there, and unsent, so you review it before sending. "Summarize and Send" first asks the sub-thread for a summary, as a visible message, and puts that summary in the parent the same way once its reply ends; if that reply is stopped, refused or fails, nothing is inserted and the sub-thread says so. A parent that is not open is opened first. A choice is disabled, with the reason on hover, while a reply is running, while a summary or a delivery is under way, or when the parent thread was deleted. A very long reply is cut at 200,000 characters with a note of how much was left out (patch 0071).
- Sub-threads in the Agent Tasks panel and the tasks card. Each sub-thread is listed under its parent thread with a "Sub-thread" chip, Running while it replies and Idle otherwise, with no Stop and no log; clicking it opens the sub-thread, or says the thread no longer exists. Sub-thread items are kept in the task history and are archived and deleted like the agent's tasks; a deleted one stays deleted after a restart. The task history gains two columns, `origin` and `deleted` (migration steps 5 and 6) (patch 0071).

### Changed

- With USE `devtools-panel`, patch 0063 now builds on 0068: the thread-row badge it added moves into 0068, which lets a row carry several badges, and the "Devtools threads only" view combines with a `#tag` filter.
- With USE `devtools-panel`, patch 0063 also fills its devtools flag in the Lists view's rows of 0069, so the badge shows there too.

## [0.6.1] — 2026-10-21

Zeo moves to a newer Zed snapshot and follows three of its behaviour changes: reopening a thread no
longer applies settings defaults, a thread still being confirmed cannot be archived, and connections
try the newer agent protocol first.

### Changed

- Reopening a thread restores the options it recorded and nothing else. An option the thread never recorded keeps the agent's own value instead of the default from your settings, as in Zed. Settings defaults still apply to new threads (patches 0036, 0059).
- A thread whose background tasks are still running, or whose state Zeo has not confirmed yet after a reopen, cannot be archived with the archive action, and its archive button is hidden. The thread's context menu still offers "Archive Thread", as Zed does for a running thread (patch 0029).
- Connecting to an agent now tries ACP v2 first and falls back to v1. Claude Agent (Plus) answers v1, so it keeps working, but each connection briefly starts a second adapter process. Under `ai-jail` the v2 attempt runs inside the jail like the v1 one: in the jail's working directory, with its cleared environment, never through your login shell (patches 0001, 0057).
- The browser extension's channel reports a thread waiting for that confirmation as `unconfirmed` and accepts a message sent from the browser, as the composer does. zeo-browser 0.1.0 does not know that state yet and ignores updates that carry it (patch 0058).

## [0.6.0] — 2026-10-19

Zeo learns to listen and to plan: voice input dictates into the agent composer, transcribed
on this machine, and a read-only Epic Stories panel follows a project's `.epic/` stories
live. The agent sidebar can be reordered by dragging, and a devtools panel puts your web
app and a chat with the agent side by side, on a devtools thread of the project.

### Added

- A devtools panel for your web app, under USE `devtools-panel` (on by default; it needs `browser-extension`). With the `zeo-devtools` Vite plugin, `vite dev` also serves a panel page: your app on the left, a chat with the agent on the right, on its own port of the same host. The chat is a thread in Zeo — a devtools thread of that project — so you can open it in Zeo's thread list and write to it from the editor too. The panel sees only its project's devtools threads, never your other threads, and works only while the project is open in Zeo: close the project and the panel's chat is disabled until you open it again. A devtools thread is kept once it has its first message; an empty one is gone after a restart (patch 0063).
- `devtools: start` runs the project's dev server in a terminal: its `dev` script with the package manager its lockfile or `packageManager` names, or `devtools.dev_command` from `.zed/settings.json` when the project is trusted. Running it again shows that terminal instead of starting a second server, and `devtools: stop` closes it. A server Zeo started stops when the window that started it closes, and when Zeo quits. If the server has not connected to Zeo after 60 seconds, Zeo says so (patch 0063).
- `devtools: open in browser` starts the project's dev server when it is not running yet, creates a new devtools thread and opens the panel on it. By default the panel opens in a Chromium window with a profile of its own, so it keeps its logins apart from your everyday browser; set `"devtools": { "browser": "system" }` in your user settings to use your default browser instead, or run `devtools: open in browser isolated` / `devtools: open in browser system` for one time. Without Chromium installed, the panel opens in your default browser and Zeo tells you why. `devtools.browser_extension_path` loads an unpacked extension into that Chromium window. Both browser settings are read from your user settings file only (patch 0063).
- A globe badge on devtools threads in the thread list, and a "Devtools threads only" toggle beside the search box that lists just those, together with the search text and the pinned section (patch 0063).
- Drag to reorder the agent sidebar. Drag a project's header onto another project to move it there; that order is kept per window and after a restart, and "Move Up"/"Move Down" in the header menu still work. Drag a thread onto another thread of the same project to put it there: the project switches to a manual order that new messages no longer reshuffle, new threads show above the arranged ones, and "Sort by Recent" in the project's menu returns it to most-recent-first. Drag a pinned thread to reorder the Pinned section. Thread and pinned orders are the same in every window and survive a restart. Threads and pins cannot be dragged while the thread list is filtered — by search text, or by "Devtools threads only" — since only part of the list is on screen; projects still can (patch 0065; with USE `devtools-panel`, patch 0063 adds the devtools-only half of that rule, so the two ship together).
- An Epic Stories panel, under USE `epic` (on by default; it needs `claude-agent-acp-plus`). In a project planned with the epic plugin, it lists every story in `.epic/stories/` with its number, name, status and task progress — "12/20 (+2 deferred)" — and, under a collapsed "Archived (N)" header, the archived ones; a spike shows its verdict and a superseded story the story that replaced it. Hover a row for its title, press Enter or click to open its `story.md`, or use "Open EPIC.md" for the index. The panel reads the story files themselves, so it is never as stale as `EPIC.md` can be, and it follows them live as they change; if live updates cannot start, it says so and its Refresh button still works. It is read-only: it writes nothing in `.epic/` and runs nothing. Its dock button shows only when a project has an `.epic/` directory, and `epic panel: toggle focus` opens it from the keyboard (patch 0066).
- Voice input in the agent composer, under USE `voice` (on by default; it needs `claude-agent-acp-plus`). A microphone button beside Send records you, and whisper.cpp turns the speech into text on this machine. The text lands in the composer unsent, so you can read and fix it before you send it. The button shows the time while it records and a spinner while it transcribes. One recording runs at a time; another thread's button says "Voice input is busy in another thread" (patch 0067).
- Ctrl-Alt-V (Cmd-Alt-V on macOS) records from the keyboard, in every default keymap, vim's included. A tap starts recording and the next tap stops it. Hold the keys instead, and it records until you let go (push-to-talk). Escape cancels a recording, or first closes a completion menu if one is open (patch 0067).
- The speech model is downloaded only when you agree. The first time, a strip above the composer says "Voice input needs the speech model base (148 MB) from huggingface.co. Download it?", with Not now and Download, and nothing is recorded until the model is there. The file comes from a pinned commit of `ggerganov/whisper.cpp` on Hugging Face. The strip shows the progress in percent and a Cancel button, and the file is kept only if its size and SHA-256 match the pinned ones. `voice_input.model` picks `base` (the default), `tiny` (78 MB) or `small` (488 MB); `voice_input.language` is `auto` or a lowercase two-letter code such as `en`. With USE `voice` the ebuild also pulls in the new package `app-accessibility/whisper-models`, which installs `base` into `/usr/share/whisper-models/`. Zeo uses that copy first, so nothing is downloaded (patch 0067).
- A remote speech-to-text service, off by default (`voice_input.remote.enabled: false`). In local mode Zeo opens no connection, and the model download, after you agree to it, is its only network use. To send recordings to an OpenAI-compatible transcription endpoint instead, turn `voice_input.remote.enabled` on and set `voice_input.remote.url` (https, or plain http to a loopback host). The API key is read from the environment variable named by `voice_input.remote.api_key_env` (`ZEO_VOICE_API_KEY` by default). It is never stored in settings or logged. The microphone's tooltip names the host the audio goes to, and neither mode falls back to the other (patch 0067).
- `"voice_input": { "enabled": false }` hides the button and unbinds the shortcut. To build Zeo without voice input at all, with no button, no whisper.cpp and no model package, use USE `-voice` (patch 0067).

### Changed

- The `app-editors/zeo` ebuild builds whisper.cpp for the CPU your `CFLAGS` `-march` names, not for the machine it builds on: it turns off `GGML_NATIVE` and ggml's own x86 instruction-set switches.
- The prebuilt release is built for x86-64-v3, as before. Its AppImage launcher now refuses to start on a CPU without x86-64-v3 instead of crashing, and names the CPU flags that are missing.

## [0.5.1] — 2026-10-18

### Fixed

- Open Log no longer crashes Zeo when a task's output is larger than 1 MiB and holds multibyte characters, such as accented letters or `�` (patch 0056).

### Security

- A malicious extension could crash Zeo or corrupt the memory of its WebAssembly sandbox, and an attacker on your network path could weaken the key exchange of Zeo's HTTPS connections. Zeo now builds with wasmtime 48.0.6 and rustls 0.23.46, which fix RUSTSEC-2026-0314, RUSTSEC-2026-0325, RUSTSEC-2026-0359, RUSTSEC-2026-0363 and RUSTSEC-2026-0364 (wasmtime) and RUSTSEC-2026-0349 (rustls), together with twenty more advisories in the same crates that do not affect Zeo on Linux. Upstream Zed still ships the old versions (patch 0064).

## [0.5.0] — 2026-10-14

Agents get a sandbox and a browser: Claude Agent (Plus) and TUI can run inside ai-jail,
and a browser extension shows and drives the same agent thread from a sidebar. The tasks
card shows a background shell's output, the Agent Tasks panel gets filters, selection and
a keyboard, and switches such as Fast mode now last for their session only.

### Added

- An X at the right end of the Agent Tasks panel's new top toolbar closes the panel, the way you close an editor or terminal tab. When you reopen it, the toggles, the filter text and the selection are as you left them. Rows still have no close button of their own (patch 0053).
- A vertical scrollbar on the Agent Tasks list, shown while the list is longer than the panel. Drag its thumb, or click its track to jump there (patch 0053).
- A "Filter tasks…" box on the Agent Tasks toolbar. Type part of a task's label, description or thread title to list only the matching rows, on top of the Active/Finished/Failed/Archived toggles. Case does not matter. Escape clears it, and with no match the panel says "No tasks match the filter" (patch 0053).
- Select several rows of the Agent Tasks panel:
  - Ctrl-click (Cmd-click on macOS) adds or removes one row.
  - Shift-click selects a range.
  - With the keyboard, Tab to a row and press Shift-Space.
  - A plain click still opens the task's thread and clears the selection. Escape clears it too.
  - While rows are selected, a bar under the toggles shows how many, with Clear Selection and Archive Selected. Archive Selected archives every selected task that has ended, in one go; a running task stays selected and is not archived (patch 0053).
- Delete Selected on that bar while the Archived filter is on. It asks "Delete N task records?", counting only the selected archived records, and deletes just those; the threads are not affected, and the rest of the selection stays selected. Deleting one record, and Delete All Archived, work as before (patch 0053).
- A Run button beside the "New Thread with This Command" button on a code block that holds one slash command. It opens a new thread with the same agent and sends that block's command right away, so a recommended command takes one click instead of a click and Enter. The other button still only fills in the new thread's message box (patch 0054).
- A "Skipped" line where an agent's question was, when you decline it: "Skipped" and the question, in muted text on one line, so you can still see later why the agent went on without your answer (patch 0055).
- A row of the tasks card can be expanded with the arrow at its left. It shows what the task is running and, for a shell running in the background, its last output lines, updated as they come. Needs claude-agent-acp-plus 0.26.0 or later (patch 0056).
- Open Log on a shell task, in the tasks card and in the Agent Tasks panel, saves what the task printed and opens it in a read-only tab. The log is kept in Zeo's data directory, readable only by you, up to 1 MiB, so a task's output can still be read after the task ended and after a restart. It is deleted with the task's record. In a remote project Open Log says it is not available yet (patch 0056).
- Open Thread on a subagent task opens that subagent's own thread, when the session holding it is loaded (patch 0056).
- An Agent Sandbox for the Claude adapters, under USE `ai-jail` (off by default). Settings → AI → Agent Sandbox (ai-jail) has a per-project switch "Run agents in ai-jail for this project", a default for other projects, writable folders, allowed hosts and the generated command, read-only and copyable. With the switch on, Claude Agent (Plus) and Claude Agent TUI start through ai-jail: the project is writable, its `.git` and `.zed` are read-only, Zeo's own settings and `~/.claude` are out of sight, and only the hosts you allow are reachable. If ai-jail is missing or the configuration is unusable, the agent does not start and the thread says why. Turning the jail off always asks first, and Cancel is the default button. The settings live only in your user settings file, which the jailed agent cannot see (patch 0057).
- A lock icon in the agent panel toolbar shows whether the thread's agent was started inside the sandbox, with the ai-jail version, writable folders, allowed hosts and forwarded ports in its tooltip. It turns to the warning colour for an ai-jail older than 2.4.0, and says when the settings changed and the agent needs a restart. Click it to open the Agent Sandbox page (patch 0057).
- Settings → AI → Agent Memory (ai-memory) shows whether ai-memory is reachable, its version, this project's scope and page counts, and its ten most recent pages, with a Forget button that asks before deleting. With memory on and an ai-jail that offers `--forward-port`, the jailed agent reaches ai-memory too (patch 0057).
- Palette commands `agent sandbox: toggle`, `agent memory: status` and `agent memory: open project memory` (patch 0057).
- A browser sidebar for the same agent thread, under USE `browser-extension` (on by default; it needs `devtools-bridge`). zeo-browser, an extension you build and install locally from `zed/zeo-browser` (Chrome or Chromium unpacked; Firefox installed system-wide by the ebuild), shows the thread of the Zeo window you used last, or one you pin, and streams it as it is written. From the sidebar you can send a message — with elements picked on the page, screenshots and, on Chrome, a recording of the console and network — stop the turn, answer a permission and open the thread in Zeo. It is the same thread, never a second session: what you send lands in Zeo's own queue, and the message box in Zeo keeps what you were typing (patch 0058).
- The first time the extension connects, Zeo asks "A browser extension (<browser>, <id>) wants to read and drive your agent threads." with Allow and Deny. Allow is remembered; Deny holds until Zeo restarts; the question gives up after two minutes. Palette command `devtools bridge: revoke browser access` forgets every browser you allowed and disconnects it (patch 0058).
- The ebuild installs the extension's host, `/usr/libexec/zeo-browser-host`, and the files that tell Chrome, Chromium and Firefox where it is. The browser starts it and it talks to Zeo over the same private socket as the devtools bridge; no network port is opened. Page content arrives in the thread marked as untrusted page data, with form values, editor text, tokens and link query values removed before it leaves the page (patch 0058).
- Hovering the context ring asks Claude Agent (Plus) for your 5-hour, weekly and per-model quota right then, and the tooltip updates while it is open, instead of showing what arrived last. At most one request every 5 seconds. Needs claude-agent-acp-plus 0.27.0 or later; between hovers the adapter now refreshes the quota every 30 seconds instead of 60 while the thread is idle (patch 0060).
- Creating a git worktree is refused when the repository's own git config names a program the checkout would run (includeIf, a filter driver, a Git LFS custom transfer agent or extension) or cannot be read. The error names the setting, and nothing is created (patch 0062).

### Changed

- Decline on an agent's question now asks "Skip this question?" first, but only when you have typed or picked something; an untouched question is still declined in one click. "Keep Answering" leaves everything as it was. Other kinds of forms decline as before (patch 0055).
- Agent Tasks rows read left to right. A task's name now starts at the row's left edge, under its thread's title, instead of being centred, and long names are cut at the right with the whole text in the tooltip (patch 0053).
- While the Agent Tasks filter has text, a thread header's archive button archives only the rows it lists, not tasks the filter hides (patch 0053).
- The Agent Tasks panel can be used from the keyboard. Tab and Shift-Tab now move between its controls; before, they did nothing there (patch 0053).
- Switches in a thread's settings row, such as Fast mode, now apply only to the session you flip them in. Shift-click no longer saves a switch as the default for new threads, and reopening a thread no longer turns one back on; the switch's tooltip says "Applies to this session only". Lists — model, mode, effort — still take Shift-click and are still restored when a thread is reopened (patch 0059).

### Fixed

- Clicking a zeo-systray notification for a session Zeo never started — a `claude` run in a terminal, another editor's Claude plugin, a script — no longer opens Zeo on "no thread found". Zeo now starts every agent with `ZEO_THREAD=1` in its environment, and zeo-systray offers Open thread only for sessions that carry it; the others still notify. Needs the zeo-systray release after 0.3.0 (patch 0061).

## [0.4.0] — 2026-10-10

### Added

- A devtools bridge for the `zeo-devtools` Vite plugin. In `vite dev`, the plugin adds an element picker to the page (a floating button or `Alt+Shift+Z`); clicking an element — or Shift+clicking several and pressing Send — puts one chip per element into the agent composer of the Zeo window that has that project open, followed by a screenshot of the elements when the browser can capture its own tab and the agent accepts images. A chip reads `<Component> <tag> · <file>:<line>`, opens the source where it points when clicked, and gives the agent the element's source lines plus the rendered DOM summary, marked as page data rather than instructions. With no thread open, a new one starts with the default agent. The window comes to the front and the composer gets the focus, unless you moved to another window while a new thread was loading. Nothing is ever sent to the agent: the chips wait for you. The bridge listens on a socket only your user can reach, `$XDG_RUNTIME_DIR/zeo/devtools.sock`, and accepts only files inside the project; turn it off with `"devtools_bridge": { "enabled": false }` in settings.json, or leave it out of the build with `USE=-devtools-bridge` (patch 0052).

## [0.3.0] — 2026-10-09

### Added

- A "Pinned" section in the threads sidebar. Pin a thread with "Pin Thread" in its context menu, the pin button on the row under the mouse, or `shift-p` on the selected row (when the sidebar's filter is not being typed in); the same three unpin it. A pinned thread leaves its project's group and is listed in the Pinned section, after the last project group, the most recently pinned first, each row labelled with its project's name; the section's header collapses like a project's. Pins survive restarts and are the same in every window, so a window also lists pinned threads of projects it does not have open: opening one opens its project in that window, or switches to the window that already has it. The sidebar's filter applies to pinned rows like any other, and so do keyboard navigation, rename and archive; an archived thread leaves the section but keeps its pin. A new thread with no message sent yet cannot be pinned. Pins are kept in a table of their own in Zeo's database; nothing already there changes (patches 0048, 0049).

### Fixed

- Starting Zeo as root or via sudo, without `ZED_ALLOW_ROOT=true`, printed "Running Zed as root or via sudo is unsupported"; the message now names Zeo. The variable keeps its name, so `ZED_ALLOW_ROOT=true` still lets it start (patch 0025).

## [0.2.3] — 2026-10-09

### Changed

- While the agent waits on an answer to its question, pressing Enter in the composer still sends nothing, but now says why: "The agent is waiting on your answer — answer the question, or click Send to send anyway." The hint goes away when the question is answered or dismissed (patch 0043).

### Fixed

- Starting Zeo while another Zeo is running printed "zed is already running"; it now says "Zeo is already running" (patch 0025).
- The onboarding page's "Trust All Projects By Default" description named Zed's features; it names Zeo's (patch 0025).

## [0.2.2] — 2026-10-09

### Fixed

- The Agent Tasks history no longer switches itself off for the session when it meets a task record it cannot read — one written by a newer Zeo, opened by an older one. That record is skipped with a warning in the log, every other record still loads, and new tasks are still saved (patch 0042).

## [0.2.1] — 2026-10-08

### Fixed

- The About window names Zeo's version — "Zeo 0.2.1", with the package version, snapshot date included, under "Version" — instead of Zed's. Zed's version moves to a row of its own, "Zed", because extensions check their compatibility against it; "Copy" includes all three (patch 0047).

## [0.2.0] — 2026-10-07

The agent's tasks become easier to follow and to reach: progress on the card,
"Open at Task" from the panel, threads opening in their own project's window.
The message box remembers what was sent, a recommended slash command is one
click from a new thread, the default Claude agents use the system adapter, and
the last places that still said Zed — the application menu and Claude Code's
`/ide` — say Zeo.

### Added

- Every running task on the tasks card shows what it is doing — its last tool and how many tools it has used, beside the elapsed time — without watching it. The Agent Tasks panel's rows now open a task at the tool call that started it ("Open at Task"), where every command and edit it made is recorded; a task with nothing to jump to (one recorded before this change, or a nested subagent's step) opens its thread and says so. The history keeps that starting point across restarts; existing records are kept (patch 0041).
- Archived task records can be deleted from the Agent Tasks panel: an archived row has a Delete button, and with the Archived filter on, "Delete All Archived" clears the whole filter. Both ask first, and only the record goes — the thread, its conversation and every task that is not archived stay as they are (patch 0042).
- Up in the agent panel's message box brings back the messages already sent in that thread, newest first — mentions and images included — so resending or adjusting an earlier prompt is one key away; Down walks forward and finally restores whatever you were typing. Up and Down only do this on the box's first and last line with nothing selected; anywhere else they move the cursor as before, and with a message waiting in the queue, Up in an empty box still pulls that message back first (patch 0044).
- When the agent recommends a slash command in a code block — `/epic:epic stories run 014`, say — the block now has a button beside Copy that opens a new thread with the same agent and that command already in the message box, waiting for you to read it and press Enter; nothing is sent for you. Only a code block holding a single command gets it, and only in the agent's replies (patch 0045).

### Changed

- Claude Agent (Plus) and Claude Agent TUI run the adapter your package manager installed — `/usr/bin/claude-agent-acp-plus` and `/usr/bin/claude-agent-acp-tui` — when it is there, and are installed from npm only when it is not. It is checked each time an agent starts, so installing or removing the adapter takes effect on the next thread without rebuilding Zeo; the Flatpak, which cannot see the host's adapter, keeps using npm. An `agent_servers` entry of your own with the same id still wins (patch 0046).
- Claude Code's `/ide` names the editor it is connected to "Zeo" instead of "Zed" (patch 0002).

### Fixed

- Opening a task from the Agent Tasks panel opens its thread in the window that holds the thread's project, and raises that window, instead of loading it into the window the panel lives in; when no window holds the project, a new one opens for it. If the thread cannot be opened (its folders were removed, say), the task's row says why. Clicking a row no longer crashes Zeo when the Agent Tasks panel and the agent panel share a dock. The tray notification's link opens threads the same way (patch 0040).
- While the agent waits on an answer to a question it asked, Enter in the message box no longer sends a message over the open question — a keystroke usually meant for the question's card. Enter and the send chords do nothing there until the question is answered, declined or cancelled; answer on the card (Tab to its field or a button, then Enter) or with the mouse. The Send button and `ctrl-shift-enter` still send, since neither is pressed by accident (patch 0043).
- The application menu in the title bar is named "Zeo", with "About Zeo" and "Quit Zeo", and the About window's title says Zeo; they still said Zed. `f10` and any keybinding that opens the menu by its old name, `["app_menu::OpenApplicationMenu", "Zed"]`, keep working (patch 0025).

## [0.1.1] — 2026-10-05

The agent's tasks become visible: a card over the agent panel, a history panel
that survives restarts, and a tray notification when a watched task ends out of
view. A reopened thread keeps its configuration, and both Claude adapters ship
as default agents.

### Added

- Claude Agent (Plus) and Claude Agent TUI are default agents: a fresh install, the Flatpak included, offers both with no `agent_servers` entry, installed from npm by Zeo's own Node runtime on first use (patch 0033).
- The agent's task feed: a thread holds the adapter's live tasks and can stop a task or send it to the background. Needs claude-agent-acp-plus 0.24.0 or later (patch 0034).
- A floating tasks card over the agent panel lists the live tasks of every conversation, with Stop, Send to Background, Open at the tool call that started it, and Watch; `agent.tasks_card.{enabled,position}` (patch 0037).
- A watched or failed task that ends out of view notifies `zeo-systray` (>= 0.3.0) over `$XDG_RUNTIME_DIR/zeo-systray.sock`; without the daemon the send is a silent no-op (patch 0038).
- An Agent Tasks dock panel lists every task the agent ran, across threads and windows, kept across restarts, with Active/Finished/Failed/Archived filters and archiving; `agent_tasks_panel::ToggleFocus` on `ctrl-alt-shift-a` (patch 0035).
- A task can be renamed from the panel, and the name is kept (patch 0039).

### Changed

- A reopened ACP thread comes back in the mode, model, effort and options it was left in, instead of the entry's `default_config_options`; a new or forked thread still starts from the defaults (patch 0036).
- The Claude Code IDE server publishes its lock file and hands its port to the terminals only while its workspace has folders, so folderless windows no longer leave stray lock files (patch 0002).
- The in-app release notes point at `github.com/zeo-workspace/zeo/releases` (patch 0021).

### Fixed

- A `zeo://` link, such as `zeo://agent?session=<id>`, reopens the thread instead of opening nothing (patch 0022).
- Under Flatpak, the CLI's escape to the host recognises `dev.zeo.Zeo` and the `zeo` binaries, so the terminal, language servers and agents get the host's tools again (patch 0032).
- A multi-line task label — a Bash heredoc, say — renders as one line in the card and the panel instead of drawing over the rows below (patch 0039).

## [0.1.0] — 2026-10-01

The first release under the Zeo name: the Zed snapshot, the downstream patch
series that carries the Claude-agent integration, and the rebrand on top.

### Changed

- Zed is rebranded as Zeo: its own state directories, the `zeo` binary and `dev.zeo.Zeo` app id, a Zeo release channel, the `zeo://` scheme with `zed://` still accepted, and the product name in the strings a user reads (patches 0019–0023, 0025).
- The patched editor is packaged as `app-editors/zeo` (and prebuilt as `app-editors/zeo-bin`); `app-editors/zed` now builds upstream's releases unpatched, and only one of them can be installed at a time.
