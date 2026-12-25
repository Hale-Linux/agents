# Recipes for the system

What the assistant may do, and everything below the desktop. How a recipe begins and ends, and what *Tag*, *Existing computers*, *a running
Hale*, *an unpacked image* and *the contract* mean here: [changes.md](changes.md#how-every-recipe-begins-and-ends). Read that first.

* **Assistant:** [something it may do](#add-an-action-for-the-assistant), [rule of the guard](#change-a-rule-of-the-guard)
* **System:** [package](#add-or-remove-a-fedora-package), [service](#turn-a-service-on-or-off),
  [kernel, SELinux, firewall](#change-the-kernel-selinux-or-the-firewall)
* **Start and installation:** [installer](#change-the-installer), [boot screen, boot menu](#change-the-boot-screen-or-the-boot-menu)
* **Hale as a whole:** [new Fedora or Plasma](#move-to-a-new-fedora), [repository](#add-a-repository-to-hale)

## Add an action for the assistant

The example is `power_profile` of the tool `sys_kde_control`. All files are in `core` unless another repository is named.

1. **The contract first:** the table in chapter 3.1, the tier by chapter 3.2. What cannot be taken back is `critical`. There is no action
   that runs a given command as root, and none is added.
2. **The action** is a `Def` in one of the lists in `internal/action/` (`desktop.go`, `network.go`, `services.go`, `packages.go`, …):

       {Tool: toolDesktop, Name: "power_profile", Tier: policy.Session, Lane: "power", Args: []Arg{{Name: "profile",
           Required: true, Check: oneOf("power-saver", "balanced", "performance")}}, Plan: powerProfile},

   `Check` knows one way to write a value and refuses all others; more checks are in `check.go`. Actions with the same `Lane` run one after
   the other. A new list has to be named in `all` in `action.go`.
3. **The plan** looks at the computer and changes nothing. It has `Titles` for every point of its life (`Will`, `Doing`, `Done`, `Failed`,
   `Refused`), `Rows` for the approval screen, `Undo`, and `Nothing` when all is so already. Its `Do` does the work, **looks whether it
   worked**, and returns the way back: `Back: back(toolDesktop, "power_profile", map[string]string{"profile": now})`. A failure is
   `problem("…", "…", output)`: Turkish, English, what the program said. Programs are started through `w.Programs` with separate arguments,
   never through a shell. What only takes back something else has `Internal: true`.
   **What belongs to the person** (desktop, windows, sound, settings of KDE) is done as that person, never as root: with
   `Program{As: c.UID, …}`, or with `sessionCall` on their bus. The models are in `look.go`: `themeApply` starts a program, `moodApply` calls
   the bus. (`power_profile` asks a service of root.) A setting of KDE is written with `/usr/bin/kwriteconfig6 --notify …`, as in
   `internal/session/looks.go`; without `--notify` the running desktop does not notice.
4. **The words** of the step in `internal/words/words.go`, at most 32 characters each, first while it runs, then afterwards:
   `"sys_kde_control/power_profile": p("Güç ayarını değiştiriyor", "Güç ayarını değiştirdi",
   "Changing the power mode", "Changed the power mode"),`
   and its group in `internal/action/kinds.go`, from which Hale Center shows what Memo may do.
5. **Tests** in `internal/action/`. `TestEveryAction` gets a line such as
   `{kde, "power_profile", args{"profile": "power-saver"}, nil, "Güç tasarrufu açıldı", "", "", true},` whose last word says that it can be
   taken back. What is refused stands in `TestImpossible`, wrong values in `TestBadRequests`, what goes wrong in `TestFailures`, and what
   Memo sends in `internal/memotest/memotest.go`. An action without a line there, without words or without a group fails. In `fake_test.go` a
   program that is new to the tests gets a function in `programs` (otherwise: `unexpected program: …`), and what the action changes goes into
   `state()`, or the test of taking it back compares nothing. Add the request to `TestWhoRunsWhat`, too, and its program to `asPerson` there
   when it runs as the person: no test notices that it is missing.
6. **Memo's side** is a patch: [memo.md](memo.md#make-change-or-drop-a-patch). `memo-package/patches/0035-*.patch` shows its three places:
   * `internal/agent/tools_os.go`: the entry in `osToolSpecs` gets the action in `enum`, its arguments, and a phrase in the description.
   * `internal/agent/compact_tools.go`: the line of the group in `osToolGroups` names it in a word or two. A model with a small window sees
     only this line until it loads the tool.
   * `internal/mcpserver/system.go`: the sentence in `systemTexts`, for Claude Code, Codex and OpenCode.

   In `core`, `MEMO_SOURCE=/path/to/that/clone go test ./internal/action` finds what Memo offers and `core` does not know. It does **not**
   find an action that Memo does not offer, and without the source it is skipped.
7. `docs/memo.md` of `hale`. The front page of the website quotes some steps by name (`moments` in `content.go`).
- **Test:** `make check`, then the action itself on a running Hale. It gets there with an image:
  [a trial](releases.md#a-trial-with-the-tag-test) of `main`, or one [from a build machine](testing.md#other-images). First without a model,
  in a terminal on that desktop, not in the root shell of the serial line (read in the code, not tried):

      busctl call org.halelinux.System1 /org/halelinux/System1 org.halelinux.System1 Execute s \
          '{"tool":"sys_kde_control","action":"power_profile","args":{"profile":"power-saver"}}'

  Then ask Memo for it, and take it back in the activity. In the usual mode nobody is asked about an action of the tier `session`. To
  approve and to refuse it, say `hale mode locked` before, and `hale mode hybrid` at the end, which asks for the password.
- **Tag:** `core` and `memo-package`, together. Commits of `core` to read: `b8ff460`, a small one, and `073ad84`, with a program of its own.

## Change a rule of the guard

`hale-guard` sees what Memo and everything started by it does. It ships with `"mode": "watch"`: it writes down and refuses nothing.
`enforce` for everybody is the owner's decision, and no rule is loosened for Memo's convenience.

* **One more name** is the usual case: `Names` in `guard/internal/rules/names.go`, such as the folder of a browser under `TagBrowser` or a
  file with passwords under `TagSecret`. At most 31 bytes, no `/`, 256 names in all. Commit `0cbcb71`.
* **A new rule** has a number in `enum rule` in `internal/kernel/bpf/guard.h` and the same one in `internal/rules/rules.go`, a line in `All`
  there with both languages, its decision in `what.h` or a hook in `guard.bpf.c` beside `guard.h`, and a line in `TestSameNumbers` in
  `internal/kernel/event_test.go`. Its row goes into the README; `SECURITY.md` of `hale` says what is watched. When the usual sentence in
  the journal does not fit: `listed` in `internal/book/words.go`.
* **Both need an attempt** in `tests/attempts/list.go`: `{"passwords: of Firefox", read(fox + "logins.json"), true, false},`. The first
  word: the guard refuses it. The second: only root could do it anyway. Add one that must go on working, too. The files: `files.go`.
- **Test:** `make check` needs `clang` and `llvm-strip`. `make vm TREE=/path/to/image` plays all attempts in QEMU, without KVM, and ends
  with `0 things that were not as they should be`. On a computer: `journalctl -t hale-guard`. **Tag:** `guard`.

## Add or remove a Fedora package

The lists are in `image/packages/`. `system.txt` and `desktop.txt` install a package with what it requires; what it only recommends does not
come along, so name it too. `remove.txt` takes a package out of Fedora's base; patterns such as `sssd-*` are possible. `prune.txt` takes out
what others brought along as a hard requirement, without asking rpm: nothing that stays may need its files.

1. Apps for people come from Flathub, not from here. What makes the system clearly larger needs the owner. See first whether it is there:
   `rpm -q NAME` on a running Hale, or `usr/share/hale-packages.txt` in an unpacked image.
2. One name in each line. A comment above it says who needs it, as in commit `f6a71d2` for `bubblewrap`; behind the name it does not work.
   A program for the terminal often brings an entry for the menu, and Hale shows none of these: add it to
   `rm -f /usr/share/applications/{htop,nvim,vim}.desktop` in `image/build/20-system.sh`.
3. If it brings a service, decide [in the preset](#turn-a-service-on-or-off). If something depends on it, add a line to
   `image/tests/image.sh`, which runs in every build.
4. **An account or a group of its own** stops the build at *the accounts of services have their fixed numbers*, which names it. Give it a
   line in `image/packages/accounts.txt` with the next lower number, such as `u greetd 970 "greetd daemon" /var/lib/greetd` (`g` for a
   group alone). Never change or reuse a number: files on installed computers belong to numbers. The build also stops at *no account has a name
   that a person may have chosen* when the media that are out there do not refuse that name:
   [the names of accounts](iso.md#what-must-not-change-in-the-image).
5. Its folders in `/var` are added by the build. `lint.sh: added to hale-var.conf` in the log names the lines; take them into
   `image/rootfs/usr/lib/tmpfiles.d/hale-var.conf`.
6. What people download for it: build before and after, then `python3 tooling/colab/compare-images.py OLD NEW` with the two OCI folders.
- Nothing holds a version: every build takes what Fedora has that day. The one exception would be [shim](iso.md#what-must-not-change-in-the-image),
  on the day when Fedora's new one lacks a signature. A name in `prune.txt` that is not there any more is only reported.
- **Test:** build the image, then an installation and an update. **Tag:** `image`. **Existing computers:** all of it comes and goes with
  the update. What a removed package has left in `/var` stays.

## Turn a service on or off

1. **Is it the service?** What people switch in KDE's settings is mostly [a setting](changes.md#change-a-setting-for-everybody), and the
   switch works only while the service runs. With `bluetoothBlocked=true` in the group `[General]` of `bluedevilglobalrc`, Bluetooth is off
   until the person switches it on, and KDE remembers what they chose. (`launchState=disable` there would switch it off at every login. Both
   read in the source of Plasma 6.8, not tried on Hale.)
2. The unit comes with a package of Fedora or with a part of ours, where `make install` copies it. It is not enabled there.
3. The decision is one line in `image/rootfs/usr/lib/systemd/system-preset/40-hale.preset`, or in `user-preset/40-hale.preset` for services
   of the person: `enable hale-guard.service`, `disable sshd.service`. What is not named follows Fedora's presets, so name it.
4. Prefer a socket, a timer or a path to a program that is always there (`haled.socket`, `memo.timer`; commits `ac3277d`, `8e86280`). What
   always runs needs the owner, and a number: `tooling/vm/memory.sh`, as root on a running Hale, lists what each program takes.
5. Some units are in no preset, and no line there switches them off: [which, and when that is right](system.md#what-runs).

**A new service of our own** goes into the part whose work it does: the unit beside those that are there (`git ls-files | grep systemd/`),
its program to `/usr/libexec/hale/`. `core`, `apps` and `boot` install every unit in that folder; the others name each one, in the
`Makefile` or, in `memo-package`, in `scripts/install.sh`. `image` has no unit of its own. The name begins with `hale-`: only such units are
checked in the image and protected from the assistant (`core/data/share/policy.json`).

* **Something daily:** copy `hale-backup-remind.{timer,service}` in `apps/data/systemd`. The timer has `OnCalendar=`, `Persistent=true` (a
  computer that was off makes it up) and `RandomizedDelaySec=`; the service is `Type=oneshot` and has no `[Install]`. The preset names the
  **`.timer`**.
* **As root** it takes over the limits in `core/data/systemd/system/hale-update.service`.
* The release line starts the system, but does not wait a day: on a test machine run `systemctl start NAME.service` once.
* It gets a row in [What runs](system.md#what-runs).

- **Test:** `image/tests/image.sh` fails when a unit named with `enable` does not exist or one of ours is not valid. On the started system:
  `systemctl is-enabled NAME` and `systemctl --failed`, both also with `--user`.
- **Tag:** `image`, and the repository of the unit. **Existing computers:** it is switched with the update, **also for those who use it**.
  Only a link that somebody made or removed on that computer stays ([note 1](system.md#what-reaches-computers-that-already-have-hale)). A
  setting counts for everybody who never chose. So ask the owner what shall happen to those who use it, and test an
  [update](testing.md#example-an-update), too.

## Change the kernel, SELinux or the firewall

| What | File in `image` | Example |
|---|---|---|
| a kernel argument | `rootfs/usr/lib/bootc/kargs.d/10-hale.toml` | `"rd.emergency=reboot"`, commit `200616f` |
| a setting of the running kernel | `rootfs/usr/lib/sysctl.d/60-hale.conf` | `vm.swappiness = 150` |
| what is in the initramfs | `rootfs/usr/lib/dracut/dracut.conf.d/60-hale.conf` | `omit_drivers+=" … "`; it has to stay below 100 MB |
| SELinux | `selinux/hale.cil` | commit `c324011` |
| what Memo may not do unasked (polkit) | `rootfs/usr/share/polkit-1/rules.d/05-hale.rules` | the list `haleAsks`, commit `7ec65c9` |
| access to devices | `rootfs/usr/lib/udev/rules.d/71-hale-seat.rules` | |

* **SELinux.** `sudo journalctl -b -o cat _TRANSPORT=audit | grep denied` shows what was refused. Allow exactly that and say why in a
  comment, such as `(allow system_dbusd_t unconfined_service_t (fifo_file (read write)))`. Never switch it off or make something permissive.
* **Firewall.** Hale has no rules of its own; `firewalld` runs with the zone of Fedora's package. A port open for everybody is the owner's
  decision. Usually an app asks `haled` for `firewall_add_port`, as Send does for `4253/tcp`: the person approves it and can take it back.
- **Test:** in a test machine, a start, a start that fails, and an update. **Tag:** `image`. **Existing computers:** all of it arrives with
  the update. bootc adds and removes kernel arguments and leaves alone what was added on that computer. Files that are in `/var` already
  keep their old SELinux label; a line `Z PATH` in a file in `/usr/lib/tmpfiles.d` would set the new one at each start (not tried yet).

## Change the installer

It is on the medium only. **No tag brings it to people**, and it is rarely reason for a new one: [iso.md](iso.md#when-a-new-one-is-needed).
`hale-install` writes the disk, `hale-installer` shows the pages. They talk in JSON: contract, chapter 5.

**A page**, in `installer/crates/hale-installer`. Commit `645b8e2` adds signing in, with all that belongs to it:

1. `enum Page` and `name()` in `src/pages/mod.rs`; the page itself in `src/pages/NAME.rs`, `appearance.rs` is a short one; its line in
   `content` and its keys in `key`, both in `src/app.rs`.
2. When it comes: `way()` in `src/app/way.rs`. What it refuses: `next()` there. Its row on the last page: `src/pages/summary.rs`.
3. What the person chose: `src/plan.rs`, chapter 5 of the contract, `plan.rs` and `check.rs` in `crates/hale-install/src`, then
   `configure.rs` there. If the first start has to do it: chapter 6 and `core/internal/firstboot`.
4. A state in `STATES` in `tests/pictures.rs`, a place in `tests/flow.rs` and in `tests/vm/play.py`, and
   [six languages](changes.md#change-a-text).

**A step of the work**, in `installer/crates/hale-install/src`: `Step`, `Piece` and its seconds in `Shares` in `report.rs`; the call in
`steps()` in `run.rs`; its sentences in `messages.rs` (`disk_ready: "Disk hazır", "The disk is ready";`). Commit `5a7b969` adds one. A
program without which nothing goes on stands in `PROGRAMS` in `run.rs`, and its package in `iso/packages.txt`. A step has to bear being
stopped at any moment, and it never touches a disk that the person did not choose.

- **Test:** `make check`. `make pictures` writes every page to `build/pictures`; after a wanted change
  `HALE_UI_ACCEPT=1 cargo test -p hale-installer --test pictures` replaces the kept ones. `hale-install run --dry-run < plan.json` only
  prints the commands. `play.py` plays the pages in QEMU with an engine that only pretends; how to call it stands at its top. Last comes
  [an installation](testing.md#example-an-installation) from a new medium.

## Change the boot screen or the boot menu

Nearly all words are pictures, because neither fonts nor languages are there so early. `make build` in `boot` draws them.

* **A text:** `boot/internal/words/words.go`, English first. Commit `3d791a9`. The titles of the versions: `libexec/hale-boot-menu`.
* **A new state of the boot screen:** its text there, what it does in `internal/splash/hale.script`, its name in `libexec/hale-splash` (it
  knows `start`, `preparing`, `updating`, `firmware`, `resetting`, `failed`), and somebody who calls `hale-splash state NAME`. Commit
  `4019f0d` adds the empty battery, which systemd reports by itself.
* **The menu:** looks in `internal/menu/`, behaviour in `grub/hale.cfg`. It stays one single statement: GRUB runs it whole or not at all.
- **Test:** `make check`, look at `build/plymouth` and `build/grub`, and always
  `make starts TREE=/path/to/image EFI_MODULES=/path/to/x86_64-efi`: it starts emulated computers with BIOS, UEFI and Secure Boot; pictures
  are in `build/starts`. A fault here can keep a computer from starting or from asking for its disk password, so try an
  [encrypted installation](testing.md#example-an-installation) too.
- **Tag:** `boot`. **Existing computers:** the boot screen is part of the initramfs and comes with the update. The menu is copied to `/boot`
  ten seconds after the login screen (`hale-boot-good.service`), so it is the new one from the second start on. Two files in `grub/` reach
  new installations only: see the traps of [boot](repositories.md#boot). The menu of the medium comes with the next medium.

## Move to a new Fedora

**A new Plasma, or anything else, inside the same Fedora** comes by itself with the next release, and nothing warns you. After a large step
go through step 4 below. What it changes in the settings that people have is carried out at their next login
([note 5](system.md#what-reaches-computers-that-already-have-hale)). To see that before, compare the Ids of both images:
`diff <(cd OLD/usr/share/kconf_update && grep ^Id= *.upd) <(cd NEW/usr/share/kconf_update && grep ^Id= *.upd)`. **A new Fedora** is a project of its own, with the owner. Work on branches and build on Google Colab, because a
trial on GitHub knows only `main` and tags. On that machine fetch the branches in the step
[Prepare it](https://github.com/Hale-Linux/hale/blob/main/docs/building.md#1-prepare-it), with `git clone -b BRANCH …`, also of `tooling`,
which names the base. How the image becomes an update on a test machine: [way B](testing.md#other-images).

1. **Is it out?** `curl -s https://bodhi.fedoraproject.org/releases/F46 | jq -r '.state, .released_on, .eol'` has to say `current` and a
   day. `pending` is for testers, although `quay.io/fedora/fedora-bootc:46` answers already. With `F45` it says until when the present one is
   repaired: 8 December 2027. Do not wait for the issue of the release line: it comes when Fedora has stopped for 30 days.
2. The number stands in five repositories and in this guide. This finds the places, from the folder that holds them:

       for r in core hale image iso tooling agents; do git -C $r grep -nE \
           'fedora-(bootc|toolbox):45|(releasever|VERSION_ID)=45|cpe:.*:45|[Ff]45|(release|Fedora) 45'; done

   In `tooling/colab/build-image.sh` the day changes along on which that Fedora came out; packages are sorted into layers by it.
   `HALE ?= 45` in `memo-package/Makefile` is something else: the oldest Hale that a new Memo works with.
3. **The address `ghcr.io/hale-linux/hale:45` stays `45`** for as long as computers shall get updates. It is the name of the channel, not
   the version of Fedora. So nothing else changes in the workflows, and nothing in `tooling/colab/{publish,release}-image.sh`, in the
   installer or on the medium.
4. What depends on Plasma: `make check HALE_TREE=/path/to/image` in `theme` (settings that nobody reads any more), the scenes of `desktop`,
   `theme` and `design` in the new image, the icons that programs ask for in `brand/internal/icons/testdata/asked.txt`, and the
   [files that were copied](repositories.md#files-of-others-that-hale-copied).
5. A package to install that the new Fedora does not have stops the build; the end of `/content/jobs/packages.log` names it.
6. Every level of [testing.md](testing.md#the-levels), above all the update from the published version, the way back, and the question for
   the disk password. Try the oldest medium, too: [iso.md](iso.md#what-must-not-change-in-the-image).
- **Tag:** all that changed, together, while [the clock is held](releases.md#hold-the-line). `tooling` names the base
  (`colab/prepare-base.sh`), `image` has the packages and `VERSION_ID`, and no test compares them: a look between two pushes could publish a
  Hale that calls itself 46 and is made of 45. When all tags are pushed, let the clock go on, and see in the job `look` of the run that every
  one of them is in it.

## Add a repository to Hale

The owner creates it. It is public from the first push on.

1. A README, a `LICENSE`, and a `Makefile` with `build`, `check` and `install DESTDIR=… PREFIX=/usr` (contract, chapter 2). `install` writes
   below `/usr` and `/etc` only, and no file with extended attributes (`setcap`), or the build of the image stops.
2. `image/parts.txt`: its name, at the place where its layer belongs. A later part may replace files of an earlier one.
3. `image/release/versions.txt`: `NAME - COMMIT`, small letters and `-` only, then all 40 digits. **Without this line no tag of it counts.**
4. `image/.github/workflows/release.yml`: its name in one of the two lines with `parts.sh` in the step *Parts*.
5. New compilers: `tooling/colab/toolchains.sh`, with version and checksum. The line runs `make check` of a new tag on Ubuntu, as root;
   programs that only this needs are fetched in `image/release/check.sh`.
6. The lists for readers: [repositories.md](repositories.md) and the command that fetches everything in
   [AGENTS.md](../AGENTS.md#the-first-ten-minutes); the README and `docs/building.md` of `hale`.
- **Test:** `bash tests/release.sh` in `image`, without a network; then [a trial](releases.md#a-trial-with-the-tag-test) with `main=true`.
- **Tag:** first push everything, then the new repository **and** `image`, because `parts.txt` counts from the newest tag of `image`, while
  `versions.txt` and the workflows count from its `main`; also `tooling` after step 5.
