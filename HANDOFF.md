# Handoff

Where the project stands, for whoever takes it up next. **Whoever changes the state updates this page in the same sitting**: correct what is
no longer true, do not add a diary. What belongs here and what does not: [Keeping this page](#keeping-this-page). History is in the commits
and in the [releases](https://github.com/Hale-Linux/image/releases).

*Last change: 24 December 2026*

## Now

| | |
|---|---|
| Version | **0.2.1 beta**, out since 24 December 2026 |
| Channel | `ghcr.io/hale-linux/hale:45` for every computer, `hale:test` for nobody |
| What it is made of | [versions.txt](https://github.com/Hale-Linux/image/blob/main/release/versions.txt) |
| How it gets out | by hand with *Publish*; the release line has not brought out a version yet, see [Open](#open), 1 |
| Base | Fedora bootc 45, Plasma 6.8 |
| Memo | 5.3.0 and five commits more (`7276219c`), with the 59 patches of `memo-package` |
| Tags | every repository but `agents` has `v0.2.1` as its first version tag; tags such as `0.2` in `image` are the numbers of Hale itself |
| Waiting for a tag | `center`: the row *Renewed* on the page Updates. It stays empty until `image` brings the list it reads, see [Open](#open), 1 |
| Medium | one for 0.2.1 is made, but nobody can download it: `Download` in `release.go` of the website is empty. [More](docs/iso.md#where-this-stands) |
| Website | https://hale-linux.github.io |

## Branches

| Branch | In | What is on it |
|---|---|---|
| `main` | every repository | what the next tag sends out |
| `wip` | `core`, `design`, `desktop`, `center`, `memo-package` | widgets and free shapes, see below |
| `wip` | `apps`, `brand`, `installer`, `theme`, `ui` | nothing that `main` does not have |
| `try` | `image`, `tooling` | the release line made anew, see [Open](#open), 1. Somebody is at work there: do not push to it |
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
| `memo-package` | patches 0061 to 0064: Memo writes widgets, looks whether they work and repairs them. For 0060 see [Open](#open), 7 |

Read first, on `wip`: chapter 8 of `CONTRACTS.md` in `core`; the chapter *Widgets* in the README of `desktop`; the chapters *Shapes of the
strip and the sheets* and *look.json* in the README of `design`.

**What is missing**, in the order in which it is best done:

1. `main` has to go into `wip`. On 24 December the two fitted in all five without a conflict
   (`git merge-tree --write-tree origin/main origin/wip` ends with 0). Whether the tests pass afterwards was not tried.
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

**To take it up**, in each of the five, `core` first: `git switch wip && git merge origin/main && make check`.

## Open

The heaviest first. Each point ends with what has to be true before it is deleted here.

1. **The release line has not brought out a version yet.** On `main` it builds everything and then always fails at the last step, and there
   are more faults: [the list](docs/releases.md#where-this-stands). Until they are repaired there, a tag brings an issue
   and no update, and a version is published by hand. The repairs are on the branch `try` of `image` and `tooling`, with much that is new: a
   clock of its own, a second try after a failure, the tests of what changed, the new system also tried as an update, `test` when no tag is
   given, smaller updates, fixed numbers for the accounts of services, and workflows that install and update Hale in virtual machines.
   `git log --reverse origin/main..origin/try` tells it. *Done when a run to `test` is green and a tag after it has reached `45`.*

   **This guide describes `main`.** When `try` goes there, these places follow in the same sitting: in `releases.md` nearly every chapter
   from *Where this stands* to *By hand*; in `testing.md` the levels 4 to 6; in `troubles.md` *A tag, but no update* and *A failed release
   run*; in `iso.md` *Where this stands*; in `system.md` the number of layers and note 3; in `changes.md` the recipes for a package (a new
   account gets a line in `packages/accounts.txt`) and for a new Fedora; rule 1 of AGENTS.md; and this page.
2. **The pictures of the ready designs on the website** (`assets/looks/`, all but `menu.webp` and `panel.webp`) show the strip as it was
   before 0.2.1. How they are made: *Build and test* in the README of `design`. *Done when the strip in them is the present one.*
3. **Documents in `hale`** that are behind, in English and Turkish. *Done when they say what is.*
   * `docs/install.md` does not name the pages for the look and the profile picture.
   * `docs/building.md`: the table lacks `design` and `apps`; step 4 leaves out `memo-package-medium`, and without it nobody can sign in to
     a subscription for Memo while installing.
   * `docs/updates.md`: the last step of *A new version* speaks of an approval. The update that comes by itself asks for none.
   * `docs/use.md` and `docs/faq.md` do not say that *Previous version* in the boot menu counts for one start only.
   * The pictures `installer-*.webp` and `login-screen.webp` are older than these screens.
4. **`wip`.** *Done when it is finished and released, or dropped. The owner decides which.*
5. **Never tested:** a real computer; *Send* with a real phone; a sign-in to a real account up to its end; an installation beside a real
   Windows (only beside a disk that looks like one, `tooling/vm/windows-disk.sh`). There was no independent security review, and
   `hale-guard` only watches: its mode is `watch`. *Done, one by one, when somebody did it and wrote down on what.*
6. **Memo's own way of updating** is built in and does nothing, because it has neither an address nor a key: Memo comes with the image. Its
   units are switched on all the same, and the installer calls it. *Done when the owner has said whether it stays, and if not, when it is
   out of every place in [this list](docs/memo.md#the-former-update-channel).*
7. **One repair is only on `wip`:** patch 0060 of `memo-package`. On `main`, giving up the sign-in to another assistant does not stop the
   installation of its program. *Done when it is on `main` without the patches for widgets.*
8. **The five visual rules** in the README of `brand` are older than the desktop: "a box is never a button", one radius of 5, everything on
   the horizon. *Done when the owner has said which holds, and the README and the desktop agree.*
9. **Small ones.**
   * `tooling/colab/shot.sh` calls `/content/scripts/in-root.sh`; that script is in `tooling/colab`.
   * In `apps` and `design` nobody can report a hole in private, although `SECURITY.md` of `hale` says so for every repository.
   * The contract is behind the code: chapter 5 lacks `mark` of a disk and the step `engine`, and chapter 2 says that no part switches on
     units, but `boot` and `desktop` link theirs themselves.

## Only the owner can do

* Give the word for tags, images and media.
* Keep the signing key, the keys of the storage and the accounts; change the settings of the organisation, such as the private reports in
  point 9.
* Decide about Memo's own repository.

Waiting for a decision: points 4, 6 and 8 above; whether the branches that hold nothing are deleted; where the medium is offered for
download.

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
