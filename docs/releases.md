# Versions, tags and updates

How a change becomes a version and reaches the computers of people. The installation medium is another matter: [iso.md](iso.md).

## In short

    git switch main && git pull --ff-only && make check
    git tag -a v0.2.2 -m "What is new, in one sentence"
    git push origin v0.2.2

**This is a release.** The workflow `.github/workflows/release.yml` in `image`, here called *the line*, finds the tag, builds the whole
system from the newest tag of every repository, tests it, starts it once, signs it, and publishes it with a number and notes. Every
installed Hale downloads it by itself and starts it with the next restart. Nobody is asked again on the way, so push a tag only when the
owner has asked for a release.

A commit without a tag reaches nobody. A new ISO is not needed.

## Where this stands (24 December 2026)

**No Hale has come out of the line yet.** 0.2 and 0.2.1 were published [by hand](#publish-an-image-that-was-built-elsewhere). The only full
run so far, with the tag `test`, built everything and then failed in *Start it*, although the system had started. More than an hour after
the workflow came to `main`, GitHub's clock had not started a single run. Known faults, all in `image`:

* **`release/start.sh`: every release stops here.** Its report and the login prompt share one serial line, and the prompt hangs up whoever
  writes there. *Start it* then says `the system did not start` about a good system.
* **`build/10-packages.sh`: a new build gives the accounts of some services other numbers** than the published image has. Files on an
  installed computer belong to numbers, so after an update `colord`, `geoclue`, `greetd` and others can lose theirs.
* `release/notes.sh`, line 14: a repository with more than about 20 commits since its last release ends *Fetch the sources* with exit code
  141 and no other word.
* `release.yml`, job `look`: it takes the commit of `image` from the moment when the run was created. By the code, a run that waited for
  another one does not see what that one wrote down, and publishes the same Hale again with the next number.
* `release.yml`, job `failed`: the issue says "Nothing reached the installed computers" also when only *Write it down* failed. Then the
  image is out.

The branches `try` of `image` and `tooling` hold repairs of the first two and more: a trial that builds the `main` branches in place of the
tags, compilers of a fixed version, smaller updates, and a workflow that installs and updates Hale in a virtual machine. This page describes
`main`. Before the first real release: repair these faults, let a run with [`test`](#a-trial-with-the-tag-test) go through, and see that the
clock starts runs. Whoever repairs a point deletes it here, and this chapter when all are gone.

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
menu, and as the name of a release in `image`. The line chooses it (`release/number.sh`): the last release with its last part raised by one
(after `0.2.9` comes `0.2.10`), or `VERSION` in `image/rootfs/usr/lib/os-release` on `main` if a person has raised that above it:
[a larger step](#4-a-larger-step-hale-03). One Hale can bring new tags of many repositories. A run that failed, and one with `test`, uses up
no number.

## What a version is, part by part

| Repository | How it gets a version | Where a number is seen |
|---|---|---|
| `core`, `guard` | the tag; no file is changed for it | `hale --version`, `hale-guard --version`: a commit |
| `center`, `apps`, `ui` | the tag; `version` in `Cargo.toml` stays `0.1.0` | `hale-center --version`, `hale-backup --version`: `0.1.0` |
| `brand`, `desktop`, `theme`, `boot`, `terminal`, `design`, `tooling` | the tag | nowhere; the `1.0` in `metadata.json` is for KDE |
| `memo-package` | the tag | `/usr/lib/memo/version`: Memo's number and the time of the build |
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
* In a published Hale `hale --version` shows the beginning of a commit and not the tag, because the line fetches single commits without
  tags. The tag stands beside that commit in [versions.txt](https://github.com/Hale-Linux/image/blob/main/release/versions.txt).

`release/versions.txt` in `image` is the truth about the published Hale, one line `repository tag commit` for each. The line writes it. A
repository that is not in it is not looked at; today these are `installer`, `iso`, `hale`, the website and `agents`.

## Before a tag

1. The owner has asked for this release. If you may not push to the repository, prepare everything and let the owner push the tag.
2. The change is on `main` and pushed: `git status -sb` shows only `## main...origin/main`. Never tag `wip`.
3. `make check` passed on this very commit. **The line does not do it for you.** `image` has no Makefile: `bash tests/release.sh` there.
4. It was tested as [testing.md](testing.md) asks. What people see was looked at, and a change to services, `/etc` or the start was tried as
   an *update*.
5. What it needs in other repositories is pushed too, and gets its tag as well: [repositories.md](repositories.md#what-depends-on-what).
6. The subjects since the last tag read well, they become the notes:
   `git log --no-merges --format='* %s' "$(git describe --tags --abbrev=0)"..`
7. You know what the next Hale will bring: `release/newest.sh release/versions.txt` in a clone of `image` lists every tag that is newer than
   the published Hale, and prints nothing when there is none.
8. You have the time to watch it until it is out.

## Making the tag

    git tag -a v0.2.2 -m "One sentence: what is new"
    git log -1 --oneline v0.2.2          # is it the right commit?
    git push origin v0.2.2

* Annotated (`-a`), so that it carries a date and a sentence. The line takes plain tags too, and reads the sentence of neither.
* **Only `vN.N.N` counts.** `v0.2`, `0.2.2`, `v0.2.2-test` and `v0.2.2-rc1` are ignored, and so is a tag lower than the last one.
* **Never move or reuse a tag that was pushed.** The line compares names, so a moved tag is ignored. A change needs the next number.
* **The first tag of a repository** can be any `vN.N.N`. It counts only when the repository has a line in `versions.txt`: `name - COMMIT`,
  with all 40 digits. How a repository is added: [changes.md](changes.md).
* **Several repositories for one change:** first push all commits, then all tags in one go, first those on which the others depend. The line
  takes all that it finds in one look. If it comes in between, the rest becomes a Hale of its own, an hour later. So the new state of each
  repository has to work with the published state of the others: the side that understands both comes first.
* **Pushed by mistake:** say so at once. `gh run list -R Hale-Linux/image -w release.yml -L 3` shows whether a run builds it. If none does,
  `git push origin --delete v0.2.2` takes it back. If one does, `gh run cancel RUN -R Hale-Linux/image` stops it as long as *Sign and
  publish* has not begun; delete the tag then. After that it is out, and only [the next version](#a-bad-version-is-out) helps.

## From the tag to the registry

The workflow [Release](https://github.com/Hale-Linux/image/actions/workflows/release.yml) starts at minute 7, 22, 37 and 52 of every hour.
GitHub may be late or leave one out. (It switches off a clock after 60 days without a commit; the workflow prevents that by enabling itself
with every look.) The job `look` asks every repository in `versions.txt` for its highest tag. If nothing is new, or if an open issue is
about exactly this list, it ends after some seconds: that is the usual run. Otherwise the list and the number are fixed, and the rest
begins:

| Job | Step | What happens | Took |
|---|---|---|---|
| `look` | | compares the tags, chooses the number | 7 s |
| `build` | *Make room* | empties GitHub's machine, lays out `/content` | 2.5 min |
| | *Fetch the sources* | `release/fetch.sh`, then the number in `os-release`, then the notes | 0.3 min |
| | *Compilers* | `setup.sh` and `toolchains.sh` of `tooling/colab` | 8.5 min |
| | *Parts* | `parts.sh`: builds 12 repositories, in two groups to save memory | 6 min |
| | *Test Memo* | `make check` of `memo-package`, with the Memo just built | 0.5 min |
| | *Image* | `build-image.sh`: Fedora's base and packages, the parts, checks, packing | 6.5 min |
| | *Start it* | `release/start.sh`: installs it into a file and starts that | 17 min, failed |
| `publish` | *Sign and publish* | `publish-image.sh`: checks, signs, sends it to the registry | 2 to 7 min by hand |
| | *Write it down* | the new `versions.txt` on `main`, and the release with its notes | not seen yet |
| `failed` | | only after a failure: opens an issue | |

The times are those of 24 December 2026; count on 45 minutes for a run.

* *Fetch the sources* takes every repository at its tagged commit, and lays the patches of `memo-package` over Memo.
* *Image* starts from today's `quay.io/fedora/fedora-bootc:45` with today's packages, and ends with `image/tests/image.sh` and
  `bootc container lint`.
* *Start it* waits at most 400 seconds for the login screen (`greetd`), the network and the firewall in a virtual machine.
* *Sign and publish* refuses an image without Hale's public key or one of its main programs. The target is `ghcr.io/hale-linux/hale:45`.
  Nobody is asked: the environment `release`, which holds the key, only demands that the run belongs to the branch `main`.

**What counts from where.** From `main` of `image`, at once and without a tag: the workflows, `release/`, `signing/`, and a `VERSION` that
was raised. From the newest *tag*: everything else in `image` (packages, `rootfs`, `build`, `tests/image.sh`) and all other repositories,
also `tooling/colab`. So a repair of a build script needs a tag in `tooling`, and this tag is a release too.

**What the line does not do.** It does not run `make check` of the repositories, except for Memo's package. It does not ask whether a tag
lies on `main`. It tries a new installation, never an *update*. It insists on three services only; others that did not start are printed in
the log as `HALE failed: …` and stop nothing. Read that line.

## On a computer

1. `hale-update.timer` looks 5 to 15 minutes after the start, then about every hour. Not at a bad moment: no internet, a connection paid by
   use, on battery with less than half left, or `"updates": "off"` in `/etc/hale/policy.json`. `journalctl -u hale-update -b` then says
   `not now: …`.
2. If the registry has a newer image with Hale's signature, `haled` downloads the layers that changed, with low priority, and puts them
   beside the running system. **Nobody is asked**: a timer of the system does it, and it can be taken back. As packages and compilers are
   taken fresh for every release, this is more than the program that changed.
3. The person gets one notification: *The system update is ready. Version 0.2.2 starts with the next restart.* No restart is forced.
4. After the next restart it runs. The version before stays, for going back.

Not waiting for the hour: Hale Center, *Updates*, *Look for an update*, then *Download*. Now a person asks, so the approval screen comes; in
the usual mode one holds Enter there. Then *Restart*. In a terminal: `hale status`, `hale update`.

From the push of the tag to an update that is ready: up to 15 minutes for the clock, 45 for the run, up to 70 for the computer.

## Watching it

    gh run list -R Hale-Linux/image -w release.yml -L 5           # a run of a few seconds only looked
    gh run watch RUN -R Hale-Linux/image                          # RUN is the long number in the list
    gh run view RUN -R Hale-Linux/image --log-failed | tail -60
    gh run download RUN -R Hale-Linux/image -n logs -D logs       # part-NAME.log, packages.log, start.log; kept for 7 days
    gh issue list -R Hale-Linux/image
    gh release view -R Hale-Linux/image                           # the newest Hale and its notes

It is out when three things are there: the release `0.2.2`, the new line in `versions.txt`, and the number in the registry:

    t=$(curl -s 'https://ghcr.io/token?scope=repository:hale-linux/hale:pull' | jq -r .token); r=https://ghcr.io/v2/hale-linux/hale
    get() { curl -sL -H "Authorization: Bearer $t" -H 'Accept: application/vnd.oci.image.manifest.v1+json' "$r/$1"; }
    get "blobs/$(get manifests/45 | jq -r .config.digest)" | jq '.created, .config.Labels["org.opencontainers.image.version"]'

**No run builds it after half an hour?** Is the tag `vN.N.N`, pushed, and higher than the last one? Is the repository in `versions.txt`? Is
an issue about the same list open? If all is well, the clock is late: [start the line now](#start-the-line-now).

**Another tag while a run is going** is not in that run, because its list is fixed. The next look finds it, and it becomes the next Hale.
One run works and one more can wait; when a newer one wants to wait, GitHub shows the older one as `cancelled`. That is normal. A run with
`test` occupies the line too.

## When a run fails

Before *Sign and publish* nothing has changed for anybody, and the number is free again. An issue *Hale 0.2.2 was not published
(1a2b3c4d5e6f)* opens in `image`; with `test` there is none. The word in brackets stands for this exact list of tags: while the issue is
open, the line does not try the list again.

| Failed step | Usual cause | Way out |
|---|---|---|
| *Fetch the sources*: `The new Memo does not fit: …` | Hale's patches and the new Memo | [a new Memo](#3-a-new-memo) |
| *Fetch the sources*: exit code 141 | the fault in `notes.sh`, see above | repair it on `main`, close the issue |
| *Compilers*, or any other word in *Fetch the sources* | a download from outside | close the issue |
| *Parts*: `NAME FAILED:` | that repository; see `part-NAME.log` | repair it there, new tag |
| *Test Memo* | a patch, or something new in Memo | `memo-package`, new tag |
| *Image* | Fedora renamed or dropped a package (`packages.log`), or a `FAIL` of `tests/image.sh` | the repository it names, new tag |
| *Start it* | see `start.log` | where the cause is, new tag; `start.sh` itself: on `main`, close the issue |
| *Sign and publish* | the registry, or something that the script misses | does the log say `published sha256:…`? Repeat the job |
| *Write it down* | `versions.txt` was changed meanwhile, or the release exists | **the image is out**; repeat the job, or do it by hand |

Three ways to go on:

* **A new tag**, when the fault is in a repository. The list is a new one then, so it is tried by itself although the issue is open. Close
  the old issue later.
* **Closing the issue** (`gh issue close ISSUE -R Hale-Linux/image`), when the cause was outside or the repair needed no tag. The next look
  builds the same tags again from the beginning, with the workflow as it is on `main` then.
* **Repeating the job**, when only `publish` failed: `gh run rerun RUN --failed -R Hale-Linux/image`. The finished image is kept for one day
  only. A repeated run uses the workflow of its first try, so a repair of the workflow does not count. Close the issue afterwards. Nobody
  has needed this yet.

Written down by hand, in a fresh clone of `image`. Do it before you close the issue, or the same tags are published once more:

    gh run download RUN -R Hale-Linux/image -n ready -D /tmp/ready          # kept for 7 days
    cp /tmp/ready/versions.txt release/versions.txt
    git commit -am "Write down what Hale 0.2.2 is made of" && git push origin main
    gh release create 0.2.2 -R Hale-Linux/image --target main --title "Hale 0.2.2" --notes-file /tmp/ready/notes.md

## The notes

`release/notes.sh` writes them: for each repository with a new tag the subjects of its commits since the tag before, newest first, without
merges, at most 20, and a link to all changes. So **the subject of a commit is the note**: "Keep the menu on the screen while Esc is held"
helps people, "fix field" does not. The line writes English only; those of 0.2.1 were written by hand in both languages. Notes can be made
better afterwards with `gh release edit 0.2.2 -R Hale-Linux/image --notes-file FILE`. Nothing reads them back.

## A trial with the tag `test`

    gh workflow run release.yml -R Hale-Linux/image -f tag=test -f anyway=true

Everything runs as for a release, but the image goes to `ghcr.io/hale-linux/hale:test`, which no computer follows. Nothing is written down,
there is no release, and no issue after a failure. `anyway=true` builds although no tag is new; without it such a run ends at once.

It takes the newest **tags**, not commits. It is good for trying the workflow, `release/` and today's packages of Fedora. It is **not** a
way to try a tag first: a tag that you push for it also goes to `45` with the next look. Commits without a tag are tried on a Colab machine:
[testing.md](testing.md). To use the result, install a virtual machine from it: [iso.md](iso.md#5-try-it).

## By hand

With the tag `45` both ways reach every computer. Each time the owner has to say yes.

### Start the line now

    gh workflow run release.yml -R Hale-Linux/image                       # as the clock does, but at once
    gh workflow run release.yml -R Hale-Linux/image -f anyway=true        # also when no tag is new

The second one is the way to **bring Fedora's repairs**. The line does not look at Fedora: without a new tag no security update of Fedora
reaches anybody, however old the published image is. How often this is done is not decided. The notes are then only their first line.

### Hold the line

    gh workflow disable release.yml -R Hale-Linux/image                   # no tag becomes a release any more
    gh workflow enable release.yml -R Hale-Linux/image                    # the next look takes everything that came meanwhile

For example while a bad version is looked into; nobody has needed it yet. It takes the owner's word. While it is off, the line cannot be
started by hand either. A look that ran at that very moment switches it on again, so check with
`gh workflow list -R Hale-Linux/image --all`. And do not forget the second command.

### Publish an image that was built elsewhere

Only when GitHub cannot build and the release cannot wait. 0.2 and 0.2.1 came out this way.

1. In `image`, right after the tags are pushed and before the clock comes, write down what this Hale is made of. Otherwise the line builds
   the same tags too.

       release/newest.sh release/versions.txt /tmp/next && cp /tmp/next release/versions.txt && git diff
       git commit -am "Write down what Hale 0.2.2 is made of" && git push origin main

2. Build it on a Colab machine: steps 1 to 3 in [iso.md](iso.md#making-one), the second way in step 3. They take what `versions.txt` names.
   The result is `/content/out/oci`.
3. Give it to GitHub. With the image on a computer that is signed in with `gh`:

       bash tooling/colab/release-image.sh OCI-FOLDER 0.2.2 notes.md

   It makes the release `0.2.2`, sends the image in pieces of 64 MB, goes on where it stopped when it is run again, and starts the workflow
   [Publish](https://github.com/Hale-Linux/image/actions/workflows/publish.yml). Without `gh` beside the image: pack it, put the file where
   an https address hands it out without a redirect, start the workflow yourself, and make the release by hand afterwards.

       tar -C OCI-FOLDER --sort=name --mtime=@0 --owner=0 --group=0 -cf hale-oci.tar . && sha256sum hale-oci.tar
       gh workflow run publish.yml -R Hale-Linux/image -f release=0.2.2 -f sha256=SUM -f address=https://… -f tag=45

   To try the way itself, take the tag `test`, which reaches nobody: as a fourth word of the script, or as `-f tag=test`. Give the script a
   name that is no number then, such as `trial`, and delete that release afterwards.

4. `gh run list -R Hale-Linux/image -w publish.yml`. The log of *Sign and publish* ends with `published sha256:… with 1 signature(s)`. If it
   fails, the computers have nothing new: repair and repeat, or take the commit of step 1 back.
5. The release has to have the plain number as its name (`gh release create` as above). The next number is counted from it.

## A bad version is out

1. **Tell the owner at once**: the number, what breaks, and for whom.
2. Whoever has it can go back: Hale Center, *Updates*, *Go back to it* beside the previous version, then a restart. If Hale does not start:
   Esc or F8 in the first second after switching on, *Previous version*; after a start that did not reach the login screen this menu comes
   by itself. Programs go back, files and settings stay. The computer does not take the same version again by itself, but it does take the
   next one.
3. Repair forward: `git revert` the commit, `make check`, next tag. Do not wait for the clock: [start the line now](#start-the-line-now).
4. Until that is out, more computers take the bad one every hour. The owner can put the version before back into the registry, where its
   signature still is. Computers that have the bad one do not go back by that, because an older image is never taken by itself, but the
   others stay where they are. There is no script for it, and it was never tried:

       skopeo copy --preserve-digests docker://ghcr.io/hale-linux/hale@sha256:OLD docker://ghcr.io/hale-linux/hale:45

   `OLD` stands in the log of its *Sign and publish*. It needs a token that may write packages of the organisation. Hale Center then offers
   the older image as "a new version" to people with the bad one; only the approval screen says that it is older, and asks for the password.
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

    cd core && git switch main && git pull --ff-only
    # find the cause, write a test that fails, repair it
    make check && git status --short                                      # only what you meant to change?
    git add -A && git commit -m "Look for updates again after the computer slept" && git push origin main
    git tag --sort=-v:refname | head -1                                   # v0.2.1
    # the owner has asked for the release
    git tag -a v0.2.2 -m "Updates are found after sleep" && git push origin v0.2.2
    gh run list -R Hale-Linux/image -w release.yml -L 3                   # soon a run that goes on for longer than some seconds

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

`cargo update` takes the newest commit on `main` of `ui` from GitHub, so `ui` has to be pushed first. `installer` needs the commit and no
tag for now: people get it with the next medium, and this alone is no reason to make one.

### 3. A new Memo

The owner sets the tag in Memo's repository, for example `v5.4.0`. **When Hale's patches fit, that is all**: the next look takes it, and
*Test Memo* tries it. To see whether they fit, without building anything:

    git clone https://github.com/Hale-Linux/image && cd image
    release/newest.sh release/versions.txt /tmp/next                      # prints "memo v5.3.0 v5.4.0 …" when the tag is there
    grep -E '^memo(-package)? ' /tmp/next > /tmp/memo.txt                 # before the tag: write "memo v5.4.0 COMMIT" into it by hand
    release/fetch.sh /tmp/memo.txt "$(mktemp -d)"; echo $?                # 0: they fit. 3: "does not fit: …" names the patch

When they do not fit, there are two cases. If other tags are new as well, Hale is published with the Memo of before, and an issue *The
newest Memo is not in Hale 0.2.2* names the patch. If Memo alone is new, the run fails. Either way the patches have to be adapted:
[memo.md](memo.md) says how. Check with the commands above that they fit the *tag*, because `make newer-memo` goes to the newest commit of
Memo's `main`. Then:

    git -C memo-package add patches && git -C memo-package commit -m "Adapt the changes to Memo 5.4.0"
    git -C memo-package push origin main
    git -C memo-package tag -a v0.2.2 -m "Memo 5.4.0" && git -C memo-package push origin v0.2.2      # with the owner's word

The next look takes both. Leave the issue open until then, and close it when the new Hale is out.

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

What else names the version: `README.md` and `tr/README.md` in `hale`, `Version` and `Stage` (*beta*) in `release.go` of the website, and
[HANDOFF.md](../HANDOFF.md). The word *beta* goes only when the owner says so. A new medium is a question of its own.

## Never

* Push a tag, start *Release* or *Publish* with `45`, or touch the registry without the owner's word.
* Move a tag, or delete a release with a plain number: the next number is counted from the releases, and one would be used twice.
* Change `versions.txt` on `main` to try something. What stands there is built into the next Hale, tag or not.
* Take out *Test Memo*, *Start it* or a check in `publish-image.sh` to get something through.
* Publish an image without a signature, or tell anybody to switch the check off.
* Delete `45` or anything called `sha256-….sig` in the registry. Without the signatures no computer accepts the images.
* Tag or build a release from `wip`.
