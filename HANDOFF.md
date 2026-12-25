# Handoff

Where the project stands, for whoever takes it up next. **Whoever changes the state updates this page in the same sitting**: correct what is
no longer true, do not add a diary. What belongs here and what does not: [Keeping this page](#keeping-this-page). History is in the commits
and in the [releases](https://github.com/Hale-Linux/image/releases).

*Last change: 25 December 2026*

## Now

| | |
|---|---|
| Version | **0.2.3 beta**, out since 25 December 2026, made of [versions.txt](https://github.com/Hale-Linux/image/blob/main/release/versions.txt) |
| Channel | `ghcr.io/hale-linux/hale:45` for every computer; `hale:test` for nobody, the last trial |
| How it gets out | through the release line in `image`; its clock runs, so **a tag is a release**. 0.2.3 is the first that was tried by the line before anybody had it |
| Base | Fedora bootc 45, Plasma 6.8 |
| Memo | 5.3.1 |
| Tags | every repository but `agents` and the website has version tags, the first is `v0.2.1`; tags such as `0.2` in `image` are the numbers of Hale itself |
| Waiting for a tag | `release/newest.sh --main release/versions.txt` in a clone of `image` lists it |
| Medium | the large one of **0.2.2** is on the [website](https://hale-linux.github.io/#get). That of 0.2.1 stays in the storage, because [every release is tried with it](docs/iso.md#6-give-it-to-people) |

## Branches

| Branch | In | What is on it |
|---|---|---|
| `main` | every repository | what the next tag sends out |
| `wip` | `core`, `design`, `desktop`, `center`, `memo-package` | widgets and free shapes, see below |
| `wip` | `apps`, `brand`, `installer`, `theme`, `ui` | nothing that `main` does not have |
| `attack`, `release-0.2`, `screens`, `login`, `new-look` | `guard`, `hale`, `installer`, `ui`, `desktop` | old; all of it is on `main` |

Tag only what is on `main`: the release line looks at tags and not at branches, so a tag on `wip` reaches everybody too. Do not merge `wip`
into `main` without the owner. Repairs go to `main` and are then taken into `wip`, not the other way round.

## `wip`: widgets and free shapes

**What it is meant to become.** Today a person can change how Hale looks, but not add anything to it. With this they ask the assistant for
something of their own, such as a clock or a list of things to do, and get it on the desktop: a *widget*, which the assistant writes and
Hale shows in a sandbox. And the strip, the side panel, the field and the activity can have another place and shape.

**What is there**

| Repository | What |
|---|---|
| `core` | tools for the assistant: `design_widget_put`, `_show`, `_remove`, `_allow`, `_revoke`. What a person allowed is kept in `/var/lib/hale/widgets/UID.json` |
| `design` | `hale-design widget put`, `show`, `move`, `remove`, with undo; the fields for the shapes; two ready designs with widgets, `gozlemevi` and `masa` |
| `desktop` | the program `hale-widgets` that shows them, its filter (`internal/shield`) and its data (`internal/feed`); rules and examples in `widgets/` |
| `center` | the page *Memo* lists what widgets were allowed, and takes it back |
| `memo-package` | patches 0061 to 0064: Memo writes widgets, looks whether they work and repairs them. The ones before are on `main` |

Read first, on `wip`: chapter 8 of `CONTRACTS.md` in `core`; the chapter *Widgets* in the README of `desktop`; the chapters *Shapes of the
strip and the sheets* and *look.json* in the README of `design`.

**What is missing**, in the order in which it is best done:

1. `main` has to go into `wip`. On 25 December there were conflicts in `core` (`CONTRACTS.md`, `internal/worldtest/worldtest.go`), `desktop`
   (`Makefile`) and `center` (`src/app/jobs.rs`), none in `design`. `git merge-tree --write-tree --name-only origin/main origin/wip` shows
   them without changing anything. In `memo-package` the patches have to move as well: `main` has written its series anew.
   [How](#to-take-it-up). Whether the tests pass afterwards was not tried.
2. `image` knows nothing of it yet. The program `qml` of Qt draws the widgets, and no list in `image/packages/` names it. `hale-widgets`
   looks for it as `/usr/libexec/hale-qml`, `/usr/bin/qml-qt6` and `/usr/bin/qml6` (`cmd/hale-widgets/box.go`). It also needs `pactl`; look
   whether the image has it.
3. No wish of a widget can be granted yet. `hale-widgets --enforces` (`cmd/hale-widgets/main.go`) answers `{"enforces": []}`, so `haled`
   refuses every widget that wants the calendar, the tasks, the media, the weather or an address on the internet. What gives them these
   things, and holds them to it, has to be built first. Widgets without wishes are not affected.
4. The desktop does not draw the new shapes, apart from what Plasma does by itself for the strip. `hale-design` takes a strip at all four
   edges and 32 to 160 high; `module/Design.js` of `desktop` still knows top and bottom, 40 to 96.
5. The documents in `hale` do not name any of it.

**What depends on what.** `hale-widgets` reads the widgets from the `look.json` that `design` writes. `haled` starts `hale-design` for the
assistant, and asks `hale-widgets` what it can enforce. `design` tells `haled` when a widget is gone. The patches of Memo need the tools of
`core`. `center` shows nothing with an older `haled`. So the five belong into one release.

**How far it was tested.** There are tests in each repository; scenes with honest, hostile and very large widgets in a Plasma without a
screen, also with the real `hale-design` (`tests/session/` in `desktop` and `design`); and a way back to the `hale-design` of 0.2 and forth
again (`tests/older.sh` in `design`). No commit speaks of the five together in an image, of Memo with a real model, of an update, or of a
real computer: take these as not tested.

### To take it up

Best in a folder of its own with fresh clones. First `git switch wip` in `core`, `design`, `desktop` and `center`; the others stay on `main`.
Tests read their neighbours, and `core` leaves its comparison with `design` out in silence when that is on `main`. Then in each of the four,
`core` first: `git merge origin/main && make check`. At last `memo-package`, with a clone of Memo beside it that has the patches of `main`
([step 1](docs/memo.md#1-a-clone-with-the-changes-in-it)):

    git -C memo-package worktree add ../memo-wip origin/wip                    # the old series with its 64 patches
    cd memo-hale && git checkout -B old 7276219c && git am --3way ../memo-wip/patches/*.patch
    git checkout main && git cherry-pick old~4..old                            # stops at handoff.md, which stays as Memo has it:
    git checkout --ours handoff.md && git add handoff.md && GIT_EDITOR=true git cherry-pick --continue
    cd ../memo-package && git worktree remove ../memo-wip && git switch wip
    git merge origin/main                                                      # README.md: keep both; scripts/patches.sh: that of main
    git rm patches/006[0-4]-*.patch && make patches MEMO_SRC=../memo-hale      # writes four new ones, and one in tests/

## Open

The heaviest first. Each point ends with what has to be true before it is deleted here.

1. **`wip`.** *Done when it is finished and released, or dropped. The owner decides which.*
2. **Never tested:** a real computer; *Send* with a real phone; a sign-in to a real account up to its end; an installation beside a real
   Windows (only beside a disk that looks like one, `tooling/vm/windows-disk.sh`). There was no independent security review, and
   `hale-guard` only watches: its mode is `watch`. *Done, one by one, when somebody did it and wrote down on what.*
3. **Memo's own way of updating** is built in and does nothing, because Memo comes with the image. *Done when the owner has said whether it
   stays, and if not, when it is out of every place in [this list](docs/memo.md#the-former-update-channel).*
4. **Flathub's key ends on 14 June 2027** (shown with the real key and a moved clock). Flatpak copies it when it first meets the shop and
   never looks into `/etc/flatpak/remotes.d` again, so every computer that is installed by then keeps the old one, and gets no apps. Flathub
   may hand the renewed key out by itself, as long as the old one counts; nobody knows yet. *Done when the renewed key is in
   `image/rootfs/etc/flatpak/remotes.d/flathub.flatpakrepo` and in `data/` of `installer`, and a service gives it once to the computers that
   have the old one: `flatpak remote-modify --system --gpg-import=FILE flathub`.*
5. **On an EFI partition that Hale shares with another system, a newer GRUB or shim of Fedora replaces that system's
   `EFI/Boot/bootx64.efi`**, which the installer had left alone. Fedora's `bootloader-update.service` does it (`bootupctl update`). Windows goes
   on starting, because its own loader and its entry in the firmware stay; what is lost is the way back on a computer that has forgotten its
   list of systems. Seen on 25 December 2026 on two of two machines, with files that only bootupd's notes called older; where Hale had an EFI
   partition of its own, nothing of the other system changed. *Done when `image` keeps that file through the update, for example with a drop-in for the service that
   puts it back when it is not Hale's, and the trial `beside` has seen it.*
6. **Chapter 5 of the contract does not name `mark`**, by which the engine knows the disk that a person chose. *Done when it says what the
   README of `installer` says.*
7. **Two small ones in `ui`.** `hale-auth-spare.service` has no limit for its restarts: without a display it starts again every 3 seconds.
   And a language that somebody writes into `/etc/locale.conf` by hand in single quotes counts as English for the login and the approval
   screen. *Done when each has its repair and a test.*
8. **The message about an update knows only its own session.** All of it is in `core/internal/session`; Hale Center always shows what is true.
   * A download that takes the place of the waiting version and then fails leaves the old message where it is, usually for an hour. Its button
     restarts into the version that runs already. The events do not show this; `bootc_status` does.
   * What another person of the same computer fetches or goes back to is not in the events of this session, so the message keeps its old number.
   * After a crash of `hale-session` it stands there without its button, and after a restart of `plasmashell` it is gone. Nothing renews it.
   * A click opens a second Hale Center when one is open.

   *Done, one by one, with a test in `update_test.go`.*

## Only the owner can do

* Give the word for tags, images and media.
* Give the website its own address, `hale.memocpp.com`. Until then it stays at `hale-linux.github.io`. In the DNS of `memocpp.com` at Cloudflare
  it takes one record: `CNAME`, name `hale`, target `hale-linux.github.io`, *Proxy status* off. **Only then, but at once,** enter the name in
  the repository `hale-linux.github.io` under *Settings, Pages, Custom domain*. Without the record nobody would reach the site, because the
  old address leads to the new one from then on; and a record whose name GitHub does not know yet can be claimed by anybody for a site of
  their own. When GitHub has its certificate, switch on *Enforce HTTPS*.
* Keep the signing key, the keys of the storage and the accounts; change the settings of the organisation.
* Decide about Memo's own repository.

Waiting for a decision: points 1 and 3 above; whether the branches that hold nothing are deleted.

## Keeping this page

**In:** what one cannot see in a minute from git or GitHub. The state of what is half done and why, what it waits for, what was never
tested, known faults without an issue, decisions that somebody waits for.

**Not in:** what was done (commits, releases); how things work (`docs/`); rules and decisions (AGENTS.md); ideas nobody has decided on; who
did it; a hole in security before its repair is out; names, addresses, keys. What one command shows is not copied here: name the command.

**How:** an entry says what, where, what is missing, and when it is done. Then it is deleted, not struck through, and the numbers below it
move up. The page stays below 150 lines: what needs more room is written down in the repository it is about, as the README of `design` does
on `wip`, and named here.

**When:** in the same sitting as the change, by the agent who leads, with the date above. After a release: the rows *Version*, *Memo* and
*Waiting for a tag*. In the first minutes of a session, compare it with what [the commands](AGENTS.md#the-first-ten-minutes) say, and
correct it before anything else.
