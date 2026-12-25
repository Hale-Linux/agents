# Testing

Test at the level where the mistake would show, and always the levels below it. A tag reaches every computer: after it there is no time left.

The commands start in the folder in which all repositories lie side by side. When a test fails: [troubles.md](troubles.md).

## Which test for which change

`make check` in the repository comes first, always. Then (the numbers are the [levels](#the-levels)):

| Changed | Test this too |
|---|---|
| a colour or size in `brand` | renew the [copies](repositories.md#colours-sizes-durations), with `make check` in all seven repositories that have one; then the [toolkit](repositories.md#the-toolkit), with the pictures of `ui`, `center`, `apps` and `installer` |
| `desktop` | the scenes by day and night, in both languages, on a small screen; at the end a test machine |
| `theme` | its scenes; an update (6), because a new default has to reach people who already have Hale |
| `ui`: the toolkit | pictures; after `cargo update -p hale-ui` also `make check` and pictures in `center`, `apps`, `installer` |
| `ui`: login, approval, password window | `make vm-login`, `vm-approve`, `vm-whole`, `vm-core` (3); then log in, approve and refuse on a test machine |
| `core`: an action or a right | tests for allowed, refused, wrong arguments and undo; `make vm-core` in `ui`; the action itself on a test machine |
| `core`: update, going back, first start, restore points | an installation (5) and an update (6), going back included |
| `core`: what the desktop is told | `hale-session --demo`; the real Memo with a [pretended model](memo.md#test-memo-without-an-account) |
| `center` | the [example below](#example-one-program) |
| `apps` | pictures; for Backup and Free Up Space also `HALE_APPS_MOUNT=1 make check`, as root on a machine that is thrown away |
| `design` | its scenes on a real Plasma; an update (6): `hale-design refresh` runs at the next login |
| `terminal` | `make check` with `HALE_FISH`; on a test machine open the terminal and use `sudo` |
| `boot` | `make starts` (3); an encrypted installation, `-bios`, `-secureboot`; an update, because only then the menu has two versions |
| `guard` | `make vm` (3); a test machine on which Memo is set up |
| `memo-package`, a patch, a new Memo | `make build check` there; the image (4); on a test machine: open Memo, ask, approve something |
| `image`: packages, services, SELinux, settings | the image (4), an installation (5) **and** an update (6): services and `/etc` behave differently in the two |
| `image/release`, workflows | `bash tests/release.sh` in `image`; a run with the tag `test` (4) |
| `tooling` | `make check`, which only reads the scripts; then use the one you changed |
| `installer` | pictures; `play.py` (3); then a **new medium** ([iso.md](iso.md)), because only that brings a changed installer, and an installation (5) |
| `iso` | a new medium ([iso.md](iso.md)), an installation with `-offline`, with `-bios` and with `-secureboot` |
| something that [old media](iso.md#what-must-not-change-in-the-image) rely on | `image/tests/media.sh` looks in every build for what can be seen in the finished system, and the release line installs it from the large medium of 0.2.1 before anybody has it. To see that before the tag: [a trial](releases.md#a-trial-with-the-tag-test). And an old small medium with `hale:test` as the [`source`](#other-images) of the plan |
| the website, documents in `hale` | `go test .` in the website's repository, with `hale` beside it: it finds broken links in both languages |

## The levels

| | Command | Needs | Does not show |
|---|---|---|---|
| 1. The part | `make check` in the repository | its compilers; no root | how it looks, whether it fits the others |
| 2. What it looks like | pictures of the tests; scenes without a screen | for the scenes Plasma, KWin, bubblewrap | graphics cards, real services |
| 3. On a real kernel | `make vm…`, `make starts`, `play.py` | QEMU (no KVM) and an unpacked image | the whole system together |
| 4. The image | *Release* on GitHub with the tag `test` | the right to start workflows | what Memo answers, other programs than Hale Center, and whether it looks right: the pictures are there, look at them |
| 5. An installation | `tooling/vm/test-install.sh`; through the pages `test-pages.sh` | KVM, QEMU, OVMF, a medium | real hardware |
| 6. An update | 5 with the older image, then `tooling/vm/test-update.sh`; on GitHub [*Try*](#on-github-try) | two images | the signature, unless the image comes from `ghcr.io` |
| 7. The installed system | `tooling/vm/check-system.sh` inside | a root shell in it | whether it looks right |

Times that are known, from GitHub's machines on 25 December 2026, in minutes: a full run of *Release* 30 to 40, *Publish* 2 to 7, *Try* 10
to 15, making a medium 8, an installation (5) 3 to 5, an update with its checks (6) 4. The others were never measured.

## 1. The part: `make check`

It passed when `make` ends with 0. But some parts are left out, without failing, when a tool is missing. Read the output for them:

    make check > /tmp/check.log 2>&1; echo "exit status $?"; grep -nE 'NOT |left out|skipping|^note:' /tmp/check.log
    go test -v ./... 2>&1 | grep -B1 -e '--- SKIP'       # Go: single tests that were left out, and why

| Repository | Needs | Left out without failing |
|---|---|---|
| all; `brand` and `tooling` nothing more | Go 1.27, or Rust 1.90 with rustfmt and clippy; the internet the first time, for modules and crates | |
| `design` | `../theme`: it fails without that folder | the comparison with `../brand`, `../terminal` and `../desktop`, and with `kreadconfig6` |
| `boot` | | the syntax of the menu, without `grub-script-check` |
| `core` | a C compiler, for the race detector | `staticcheck`; single tests without `dbus-daemon`, without root, without the source of Memo in `../memo` |
| `guard` | clang, `llvm-strip`, a C compiler | `staticcheck` |
| `desktop` | Qt 6.12 with `qmllint`, `qmltestrunner` and `qsb`; Plasma 6.8's QML modules; `dbus-run-session` | all scenes, when `bwrap`, `dbus-daemon`, KWin or Plasma is missing |
| `theme` | `qmllint` with Plasma's modules | whether every setting is known to a program: only with `HALE_TREE=/unpacked/system` |
| `terminal` | | the tests in a real fish, without fish 4.3 (`HALE_FISH=/path/to/fish`) |
| `ui` | headers of libinput, libudev, libxkbcommon, libseat and PAM | the comparison with `../brand` |
| `center` | headers of libxkbcommon; `dbus-daemon` | |
| `apps` | headers of libxkbcommon; `dbus-daemon`; `python3` | desktop files, units, and the page of Send without `node` |
| `installer` | headers of libinput, libudev and libxkbcommon | the comparison with `../memo-package`; tests that need the internet: `cargo test -- --ignored` |
| `memo-package` | `make build` **before** it (Flutter, GTK 3, internet); no other Memo running | tests with two people, unless root |

* `HALE_LINT=optional make check` lets `desktop` and `theme` pass without Qt's tools. The QML is then **not** checked: say so in the report.
* An unpacked system can stand in for a missing Plasma: `HALE_RUN` and `HALE_ROOT`, explained at the top of `tests/lint.sh` in both.

## 2. What it looks like

Pictures that the tests draw, without a screen. Open them and look; the exit status does not see what is ugly:

| Repository | Command | Where they are |
|---|---|---|
| `ui` | `make pictures` | `tests/out` |
| `center` | `HALE_CENTER_OUT=tests/out/pictures make test` | there, as `PAGE/STATE-SIZE-LANGUAGE-MOOD.png`, such as `updates/ordinary-760x520-tr-Night.png` |
| `installer` | `make pictures` | `build/pictures`: every page in four sizes and both languages |
| `apps` | `HALE_APPS_OUT=$PWD/tests/out make test` (an absolute path) | there |

`ui` and `installer` also compare with pictures that are kept in the repository. A difference fails with `… pixels are different`;
`NAME.actual.png` and `NAME.diff.png` then lie beside the kept one. If the change is wanted, look at every new picture, take them over with
`HALE_UI_ACCEPT=1 make check`, and commit them.

Scenes on a real Plasma without a screen, in a sandbox that changes nothing outside:

    cd desktop && make build
    bash tests/session/run.sh -s 1366x768 -l en -m day buttons panel ground      # the names: tests/session/scenes
    bash tests/session/run.sh -r /unpacked/image buttons                         # with the Plasma of an image

Each ends with `passed: NAME` or `FAILED: NAME (exit N), logs in …`. Pictures and logs are in `build/session`. To see something else, write a
scene of your own; `play`, `shot`, `see`, `hands` and `check` come from `tests/session/session.sh`:

    cat > /tmp/mine.sh <<'END'
    until_ 20 see is Activity button; sleep 2                 # the strip is there; "Akış" in Turkish
    play Scene waiting; sleep 2; shot waiting                 # a state of the pretended session
    hands press Meta M wait 1500; shot panel; echo "ok"       # a scene has to say ok at least once
    END
    bash tests/session/run.sh -l en -m day /tmp/mine.sh       # build/session/mine-waiting.png, mine-panel.png

The scenes of `design` are played with the same script (see its README), those of `theme` with its own, on the build machine.

With a screen, but without Hale:

    cd center && cargo build --bins --examples
    dbus-run-session -- sh -c 'target/debug/examples/fake-hale &
        DBUS_SYSTEM_BUS_ADDRESS=$DBUS_SESSION_BUS_ADDRESS target/debug/hale-center updates; kill $!'

## 3. On a real kernel

Small machines in QEMU, without KVM, so they also run on Google Colab. They need `TREE`, an unpacked image:
[how to get one](repositories.md#an-unpacked-image).

| Repository | Command | Tries |
|---|---|---|
| `ui` | `make vm-approve TREE=…` | the approval screen with systemd, logind and PAM |
| | `make vm-login TREE=…` | the login screen with greetd, its crashes, and the spare one |
| | `make vm-whole TREE=…` | the whole tree: login, KWin, passwords for polkit and `sudo` |
| | `make vm-core TREE=… CORE=…` | the same with the real `haled`; `CORE` is the `DESTDIR` of a `make install` in `core` |
| | `make vm`, `vm-monitors`, `vm-kwin` | drawing, two monitors, the approval screen above KWin |
| `guard` | `make vm TREE=…` | every attack on the list, watching and refusing |
| `boot` | `make starts TREE=… EFI_MODULES=…/x86_64-efi [ONLY=NAME]` | the boot menu with BIOS, UEFI and Secure Boot; ends after 30 minutes at the latest |
| `installer` | `python3 crates/hale-installer/tests/vm/play.py`, explained at its top | the pages of the installer with the keyboard alone; the engine is played |

`ui` also needs `python3` with Pillow. Pictures and logs: `tests/out` in `ui`, `build/starts` in `boot`. `make desktop TREE=…` in `ui` and
`center` and the scenes of `theme` run in the KWin of the tree, on the build machine, with the scripts in `/content/src/tooling/colab`. They
need a message bus that `shot.sh` fetches when it runs for the first time, so begin with a picture of the desktop:

    bash /content/src/tooling/colab/shot.sh -r /content/ram/image /content/out/desktop.png

## 4. The image

A whole image that reaches nobody, from what is on `main` in every repository, tagged or not:

    gh workflow run release.yml -R Hale-Linux/image -f tag=test -f main=true
    gh run list -R Hale-Linux/image -w release.yml -L 3
    gh run watch RUN -R Hale-Linux/image --exit-status

* `-f anyway=true` in place of `main=true` takes the newest tags, with today's packages of Fedora. With neither only new tags are built, and
  when there is none the run is green and has built nothing.
* What is only on another branch is built on a Colab machine: [building](https://github.com/Hale-Linux/hale/blob/main/docs/building.md).
* It runs `make check` of every repository that changed, builds everything, runs the tests of Memo and of the image, starts the image, lets
  the published Hale take it as an update, and uses it as a person does with [*Try*](#on-github-try). What passes is published as
  `ghcr.io/hale-linux/hale:test`, signed like every release. The number inside is the one the next release would get.
* When it fails: [troubles.md](troubles.md#a-failed-release-run). More about trials: [releases.md](releases.md#a-trial-with-the-tag-test).

Without publishing, on the build machine: `build-image.sh` runs `image/tests/image.sh` and bootc's own checks. They passed when it says
`all checks passed` and `lint exit code: 0`. `python3 tooling/colab/compare-images.py OLD NEW` shows which files make two OCI layouts differ,
and so what people will have to download.

## Test machines

`tooling/cmd/hale-vm` starts a virtual machine and uses it like a person. It needs KVM, `qemu-system-x86_64`, `qemu-img`, `choom`, and the
firmware OVMF as `OVMF_CODE.4m.fd` and `OVMF_VARS.4m.fd` in `/usr/share/edk2-ovmf/x64/`, for `-secureboot` also `OVMF_CODE.secboot.4m.fd`. It
looks in no other place: where a distribution has them elsewhere, make links there (Ubuntu: `OVMF_CODE_4M.fd` and `OVMF_VARS_4M.fd` in
`/usr/share/OVMF`). The scripts in `vm/` also need `jq` and `python3`.

    cd tooling && make build                              # needs Go; makes build/hale-vm and build/hale-registry
    mkdir -p ~/.cache/hale/iso                            # for the media

`build/hale-vm [-n NAME] COMMAND`; without `-n` the name is `hale`. What belongs to a machine is in `~/.cache/hale/vm/NAME/`.

| Command | |
|---|---|
| `start [flags]` | starts it in the background; the flags are below |
| `stop [SECONDS]` | presses the power button, waits so long, then switches off. Without a number it pulls the plug |
| `status` | whether it runs, and how much memory it takes |
| `shot FILE.png` | a picture of the screen |
| `key CHORD…`, `hold CHORD MS` | letters, `enter tab esc space del bksp pageup meta f1` and so on, with `ctrl+ alt+ shift+ meta+ altgr+` |
| `type [-l us\|tr] TEXT` | the layout has to be the one of the machine |
| `click X Y [right]`, `move X Y` | in thousandths of the screen: `500 500` is the middle |
| `sh [-t SECONDS] COMMAND` | in a root shell on the serial line; waits 30 seconds unless told otherwise; ends with 1 when the command fails |
| `wait [-t SECONDS] REGEXP` | until the text is in the serial log, counted from the start of the machine |

* `start` takes `-disk FILE.qcow2:40G` (made when missing; several with commas), `-iso FILE`, `-size 1920x1080`, `-mem 3072`, `-cpus 4`,
  `-bios`, `-secureboot`, `-offline`, `-window` and `-gl` for people, `-disk-first`, and `-kernel`, `-initrd`, `-append`. It refuses when
  less than `-mem` plus `-reserve 1024` MiB are free; `-wait SECONDS` lets it wait for them.
* `sh` works only with the kernel argument `systemd.debug_shell=ttyS0`, which `test-install.sh` sets. **It is a root shell without a
  password: never set it on the computer of a person.**
* Switch off cleanly with `sh 'systemctl poweroff'`, then `stop 60`. On a desktop the power button may only ask.
* From inside, this computer is `10.0.2.2`. The machine reaches the internet; nobody reaches the machine from outside.
* The approval screen: `hold enter 2700` approves (two seconds are needed), `key esc` refuses. `key ctrl+alt+shift+esc` calls it. `key meta`
  opens the field, `key meta+enter` the terminal.

`build/hale-registry NAME=LAYOUT…` serves OCI layouts of this computer on `127.0.0.1:5000`, read-only, whatever tag is asked for, until you
end it. `-rate 2` allows 2 MiB/s, like a slow connection. `-files DIR` hands out a folder at `/files/`, and takes files there (`PUT`).

**On the owner's computer** other rules hold as well: [AGENTS.md](../AGENTS.md#protect-the-owners-computer). The machine `try` (`vm/try.sh`,
Hale in a window) belongs to the owner. Stop yours at the end and delete its disk.

## Example: one program

A sentence on the page *Updates* of Hale Center was changed.

    cd center && git status --short                       # nothing of somebody else
    make check                                            # "test result: ok" for every file, exit status 0
    HALE_CENTER_OUT=tests/out/pictures make test

Look at `tests/out/pictures/updates/`: `ordinary`, `long`, `empty` and `broken`, the smallest size (760x520) and a large one, `tr` and `en`,
`Night` and `Day`. The longest word fits, nothing is cut, both languages say the same. With a screen, play an update with `fake-hale`
([above](#2-what-it-looks-like)): it approves after six seconds and downloads for 18.

When the program speaks to `haled` in another way than before, on the build machine as root, with `core` and `ui` beside it:

    make -C ../core build && make real CORE=../core       # the real haled and hale-session; bootc and the approval are played
    make desktop TREE=/content/ram/image                  # in KWin: "passed" for each of alone, update and window

Then the [example of an update](#example-an-update), because that is what the page is for. The report says for example: "`make check` passed.
Looked at the pictures of the page in both languages, day and night. Tried with the real `haled`. Not tried on a test machine."

## Example: an installation

**The medium** is `~/.cache/hale/iso/hale-full.iso` (large, carries the system) or `hale.iso` there (small, fetches it). The website
offers the large one of the newest medium; that of 0.2.1 lies at the address that `image/.github/workflows/try.yml` has as `MEDIUM`. Fetch
them with `curl -fL -o`. A small one: ask the owner, or make one ([iso.md](iso.md)).

**The plan** is what the pages of the installer would have asked:
[contract, chapter 5](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md#5-installer). Four are ready in `vm/plans`,
all with the person `deniz`, the password `hale1234` and no apps: `tr.json` and `en.json` take the whole disk, `locked.json` encrypts it, and
`beside.json` takes the free space next to another system. Only `tr.json` sets Memo up, in the mode `free`. For another one make a copy
outside of the repositories and change what you need:

    jq '.apps = ["org.mozilla.firefox"] | .look = "night"' vm/plans/tr.json > ~/.cache/hale/plan.json

| Field | Allowed |
|---|---|
| `language`, `locale`, `timezone`, `keyboard` | `tr` or `en`; `xx_YY.UTF-8`; a zone that exists; names of xkb. For English: `en`, `en_US.UTF-8`, layout `us` |
| `disk.mode`, `path` | `erase` takes the whole disk; `alongside` takes free space (only UEFI and GPT), and with `start` and `size` 0 the script takes the largest one. The disk of `hale-vm` is always `/dev/vda` |
| `disk.mark` | **needed, and not in these plans:** `probe` gives each disk a mark, and the engine refuses a plan with another one or none. `test-install.sh` fills it in. The contract does not name it yet |
| `disk.encrypt`, `passphrase` | with `true` a passphrase of 8 to 128 plain ASCII characters |
| `user.name` | begins with a letter, then `a-z 0-9 - _`, at most 31, no name of the system |
| `user.password`, `picture` | 6 to 256 characters (these are the same keys on both layouts); a name from `/usr/share/hale/avatars` |
| `user.autologin` | `true` opens the desktop without a password, once after each start: good for `check-system.sh` |
| `look`, `hostname` | `auto`, `night` or `day`; `a-z 0-9 -`, at most 63 |
| `apps` | names on Flathub, or `[]`. Without internet they are installed after the first start |
| `memo.mode` | `later`: not set up. `free`, `local`: no account. `key` needs `provider` and `api_key`, `subscription` a `service`, `agents` a list `agents`; the names are in `memo-package/data/setup.json` |
| the rest of `memo` | never write a real key into a file. Leave `state` out: the empty `{}` in the example of the contract is refused |
| `image.source`, `target` | from where it is installed (`…/hale:test`: the image of a [trial](#4-the-image)); which address the computer follows for updates |
| `image.insecure`, `spare` | `true` allows a registry without TLS, only at an address like `10.0.2.2` or on the computer itself. `spare` only comes from `hale-install newest` |

**Run it.** Nobody has to click. A disk of the same name is deleted without a question:

    cd tooling
    bash vm/test-install.sh -i ~/.cache/hale/iso/hale-full.iso vm/plans/tr.json -offline

It copies the medium, starts it with a root shell, gives the plan to `hale-install check` and `run`, and then starts the disk alone. Between
these lines stand the answers of the engine:

```text
== starting the medium (1s)
{"newest":"offline","bytes":null}
{"ok":true}
== installing (…s)
  …s  finish done 100% …
== adding a root shell for the checks, then starting the installed disk alone (…s)
options … systemd.debug_shell=ttyS0
started; an encrypted disk now waits for its passphrase
```

It gives up after 25 minutes. When a step fails it prints the error of the engine and the end of its log; the medium keeps running.

* The **large** medium asks the registry for a newer system, as the pages do, and says so in the second line: `newer`, `same`, or `unknown`
  when no answer came within 20 seconds. It installs the newer one, and with `-offline` the one it carries. The `image` of the plan is
  replaced.
* The **small** medium installs the `source` of the plan, so it needs the network. In these plans that is a `hale-registry` on this
  computer; for the published system change the plan as in the [next example](#example-an-update).
* Before the plan: `-n NAME` (otherwise `install`), `-m MiB`, `-d SIZE`, `-i ISO`, `-p SCRIPT`, and `-t TAG`, which the large medium asks
  for and the computer then follows (otherwise `45`); `-f NEXT` when it is to follow another one from then on, so that its next update comes
  from there. After the plan, for the medium and for the installed disk: `-bios`, `-secureboot`, `-offline`.
* `-secureboot` needs firmware with keys. When that is missing, the error shows the command that makes it, once.
* Beside another system: `-p vm/windows-disk.sh` and the plan `vm/plans/beside.json`, with internet. The script lays out a disk that looks
  like one with Windows. Its parts are made by `colab/windows-parts.sh`, on the build machine, belong into `~/.cache/hale/files/dual`, and are
  fetched from `hale-registry -files ~/.cache/hale/files`. Call `test-update.sh` right after it: it starts that Windows from the boot menu,
  and in the end it looks whether Windows is as it was.
* On an encrypted disk: the plan `vm/plans/locked.json`. `test-update.sh` types its passphrase at every start, on the keys of a Turkish
  keyboard.
* To use the pages themselves, and what has to be tried with a new medium: [iso.md](iso.md#5-try-it).

**Log in and look:**

    vm() { build/hale-vm -n install "$@"; }
    vm sh -t 300 'systemctl is-system-running --wait'     # "running"
    vm shot login.png                                     # look at it: the name, and the field for the password
    vm type hale1234; vm key enter; sleep 40; vm shot desktop.png

Then [check the system](#check-systemsh). To start the same disk again, with another screen for example, switch it off cleanly and use
`vm start -disk ~/.cache/hale/vm/install.qcow2 -size 1366x768`. At the end:
`vm stop; rm -r ~/.cache/hale/vm/install ~/.cache/hale/vm/install.qcow2`.

## Example: an update

`vm/test-update.sh` takes an update as a person does: it logs in, opens Hale Center from the field, looks for the new version, approves it,
restarts and logs in again. Then it looks whether the files of the person and the way back are there, and runs `check-system.sh`. The usual
case is an older large medium and the published version:

    cd tooling
    bash vm/test-install.sh -i ~/.cache/hale/iso/hale-full.iso vm/plans/tr.json -offline      # installs what the medium carries
    build/hale-vm -n install stop 30
    build/hale-vm -n install start -mem 3072 -disk ~/.cache/hale/vm/install.qcow2             # with internet from here on
    bash vm/test-update.sh -o shots deniz hale1234 0.2.2                                      # the number that has to run at the end

It passed when it ends with `all checks passed`. **Look at the pictures in `shots` as well**, one for each step. `waited in vain for …`
names what did not come, and the last picture shows the screen at that moment. If the wanted version runs already, it says so and only
checks. With `-a` nobody looks for the update: the computer has to bring it by itself, and the script waits for that for half an hour. When
the message about it has a button, as it does since 0.2.3, that is clicked; otherwise the restart comes from Hale Center.

### On GitHub: *Try*

The release line does this with every version before anybody has it, and with every trial. By hand:

    gh workflow run try.yml -R Hale-Linux/image                       # the published version; with -f medium=https://… from another medium
    gh workflow run try.yml -R Hale-Linux/image -f tag=test           # the last trial; -f tag=0.2.2 a certain version

It takes 10 to 15 minutes on GitHub's machines, with the large medium of 0.2.1. Nobody else notices anything of it. Medium and computer look at
that tag, signature included. Each job leaves its pictures in an artifact `try-JOB` for 14 days:

| Job | The medium installs | Then |
|---|---|---|
| `update` | what it carries, without internet, with Secure Boot | the new version is taken in Hale Center |
| `alone` | the published version, with internet (with `tag=45` what it carries) | nobody looks for the new one: the computer has to find it, fetch it and tell the person, and a click on the button of that message restarts it. It looks 2 minutes after the start here, not 5 to 15 |
| `newest` | the newest version, with internet, on an old BIOS | login and checks |
| `pages` | the same through its pages, with the keyboard, Secure Boot, Firefox and Memo | login and checks |
| `beside` | the newest version, with internet, next to something that looks like Windows | that one is started from the boot menu, and Hale starts by itself again; login and checks. In the end the partitions of Windows, its files on the EFI partition and its entry in the firmware have to be what they were |
| `locked` | the newest version, with internet, on an encrypted disk | the passphrase is typed on the keys of a Turkish keyboard; login and checks |
| `english` | what it carries, without internet, in English | login and checks; only for the published version |

While a medium carries the published version, `update` and `alone` have nothing to do and say so. With any other tag that is a failure.

### Other images

**The signature rule.** `/usr/share/containers/policy.json` (made from `image/signing/policy.jq`) takes an image from `ghcr.io/hale-linux`
only with Hale's signature, whatever its tag. Every other address is taken without one. Three ways, and none weakens the rule:

| | From | To | Signature | Good for |
|---|---|---|---|---|
| A | what a medium has installed | the tag `test`, from [level 4](#4-the-image) | checked | what is not released yet |
| B | an image on this computer | another one; `hale-registry` serves both under an address of its own | not checked | what was built and not published |
| C | an older published version | the published version | checked | without a large medium that is old enough |

**Not possible, and not to be made possible:** an unsigned image under `ghcr.io/hale-linux`; signing without the key; an exception or another
key in the rule. A test that passes only with a changed rule has tested nothing.

**A** is the [example above](#example-an-update) with `-t test`: the large medium asks for that tag in place of `45`, and the installed
computer follows it from its first start. Hale Center then finds the trial as it does for everybody:

    bash vm/test-install.sh -t test -i ~/.cache/hale/iso/hale-full.iso vm/plans/tr.json -offline
    skopeo inspect docker://ghcr.io/hale-linux/hale:test | jq '.Labels["org.opencontainers.image.version"]'       # the number to wait for

Go on as there, with that number. Without `-offline` the medium installs the trial at once, as it will for people when it is out.

**B and C** take the small medium: only there the `image` of the plan counts. From `source` it is installed, and `target` is the address the
machine follows afterwards. The new image has to be made after the old one, because Hale takes no older one by itself.

* **B:** `source` is `docker://10.0.2.2:5000/hale-linux/hale:45`, `target` the same without `docker://`, `insecure` is `true`. The new image
  is `/content/out/oci` of a build machine, or the artifact `oci` of a run whose job `build` passed, kept for one day:
  `gh run download RUN -R Hale-Linux/image -n oci -D ~/.cache/hale/oci-new`. The folder holds `index.json`. For the old one, in `tooling`:

      skopeo copy docker://ghcr.io/hale-linux/hale:45 oci:$HOME/.cache/hale/oci-old:hale        # the published version, about 1.5 GB
      build/hale-registry hale-linux/hale=$HOME/.cache/hale/oci-old                             # keeps running: go on in a second terminal

* **C:** `source` is `docker://ghcr.io/hale-linux/hale:0.2.2`, or for versions without such a name `…/hale@sha256:…`: the run that published
  it has the digest in its log (`gh run view RUN -R Hale-Linux/image --log | grep 'published sha256'`). 0.2 is
  `sha256:6a91c67ca408434198e40ac4af697736e5b455f1b646d9f1d51c751d817d7a9a`, 0.2.1 is
  `sha256:29f67db45d3db157a49c69005fc6b2961390c26773741437d526768b411344da`.

The steps, in `tooling`. With the small medium they were not tried yet; they are read from the code.

1. The plan with its `image`, and the installation. Here it is the published version; for B and C take the values above:

       jq '.image = {source: "docker://ghcr.io/hale-linux/hale:45", target: "ghcr.io/hale-linux/hale:45", insecure: false}' \
           vm/plans/tr.json > ~/.cache/hale/plan.json
       bash vm/test-install.sh -n update ~/.cache/hale/plan.json; vm() { build/hale-vm -n update "$@"; }

2. Only B: let this one machine fetch from here without TLS. The `insecure` of the plan counts only on the medium. Then end `hale-registry`
   and start it with the new image **under the same name**: `build/hale-registry hale-linux/hale=$HOME/.cache/hale/oci-new`.

       vm sh 'printf "[[registry]]\nlocation = \"10.0.2.2:5000\"\ninsecure = true\n" > /etc/containers/registries.conf.d/50-test.conf'

3. Leave more traces that have to survive, if the change could touch them: a changed setting, a changed file in `/etc`, an app, a chat.
4. `bash vm/test-update.sh -n update -o shots deniz hale1234 NUMBER`. Or like the clock, which asks nobody, and then a restart from inside:
   `vm sh -t 1800 'systemctl start hale-update.service; journalctl -b -u hale-update -o cat | tail -5'`, `vm sh 'systemctl reboot'`.
5. Look at your traces, and at the thing that was changed in this version. `vm sh 'bootc status'` shows both versions with their digests.
6. The script does not go back. Do that once by hand, and forward again: *Go back to it* on the page *Updates*, or `hale rollback` in the
   terminal; restart; look at the traces again.

**The rule itself** goes by the name of an image, not by the place it is fetched from. After a change to `image/signing` or to the way
updates are fetched, see that it still refuses. On a machine that follows `ghcr.io/hale-linux/hale:45`, let this name be fetched from here,
where `hale-registry` serves an image without a signature, such as the new one of B:

    vm sh 'printf "[[registry]]\nprefix = \"ghcr.io/hale-linux\"\nlocation = \"10.0.2.2:5000/hale-linux\"\ninsecure = true\n" \
        > /etc/containers/registries.conf.d/50-test.conf; bootc upgrade'        # has to fail, and to speak of a signature

Not tried in this form; an unsigned image and one signed by a stranger [were refused](https://github.com/Hale-Linux/hale/blob/main/docs/updates.md#signing).

## check-system.sh

Looks for faults from inside, as root. With the name of a person it also checks that person's session; the person has to be logged in at the
screen then:

    cd tooling && vm() { build/hale-vm -n install "$@"; }
    vm sh "echo $(gzip -9 < vm/check-system.sh | base64 -w0) | base64 -d | gunzip > /run/check.sh"
    vm sh -t 300 'systemctl is-system-running --wait; bash /run/check.sh deniz'

Every line begins with `ok` or `FAIL`. It ends with `all checks passed`, or with `N checks failed` and the exit status 1.

| Part | What it checks |
|---|---|
| System | started completely from Hale's image; no service failed, no program crashed; `/usr` cannot be changed |
| | SELinux on and nothing refused, firewall on, no SSH; zram, a healthy disk, more than 900 MiB free in `/boot`, Flathub |
| Session of USER | fish, Wayland, Plasma, no failed unit, sound |
| Hale's own services | `haled` answers, the approval is ready, programs can neither reach it nor press keys, `hale-session` answers |
| Numbers | time of the start, memory, processes, disk, errors in the log |

The numbers never fail: compare them with those of the version before. 0.2.1 had, with 4 GB on a machine of GitHub: a start of 5 to 8
seconds, 1.2 GB of memory, 205 processes, 4 GB on the disk, 49 errors in the log. What takes the memory is shown by `vm/memory.sh`, brought
in the same way. The script does not see what is ugly, missing or in the wrong language.

## Without an assistant, and with a pretended one

**Hale has to work without Memo.** Install with `"memo": {"mode": "later"}`: the field opens apps, Hale Center works, and what needs Memo
says so, such as `hale ask x`: *Memo cannot be used: it is not installed or not set up.* `build-image.sh brand core desktop …` without
`memo-package` makes an image without Memo, for tests only.

| Pretended | How | Stands for |
|---|---|---|
| the session, for the desktop | the scenes of `desktop`; the states for `play Scene` are in `tests/fake-session/scenes.go` | `hale-session`, `haled`, Memo |
| the session, for any program | `hale-session --demo`, see below | `haled`, Memo |
| the services, for Hale Center | `fake-hale` in `center` | `haled`, `hale-session` |
| only the model | `MEMO_ROOT=/unpacked/image go test -run Real ./internal/session` in `core`; `make check` in `memo-package` | the company behind Memo; Memo itself is the real one |

A program that listens to the session is tried in `core` like this; the moments for `--at` and the other files are in the README there:

    make build && dbus-run-session -- sh -c 'build/hale-session --demo demo/story.json --at waiting --lang en & YOUR-PROGRAM; kill $!'

**In a whole test machine** the pretended model of Memo's own source can stand in, or Memo is set up in the mode `free`, without an account.
Then it really asks a service on the internet: type nothing private. How to do both: [memo.md](memo.md#test-memo-without-an-account).

## What has to be looked at

Turkish and English. Night and day. A small screen (`-size 1366x768`) and a large one with scaling. Long words. Empty lists. No internet
(`-offline`). No Memo. The keyboard alone. 4 GB of memory (`-mem 4096`).

**None of this covers** a real computer: graphics cards, Wi-Fi, Bluetooth, sound that can be heard, sleep, batteries, touch and real
monitors. Neither does it cover *Send* with a real phone, signing in with a real account, and a real Windows beside Hale.

**In the report** stands what was tested, on what, and what was not, tests that were left out included. A test that fails is never deleted
or loosened to get a green result: either the program is wrong or the test is. Find out which, and say why.
