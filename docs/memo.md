# Memo

Memo is the assistant in Hale and a project of its own, with [its own repository](https://github.com/BugraAkdemir/memo): AGPL-3.0, written
in Go with a window in Flutter. It also runs on other systems and has users, releases and rules of its own. Hale takes a version of it, lays
its own changes over it while building, and puts the result into the image.

This page says how to work on that. Two things it does not repeat: the README of [memo-package](https://github.com/Hale-Linux/memo-package)
(set-up, sign-in, engine, HTTP interface) and [CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md), chapters 3
(`haled`), 4 (chats on the desktop), 5 and 6 (installer and first start), 7 (address and key).

## The rules

1. **Memo's own repository is not changed for Hale** unless the owner asks for exactly that: no commit, branch, tag, issue or pull request.
   Already a push to its `main` gives a test version to its users. What only Hale needs is a patch in `memo-package/patches`.
2. **A tag `vN.N.N` is a release in both places and needs the owner's word.** In Memo's repository it also publishes Memo for other systems.
3. Memo gets no second way of updating and no way to more rights. Nobody gets to read what a person writes unless the person chose them.
4. Work in a clone of your own, never in a folder in which somebody else works, and never push from it to Memo.
5. Build and test Memo on a build machine, not on the owner's computer: [AGENTS.md](../AGENTS.md).

## Where a change belongs

| I want to change | Place |
|---|---|
| what Memo does for everybody | Memo's repository, only with the owner |
| what Memo does only in Hale | a patch: [Make, change or drop a patch](#make-change-or-drop-a-patch) |
| choices, words, companies and models of the set-up | `memo-package/data/setup.json`, then `make choices` in `installer` |
| the first settings of a new person | `memo-package/config/config.yaml` |
| how Memo is started, how much it may use; launcher, icon | `memo-package/systemd/`, `share/`; what is on: the presets in `image` |
| what Memo may do to the system | `core`, contract first: [the recipe](changes-system.md#add-an-action-for-the-assistant) |
| how the desktop talks to Memo and shows it | `core/internal/memo`, `core/internal/session`, `desktop` |
| Fedora packages that Memo needs | `image/packages/system.txt` |

## How it is built

    make build                          # fetches the commit in patches/BASE, applies the patches, builds, installs into build/root
    make build MEMO_SRC=../memo-hale    # takes a folder that has the changes in it already; the release line does this
    make check                          # starts what was built; needs make build first, no root, no network
    make install DESTDIR=/some/tree PREFIX=/usr

This needs Go, a C compiler, GTK 3 and Flutter, as `tooling/colab/toolchains.sh` installs them. `scripts/build.sh` makes:

* **Memo**, with cgo and `-tags sqlite_fts5`. Without the tag its memory searches worse, and no error says so. It becomes
  `/usr/lib/memo/memo-backend`; `/usr/bin/memo` and `/usr/lib/memo/setup` are links to it.
* **The window**, with `MEMO_WITHOUT_TRAY=1`: `/usr/lib/memo/memo_flutter` with `lib/` and `data/`. `memo gui` opens it.
* **CLIProxyAPI**, for subscriptions: `/usr/lib/memo/binaries/linux/cliproxy/`. It is fetched and compared with the checksum in Memo's
  `internal/cliproxy/PINNED.txt`.
* **`medium-setup`**, a small program that can only sign in and fetch the engine. It goes onto the installation medium as
  `/usr/lib/memo/setup`, not into the image.

`/usr/lib/memo/version` is Memo's version and a time, such as `5.3.0.202612241130`: that of the build, or of the last commit in
`memo-package` when `parts.sh` or the release line builds. **Left out on purpose:** the engine for models on this computer and for speech
(llama.cpp and whisper.cpp, about 500 MB, fetched later), the models, browser control, the tray icon and the web app. `make check` fails
when Memo takes more than 240 MB.

## The patches

`patches/` holds 50 files made by `git format-patch`, in order, on top of the commit in `patches/BASE`: Memo's tag `v5.3.1`. The message of
a patch says why Hale needs it. Read it first: `sed '/^---$/q' patches/0022-*.patch`

`patches/tests/` holds what the same changes do to Memo's own tests, with the same titles and with numbers of their own. Nobody needs them
to build Memo, so a test that no longer fits cannot stop a release. `go.mod` and Memo's documents stay as Memo has them. Only documents
below `internal/` may be changed: they are built into the program.

| Patches | What they do | Without them |
|---|---|---|
| 0001, 0002, 0015, 0017, 0020, 0031, 0032 | tools for the computer, the rules of Hale | Memo tries `sudo` and `dnf`, or only explains |
| 0003, 0006, 0033, 0040 | steps and live activity for the desktop | the desktop cannot show what Memo does or that it waits |
| 0004, 0005, 0018 | no update, removal or counting of its own | offers that cannot work in `/usr`, a switch for telemetry |
| 0007, 0011, 0012, 0021 to 0026 | one Memo per person, with its own address and key | others, sandboxed apps and web pages reach it |
| 0010, 0013, 0016 | its window in the system, reminders while it is closed | several windows, a tray icon, lost reminders |
| 0008, 0028, 0029, 0041, 0050 | set-up while installing, the welcome | what was chosen in the installer is lost |
| 0009, 0014, 0019, 0038, 0039 | light at rest; the engine for local models comes by itself | more memory all the time, no engine |
| 0027, 0034, 0036, 0048, 0049 | subscriptions; Claude only through Claude Code, after a yes | no sign-in page from a service without a display |
| 0030, 0042 to 0045, 0047 | other assistants: tools through MCP, answers in chats, confined | none of that |
| 0046 | only the company that was chosen answers | when a model fails, another company may get the chat |
| 0035, 0037 | a design by talking or from a picture; up to 4 pictures in a message | the design cannot be changed by asking for it |
| `tests/` | Memo's tests; since `tests/0044` none reaches the real desktop | tests that depend on the computer |

What must not change Memo on other systems depends on one of two questions, so the same source still makes the ordinary Memo:

* `bysystem.Installed()`: the file `updated-by-system` lies beside the program, as in the image.
* `agent.OSMode()`: `KORTEKS_OS_MODE=1`, or `/run/hale/sysd.sock` exists. `KORTEKS` is the name of an earlier system. It stays in the
  variables because units and tests use them.

## A new Memo

A new tag in Memo's repository is enough **as long as the patches fit**. The release line of `image`

1. looks every ten minutes for a tag `vN.N.N` higher than the one in `image/release/versions.txt` (`release/newest.sh`),
2. fetches it with its whole history and applies `patches/*.patch`, without those for the tests, with `git am --3way` (`release/fetch.sh`).
   Lines that have moved are no problem. A real conflict ends it with code 3,
3. builds `memo-package` with `MEMO_SRC` and runs its `make check`,
4. builds, starts, signs and publishes the image: [releases.md](releases.md).

It does **not** run Memo's own tests, and the start of the image says nothing about Memo: nobody logs in there. `patches/BASE` plays no part
here and may be older than the published Memo, which stands in `versions.txt`.

| What happens | Result |
|---|---|
| everything fits, the tests pass | published; the notes name Memo's commits |
| a new Memo and the patches do not fit each other | one of them waits (`release/together.sh`), and Hale keeps what it has of it. An issue in `image` says which one, and names the first patch that does not fit: *Memo v5.4.0 does not fit Hale's changes v0.2.1; Memo waits*, or *; the changes wait*, or *; both wait* |
| everything fits, but a build or a test fails | nothing is published: *Hale N was not published (…)* |

What waits is not tried again until one of the two has a newer tag, and everything else goes on without it. The way out is a repair in
`memo-package` and, with the owner's word, a new tag there. The issue is closed when both are in a published Hale.

**Look ahead.** Whether the patches fit, without building anything and just as the line does it, also before Memo has its tag:

    git clone https://github.com/Hale-Linux/image && cd image
    release/newest.sh release/versions.txt /tmp/next                      # prints "memo v5.3.0 v5.4.0 …" when the tag is there
    grep -E '^memo(-package)? ' /tmp/next > /tmp/memo.txt                 # before the tag: write "memo v5.4.0 COMMIT" into it by hand
    release/fetch.sh /tmp/memo.txt "$(mktemp -d)"; echo $?                # 0: they fit. 3: "does not fit: …" names the patch

## Fit the patches to a new Memo

**First see whether `main` fits already.** The line takes the last *tag* of `memo-package`. Perhaps the work is done and only its tag is
missing, as with Memo 5.3.1 in December 2026. Run the lines above with `release/newest.sh --main`: with 0 go on at step 5, with 3 here.

Steps 1 to 4 are git only and work on any computer. `memo-package` and the clone lie side by side.

### 1. A clone with the changes in it

    git clone https://github.com/BugraAkdemir/memo memo-hale       # the whole history, not --depth 1
    cd memo-hale
    git remote set-url --push origin no-push                       # nothing from here ever goes to Memo's repository
    git config user.name Hale && git config user.email build@localhost       # in this clone only: git am and rebase want a name
    git checkout -B main "$(cut -d' ' -f2 ../memo-package/patches/BASE)"
    git am --3way ../memo-package/patches/*.patch ../memo-package/patches/tests/*.patch    # "Applying: …" for each file
    git branch -f before                                           # to compare with in step 4
    cd ../memo-package
    make patches MEMO_SRC=../memo-hale && git status --short patches

The last line names no file: clone and patches are the same. If it names some, look at `git diff patches` before you go on. Many changes are
two commits with the same title in this clone: one for the program, further up one for the tests. That is fine.

### 2. Move them

    make newer-memo MEMO_SRC=../memo-hale

This fetches Memo's tags, moves the changes onto the newest tag `vN.N.N`, the one that the release line takes, and writes `patches/BASE` and
the patches. When it worked one reads `Memo v5.4.0 COMMIT` and no error after it. When it stops at a conflict, go on with step 3. If there is
no newer tag, everything stays as it is: it never goes back to an older Memo.

### 3. Solve what does not fit

Git stops at the first patch that does not fit, with `CONFLICT (content): Merge conflict in FILE`. `memo-package` stays as it is until the
rebase is finished. In the clone:

    git status                                 # which files
    git show REBASE_HEAD                       # what the patch wants, with its reason
    git log -p OLD..NEW -- FILE                # what Memo did there; OLD is the commit in patches/BASE, NEW the new tag
    git add FILE                               # after solving it
    GIT_EDITOR=true git rebase --continue      # the next one; git rebase --abort takes everything back

* Above `=======` is the new Memo with the patches before this one, below it is Hale's patch. Do not take one side whole. Write the lines so
  that both Memo's change and the reason of the patch hold. When Memo has moved the code, take the change to its new place.
* Memo does by now what the patch did: `git rebase --skip`, and tell the owner.
* Expect most of the work in `internal/app/app.go` (12 patches), `main.go` (8), `internal/app/chat.go` and `internal/webserver/server.go`
  (7 each).

### 4. Write them and read them

When `git status` in the clone no longer speaks of a rebase, run `make newer-memo MEMO_SRC=../memo-hale` again. It sees that the changes
have moved, and writes `patches/BASE` and the patches. If Memo has a still newer tag by then, it moves them on to that one.

If a patch fell away or its first line changed, files with old numbers are left. The script names them
(`no longer one of the changes, remove it: …`) and ends with an error. Then write the series anew:
`rm patches/*.patch patches/tests/*.patch && make patches MEMO_SRC=../memo-hale`

    git -C ../memo-hale range-diff "$(git show HEAD:patches/BASE | cut -d' ' -f2)..before" "$(cut -d' ' -f2 patches/BASE)..main"

shows every patch before and after: `=` is the same, `!` has changed, with the difference below it. Read each of those.

**That everything fits does not mean that it still holds.** Look through `git -C ../memo-hale log --oneline OLD..NEW`: does something new
ask a server, update or remove Memo, write beside the program, run from the start, open a port, use another company when one fails, or need
the tray? The patches in the table exist for exactly these things, and a new place needs the same change.

### 5. Build and test

On a [build machine](https://github.com/Hale-Linux/hale/blob/main/docs/building.md#the-machine) that is thrown away afterwards, as root. The
machine fetches `memo-package` from GitHub, so push the commit first: **without a tag**, then it reaches nobody, and on a branch until it is
tested. This does what the release line does:

    mkdir -p /content && cd /content
    git clone https://github.com/Hale-Linux/image && git clone -b BRANCH https://github.com/Hale-Linux/memo-package
    { grep '^tooling ' image/release/versions.txt
      echo "memo-package - $(git -C memo-package rev-parse HEAD)"
      echo "memo $(cat memo-package/patches/BASE)"; } > list
    image/release/fetch.sh list /content/src                       # as the line does it; must not say "does not fit: …"
    bash src/tooling/colab/setup.sh && bash src/tooling/colab/toolchains.sh
    cd src/tooling && MEMO_SRC=/content/src/memo bash colab/parts.sh memo-package     # log: /content/jobs/part-memo-package.log
    make -C /content/src/memo-package check

Then Memo's own tests. The release line does not run them, so this is the only time:

    cd /content/src/memo                                           # fetch.sh has left out the changes to the tests
    git -c user.name=Hale -c user.email=build@localhost am --3way ../memo-package/patches/tests/*.patch
    CGO_ENABLED=1 go vet -tags sqlite_fts5 ./... && CGO_ENABLED=1 go test -tags sqlite_fts5 ./...
    cd frontend && flutter analyze --no-fatal-infos && flutter test

* A test that also fails in Memo without the patches is not yours. Say so, do not repair it here.
* The tests of the confinement (`internal/confine`) skip themselves without `bwrap`. With it they need a kernel from 6.12 on with Landlock.
  Say in your report whether they ran.

At last, whether Memo asks only for what `haled` knows. The line does not look at that either:

    git clone https://github.com/Hale-Linux/core /content/src/core && cd /content/src/core
    MEMO_SOURCE=/content/src/memo go test -count=1 -v -run TestMemoSourceAgrees ./internal/action       # has to say PASS, not SKIP

### 6. Hand it in

One commit on `main` of `memo-package` with `patches/` and `patches/BASE`, such as "Fit the changes to Memo 5.4.0". Report which patches
changed, what fell away and what was tested. Then the owner decides about the tag of `memo-package`. It comes after Memo's tag: earlier the
patches do not fit the Memo that Hale has, and wait. The branch `wip` has patches of its own that have to follow:
[HANDOFF.md](../HANDOFF.md#wip-widgets-and-free-shapes).

## Make, change or drop a patch

In the clone of step 1. If Memo has a newer tag than `patches/BASE`, move the patches there first (steps 2 to 4): the release line lays them
over the newest tag. `BASE` stands for the commit in `patches/BASE`.

| Task | In the clone |
|---|---|
| find the commit of a patch | `git log --oneline --reverse BASE..main`: line 33 is patch 0033; after the last one come those for the tests |
| make a new one | change, test, `git commit`, the tests with it: `make patches` takes the two apart |
| change one | change, `git add`, `git commit --fixup=COMMIT`, `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash BASE`. What belongs to a test goes to the commit for the tests |
| drop one | `git rebase --onto COMMIT^ COMMIT main`, and the same with its commit for the tests |

Then `make patches MEMO_SRC=../memo-hale` in `memo-package`; if it names files to remove, write the series anew as in step 4. Build and test
as in step 5, and commit there.

* **A commit on top is a new patch.** What repairs an earlier patch belongs into that one. Fewer patches are less work with every new Memo.
* One subject. The first line is like Memo's own (`fix(os): …`) and becomes the name of the file. The message says what was wrong for the
  person and why Hale needs the change.
* For the code follow Memo's `AGENTS.md`: a test that fails without the change, every visible text in Turkish and English. Its rules about
  pushing and about entries in `handoff.md` do not apply here.
* **Change as few of Memo's own lines as possible.** Each one can collide with the next Memo. New things go into files of their own, the
  words of the window into `frontend/lib/core/l10n_system.dart`, imports into a declaration of their own below Memo's. Do not indent, sort
  or reword what is Memo's.
* The files are public. `make patches` names the project as the sender of each, and `make check` refuses every other address in them.
* Change what depends on it in the same release: [What must change together](#what-must-change-together), and [the table](#the-patches) here.
* Tell the owner which behaviour of Memo the patch changes or takes away. What is good for everybody the owner can take over into Memo.

## How Memo runs

As the person, never as root. Each person who is logged in has a Memo of their own.

| Unit | |
|---|---|
| `memo.timer` | starts `memo.service` 15 s after the desktop, if `~/.memo/config/config.yaml` exists, that is if Memo was set up |
| `memo.service` | `/usr/lib/memo/memo-backend --headless`. `hale-session` and `memo gui` start it too when it is needed |
| `memo.slice` | Memo, a local model, every command. The person's own programs come first; above 60% of the memory it is slowed down |
| `memo-agents.timer`, `.service` | connect other agents: [Other assistants](#other-assistants) |
| `hale-memo.service`, `hale-memo-update.*` | of the system; not switched on, do nothing: [The former update channel](#the-former-update-channel) |

* `memo.service` has `NoNewPrivileges=yes`: nothing below Memo can become root, not even with a password. It must stay. Do not add
  `RestrictNamespaces=` or `AmbientCapabilities=` either: then other assistants could not be confined, and `image/tests/image.sh` refuses
  it.
* Memo listens on 127.0.0.1, port 8090 or the next free one up to 8190. `$XDG_RUNTIME_DIR/memo/address` is there exactly while it answers.
  `token` beside it is the key for every request, new at each start. Sandboxed apps and web pages can reach the address but not the key. So
  never assume the port, and never hand the key on.
* The tests hold limits: ready within 5 s, 90 MB at rest, 130 MB after a question. What a patch adds in the background has to fit in.

## Set-up

    page "Meet Memo" of the installer → "memo" in the plan → /etc/hale/firstboot.json → hale-firstboot
      → /usr/lib/memo/setup (as the person, JSON on stdin) → ~/.memo → the welcome, when Memo's window opens for the first time

| `mode` | Who answers | What it needs |
|---|---|---|
| `free`, chosen beforehand | free models through the company Kilo | internet, no account |
| `key` | Google Gemini, OpenRouter, Groq, OpenAI, Anthropic Claude or xAI Grok | a key from there |
| `subscription` | ChatGPT or Claude | an account there, see below |
| `local` | one of three models on this computer | the smallest: 7000 MB of memory, 3.7 GB to download |
| `agents` | nobody: Memo only lends its tools | Claude Code, OpenCode or Codex, at least one |
| `later` | nobody: no settings are written and Memo stays off | nothing |

A key is tried first. One that is refused is not saved; without internet it is saved untried. If the set-up fails, the first start goes on
and the person finds the choice again in the welcome. Answers and problem codes of `setup` are in the README of `memo-package`. The ways to
sign in, as they are now (which ones are offered, in which order and with which words, the owner decides):

* **ChatGPT**: through CLIProxyAPI, an independent program that comes with Memo and is not made by OpenAI. What is used counts against the
  Codex limits of the plan. While installing with a second device, or later in Memo's window.
* **Claude**: through Claude Code, Anthropic's own program. It is fetched, and its sign-in opened, only after the person has pressed the
  button that names it. Not while installing.
* Memo's settings offer more: a Google account (Antigravity) through CLIProxyAPI, other providers, an address of one's own.

**`data/setup.json`** holds all of this. Memo's set-up and its welcome read it in the image, so a change arrives with an update. The
installer has a **copy** built in, `installer/data/memo.json`: a change there needs a new medium ([iso.md](iso.md)). With both repositories
side by side `make check` in `installer` fails when the two differ, and `make choices` takes the new one over. Media that are out there send
the ids they know to the newest Memo. So do not rename or remove an id without need. One that is unknown counts as not chosen: a model that
suits the computer is taken, the key tells its provider, after a subscription the welcome asks again (up to 0.2.1 all of it was lost).

**`config/config.yaml`** is copied once, when a person has no settings yet. From then on every setting stands in their own file. A changed
first setting, or a new default in Memo itself, therefore **does not reach people who already have Memo**.

## Updates

Memo comes only with the image. `updated-by-system` tells it so: it looks for no new version of itself, and `memo update` answers "Memo is
updated together with the system." Do not build a second way.

What Memo fetches itself is another matter:

* **The engine** comes from Memo's server, with a signature. When `local` was chosen, the installer puts it into `/var/lib/memo/components`
  for everybody. If it is missing, Memo fetches it into `~/.memo/data/components`: at once for a local model, otherwise ten minutes after
  its start, and then not over a metered connection and not with less than 8 GB free.
* **Newer parts of the engine and a newer CLIProxyAPI** are offered in Memo's settings and go into the same folder. What the system has as
  new or newer, Memo removes there at its next start.

### The former update channel

Memo was once meant to be updated without a new image. The pieces are still installed, **but do nothing**: `hale-memo-update.service` starts
only when `/usr/share/pki/hale/memo.pub` exists, and no repository has that key; no build gives it an address (`MEMO_UPDATES`);
`hale-memo.service` starts only when `/var/lib/hale/memo` holds something. After 0.2.1 the image no longer switches them on. Computers
installed with 0.2.1 or older keep them switched on, which changes nothing.

Do not revive it, and do not remove it on the side: both are the owner's decision. Its pieces are in `memo-package` (`updater/`, three
units, `scripts/`, `Makefile`, tests, README), `image` (`selinux/hale.cil`, `tests/image.sh`), `installer` (step `memo`, `memo_update.rs`:
it asks only when the new system has that key) and chapter 5 of the contract. Media up to 0.2.1 call the program in every new system and go
on when it fetches nothing or is missing.

## Asking the system

Memo changes the system only through `haled`. The model calls a tool, `internal/agent/tools_os.go` sends it to `/run/hale/sysd.sock`, and
`haled` decides. Memo does not know the rules and cannot bend them. Who has to approve what: [system.md](system.md#who-has-to-approve).

* Six tools: `sys_package_env` (apps, versions of the system), `sys_systemd_manage` (services, logs), `sys_btrfs_snapshot` (restore points),
  `sys_kde_control` (display, sound, design), `sys_network_security` (firewall, sandbox), `sys_gpu_model_orchestrator` (reads the graphics
  card).
* Five answers: `ok`, `failed`, `denied`, `pending_approval`, `running`. A request that needs the person is held for up to 45 s. After
  `pending_approval` Memo asks the person to press Ctrl+Alt+Shift+Esc and sends the same request again to wait on.
* When `haled` does not answer, nothing is done, and Memo is told not to try the same with a command.

What Memo may not do, and no patch may change:

* become root or run a command as root: there is no such action;
* approve anything: `approved: true` in a request means nothing, only the approval screen counts;
* let a command, or an assistant that runs below Memo, ask `haled` directly: that is refused (403), they have Memo's tools;
* raise its own level without the person's password on the approval screen, or stop the services that watch it;
* run a free command (`distrobox_exec`, `sandbox_run`) through these tools without asking in the chat, as it does for any other command.

The person sets the level in Hale Center, *Memo*, or with `hale mode locked|hybrid|autonomous`. `hale lock` locks it and stops what is
running. `hale-guard` watches everything in `memo.slice`; as shipped it writes down and refuses nothing.

If Memo offers `dnf`, asks for permission in the chat or explains commands: the rules it hears are in `internal/app/os_prompt.go`, the line
`next` after each answer is in `internal/agent/tools_os.go`. Keep both short, small models read them too.

## Other assistants

**Agents that the person starts** are connected to Memo through MCP. `memo-agents.timer` runs `memo mcp follow` about once a minute. It
fetches the agents chosen in the set-up from their makers' installers (addresses in `setup.json`) and connects every agent it finds, once.
Whoever disconnects one is not contradicted. By hand: `memo mcp status`, `memo mcp install claude-code`, `memo mcp uninstall claude-code`,
`memo mcp doctor`. These agents get all of Memo's tools, also those that write to its memory, and the tools for the computer. What acts for
the person, such as sending a mail, is asked for each time. `haled` sees the agent's process, not Memo. They run with the person's rights,
outside of `memo.slice`, and the guard does not watch them.

**Claude or Codex in a chat of Memo's** is something else. Memo starts the program for each answer, confined (`internal/confine`:
bubblewrap, Landlock, seccomp). It sees `/usr`, `/etc`, a home of its own and what was attached; not the person's files, Memo's keys, the
message buses or `haled`. Where confining is not possible it is not offered. OpenCode cannot work that way and is only connected. Never
loosen the confinement to make something work.

**Only who was chosen answers.** When Memo has no model, or its model fails, no other company stands in. Memo says so instead.

## What must change together

| Changed | Goes with it |
|---|---|
| a call of the HTTP interface, a field, a state | README of `memo-package`, `core/internal/memo` |
| a tool or an action | contract 3.1 and 3.2, `haled`, `core/internal/memotest/memotest.go` with every request of Memo |
| which assistants there are | `core/internal/engine/engine.go`, contract 3.4 and 4 |
| `address`, `token`, `memo gui`, `setup` | contract 5 to 7, `core/internal/session`, `core/internal/firstboot`, `installer` |
| `data/setup.json` | `make choices` in `installer` |
| the tools for the design | `design`, contract 8 |
| `/usr/lib/memo`, names of the units | `core/internal/origin`, `guard` (`who.h`), `image` (presets, tests), `tooling/colab/publish-image.sh` |
| a library that Memo or the engine needs | `image/packages/system.txt`, `image/tests/image.sh` |
| what people see, choose or have to know | `hale/docs/memo.md` and `hale/tr/docs/memo.md` |

## A person's data

| Place | |
|---|---|
| `~/.memo/config/` | settings, what was chosen, which agents are connected |
| `~/.memo/data/` | chats, memory, calendar, pictures, models, sign-ins, keys (encrypted; `machine.key` beside them opens them) |
| `~/.config/Memo/image.key` | opens the stored pictures; a copy of `~/.memo` alone cannot show them |
| `/var/lib/memo/` | the engine, for everybody |
| `$XDG_RUNTIME_DIR/memo/` | address and key, gone after logout |

* An update touches none of it. Only Memo and its `setup` write into `~/.memo`. A restore point puts the whole home folder back, `~/.memo`
  with it.
* People can go back to the version of Hale before, and Memo's database and settings carry no version number. So an older Memo has to read
  what a newer one wrote: a patch only adds to the files, and lives with files that lack what it adds. Test the way there **and back**.
* No question, answer or key in a log. `make check` looks for the question and the key in the output of Memo.
* Never print, copy or send somebody's `~/.memo`, also not for a test.

## Test Memo without an account

Memo has to start with 4 GB of memory, without internet and without an account.

| Way | What it shows |
|---|---|
| `make build check` in `memo-package`, with no other Memo running | the packaged Memo, a pretend model, a pretend `haled`; not the window |
| `MEMO_ROOT=/some/tree go test -run Real ./internal/session` in `core` | that `hale-session` and the packaged Memo understand each other |
| `dbus-run-session -- sh -c 'hale-session --demo demo/story.json & PROGRAM'` in `core` | the desktop's side, without any Memo |
| an installed Hale with a pretend model, below | field, panel, Memo, `haled` and approval screen together |
| an installed Hale with `free` | real answers. What is written goes to Kilo: nothing private |

A pretend model comes with Memo's source and does what the question says. Build it (`go build ./cmd/fakeprovider`, small and without cgo)
and start it on the computer on which the [virtual machine](testing.md#test-machines) runs: `./fakeprovider -log requests.jsonl`. It
listens on 127.0.0.1:4959. In a terminal inside the machine, which reaches that computer as 10.0.2.2:

    systemctl --user start memo.service
    memo provider add --type custom --name Pretend --base-url http://10.0.2.2:4959/v1 --model fake-chat --key none --activate
    hale ask '[[say Merhaba]]'                                                                   # answers Merhaba
    hale ask '[[tool sys_network_security {"action":"firewall_add_port","port":"8080/tcp"}]]'    # the approval screen has to ask

More words (`[[error 429]]`, `[[slow 20]]`, `[[cut]]`) are listed at the top of `cmd/fakeprovider/main.go`. These steps follow from the
sources and have not been walked through as a whole; correct them here if one differs. An installed Hale has the Memo of its image. To see a
change of the window there before it has a tag, build an image with it: [testing.md](testing.md#4-the-image).

Set-up by hand, with Memo stopped: `echo '{"mode":"free"}' | /usr/lib/memo/setup`. While Memo runs it answers `running` and changes nothing.

## Only the owner decides

* everything in Memo's repository, and every tag;
* which companies, models, agents and ways to sign in are offered, their order, and what is chosen beforehand;
* taking away or replacing something that Memo does;
* the former update channel and the branch `wip`;
* whatever lets Memo do more without asking, or confines anything less.

## When something is wrong

On an installed system:

    /usr/lib/memo/setup status                       # is it set up, and how; no key in it
    systemctl --user status memo.timer memo.service
    journalctl --user -u memo.service -b
    memo doctor                                      # what Memo itself finds wrong; changes nothing
    journalctl -t hale-guard -b                      # what the guard saw

| What you see | Cause and way out |
|---|---|
| `… does not have the changes`, `… has none of the changes in patches/` | the clone has none: [step 1](#1-a-clone-with-the-changes-in-it) |
| `… has a rebase or git am that is not finished`, also `… has changes that are not committed, or …` | finish or abort it in the clone |
| `make build` says `patch does not apply` | `patches/BASE` and the patches are not from the same run: write both anew |
| the checksum of CLIProxyAPI is wrong | never skip it. Look at `internal/cliproxy/PINNED.txt` in Memo and tell the owner |
| Memo does not start after the login | not set up (no `config.yaml`): open Memo. Otherwise the journal |
| 401 from Memo | the key is new at every start: read `token` again |
| Claude and Codex are not offered | they cannot be confined there: `/usr/bin/bwrap`, Landlock in the kernel |
