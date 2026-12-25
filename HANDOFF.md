# Handoff

Where the project stands, for whoever takes it up next. **Whoever changes the state updates this page in the same sitting**: correct what is
no longer true, do not add a diary. What belongs here and what does not: [Keeping this page](#keeping-this-page). History is in the commits
and in the [releases](https://github.com/Hale-Linux/image/releases).

*Last change: 25 December 2026*

## Now

| | |
|---|---|
| Version | **0.2.1 beta**, out since 24 December 2026, made of [versions.txt](https://github.com/Hale-Linux/image/blob/main/release/versions.txt) |
| Channel | `ghcr.io/hale-linux/hale:45` for every computer; `hale:test` for nobody, today a trial that calls itself 0.2.2 |
| How it gets out | through the release line in `image`. It has not brought out a version yet and its clock is switched off: [Open](#open), 1 |
| Base | Fedora bootc 45, Plasma 6.8 |
| Memo | 5.3.0 and five commits more (`7276219c`). Its tag `v5.3.1` waits for the next release; `memo-package` on `main` is made for it |
| Tags | every repository but `agents` has `v0.2.1` as its first version tag; tags such as `0.2` in `image` are the numbers of Hale itself |
| Waiting for a tag | most of the repositories: `release/newest.sh --main release/versions.txt` in a clone of `image` lists them. `tooling` and `image` [have to be in the first release](docs/releases.md#where-this-stands) |
| Medium | one for 0.2.1 is made, but the website does not offer it: `Download` in its `release.go` is empty. [What it lacks](docs/iso.md#where-this-stands). What came to `installer` and `iso` since waits for the next one |

## Branches

| Branch | In | What is on it |
|---|---|---|
| `main` | every repository | what the next tag sends out |
| `wip` | `core`, `design`, `desktop`, `center`, `memo-package` | widgets and free shapes, see below |
| `second` | `core`, `boot`, `installer` | repairs, see below. Somebody was at work there on 25 December: do not push to it |
| `wip` | `apps`, `brand`, `installer`, `theme`, `ui` | nothing that `main` does not have |
| `attack`, `release-0.2`, `screens`, `login`, `new-look` | `guard`, `hale`, `installer`, `ui`, `desktop` | old; all of it is on `main` |

Tag only what is on `main`: the release line looks at tags and not at branches, so a tag on `wip` reaches everybody too. Do not merge `wip`
into `main` without the owner. Repairs go to `main` and are then taken into `wip`, not the other way round.

**`second`** goes to `main` when it is finished. `core`: computers look for a new version on every connection and say what stands in its
way. `boot`: a start is good only when the login screen was really shown, and a session in Windows beside Hale is no failed start.
`installer`: after a failure it takes the system of the medium. Then these follow: [when an update waits](docs/system.md#by-itself),
[the black login screen](docs/troubles.md#a-computer-that-does-not-start), [what an old medium does](docs/iso.md#what-an-old-medium-does).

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

1. **The release line has not brought out a version yet.** It is on `main` since the evening of 24 December. Three trials with what was on
   `main` went through it, the last one with Memo 5.3.1 and `image` at `5ffdbed`
   ([run](https://github.com/Hale-Linux/image/actions/runs/51683830742)). The medium of 0.2.1 installed this one, and an installed 0.2.1 took
   it, in Hale Center and by itself ([run](https://github.com/Hale-Linux/image/actions/runs/51688451406)). Not run yet: what came to `main`
   after that, and what happens only with the tag `45`, such as the issues, the second try and the lasting name of a version.
   ***Clock* is switched off by hand, so a tag starts nothing.** *Done when the owner has let it be
   [switched on](docs/releases.md#hold-the-line), a tag has reached `45` by itself, and the run of `try.yml` after it was green.* Then
   [the chapter about it](docs/releases.md#where-this-stands) goes as well.
2. **The pictures of the ready designs on the website** (`assets/looks/`, all but `menu.webp` and `panel.webp`) show the strip as it was
   before 0.2.1. How they are made: *Build and test* in the README of `design`. *Done when the strip in them is the present one.*
3. **Documents that are behind.** *Done when they say what is, in English and Turkish.*
   * `docs/use.md` and `docs/faq.md` of `hale` do not say that *Previous version* in the boot menu counts for one start only, and what to do
     then: [the steps](docs/troubles.md#a-computer-that-does-not-start).
   * The pictures `installer-*.webp` and `login-screen.webp` there are older than these screens.
4. **`wip`.** *Done when it is finished and released, or dropped. The owner decides which.*
5. **Never tested:** a real computer; *Send* with a real phone; a sign-in to a real account up to its end; an installation beside a real
   Windows (only beside a disk that looks like one, `tooling/vm/windows-disk.sh`). There was no independent security review, and
   `hale-guard` only watches: its mode is `watch`. *Done, one by one, when somebody did it and wrote down on what.*
6. **Memo's own way of updating** is built in and does nothing, because Memo comes with the image. *Done when the owner has said whether it
   stays, and if not, when it is out of every place in [this list](docs/memo.md#the-former-update-channel).*
7. **Chapter 5 of the contract does not name `mark`**, by which the engine knows the disk that a person chose. *Done when it says what the
   README of `installer` says.*

## Only the owner can do

* Give the word for tags, images and media.
* Keep the signing key, the keys of the storage and the accounts; change the settings of the organisation.
* Decide about Memo's own repository.

Waiting for a decision: points 1 (switching *Clock* on), 4 and 6 above; whether the branches that hold nothing are deleted; where the
medium is offered for download.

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
