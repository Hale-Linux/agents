# Versions, tags and updates

How a change becomes a version and reaches the computers of people. The installation medium is another matter: [iso.md](iso.md).

## In short

    git switch main && git pull --ff-only && make check
    git tag -a v0.2.2 -m "What is new, in one sentence"
    git push origin v0.2.2

**This is a release.** In `image`, the workflow *Clock* finds the tag within ten minutes and starts the workflow *Release*, here called *the
line*. That one runs the tests of what changed, builds the whole system from the newest tag of every repository, starts it, lets the
published Hale take it as an update, signs it, and uses it as a person does: an old medium installs it, and an installed Hale takes it. Only
when all of that went well does anybody get it, with a number and notes. Every installed Hale downloads it by itself and starts it with the
next restart. Nobody is asked again on the way, so push a tag only when the owner has asked for a release.

A commit without a tag reaches nobody. A new ISO is not needed.

## Two kinds of numbers

**A repository** has its own number, as a tag `vMAJOR.MINOR.SMALL`. The numbers of different repositories have nothing to do with each
other; they all began at `v0.2.1`. The last one: `git fetch --tags && git tag --sort=-v:refname | head -1`. The next one:

| Raise | When | After `v0.2.1` |
|---|---|---|
| SMALL | a repair, a text, a colour | `v0.2.2` |
| MINOR | something new; everything that used the old still works | `v0.3.0` |
| MAJOR | others have to change with it | `v1.0.0` |

No program reads a meaning out of it. The line only asks whether a tag is higher than the last one. When in doubt, raise SMALL.

**Hale** has one number, such as `0.2.1`, without `v`. It is the only one that people see: in Hale Center, in `hale status`, in the boot
menu, and as the name of a release in `image`. The line chooses it (`release/number.sh`): the last published one with its last part raised
by one (after `0.2.9` comes `0.2.10`), or `VERSION` in `image/rootfs/usr/lib/os-release` on `main` if a person has raised that above it:
[a larger step](#4-a-larger-step-hale-03). One Hale can bring new tags of many repositories, or none and only Fedora's repairs. A run that
failed, and one with `test`, uses up no number.

## What a version is, part by part

| Repository | How it gets a version | Where a number is seen |
|---|---|---|
| `core`, `guard`, `center`, `apps` | the tag; no file is changed for it, `version` in a `Cargo.toml` stays `0.1.0` | `hale --version`, `hale-guard --version`, `hale-center --version`, `hale-backup --version`: the tag; in 0.2.1 a commit or `0.1.0` |
| `brand`, `desktop`, `theme`, `boot`, `terminal`, `ui`, `design`, `tooling` | the tag | nowhere; the `1.0` in `metadata.json` is for KDE |
| `memo-package` | the tag | `/usr/lib/memo/version`: Memo's number and the time of the last commit in `memo-package` |
| Memo | a tag in its own repository, by the owner | the same file |
| `image` | the tag, for its content; Hale's number is another thing | `/usr/lib/os-release` |
| `installer` | a tag, but it starts nothing; `Cargo.toml` stays `0.1.0` | `hale-install --version` |
| `iso` | a tag, but it starts nothing; its `rootfs/usr/lib/os-release`, by hand | `/etc/os-release` on the medium |
| `hale`, the website, `agents` | none: what is on `main` counts | the commit |

Everything down to `image` reaches people with the next Hale, `installer` and `iso` with the next medium, the rest with the push (the
website takes `hale` over within six hours).

* **A new version of an app** (Send, Free Up Space, Backup, First Steps) is a tag in `apps`; the four share it. Hale Center is a tag in
  `center`.
* Apps from Flathub, such as Firefox, are not ours. They have versions of their own and come through *Discover*.

[release/versions.txt](https://github.com/Hale-Linux/image/blob/main/release/versions.txt) in `image` is the truth about the published Hale,
one line `repository tag commit` for each. The line writes it. A repository that is not in it is not looked at; today these are `installer`,
`iso`, `hale`, the website and `agents`. Each image carries its own list as `/usr/share/hale/versions.txt`, with the tag before where
something is new; Hale Center makes the row *Renewed* from it. 0.2.1 does not have it yet.

## Before a tag

1. The owner has asked for this release. If you may not push to the repository, prepare everything and let the owner push the tag.
2. The change is on `main` and pushed: `git status -sb` shows only `## main...origin/main`. Never tag `wip`.
3. `make check` passed on this very commit; `image` has no Makefile, `bash tests/release.sh` there. The line runs it again, but without Qt's
   tools and Plasma: what those would find, nobody finds after you.
4. It was tested as [testing.md](testing.md#which-test-for-which-change) asks. What people see was looked at, and a change to services,
   `/etc` or the start was tried as an *update*. For several repositories at once, or anything that is built in another way than before:
   first [a trial](#a-trial-with-the-tag-test) with `main=true`. *Try* is part of it; look at its pictures.
5. What it needs in other repositories is pushed too, and gets its tag as well: [repositories.md](repositories.md#what-depends-on-what).
6. The subjects since the last tag read well, they become the notes:
   `git log --no-merges --format='* %s' "$(git describe --tags --abbrev=0)"..`
7. You know what the next Hale will bring: `release/newest.sh release/versions.txt` in a clone of `image` lists every tag that is newer than
   the published Hale, and prints nothing when there is none. With `--main` before it, it lists what is on `main` and not published.
8. The clock runs: `gh workflow list -R Hale-Linux/image --all` says `active` beside *Clock*. With `disabled_manually` a tag alone starts
   nothing. Then ask in the same message what shall follow the tag: [start the line once](#start-the-line-now) or
   [switch the clock on](#hold-the-line). Either takes every tag that waits.
9. You have the time to watch it until it is out.

## Making the tag

    git tag -a v0.2.2 -m "One sentence: what is new"
    git log -1 --oneline v0.2.2          # is it the right commit?
    git push origin v0.2.2

* Annotated (`-a`), so that it carries a date and a sentence. The line takes plain tags too, and reads the sentence of neither.
* **Only `vN.N.N` counts.** `v0.2`, `0.2.2`, `v0.2.2-test` and `v0.2.2-rc1` are ignored, and so is a tag lower than the last one.
* **Never move or reuse a tag that was pushed.** The line compares names, so a moved tag is ignored. A change needs the next number.
* **The first tag of a repository** can be any `vN.N.N`. It counts only when the repository has a line in `versions.txt`: `name - COMMIT`,
  with all 40 digits. How a repository is added: [the recipe](changes-system.md#add-a-repository-to-hale).
* **Several repositories for one change:** first push all commits, then all tags in one go, first those on which the others depend. The line
  takes all that it finds in one look. If it comes in between, the rest becomes a Hale of its own, an hour later. So the new state of each
  repository has to work with the published state of the others: the side that understands both comes first.
* **Pushed by mistake:** say so at once. `gh run list -R Hale-Linux/image -w release.yml -L 3` shows whether a run builds it already. As
  long as the job `publish` has not begun, take the tag back with `git push origin --delete v0.2.2`, stop the run with
  `gh run cancel RUN -R Hale-Linux/image`, and close the issue that this writes. After its step *Let the computers have it* it is out: leave
  the tag, and make [the next version](#a-bad-version-is-out). If it were gone, every later tag would be lower than the published one and
  not be taken.

## From the tag to the registry

**[Clock](https://github.com/Hale-Linux/image/actions/workflows/clock.yml)** looks every ten minutes (`release/look.sh`): it asks each
repository in `versions.txt` for its highest tag, and starts the line with the tag `45` when one is new. Its last step starts the next
*Clock*, which waits for ten minutes. So in the list of runs one always waits, and that is right. GitHub's own timer comes hours late; it is
only there to wind the clock up again if it ever stopped. The clock starts nothing

* while a run of the line has not ended, a trial included. The look after it takes what came meanwhile;
* while an issue of the line is open about exactly this list of versions: [when a run fails](#when-a-run-fails);
* when nothing is new. But **seven days after the last release it has the published versions built once more**, for what Fedora has repaired
  since, also when something newer is held up by an issue.

**[Release](https://github.com/Hale-Linux/image/actions/workflows/release.yml)**, the line, compares the tags once more. From then on the
list and the number are fixed:

| Job | Step | What happens | Took |
|---|---|---|---|
| `look` | | which versions, which number | 0.3 |
| `Tests of NAME` | | `release/check.sh`: `make check` of each repository with a new tag, all at the same time | 0.2 to 5 |
| `build` | *Make room* | lays out `/content`; clears GitHub's machine when less than 70 GB are free | 0 |
| | *Fetch the sources* | `release/together.sh`; then the number in `os-release`, the list for the image, the notes | 0.2 |
| | *Compilers* | `setup.sh` and `toolchains.sh` of `tooling/colab`, in versions that are written down there | 1.6 |
| | *Parts* | `parts.sh`: builds 12 repositories, in two groups to save memory | 5 |
| | *Test Memo* | `make check` of `memo-package`, with the Memo just built | 0.4 |
| | *Image* | `build-image.sh`: Fedora's base and packages, the parts, checks, packing | 4.6 |
| | *Start it* | `release/start.sh`: the new Hale in a virtual machine, see below | 3 to 6 |
| *The update from the published Hale* | | `release/start.sh` once more, on a machine of its own | 7 |
| `sign` | *Sign it and store it* | the only job that sees the key: `publish-image.sh` checks, signs and sends it as `hale:0.2.3`, which no computer follows | 2 |
| `try` | | calls the workflow *Try* with `hale:0.2.3`, see below | 10 to 15 |
| `try-again` | | only when that failed: the same on other machines | 10 to 15 |
| `publish` | *Let the computers have it* | `release/move.sh`: `45` moves to exactly the image that was tried | 0.5 |
| | *Write it down* | only for `45`: the new `versions.txt` on `main`, and the release with its notes | |
| | *What a person has to know* | only for `45`: closes the issues that are settled, writes new ones | |
| `failed` | | only for `45`, after a failure: a second run, then an issue | |

*Took* is in minutes, from runs of 24 and 25 December 2026; GitHub's machines differ by a factor of two. The update, `sign` and `try` run
beside the tests. A whole run takes 30 to 40, and up to 15 more when the trial needs its second try.

* *Tests of NAME* runs on Ubuntu, as root, with `HALE_LINT=optional`: the QML is not checked and no scene is played. For `image` it is
  `tests/release.sh`. Memo is tested in the job `build`. One failure here stops the publishing.
* *Fetch the sources* takes every repository at its tagged commit, and lays the patches of `memo-package` over Memo. When these two do not
  fit each other, one of them waits, and the rest goes on: [memo.md](memo.md#a-new-memo).
* *Image* starts from today's `quay.io/fedora/fedora-bootc:45` with today's packages, and ends with `image/tests/image.sh` and
  `bootc container lint`.
* *Start it*: the new Hale is installed into a file and started. The login screen has to come within 200 seconds; `haled`, the login, the
  network and the firewall have to run; **no service at all may have failed**; and the hourly look for updates has to work, by which it gets
  its own next version.
* **The update from the published Hale**, beside it on another machine: the published Hale is installed, takes the new one as an update,
  restarts, and has to pass the same without that last point.
* *Sign it and store it* refuses an image without Hale's public key or one of its main programs. It begins as soon as the image has started
  once. Nobody is asked: the environment `release`, which holds the key, only demands that the run belongs to the branch `main`.
* **`try`** uses the stored image as a person does: [what it does](testing.md#on-github-try). A machine can be slow and a download can break
  off, so a failure counts only when it comes twice. The pictures are in `try-NAME`, those of the second try in `try-NAME-again`.
* **`publish`** runs only when the tests, the update and one of the two trials have passed. It moves `45`, which computers follow, to the
  image that was tried, and refuses when this or a newer Hale is out or another run has taken the number. It needs no key. Afterwards
  nothing is tried again, because it is the same image.
* When Fedora has not made its base anew for 30 days, an issue says *Fedora 45 has come to its end*:
  [move to a new Fedora](changes-system.md#move-to-a-new-fedora).

**What counts from where.** From `main` of `image`, at once and without a tag: the workflows, `release/`, `signing/`, and a `VERSION` that
was raised. From the newest *tag*: everything else in `image` (packages, `rootfs`, `build`, `tests/image.sh`) and all other repositories,
also `tooling/colab`. So a repair of a build script needs a tag in `tooling`, and this tag is a release too. (*Publish* and *Try* are
different: they take `tooling` from `main`, so a repair in `tooling/vm` needs none. But a mistake there stops every Hale, because the line
uses *Try*.)

**What the line does not do.** It does not ask whether a tag lies on `main`. It tries the update from the published version and from 0.2.1,
not from those in between. Hale Center is the only program that it opens; Memo is started, but nobody talks to it. Nobody looks at the
pictures of a run that went well: `gh run download RUN -R Hale-Linux/image -n try-update -D shots`.

## On a computer

Each computer looks 5 to 15 minutes after its start and then about every hour. It downloads the layers that changed, with low priority, and
puts the new version beside the running one. **Nobody is asked.** The person gets one notification from Hale Center, *The system update is
ready. Version 0.2.3 starts with the next restart.* It stays until somebody answers it, and its button *Restart* opens Plasma's question
before a restart (0.2.2 and older: without the button, and gone after a while). No restart is forced, and the version before stays, for going
back. What can hold it up, and what happens in which order: [system.md](system.md#how-an-update-happens). Fedora's packages are taken fresh
for every release, so the download is usually more than the program that changed.

To have it at once: Hale Center, *Updates*, *Look for an update*, then *Download*. Now a person asks, so the approval screen comes; in the
usual mode one holds Enter there. Then *Restart*. In a terminal: `hale status`, `hale update`.

From the push of the tag to an update that is ready: up to 10 minutes for the clock, 30 to 40 for the run, up to 70 for the computer.

## Watching it

    gh run list -R Hale-Linux/image -w release.yml -L 5           # runs of the line; those of Clock: -w clock.yml
    gh run watch RUN -R Hale-Linux/image                          # RUN is the long number in the list
    gh run view RUN -R Hale-Linux/image --log-failed | tail -60
    gh run download RUN -R Hale-Linux/image -n logs -D logs       # part-NAME.log, packages.log, start.log and so on; kept for 7 days
    gh run download RUN -R Hale-Linux/image -n try-update -D shots   # pictures of the trial; kept for 14 days
    gh issue list -R Hale-Linux/image
    gh release view -R Hale-Linux/image                           # the newest Hale and its notes

It is out when three things are there: the release `0.2.2`, the new line in `versions.txt`, and the number in the registry:

    t=$(curl -s 'https://ghcr.io/token?scope=repository:hale-linux/hale:pull' | jq -r .token); r=https://ghcr.io/v2/hale-linux/hale
    get() { curl -sL -H "Authorization: Bearer $t" -H 'Accept: application/vnd.oci.image.manifest.v1+json' "$r/$1"; }
    get "blobs/$(get manifests/45 | jq -r .config.digest)" | jq '.created, .config.Labels["org.opencontainers.image.version"]'

**No run builds it after 20 minutes?** Go through [this list](troubles.md#a-tag-but-no-update).

**Another tag while a run is going** is not in that run, because its list is fixed. The clock finds it after the run, and it becomes the
next Hale. Runs that a person starts wait for each other: one works, one more can wait, and an older one that waited ends as `cancelled`.

## When a run fails

Before *Let the computers have it* nothing has changed for anybody, and the number is free again; the next attempt takes over the image that
lies under it. **A trial that failed is repeated at once, in the same run. Everything else that fails gets a second run by itself**, from
the beginning, because most failures are a download that broke. When it fails again, or when a run was stopped or ran out of time, an issue
opens in `image`. It names what did not work and the run, and the owner gets a message from GitHub. The word in brackets stands for this
exact list of tags: while the issue is open, the line does not try the list again. A run whose first trial failed and whose second passed
stays red in the list although that Hale is out.

| Title of the issue | What it means | Way out |
|---|---|---|
| *Hale 0.2.2 was not published (1a2b3c4d5e6f)* | nothing reached anybody; the text names what did not work, and after a trial the pictures are in `try-…-again` | one of the three below |
| *Hale 0.2.2 is out, but it is not written down (…)* | everybody gets it; *Write it down* failed | repeat the job within a week: that closes the issue too. Closed before, the same is built again under the next number |
| *Memo v5.4.0 does not fit Hale's changes v0.2.1; Memo waits* (*the changes wait*, *both wait*) | the rest goes on without what waits | [memo.md](memo.md#fit-the-patches-to-a-new-memo) |
| *A tag is lower than the published one* | a published tag was deleted, and that repository is stuck | a higher tag, or the right line in `versions.txt` when the tag was a mistake; then close it |
| *The clock cannot look for new tags* | GitHub or a repository does not answer. It goes on trying | close it when *Clock* is green again |

The first two are closed by the next Hale that comes out (the first not by one that was made for Fedora's repairs only), the third when both
are in a published Hale. A run with `test` gets no second run and no issue; its trial is repeated like every other.

Which step failed, what its words mean, and where the repair belongs: [troubles.md](troubles.md#a-failed-release-run). Then:

* **A new tag**, when the fault is in a repository. The list is a new one then, so it is tried by itself although the issue is open. It
  holds everything that waits: **as long as the faulty tag is the highest of its repository, it stops every Hale**, also one for a tag
  elsewhere. When a repair takes longer, take that tag away, with the owner's word: `git push origin --delete v0.2.2`.
* **Closing the issue** (`gh issue close ISSUE -R Hale-Linux/image`), when the cause was outside or the repair needed no tag. The next look
  builds the same tags again from the beginning, with the workflow as it is on `main` then.
* **Repeating the failed jobs**, `gh run rerun RUN --failed -R Hale-Linux/image`, within a week: when only `publish` failed, or when a trial
  failed twice for a reason outside of Hale or in the scripts of `tooling` (those count from `main`, without a tag). The image that lies in
  the registry is tried again, and nothing is built. For `update` and `sign` the finished image is needed, and that is kept for one day only.
  A repeated run uses the workflow of its first try, so a repair of the workflow does not count. When this or a newer Hale is out by then, or
  another run has taken the number, it refuses.

**While *Clock* is held,** neither a new tag nor a closed issue starts anything: [start the line](#start-the-line-now) yourself, with the
owner's word.

If the image is out and the job cannot be repeated any more, write it down by hand, in a fresh clone of `image`, and close the issue then:

    gh run download RUN -R Hale-Linux/image -n next -D /tmp/next            # kept for 3 days
    gh run download RUN -R Hale-Linux/image -n notes -D /tmp/notes          # kept for 7 days
    cp /tmp/next/versions.txt release/versions.txt                          # did Memo or its patches wait? Put the old line back
    git commit -am "Write down what Hale 0.2.2 is made of" && git push origin main
    gh release create 0.2.2 -R Hale-Linux/image --target main --title "Hale 0.2.2" --notes-file /tmp/notes/notes.md

## The notes

`release/notes.sh` writes them: in Turkish and English that the update comes by itself and holds Fedora's repairs; then for each repository
with a new tag the subjects of its commits since the tag before, newest first, without merges, at most 20, and a link to all changes. So
**the subject of a commit is the note**: "Keep the menu on the screen while Esc is held" helps people, "fix field" does not. Notes can be
made better afterwards with `gh release edit 0.2.2 -R Hale-Linux/image --notes-file FILE`. Nothing reads them back.

## A trial with the tag `test`

    gh workflow run release.yml -R Hale-Linux/image -f tag=test -f main=true      # what is on main in every repository, tagged or not
    gh workflow run release.yml -R Hale-Linux/image -f tag=test -f anyway=true    # the newest tags, with today's Fedora

Everything runs as for a release, *Try* included: the image is stored as `hale:test-new`, used there as a person does, and when that went
well `hale:test` moves to it. No computer follows either. Nothing is written down, there is no release, no second run and no issue. **The
first one is how to see before tagging whether the main branches go together.** It takes Memo at its newest tag. What is only on another
branch is tried on a Colab machine: [testing.md](testing.md#4-the-image). `test` is also what the workflow takes when no tag is given, and
`main` with the tag `45` is refused.

While a trial runs, the clock waits: a tag that is pushed now is built afterwards. When it has gone through, **look at the pictures**:
`gh run download RUN -R Hale-Linux/image -n try-update -D shots`. To use its result once more, 10 to 15 minutes:

    gh workflow run try.yml -R Hale-Linux/image -f tag=test

The medium of 0.2.1 [installs the trial there, and its own version, which then has to take it](testing.md#on-github-try). The same on a test
machine of your own, where you can look around afterwards: [way A](testing.md#other-images).

## By hand

Both workflows take `test` when no tag is given. **With `45` they reach every computer**, and each time the owner has to say yes.

### Start the line now

    gh workflow run release.yml -R Hale-Linux/image -f tag=45                     # as the clock does, but at once
    gh workflow run release.yml -R Hale-Linux/image -f tag=45 -f anyway=true      # also when no tag is new, for Fedora's repairs

### Hold the line

    gh workflow disable clock.yml -R Hale-Linux/image                             # no tag becomes a release any more
    gh workflow enable clock.yml -R Hale-Linux/image && gh workflow run clock.yml -R Hale-Linux/image     # go on

For example while a bad version is looked into. It takes the owner's word. A run of the line that has begun goes on; `gh run cancel` stops
it. `gh workflow list -R Hale-Linux/image --all` says `disabled_manually` as long as the clock is held; what it lists beside *Clock*,
*Release*, *Publish* and *Try* is left over from branches that are gone. Do not forget the second command: it switches the clock on **and**
winds it up, and then everything that came meanwhile is taken.

### Publish an image that was built elsewhere

Only when GitHub cannot build and the release cannot wait. 0.2 and 0.2.1 came out this way.

1. [Hold the line](#hold-the-line), or it builds the same tags too. Then write down in `image` what this Hale is made of:

       release/newest.sh release/versions.txt /tmp/next && cp /tmp/next release/versions.txt && git diff
       git commit -am "Write down what Hale 0.2.2 is made of" && git push origin main

2. Build it on a Colab machine: steps 1 to 3 in [iso.md](iso.md#making-one), the second way in step 3. They take what `versions.txt` names.
   The result is `/content/out/oci`.
3. Give it to GitHub. With the image on a computer that is signed in with `gh`:

       bash tooling/colab/release-image.sh OCI-FOLDER 0.2.2 notes.md 45

   It makes the release `0.2.2`, sends the image in pieces of 64 MB, goes on where it stopped when it is run again, and starts the workflow
   [Publish](https://github.com/Hale-Linux/image/actions/workflows/publish.yml). Without `gh` beside the image: pack it, put the file where
   an https address hands it out without a redirect, start the workflow yourself, and make the release by hand afterwards.

       tar -C OCI-FOLDER --sort=name --mtime=@0 --owner=0 --group=0 -cf hale-oci.tar . && sha256sum hale-oci.tar
       gh workflow run publish.yml -R Hale-Linux/image -f release=0.2.2 -f sha256=SUM -f address=https://… -f tag=45

   **This way has no trial of its own.** Send the image with `test` in place of `45` first, run *Try* with `tag=test`, and only then send it
   with `45`. The pieces in the release are deleted after each run, so they are sent twice; a file given with `address` stays. For `test` the
   script wants a name such as `0.2.2-test`; delete that release afterwards.

4. `gh run list -R Hale-Linux/image -w publish.yml`. The log of *Sign and publish* ends with `published sha256:… with 1 signature(s)`. If it
   fails, the computers have nothing new: repair and repeat, or take the commit of step 1 back.
5. The release has to have the plain number as its name (`gh release create` as above). The next number is counted from it. Then let the
   line go on. In such a version the row *Renewed* in Hale Center stays empty: only the line puts the list for it into the image.

## A bad version is out

1. **Tell the owner at once**: the number, what breaks, and for whom.
2. Whoever has it can go back: Hale Center, *Updates*, *Go back to it* beside the previous version, then a restart. Programs go back, files
   and settings stay. The computer does not take the bad version again by itself. The next one comes by itself, **but not when people went
   back to 0.2 or 0.2.1**: these have to fetch it with `sudo bootc upgrade` in the terminal and restart.

   If Hale does not start: Esc or F8 in the first second after switching on, then *Previous version*. **That counts for one start only.** So
   tell people the second step as well. Step by step, with what is different on 0.2 and 0.2.1:
   [troubles.md](troubles.md#a-computer-that-does-not-start).
3. Repair forward: `git revert` the commit, `make check`, next tag. Do not wait for the clock: [start the line now](#start-the-line-now).
4. Until that is out, more computers take the bad one every hour, so be quick. The owner can [hold the line](#hold-the-line), so that
   nothing else is built on top. **Never point `45` back to the version before.** Played through with the real `bootc`: a computer that has
   seen the newer one and not fetched it yet goes on offering a version that is not there, fails every hour, and drops an update that
   waited, until the next release. The way back for everybody is a higher number with the old content.
5. Leave the release and its number in place. Say in its notes what was wrong.

The worst case is a version that can no longer update itself. Then step 2 is all that is left, and every person has to do it. That is why
anything that touches `haled`, the network, `/etc` or the start is tried as an update first.

## The signature

Computers install only what is signed with Hale's key. The public half is `image/signing/hale.pub`; it is in every image, and on the media
since 0.2. The private half and its passphrase are secrets of the environment `release` in `image`, which only runs of the branch `main` can
use, and the owner has them. No agent needs to see them. `publish-image.sh` refuses an image that carries another public key.

There is **no way to change the key** yet. An image trusts exactly one, so a new one would first have to come with an image that is signed
with the old one and trusts both. Media that were made before would accept only the old one. If the key is lost, installed computers can
never be updated again; if it leaks, somebody else can update them. In both cases: the owner, at once.

## Examples

The repositories lie side by side in one folder, and the examples start in it. The numbers stand for the next free ones.

### 1. A repair in one program

A new version of an app of Hale is made in the same way: `center` for Hale Center, `apps` for the small ones.

    cd core && git switch main && git pull --ff-only
    # find the cause, write a test that fails, repair it
    make check && git status --short                                      # only what you meant to change?
    git add -A && git commit -m "Look for updates again after the computer slept" && git push origin main
    git tag --sort=-v:refname | head -1                                   # v0.2.1
    # the owner has asked for the release
    git tag -a v0.2.2 -m "Updates are found after sleep" && git push origin v0.2.2
    gh run list -R Hale-Linux/image -w release.yml -L 3                   # after ten minutes at the latest a new run, if the clock is on

### 2. A change in the toolkit `ui`

`center`, `apps` and `installer` build the toolkit in, at the commit that their `Cargo.lock` names. A tag in `ui` changes only what `ui`
installs itself: the login screen, the approval screen and the password window.

    cd ui && git switch main && git pull --ff-only                        # change it, make check
    git commit -am "Scroll to a text field when Tab reaches it" && git push origin main && cd ..
    for r in center apps installer; do
        git -C $r switch main && git -C $r pull --ff-only
        (cd $r && cargo update -p hale-ui && make check) || break         # changes only Cargo.lock; look at the pictures too
        grep -o 'Hale-Linux/ui#[0-9a-f]*' $r/Cargo.lock                   # has to be the commit that ui has now
        git -C $r commit -am "Take the newer toolkit: Tab scrolls to a field" && git -C $r push origin main
    done
    # the owner has asked for the release
    for r in ui center apps; do git -C $r tag -a v0.2.2 -m "Tab scrolls to a field"; done
    for r in ui center apps; do git -C $r push origin v0.2.2; done

`cargo update` takes the newest commit on `main` of `ui` from GitHub, so `ui` has to be pushed first. When the change can be seen, the loop
stops at `installer`, after `center` and `apps` are pushed: [why, and how to go on](repositories.md#the-toolkit). `installer` needs the
commit and no tag for now: people get it with the next medium, and this alone is no reason to make one.

### 3. A new Memo

The owner sets the tag in Memo's repository, for example `v5.4.0`. **When Hale's patches fit, that is all**: the next look takes it, and
*Test Memo* tries it. What the line does when they do not fit, and how to see it beforehand: [memo.md](memo.md#a-new-memo). Then the patches
have to be adapted: [how](memo.md#fit-the-patches-to-a-new-memo). At the end:

    git -C memo-package add patches && git -C memo-package commit -m "Adapt the changes to Memo 5.4.0"
    git -C memo-package push origin main
    git -C memo-package tag -a v0.2.2 -m "Memo 5.4.0" && git -C memo-package push origin v0.2.2      # with the owner's word

The next look takes both, and the issue is closed when the new Hale is out.

### 4. A larger step: Hale 0.3

    cd image && git switch main && git pull --ff-only
    sed -i -e 's/^VERSION=.*/VERSION="0.3"/' -e 's/^PRETTY_NAME=.*/PRETTY_NAME="Hale 0.3"/' rootfs/usr/lib/os-release
    release/number.sh rootfs/usr/lib/os-release 0.2.7                     # 0.2.7 stands for the last release; it has to print 0.3
    bash tests/release.sh
    git commit -am "This is version 0.3" && git push origin main
    # the owner has asked for the release
    git tag -a v0.3.0 -m "Hale 0.3" && git push origin v0.3.0

From that commit on the next Hale is called 0.3, **whichever repository's tag starts it**. After it come 0.3.1, 0.3.2 and so on by
themselves. `VERSION` is two or three plain numbers in quotes; anything else stops the job `look`. 1.0 goes the same way.

**The tag of `image` alone brings only what is in `image`.** What else is on `main` and shall be part of 0.3 needs its tag too, set together
with this one: `release/newest.sh --main release/versions.txt` lists it. So ask the owner two things in one message: whether all of that
goes out, and whether what is on `wip` shall be part of it (it is [not finished](../HANDOFF.md#wip-widgets-and-free-shapes)). Then comes a
trial of `main`, a look at its pictures, and all tags in one go.

What else names the version: `README.md` and `tr/README.md` in `hale`, and [HANDOFF.md](../HANDOFF.md). The website needs nothing: its pages
ask GitHub for the newest release and show its number (`assets/version.js`). What stands in its `release.go` belongs to the medium, and the
page names that file beside the sum. The word *beta* is `Stage` there; it goes only when the owner says so. A new medium is a question of
its own.

## Never

* Push a tag, start *Release* or *Publish* with `45`, or touch the registry without the owner's word.
* Move a tag that was pushed, delete one that is published, or delete a release with a plain number: the line counts from them.
* Change `versions.txt` on `main` to try something. What stands there is built into the next Hale, tag or not.
* Take out the tests, *Start it*, the trial or a check in `publish-image.sh` to get something through.
* Publish an image without a signature, or tell anybody to switch the check off.
* Delete `45`, a name like `0.2.2`, or anything called `sha256-….sig` in the registry. Without its signature no computer accepts an image.
* Tag or build a release from `wip`.
