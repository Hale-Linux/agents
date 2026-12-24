# Versions, tags and updates

## In short

    git switch main && git pull && make check
    git tag -a v1.2.3 -m "What is new, in one sentence"
    git push origin v1.2.3

That is the whole release. Do it only when the owner has asked for it.

## What happens then

1. `image/.github/workflows/release.yml` looks **every quarter of an hour** at the tags of all repositories in
   `image/release/versions.txt`, Memo included. GitHub sometimes starts such clocks late.
2. It fetches exactly the tagged commits and builds everything. It runs the tests of Memo and of the image, and starts the image once in a
   virtual machine.
3. It signs the image and publishes it as `ghcr.io/hale-linux/hale:45`, writes the new `versions.txt` and makes a release in `image` with notes.
4. Computers look a few minutes after the start and then **every hour**. The download runs by itself, unless the connection is paid by use or the
   battery is low.
5. Hale Center, *Updates*, shows it. One approval; it starts with the next restart.

It is not immediate: waiting for the clock, building, and the hour of the computer add up. *Look for an update* in Hale Center skips the last part.

## Two kinds of numbers

* **A repository** has tags `vMAJOR.MINOR.SMALL`: small for a repair, minor for something new, major when others have to change with it. Numbers of
  different repositories are independent; they started together at `v0.2.1`. Look at the last one: `git tag --sort=-v:refname | head -1`.
* **Hale** has a number of its own, such as `0.2.1`. The line counts up its last part. For a larger step (`0.3`) raise `VERSION` and
  `PRETTY_NAME` in `image/rootfs/usr/lib/os-release`, and tag `image`.

Rules for tags:

* Only `vN.N.N` counts. `v1.2.3-test` reaches nobody.
* **Never move or reuse a tag.** The line ignores a moved tag. Make the next number.
* Tag commits that are on `main` and pushed.
* Several repositories for one change: push all, then tag all within a few minutes.
* `installer` and `iso` may be tagged, but only a new medium brings them to people: [iso.md](iso.md).

## Notes

The line takes the subjects of the commits since the last tag. So the commit message *is* the release note: write what changes for the person.

## Watching it

    gh run list -R Hale-Linux/image -w release.yml -L 5
    gh release view -R Hale-Linux/image
    gh issue list -R Hale-Linux/image

**When it fails** nothing is published, and an issue with the link to the run opens. The same versions are not tried again while the issue is
open. Repair, push, and make a **new tag**; that is tried by itself. If the cause was outside (network, GitHub), close the issue and the line
tries again. When a new Memo does not fit Hale's changes, the rest is published with the Memo before: [memo.md](memo.md).

By hand: *Run workflow* in *Release*. The tag `test` reaches nobody; `45` reaches everybody and needs the owner's word. `publish.yml` signs and
publishes an image that was built elsewhere; it is for emergencies.

## When a bad version is out

1. Tell the owner at once.
2. People can go back themselves: Hale Center or the entry in the boot menu starts the version before.
3. Repair forward: revert the commit, `make check`, next tag. Computers never install an older image by themselves, so putting the old one back does
   not help.

## The signature

Computers accept only images signed with Hale's key; the public half is `image/signing/hale.pub`. The private half is a secret of the environment
`release` of the repository `image`, usable only from `main`, and with the owner. No agent needs to see it. If it is lost, installed computers can
never be updated again; if it leaks, somebody else can update them.
