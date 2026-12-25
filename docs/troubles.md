# When something fails

Always in this order: read the log of the part that failed, find the repository that the cause belongs to
([where it belongs](repositories.md#where-does-it-belong)), repair it there, and add a test that fails without the repair. What is changed by
hand on a computer, on a build machine or in a finished image is gone with the next one.

Never make a failure go away by weakening something. SELinux stays on, the signature rule stays as it is, an approval is not skipped, a test
is not loosened.

| It failed | Read first |
|---|---|
| in `make check` | the first error of the output, not the last one: [`make check`](#make-check) |
| on a build machine | `/content/jobs/*.log`: [the scripts](#the-scripts-of-the-build-machine) |
| after a tag: nothing happens | [a tag, but no update](#a-tag-but-no-update) |
| in a run on GitHub | the artifact `logs`: [a failed release run](#a-failed-release-run) |
| in a test machine | `~/.cache/hale/vm/NAME/serial.log`, and a picture of the screen: [test machines](#test-machines) |
| while installing | `/run/hale/install.log` on the medium: [installing](#installing) |
| an update on a computer | `hale log`: [updates on a computer](#updates-on-a-computer) |
| something else on an installed computer | the journal: [looking at an installed system](#looking-at-an-installed-system) |
| the computer does not start, or the screen stays black | [getting it back](#a-computer-that-does-not-start) |

## `make check`

| What it says | Cause and way out |
|---|---|
| `… tokens.json differs from … copy it again` (`desktop`, `theme`) | `brand` has new colours or sizes: renew [the copies](repositories.md#what-depends-on-what) |
| `crates/hale-ui/tokens.json is not the file in ../brand any more` (`ui`) | the same: `make tokens`, then look at the pictures |
| `vendor/ holds old tokens` (`terminal`), `vendor/ is older than ../NAME/FILE` (`boot`, `design`), each with `run go mod vendor` | the same, for `design` also with `terminal` and `theme`. Run it with these repositories beside it, and commit `vendor/` |
| `…; run: make generate` (`brand`) | a drawn file is older than what it is made from: `make generate`, look at the result, commit it |
| `inconsistent vendoring` (Go) | `go.mod` and `vendor/` do not fit: `go mod vendor`, with the neighbours beside it |
| `run gofmt` and names of files (Go) | `gofmt -w` with these names |
| `N pixels are different, see ….diff.png` | look at the pictures; is the change wanted? [testing.md](testing.md#2-what-it-looks-like) |
| `qmllint is missing: …`, and the same for `qmltestrunner`, `dbus-run-session`, `qsb` | [what the repository needs](testing.md#1-the-part-make-check). With `HALE_LINT=optional` it goes on without them, and then the QML is not checked |
| `run.sh: X is missing, the session was NOT tested`, `the scenes in tests/session were NOT played` | `make check` passes all the same, but the scenes were left out (`make session` alone fails). Install X or play them on the build machine |
| `FILE: nobody reads "…"` (`theme`, with `HALE_TREE=`) | no program in that image knows the setting: it has another name now, or is misspelt |
| `FILE has N lines, 500 are allowed` (`desktop`, `theme`) | divide the file by what its parts do |
| `colours written by hand: …` (`desktop`) | take the colour from `Look.qml`. If it is not there: [a new name](repositories.md#colours-sizes-durations) in `brand` |
| `data/memo.json is not data/setup.json of ../memo-package any more` (`installer`) | the choices about Memo were changed there: `make choices`, look at the difference, commit it |
| `center`, `apps` or `installer` do not see a change in `ui` | their `Cargo.lock` names one commit of `ui`: push `ui`, then `cargo update -p hale-ui` there |
| `the assistant offers "design_widget_…", which is unknown here` (`core`) | the clone of Memo beside it has the patches of `wip`. That says nothing about a release: compare with the patches of `main`, [MEMO_SOURCE](repositories.md#core). The same with any other name is a real fault: Memo asks for what `haled` does not do |
| ``Memo is not there, run `make build` first`` (`memo-package`) | do that. No other Memo may run on the machine |

A test that fails only sometimes is a fault too: repeat it alone (`go test -run NAME -count 20 ./…`, `cargo test NAME`), and repair the
program or the test. Do not just start the check again.

## The scripts of the build machine

They are in `tooling/colab` and expect the folders of [building](https://github.com/Hale-Linux/hale/blob/main/docs/building.md).

| Script | What it says | Cause and way out |
|---|---|---|
| `setup.sh` | `still missing: …` | a package could not be fetched: run it again |
| | `proot has the wrong checksum` | the download is not the file that was expected. Do not use it; find out why |
| `toolchains.sh` | `NAME failed` | `/content/jobs/toolchain-NAME.log`; NAME is `apt`, `rust`, `go` or `flutter`. `FILE: FAILED` in it: the download is not the one whose sum the script knows. Never take the check out |
| `parts.sh` | `NAME FAILED:` and 15 lines | the whole log is `/content/jobs/part-NAME.log` |
| | `no repository NAME` | `/content/src/NAME/Makefile` is missing |
| | `nothing was installed` | `make install` of that repository did not put anything below `DESTDIR` |
| `build-image.sh` | `no such part: X` | `parts.sh X` has not run, or it failed |
| | `X installs outside /usr and /etc` | the Makefile of X: an image has only these two. `/var` belongs to the computer |
| | `for tests only, without: …` | no fault: you named parts. Such an image is never published |
| | stops while it installs packages | `/content/jobs/packages.log`: a mirror did not answer, or Fedora has no package of that name any more |
| | `not there any more, take it out of prune.txt: X` | no fault: Fedora no longer brings X. Take the line out of `image/packages/prune.txt` |
| | `FAIL …`, `N checks failed` | the line names the check: find it in `image/tests/image.sh` or `image/tests/media.sh`, and see what it wants |
| | `FAIL  old and new computers accept shim with Secure Boot` | Fedora's new shim lacks one of Microsoft's signatures: [both signatures of shim](iso.md#what-must-not-change-in-the-image). At the end of `image/build/10-packages.sh` add `dnf downgrade shim-x64-16.1-7` and `bootupctl backend generate-update-metadata`, then a tag in `image` |
| | `FAIL  the accounts of services …` with `NAME:NUMBER` | a package brought an account: [a line in `accounts.txt`](changes-system.md#add-or-remove-a-fedora-package) |
| `prepare-base.sh` | `/content/ram/base is incomplete, remove it first` | an earlier run was stopped: remove that folder, run it again |
| `base.sh` | `cannot read IMAGE` | a wrong name, or no network |
| | `a newer base (…) exists but … has changes` | the unpacked tree was changed. Name another folder |
| `lint.sh` | `the check did not finish` | the lines above it. `lint exit code: 0` is a pass |
| | `added to hale-var.conf, …` | no fault: a package has a new folder in `/var`, and every computer gets it at its next start |
| `build-iso.sh` | `the part X is missing` | `parts.sh X` first; `memo-package-medium` comes from `parts.sh memo-package` |
| | stops while it installs packages | `/content/jobs/live-packages.log`, `live-system.log` |
| | `FAIL …`, `N checks failed` | the finished medium has a fault: [the lines and the way out](iso.md#4-the-medium) |
| `shot.sh` | `failed (exit N)`, `logs: …` | the logs of KWin and Plasma in the folder it names |
| `release-image.sh` | `… does not arrive; run this again` | the upload broke. It goes on where it was |
| | `call a trial something like 0.2.2-test` | without the tag `45` the name must not look like a version of Hale |

## A tag, but no update

*Clock* looks every ten minutes, and *Release* needs less than an hour:
[from the tag to the registry](releases.md#from-the-tag-to-the-registry). Go through this list when nothing has begun after 20 minutes.

1. **Is it a release tag?** `git ls-remote --tags https://github.com/Hale-Linux/NAME` has to show `vN.N.N`. `v0.3` and `v0.3.0-test` do not
   count.
2. **Is it newer?** It is compared with the line in `release/versions.txt` of `image`, as numbers. A tag that was moved to another commit is
   ignored: never move one, set the next number.
3. **Does the repository belong to the image?** Only those in `release/versions.txt` do. `installer` and `iso` reach people with a new medium
   ([iso.md](iso.md)); `hale`, `agents` and the website are not part of it.
4. **Does a run work already?** `gh run list -R Hale-Linux/image -w release.yml -L 5`. The clock starts nothing beside it, also not beside a
   trial. The look after its end takes the tag.
5. **Does an issue hold it up?** `gh issue list -R Hale-Linux/image`: [what each one means](releases.md#when-a-run-fails).
6. **Does the clock run?** `gh run list -R Hale-Linux/image -w clock.yml -L 3` has to show one that waits, and before it a green one that is
   not older than about 15 minutes. `gh run view RUN -R Hale-Linux/image --log` tells what it saw: a line for each new tag, `nothing is new`,
   `the release line is running` or `these versions failed before, …`.
   * None waits: `gh workflow run clock.yml -R Hale-Linux/image` winds it up. That alone sends out every tag that waits, so it takes the
     owner's word.
   * `a person holds everything back`, or `disabled_manually` in `gh workflow list -R Hale-Linux/image --all`: somebody
     [holds the line](releases.md#hold-the-line). Find out why, and ask the owner before you switch it on.
7. **Is it published already?** `gh release list -R Hale-Linux/image`. Then look at [the computer](#updates-on-a-computer).

All is well and it still does not run: [start it by hand](releases.md#start-the-line-now), with the owner's word.

**Which code is in a Hale?** The tag of the release in `image` holds the list, repository by repository, from 0.2.1 on:
`git -C image show 0.2.1:release/versions.txt`. On a computer with a later version: `/usr/share/hale/versions.txt`.

## A failed release run

The commands that show a run, the step that failed and what it said: [Watching it](releases.md#watching-it). A trial has had its second try in
the same run. After any other failure a run for `45` is started once more by itself; look at the second one,
`gh run list -R Hale-Linux/image -w release.yml` has both. The artifact `logs-update` holds the logs of the update from the published Hale,
`try-NAME` and `try-NAME-again` (14 days) the pictures and the journal of the trials. The artifact `logs` (7 days) holds
`toolchain-*.log`, `part-NAME.log`, `packages.log`, `initramfs.log` and those of *Start it*, as far as the run came; `next` (3 days) says
what was to be built, in `versions.txt`, `changed.txt` and `number`; the finished image `oci` (1 day) exists only when the job `build`
passed.

| Failed step | Read | What it says, and the way out |
|---|---|---|
| job `look` | the step | `the tag is 45 or test`, `what has no tag never reaches 45`: started by hand with the wrong words. Otherwise GitHub did not answer; there is no issue, and the clock tries again |
| *Tests of NAME* | the step | `make check` of that repository on Ubuntu, as root: [its messages](#make-check). Repair it there, new tag. A tool is missing: `release/check.sh` on `main` installs them |
| *Make room* | the step | GitHub's machine has another layout than before: adapt `release.yml` on `main`, close the issue |
| *Fetch the sources* | the step | `Memo v5.4.0 does not fit Hale's changes v0.2.1; …`, when nothing else was new: [fit the patches](memo.md#fit-the-patches-to-a-new-memo) |
| | | `cannot read the line of 'X'`: `release/versions.txt` is damaged. Repair it on `main`, close the issue |
| | | anything else: a download from outside. Close the issue |
| *Compilers* | `toolchain-NAME.log` | mostly a download that broke: close the issue |
| *Parts* | `part-NAME.log` | the step names the parts with `NAME FAILED:`. Repair it in that repository, new tag. `No space left on device`, or a program that was killed: keep the two groups of the step, do not build all at once. A download that broke (crates, Go modules, `ui` from GitHub, Flutter's packages, CLIProxyAPI) needs no repair: close the issue |
| *Test Memo* | the step | `--- FAIL: …`: a patch, or something new in Memo. Repair it in `memo-package`, new tag |
| *Image* | the step, `packages.log`, `initramfs.log` | Fedora renamed or dropped a package, or a line `FAIL …`: see `build-image.sh` [above](#the-scripts-of-the-build-machine). Repair it in the repository it names, new tag |
| *Start it* | `start.log` | [below](#start-it-fails). Repair it where the cause is, new tag; if `start.sh` itself is wrong: on `main`, close the issue |
| *The update from the published Hale* | `update.log`, `update.said.log` in `logs-update` | [below](#start-it-fails) |
| job `sign`, *Sign it and store it* | the step | [the next chapter](#publishing-and-the-signature). Then repeat the job |
| `try-again / NAME` | the step *Use it*, and the pictures | `waited in vain for …` or `FAIL …` names what did not come. A fault in Hale: repair it there, new tag. A fault in the script: `tooling` on `main`, close the issue. All of them already in *The medium*: the medium could not be fetched |
| *Let the computers have it* | the step | `Hale N is out already` or `hale:N is another image by now`: repeated too late, close the issue |
| *Write it down* | the step | **the image is out already**, and the issue says so. Repeat the job within a week, or write it down by hand |

How to set a new tag, close the issue, repeat the job or write it down by hand, and what each of them brings about:
[When a run fails](releases.md#when-a-run-fails). A run with the tag `test` is not started again and opens no issue: repair, and start it again
as in [releases.md](releases.md#a-trial-with-the-tag-test). Never take a check out of the line because it fails.

**To see before the tag that the repair holds,** push it to `main` and start [a trial](releases.md#a-trial-with-the-tag-test) with
`main=true`. That `make check` passes says nothing about *Parts*, which is `make build` and `make install` as root on Ubuntu 24.04. To repeat
this step alone, on a [build machine](iso.md#1-a-machine-and-the-sources):

    cd /content && git clone https://github.com/Hale-Linux/image line
    bash line/release/newest.sh line/release/versions.txt list         # what the run had; after a trial of main: newest.sh --main …
    sed -i 's/^NAME .*/NAME - COMMIT/' list                            # your repair: pushed, all 40 digits
    bash line/release/fetch.sh list /content/src && cd /content/src
    bash tooling/colab/setup.sh && bash tooling/colab/toolchains.sh
    MEMO_SRC=/content/src/memo bash tooling/colab/parts.sh NAME        # the whole log: /content/jobs/part-NAME.log

### *Start it* fails

There are two rounds. The first installs the new Hale and starts it: `start.log` is what the machine printed, `start.said.log` holds the
answers, lines that begin with `HALE`. The second, the job *The update from the published Hale*, installs that one and gives it the new one as
an update: `update.log` and `update.said.log`, in the artifact `logs-update`.

| `start.sh` says | Meaning |
|---|---|
| `something does not run as it should` | the lines with `HALE` above it name it: a service that is `inactive` or `failed`, `no login screen` (none within 200 seconds), `cannot look for updates`, `the update cannot be installed`. **Any** service that failed stops the line, also one of Fedora |
| `the system did not start` | no answer came within 16 minutes. Read the log from its end: the last thing that started, `Failed to start`, `Dependency failed`, `Kernel panic` |
| `the system did not come to an end` | the answers broke off in the middle: it hung or restarted while it was asked |
| `it does not run N` | the machine runs another version than the new one: the update did not take hold |

A service that fails only here often misses something that a virtual machine does not have. Then it needs a condition in its unit
(`ConditionPathExists=` and the like), and not an exception in `start.sh`.

## Publishing and the signature

Messages of `publish-image.sh`, in the job `sign` and in the workflow *Publish*:

| What it says | Cause and way out |
|---|---|
| `image/signing/hale.pub is missing …` | the public key is not in `image`. Without it computers would accept anything: bring it back from the history |
| `the image was built without this public key` | the image is older than the key, or of another origin. Build it again from `main` |
| `the image was built without FILE` | parts were left out (`for tests only`). Build it with all of them |
| `the registry holds another image now: …` | somebody else published at the same time. Find out who, before anything else |
| `Hale N is out already` (*Release*) | the job was repeated after a newer Hale had come out. That one has everything: close the issue |
| an error of `skopeo` about the key or the passphrase | the secrets of the environment `release` in `image`. Only the owner can renew them |
| `denied`, `unauthorized` | the package on `ghcr.io` does not let this repository write. Only the owner can change that |
| `hale-oci.tar: FAILED` (*Publish*) | the pieces did not arrive whole, or the sum was copied wrongly. Send them again |

It passed when it says `published sha256:… with 1 signature(s)`. The number grows when the same image is signed again.

**A computer refuses an image.** Its message is *The signature of the file could not be verified* or *Hale’s signature could not be
verified*. That is the rule at work. Compare the digest that is out
(`skopeo inspect --format '{{.Digest}}' docker://ghcr.io/hale-linux/hale:45`) with the one in the log of the last run of *Publish* or
*Release*. An image that nobody of us published is an emergency: tell the owner at once. Never answer with an exception in
`/usr/share/containers/policy.json` or `/etc/containers/policy.json`.

## Test machines

Everything `hale-vm` says begins with `hale-vm: `. The files of a machine are in `~/.cache/hale/vm/NAME/`: `serial.log` and `qemu.log`.

| What it says | Cause and way out |
|---|---|
| `N MiB are free, M MiB are needed` | close something, take a smaller `-mem`, or `-wait SECONDS`. Do not lower `-reserve` on the owner's computer |
| `already running, stop it first` | first see whose it is. Yours: `stop` |
| `the machine did not start: …` | QEMU's own words follow, also in `qemu.log`. It names a file `OVMF_…`: the firmware has to be in `/usr/share/edk2-ovmf/x64/` |
| `… Could not access KVM kernel module: Permission denied` | you may not use `/dev/kvm`: your account needs the group `kvm`. On a machine of GitHub: `sudo chmod 666 /dev/kvm`, after installing QEMU |
| `the shell on the serial line did not show its prompt` | the machine is still starting, or it was started without `systemd.debug_shell=ttyS0` |
| `no answer from the shell: …` | the command took longer than 30 seconds: `sh -t 300` |
| `the command never arrived whole` | messages of the starting system got into the line until the time was over. Wait for the end of the start, or `sh -t 120` |
| `the command ended with N` | the command itself failed in the machine |
| `the machine stopped` | it switched off or crashed: the end of `serial.log` |
| `"…" did not appear` | `wait` ran out of time. It looks for a regular expression in `serial.log` |
| `the us layout has no key for …` | `type -l tr`, and the machine needs the same layout |
| `the boot menu of this medium has other kernel arguments than expected` | `iso` changed its menu: adapt `vm/test-install.sh`, which looks for `loglevel=3 rd.udev.log_level=3 vt.global_cursor_default=0` |
| `this takes too long` | 25 minutes are over. The medium still runs: `sh 'tail -40 /run/hale/install.log'` |
| `index.json must name exactly one image` (`hale-registry`) | the folder is no OCI layout with one image: copy the image into a new folder |

**The screen stays black.** Wait, take another picture, press a key: it may only sleep. Then
`sh 'systemctl --failed; journalctl -b -p err | tail -40'`.

**Keys do nothing.** Look at a picture first: the window may not have the focus, or the approval screen is there, which takes all keys.

## Installing

The engine writes everything into `/run/hale/install.log` on the medium. In the installed system it is `/var/log/hale-install.log`, readable
for root. On the page of a failure, *Save the log to a USB stick* writes `hale-install.log` onto a second stick, and *Try again* starts once
more.

| What it says (English) | Cause and way out |
|---|---|
| *The disk has changed since you chose it. Choose the disk again.* | the disk was changed. In a plan of your own: `disk.mark` is missing or old, take it from `hale-install probe` |
| *Your choices could not be read …* | the plan is no valid JSON, or has a field with a wrong type: `hale-install check < PLAN.json` |
| *The sign-in for Memo does not fit this choice …* | `memo.state` in a plan. Leave it out, also the empty `{}` |
| *This disk is in use right now.* | something on it is mounted. Restart the medium |
| *There is another disk just like it …* | two disks without a difference, such as two equal sticks: unplug one |
| *This disk is too small …*, *The chosen free space is too small …* | the sentence names what is needed |
| *The system could not be downloaded: the internet cannot be reached …* | the network. The small medium cannot do without; the large one can |
| *… the server does not have it …*, *… did not allow it …* | `image.source` in the plan, or the package on `ghcr.io` is not public |
| *… Hale’s signature could not be verified …* | [the signature](#publishing-and-the-signature). Nothing was installed |
| *… the clock of this computer is wrong …* | set the clock in the settings of the computer |
| *The system could not be installed: the disk is full …* | a larger disk or more free space |
| *How the computer starts could not be set up.* | the end of the log says which file was missing or which program failed |
| *Hale could not be added to the list of systems this computer can start.* | only next to another system: the firmware takes no new entry. Look in the settings of the computer |
| *The system could not be installed.* | the log has the words of the program that failed |

After each failure a second sentence says what the disk looks like now: *Nothing was written to the disk*, *The disk is erased and has no
working system on it yet*, or *Your other system was not touched and the free space is free again*.

**No disk is shown**, or **the medium stays dark**:
[Questions and troubles](https://github.com/Hale-Linux/hale/blob/main/docs/faq.md#troubles).

**An app from the installer is missing after the first start.** `hale-apps.service` fetches it, and tries again five minutes after each
failure: `journalctl -b -u hale-apps`.

**The person cannot log in after the installation.** `hale-firstboot.service` makes the person at the first start:
`journalctl -u hale-firstboot`.

## Updates on a computer

How an update comes by itself: [system.md](system.md#how-an-update-happens). Look at these, in this order:

| Command | Shows |
|---|---|
| `systemctl list-timers hale-update.timer` | when the computer looks next |
| `journalctl -b -u hale-update` | what it did, or `not now: …` and the reason, also in the words of `bootc` |
| `hale log` | what was tried, with the sentence that the person saw |
| `sudo bootc status` | which version runs, which one waits for the restart, which one was before |
| `gh release list -R Hale-Linux/image` | whether there is a newer version at all; if not: [a tag, but no update](#a-tag-but-no-update) |

| What is seen | Cause and way out |
|---|---|
| nothing happens after a release | wait an hour, or *Look for an update* in Hale Center, or `hale update` |
| `not now: updates are only made when somebody asks for them` | `/etc/hale/policy.json` has `"updates": "off"`. Somebody wanted that |
| `not now: no internet` | it tries again by itself |
| `there is a new version, but not now: …`; up to 0.2.1 `not now: …` | the battery is low, or the connection costs by the byte. It tries again by itself; *Download* in Hale Center brings it all the same |
| *Version X was not wanted and is not installed on its own.* | somebody went back from it. `hale update` brings it all the same; the next version comes by itself again. Not on 0.2 and 0.2.1: [step 5](#a-computer-that-does-not-start) |
| *Version X on the server is not newer than the present one …*, *The server only has an older version* | the published image was made before the running one. That is what an attack looks like too: find out who published it |
| *There is not enough free space.* | an update needs room for all parts that changed. Make some, for example with *Free Up Space*, and empty the trash |
| *The signature of the file could not be verified.* | [the signature](#publishing-and-the-signature) |
| *No answer came from the update server.*, *The server cannot be reached.* | the network, or GitHub: try again later |
| *Packages were added to the system itself, so it cannot be updated. …*; up to 0.2.1 *This computer was not installed with Hale’s update system.* | somebody added packages with `rpm-ostree`. That works up to 0.2.1 and ends the updates: `sudo rpm-ostree reset`, restart, and take apps from Flathub and tools with `distrobox` instead. The second sentence comes also where Hale does not run from an image at all, such as in a container |
| *Another version has come to the server in the meantime …* | a new one was published while it asked. Ask again. If it comes each time, somebody went back on 0.2 or 0.2.1: [step 5](#a-computer-that-does-not-start) |
| *The update could not be prepared. The current version is untouched.* | `journalctl -b -u haled -u 'hale-job-*'` |
| the version is new, but a setting is not | the person had changed it, or the file lies in `/etc` or in the home folder: [what arrives and what does not](system.md#what-reaches-computers-that-already-have-hale) |
| `installer` was tagged, nobody has it | it is only on the medium: [iso.md](iso.md) |

## Looking at an installed system

The command `hale` first; it speaks the language of the person. `hale help` lists everything.

| Command | Shows |
|---|---|
| `hale` | what Memo does and may do, what waits for an approval, the version, the last thing that was done |
| `hale log 50` | each action: when, how it ended, who, its name and number, what happened, which program asked and why; `--json` for programs |
| `hale flow 20` | the same in a few words, with the number for `hale undo NUMBER` |
| `hale update`, `hale rollback`, `hale undo` | these change something, and ask for an approval |
| `hale mode locked`, `hale lock` | take Memo's access to the system away; `hale mode hybrid` gives it back |

| It says | Way out |
|---|---|
| *Hale’s system service is not running.* | `systemctl status haled.socket haled`, `journalctl -b -u haled` |
| *Only somebody who sits at this computer can do that.* | the person has no session at the screen, such as over a serial line, or another person is in front. A program that Memo itself started hears the same: it has to use Memo's tools |
| *Memo cannot be used: it is not installed or not set up.* | open Memo once; `/usr/lib/memo/setup status`, as the person, says how it is set up |
| *Memo cannot be reached, the session service is not running.* | `systemctl --user status hale-session` |
| *There was no answer.* | `journalctl --user -b -u memo`; the free models are limited. More: [memo.md](memo.md) |
| *Too many approvals were asked for in a row …* | a program asks again and again: `hale log` says which one |

Then the system itself. An administrator reads the journal of the system without `sudo`:

    sudo bootc status                                        # the running, the next and the previous image, with digests
    systemctl --failed; systemctl --user --failed
    journalctl -b -p err                                     # errors since this start; -b -1 is the start before
    journalctl -b -u haled -u hale-approve                   # actions and the approval screen; not what flatpak or bootc said
    journalctl -b -u hale-update                             # the update that comes by itself
    journalctl -b -u greetd; journalctl -b -t hale-greeter   # the login; -t hale-desktop is the start of the desktop after it
    journalctl -b -t hale-guard                              # what the guard saw; it refuses nothing unless told to
    cat /run/hale/guard.json                                 # how the guard stands
    journalctl --user -b -u hale-session -u memo             # the desktop's service and Memo; also -u hale-design, -u hale-auth
    journalctl --user -b -u hale-instructions                # what an update changed in the settings of the person
    journalctl --user -b -u plasma-plasmashell               # the panel; QML errors have the file and the line
    coredumpctl list                                         # programs that crashed; coredumpctl info PID
    journalctl -b -q -o cat _TRANSPORT=audit | grep 'avc:  denied'      # SELinux

* **SELinux.** A line with `permissive=0` was refused. `scontext` is the program, `tcontext` the thing, `{ … }` what it wanted. It is a fault
  of the program or of `image/selinux/hale.cil`. Ask first whether the program should do that at all. The answer is never `setenforce 0`.
  Two refusals mean nothing, and `check-system.sh` leaves them out: `mac_admin … comm="chcon"` comes from `bootc status`, and
  `unlink … name="default-hostname"` from `systemd-hostnamed` where the network has a name for the computer, a gap in Fedora's own rules.
* **The approval screen does not come.** Ctrl+Alt+Shift+Esc calls it. Then `systemctl status hale-approve`; `haled` writes *the approval
  screen cannot be started* when that is the reason. A request that waits for an approval ends after five minutes.
* **The local policy.** When `/etc/hale/policy.json` is damaged, Memo is locked, and `haled` says *the local policy is not used and the
  assistant is locked*. Repair the file or remove it; without it Hale's own rules hold.
* **A program with a window.** Start it in the terminal, such as `hale-center updates`: it writes its errors there.
* **All at once.** `check-system.sh` ([testing.md](testing.md#check-systemsh)) does the usual checks and needs root.
* **In a test machine only:** `bootc usr-overlay` makes `/usr` writable until the restart. Good for finding a cause, never a repair.

## A computer that does not start

**The screen stays black.** Ask what was seen last:

| Seen last | It stops | What to do |
|---|---|---|
| nothing, or the ring, and then the computer starts again by itself | before the login | the boot menu, below |
| the ring, then black | at the login screen | wait two minutes: after 90 seconds without a picture KDE's login screen comes. If not: *The login screen does not come*, below, or the boot menu |
| the login, and black after the password | on the way to the desktop | *The desktop does not come after the login*, below |
| the desktop, and black after a pause | nowhere, it may sleep | press a key |

**After a black login screen the boot menu comes by itself** at the next start ([how it knows](system.md#from-the-switch-to-the-desktop)).
**Up to 0.2.2 it does not**, and never after a black desktop: press Esc or F8. Whoever never hits the first second switches the computer off
while the ring is there, and on again: after a start that was cut off the menu comes by itself.

**After a session in another system** the menu of 0.2.1 and 0.2.2 says *Son açılış yarım kaldı* (*The last start did not finish*), although
nothing is wrong. Hale starts by itself after a few seconds. 0.2.3 no longer says it.

**This computer, or everybody?** The pictures of the last trial show the desktop in a virtual machine:
`gh run list -R Hale-Linux/image -w release.yml -L 3`, then `gh run download RUN -R Hale-Linux/image -n try-update -D shots`. When all is well
there, look first at what a virtual machine does not have, above all a real graphics card with Fedora's newest kernel and Mesa, and at the
person's own settings. Tell the owner in both cases.

**It hangs or restarts before the login screen.** A start that finds no system restarts by itself. After a start that did not reach the login
the boot menu comes by itself for 8 seconds. Otherwise it is hidden: press **Esc** or **F8** in the first second (without UEFI also
**Shift**).

1. Choose *Previous version* (*Önceki sürüm*). A computer that was never updated has none.
2. **This choice counts for one start only.** The broken version stays first in the list. Do not stop here.
3. Let the running version stay. When it is newer than 0.2.1: *Stay with this version* in Hale Center, or `hale rollback`. When it is 0.2
   or 0.2.1: `sudo bootc rollback` in the terminal, because `hale rollback` says there that the other version is chosen already.
4. `sudo bootc status` now shows the broken version as *rollback*. It is not installed again by itself.
5. The repaired version comes by itself when the running one is newer than 0.2.1. **0.2 and 0.2.1 do not find it**, also after going back
   in Hale Center or cancelling an update: they go on offering the broken one. There: `sudo bootc upgrade`, then a restart.

`sudo bootc upgrade` was tried with 0.2.1 in a virtual machine: after an update was cancelled, and after going back. What else is said here
about 0.2 and 0.2.1 was read from their code and from commits `10ba8ef` and `805cf1b` of `core`. The same for a person who asks:

> Switch the computer on and press Esc or F8 in the first second. Choose *Previous version*. Your files stay as they are. This choice counts
> for one start only. To keep it, open Hale Center, *Updates*, and press *Stay with this version*. If that button is not there, open the
> terminal with Meta+Enter and type `sudo bootc rollback`. The repaired version comes by itself. Only with 0.2 or 0.2.1 you have to fetch it:
> type `sudo bootc upgrade` and restart.

> Bilgisayarı aç ve ilk saniyede Esc ya da F8'e bas. *Önceki sürüm*'ü seç. Dosyaların olduğu gibi kalır. Bu seçim yalnızca bir açılış için
> geçerlidir. Kalıcı olması için Hale Merkezi'nde *Güncellemeler* sayfasını aç ve *Bu sürümde kal*'a bas. Bu düğme yoksa Meta+Enter ile
> terminali aç ve `sudo bootc rollback` yaz. Düzeltilmiş sürüm kendiliğinden gelir. Yalnızca 0.2 ya da 0.2.1 kullanıyorsan onu kendin
> almalısın: `sudo bootc upgrade` yaz ve bilgisayarı yeniden başlat.

**The desktop starts, but the new version is bad.** *Go back to it* in Hale Center, *Updates*, or `hale rollback`. Approve, restart.

**The login screen does not come.** After three crashes within ten minutes, or 90 seconds without a picture, KDE's login screen takes its
place, and after that a login in text. Ctrl+Alt+F3 opens a text login at any time. Then `journalctl -b -u greetd`.

**The desktop does not come after the login.** Log in with Ctrl+Alt+F3 and read `journalctl --user -b -p err`. A look or a setting of the
person: `hale-design history` shows the changes, and `hale-design undo` takes the last one back.

**The question for the disk password does not come, or no key works.** Choose the previous version. Only the keys of plain English letters
are safe there. Without the password nobody can open the disk.

**The guard is to blame?** Add `hale.guard=off` to the kernel line of the entry in the boot menu (`e` edits it, for one start).

**No version starts.** Hale's medium has no tools for repairs. Start another live system, open the disk (with its password, when it is
encrypted), and mount the large btrfs partition: the files of the person are below `ostree/deploy/default/var/home`. Copy them, then install
again.

**What to look at afterwards,** from the version that starts: `journalctl -b -1 -p err`, or `journalctl --list-boots` and `-b NUMBER`. A
start that ended very early has left nothing. Take a photo of the screen: in the boot menu press `e`, remove `quiet splash`, and start with
Ctrl+X.

What to do for everybody else when a bad version is out: [releases.md](releases.md#a-bad-version-is-out).

## What to collect for a report

1. The version (`hale`), and whether it was installed or updated. In a test machine: the medium, the plan without its passwords, the flags.
2. What was done, what was expected, what happened, at what time. Does it happen again?
3. Hale Center, *Help* (Ctrl+6): it writes a text with the system, the hardware, failed services and the log, without names, serial numbers
   and addresses, into *Documents*. It sends nothing. **Read it before you pass it on.** Its log is that of the start which runs. For a start
   that failed ask in addition for `journalctl -b -1 -p err --no-pager`; nothing is taken out of that text, so the person reads it first.
4. The lines of the journal around that time, not the whole journal: `journalctl --since "10 minutes ago" -p warning`.
5. A picture of the screen, without private things on it.

An issue is public. No names, addresses, keys or chats with Memo. It belongs into the repository of the part, or into `hale` when that is not
clear. A hole in the security never goes into an issue:
[SECURITY.md](https://github.com/Hale-Linux/hale/blob/main/SECURITY.md#reporting-a-problem).

## Things that cost us time

* Sockets, presets and links of systemd behave differently in a new installation and in an update. Test both.
* A file in `/etc` that was changed on a computer never follows the image again. Ship defaults in `/usr`.
* Plymouth crashes without `plymouth-plugin-label`, and the question for the disk password goes with it.
* The initramfs has to be made after the files of `boot` are in place.
* `StandardOutput=tty` on a line where a login prompt starts loses what is written: the prompt hangs the line up.
* Files belong to numbers, not to names. A service account that gets another number in a new image loses its files in `/var`. So the numbers
  are fixed, in `image/packages/accounts.txt`.
* `/var` of the image reaches a computer once, at the installation. What a later version has there needs a line for `systemd-tmpfiles`.
* Folder names can have letters outside of ASCII, and spaces. Quote every path.
* A run on GitHub without an error is not a published version. Look at `gh release list`, and at the digest that is out.
