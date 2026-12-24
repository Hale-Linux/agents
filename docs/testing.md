# Testing

Test at the level where the mistake would show, and always the levels below it. A tag brings a change to every computer: there is time to
test before it and none after it.

The commands are meant for the folder in which all repositories lie side by side ([repositories.md](repositories.md)). What to do when a test
fails: [troubles.md](troubles.md).

## Which test for which change

`make check` in the repository comes first, always. Then (the numbers are the [levels](#the-levels)):

| Changed | Test this too |
|---|---|
| a colour or size in `brand` | renew the [copies](repositories.md#what-depends-on-what); `make check` in `ui`, `desktop`, `theme`, `terminal`, `boot`; pictures of `ui` and `center` |
| `desktop` | the scenes by day and night, in both languages, on a small screen; at the end a test machine |
| `theme` | its scenes; an update (6), because a new default has to reach people who already have Hale |
| `ui`: the toolkit | pictures; after `cargo update -p hale-ui` also `make check` and pictures in `center`, `apps`, `installer` |
| `ui`: login, approval, password window | `make vm-login`, `vm-approve`, `vm-whole`, `vm-core` (3); then log in, approve and refuse on a test machine |
| `core`: an action or a right | tests for allowed, refused, wrong arguments and undo; `make vm-core` in `ui`; the action itself on a test machine |
| `core`: update, going back, first start, restore points | an installation (5) and an update (6), going back included |
| `core`: what the desktop is told | `hale-session --demo`; the real Memo with a [pretended model](#without-an-assistant-and-with-a-pretended-one) |
| `center` | the [example below](#example-one-program) |
| `apps` | pictures; for Backup and Free Up Space also `HALE_APPS_MOUNT=1 make check`, as root on a machine that is thrown away |
| `design` | its scenes on a real Plasma; an update (6): `hale-design refresh` runs at the next login |
| `terminal` | `make check` with `HALE_FISH`; on a test machine open the terminal and use `sudo` |
| `boot` | `make starts` (3); an encrypted installation, `-bios`, `-secureboot`; an update, because only then the menu has two versions |
| `guard` | `make vm` (3); a test machine on which Memo is set up |
| `memo-package`, a patch, a new Memo | `make build check` there; the image (4); on a test machine: open Memo, ask, approve something |
| `image`: packages, services, SELinux, settings | the image (4), an installation (5) **and** an update (6): services and `/etc` behave differently in the two |
| `image/release`, workflows | `bash tests/release.sh` in `image`; a run with the tag `test` |
| `tooling` | `make check`; `bash -n vm/*.sh`, which the check does not do; then use the script you changed |
| `installer` | pictures; `play.py` (3); then a **new medium** ([iso.md](iso.md)), because only that brings a changed installer, and an installation (5) |
| `iso` | a new medium, `bash iso/tests/iso.sh FILE.iso`, an installation with `-offline`, with `-bios` and with `-secureboot` |
| the website, documents in `hale` | `go test ./...` in the website's repository, with `hale` beside it: it finds broken links in both languages |

## The levels

| | Command | Needs | Does not show |
|---|---|---|---|
| 1. The part | `make check` in the repository | its compilers; no root | how it looks, whether it fits the others |
| 2. What it looks like | pictures of the tests; scenes without a screen | for the scenes Plasma, KWin, bubblewrap | graphics cards, real services |
| 3. On a real kernel | `make vm…`, `make starts`, `play.py` | QEMU (no KVM) and an unpacked image | the whole system together |
| 4. The image | *Release* on GitHub with the tag `test` | the right to start workflows | login, Memo, an update |
| 5. An installation | `tooling/vm/test-install.sh` | KVM, QEMU, OVMF, a medium | real hardware, the pages of the installer |
| 6. An update | 5 with the older image, then the newer one | two images | the signature, unless the image comes from `ghcr.io` |
| 7. The installed system | `tooling/vm/check-system.sh` inside | a root shell in it | whether it looks right |

Times that are known, from GitHub's machines on 24 December 2026, in minutes: a full run of *Release* 41, *Publish* 2 to 7, making a medium 4
to 6, an installation (5) 3 to 4, an update with its checks (6) 4. The others were never measured.

## 1. The part: `make check`

It passed when `make` ends with 0. That is not all: some parts are left out when a tool is missing, and the exit status is 0 all the same.
Read the output for them:

    make check > /tmp/check.log 2>&1; echo "exit status $?"; grep -nE 'NOT |left out|skipping|^note:' /tmp/check.log
    go test -v ./... 2>&1 | grep -B1 -e '--- SKIP'       # Go: single tests that were left out, and why

| Repository | Needs | Left out without failing |
|---|---|---|
| all; `brand` and `tooling` nothing more | Go 1.27, or Rust 1.90 with rustfmt and clippy; the internet the first time, for modules and crates | |
| `design` | `../theme`: it fails without that folder | the comparison with `../desktop`, and with `kreadconfig6` |
| `boot` | | the syntax of the menu, without `grub-script-check` |
| `core` | a C compiler, for the race detector | `staticcheck`; single tests without `dbus-daemon`, without root, without the source of Memo in `../memo` |
| `guard` | clang, `llvm-strip`, a C compiler | `staticcheck` |
| `desktop` | Qt 6.12 with `qmllint`, `qmltestrunner` and `qsb`; Plasma 6.8's QML modules; `dbus-run-session` | all scenes, when `bwrap`, `dbus-daemon`, KWin or Plasma is missing |
| `theme` | `qmllint` with Plasma's modules | whether every setting is known to a program: only with `HALE_TREE=/unpacked/system` |
| `terminal` | | the tests in a real fish, without fish 4.3 (`HALE_FISH=/path/to/fish`) |
| `ui` | headers of libinput, libudev, libxkbcommon, libseat and PAM | tokens that differ from `../brand` are only a `note:` |
| `center` | headers of libxkbcommon; `dbus-daemon` | |
| `apps` | headers of libxkbcommon; `dbus-daemon`; `python3` | desktop files, units, and the page of Send without `node` |
| `installer` | headers of libinput, libudev and libxkbcommon | tests that need the internet: `cargo test -- --ignored` |
| `memo-package` | `make build` **before** it (Flutter, GTK 3, internet); no other Memo running | tests with two people, unless root |

* `HALE_LINT=optional make check` lets `desktop` and `theme` pass without Qt's tools. The QML is then **not** checked: say so in the report.
* An unpacked system can stand in for a missing Plasma: `HALE_RUN` and `HALE_ROOT`, explained at the top of `tests/lint.sh` in both.
* `image`, `iso` and `hale` have no Makefile. `image/tests/image.sh` runs in every build, inside the finished tree.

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

The scenes of `design` are played with the same script (see its README), those of `theme` with its own `tests/session/run.sh`, on the build
machine.

With a screen, but without Hale:

    cd center && cargo build --bins --examples
    dbus-run-session -- sh -c 'target/debug/examples/fake-hale &
        DBUS_SYSTEM_BUS_ADDRESS=$DBUS_SESSION_BUS_ADDRESS target/debug/hale-center updates; kill $!'

## 3. On a real kernel

Small machines in QEMU, without KVM, so they also run on Google Colab. They need `TREE`, an unpacked image. After `build-image.sh` on the
build machine that is `/content/ram/image`. Without building one, as root on a machine that is thrown away, after `tooling/colab/setup.sh`:

    bash tooling/colab/base.sh ghcr.io/hale-linux/hale:45 /content/hale          # then TREE=/content/hale/tree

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
`center` and the scenes of `theme` run in the KWin of the tree. They expect the scripts of `tooling/colab` in `/content/scripts`, and nothing
makes that folder. Once, on the build machine:

    ln -s /content/src/tooling/colab /content/scripts
    bash /content/scripts/shot.sh -r /content/ram/image /content/out/desktop.png    # a picture of the desktop; also fetches a message bus

## 4. The image

A whole image that reaches nobody:

    gh workflow run release.yml -R Hale-Linux/image -f tag=test -f anyway=true
    gh run list -R Hale-Linux/image -w release.yml -L 3
    gh run watch RUN -R Hale-Linux/image --exit-status

* **Always write `-f tag=test`.** Without it the tag is `45`, and that reaches every computer.
* `anyway=true` builds although no tag is new. Without it the run is green and may have built nothing.
* It takes the **newest tags**, not the newest commits. To try commits without a tag, build on a Colab machine:
  [building](https://github.com/Hale-Linux/hale/blob/main/docs/building.md).
* It builds everything, runs the tests of Memo and of the image, installs the image into a disk file and starts it once. What passes is
  published as `ghcr.io/hale-linux/hale:test`, signed like every release. The number inside is the one the next release would get.
* It does not log in, does not set Memo up, and does not update an older system.
* When it fails, read [troubles.md](troubles.md#a-failed-release-run). On 24 December 2026 the last step, *Start it*, failed although the
  image had started. Until that is repaired, no run publishes `test`.

Without publishing, on the build machine: `build-image.sh` runs `image/tests/image.sh` and bootc's own checks. They passed when it says
`all checks passed` and `lint exit code: 0`. `python3 tooling/colab/compare-images.py OLD NEW` shows which files make two OCI layouts differ,
and so what people will have to download.

## Test machines

`tooling/cmd/hale-vm` starts a virtual machine and uses it like a person. It needs KVM, `qemu-system-x86_64`, `qemu-img`, `choom`, and OVMF
in `/usr/share/edk2-ovmf/x64/`; it looks in no other place.

    cd tooling && make build                              # build/hale-vm and build/hale-registry
    mkdir -p ~/.cache/hale/iso ~/.cache/hale/vm           # test-install.sh fails when the second one is missing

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

**Rules on the owner's computer.** First look whether a machine runs (`pgrep -a qemu`); leave it alone if you did not start it. One machine
at a time, 3 GB. The machine `try` (`vm/try.sh`, Hale in a window) belongs to the owner. Stop yours at the end and delete its disk.

## Example: one program

A sentence on the page *Updates* of Hale Center was changed.

    cd center && git status --short                       # nothing of somebody else
    make check                                            # "test result: ok" for every file, exit status 0
    HALE_CENTER_OUT=tests/out/pictures make test

Look at `tests/out/pictures/updates/`: `ordinary`, `long`, `empty` and `broken`, the smallest size (760x520) and a large one, `tr` and `en`,
`Night` and `Day`. The longest word fits, nothing is cut, both languages say the same.

With a screen, play an update with `fake-hale` ([above](#2-what-it-looks-like)): it approves after six seconds and downloads for 18.

When the program speaks to `haled` in another way than before, on the build machine as root, with `core` and `ui` beside it:

    make -C ../core build && make real CORE=../core       # the real haled and hale-session; bootc and the approval are played
    make desktop TREE=/content/ram/image                  # in KWin: "passed" for each of alone, update and window

Then the [example of an update](#example-an-update), because that is what the page is for. The report says for example: "`make check` passed.
Looked at the pictures of the page in both languages, day and night. Tried with the real `haled`. Not tried on a test machine."

## Example: an installation

**The medium** is `~/.cache/hale/iso/hale-full.iso` (large, carries the system) or `hale.iso` there (small, fetches it). On 24 December 2026
neither has a public address: ask the owner for the file, or make one ([iso.md](iso.md)).

**The plan** is what the pages of the installer would have asked:
[contract, chapter 5](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md#5-installer). This one is complete and valid. Save it outside
of the repositories, here as `~/.cache/hale/plan.json`:

```json
{
  "version": 1, "language": "tr", "locale": "tr_TR.UTF-8", "timezone": "Europe/Istanbul",
  "keyboard": { "layout": "tr", "variant": "" },
  "disk": { "mode": "erase", "path": "/dev/vda", "start": 0, "size": 0, "encrypt": false, "passphrase": "" },
  "user": { "name": "deniz", "full_name": "Deniz Kaya", "password": "deneme123", "autologin": false, "picture": "tutulma" },
  "look": "night", "hostname": "hale", "apps": ["org.mozilla.firefox"], "memo": { "mode": "later" },
  "image": { "source": "docker://ghcr.io/hale-linux/hale:45", "target": "ghcr.io/hale-linux/hale:45", "insecure": false }
}
```

| Field | Allowed |
|---|---|
| `language`, `locale`, `timezone`, `keyboard` | `tr` or `en`; `xx_YY.UTF-8`; a zone that exists; names of xkb. For English: `en`, `en_US.UTF-8`, layout `us` |
| `disk.mode`, `path` | `erase` takes the whole disk; `alongside` takes free space (only UEFI and GPT), and with `start` and `size` 0 the script takes the largest one. The disk of `hale-vm` is always `/dev/vda` |
| `disk.mark` | **needed, and not in the plan above:** `probe` gives each disk a mark, and the engine refuses a plan with another one or none. `test-install.sh` fills it in. The contract does not name it yet |
| `disk.encrypt`, `passphrase` | with `true` a passphrase of 8 to 128 plain ASCII characters |
| `user.name` | begins with a letter, then `a-z 0-9 - _`, at most 31, no name of the system |
| `user.password`, `picture` | 6 to 256 characters (these are the same keys on both layouts); a name from `/usr/share/hale/avatars` |
| `user.autologin` | `true` opens the desktop without a password, once after each start: good for `check-system.sh` |
| `look`, `hostname` | `auto`, `night` or `day`; `a-z 0-9 -`, at most 63 |
| `apps` | names on Flathub, or `[]`. Without internet they are installed after the first start |
| `memo.mode` | `later`: not set up. `free`, `local`: no account. `key` needs `provider` and `api_key`, `subscription` a `service`, `agents` a list `agents`; the names are in `memo-package/data/setup.json` |
| the rest of `memo` | never write a real key into a file. Leave `state` out: the empty `{}` in the example of the contract is refused |
| `image.source`, `target` | from where it is installed; which address the computer follows for updates |
| `image.insecure`, `spare` | `true` allows a registry without TLS, only at an address like `10.0.2.2` or on the computer itself. `spare` only comes from `hale-install newest` |

**Run it.** Nobody has to click. A disk of the same name is deleted without a question:

    cd tooling
    bash vm/test-install.sh -i ~/.cache/hale/iso/hale-full.iso ~/.cache/hale/plan.json -offline

It copies the medium, starts it with a root shell, gives the plan to `hale-install check` and `run`, and then starts the disk alone:

```text
== starting the medium (1s)
{"source":"…","target":"ghcr.io/hale-linux/hale:45","insecure":true}
{"firmware":"uefi","secure_boot":false,"memory_mb":…,"disks":[{"path":"/dev/vda","size":…,"usable":true,…}]}
{"mode":"erase","path":"/dev/vda",…,"mark":"…"}
{"ok":true}
== installing (…s)
  …s  system progress 41% …
  …s  finish done 100% …
== adding a root shell for the checks, then starting the installed disk alone (…s)
options … systemd.debug_shell=ttyS0
started; an encrypted disk now waits for its passphrase
```

It gives up after 25 minutes. When a step fails it prints the error of the engine and the end of its log; the medium keeps running.

* The **large** medium installs the image it carries, whatever `image` says in the plan. The pages would also ask for a newer one, the script
  not.
* The **small** medium installs the plan's `source`. It needs the network, so not `-offline`.
* Before the plan: `-n NAME` (otherwise `install`), `-m MiB`, `-d SIZE`, `-i ISO`, `-p SCRIPT`. After it, for the medium and for the
  installed disk: `-bios`, `-secureboot`, `-offline`.
* `-secureboot` needs firmware with keys. When that is missing, the error shows the command that makes it, once.
* Beside another system: `-p vm/windows-disk.sh` lays out a disk that looks like one with Windows. Its parts are made by
  `colab/windows-parts.sh`, on the build machine, belong into `~/.cache/hale/files/dual`, and are fetched from
  `hale-registry -files ~/.cache/hale/files NAME=LAYOUT`.
* To use the pages themselves: `build/hale-vm -n pages start -iso FILE.iso -disk ~/.cache/hale/vm/pages.qcow2:40G`, then keys and pictures.
  What has to be tried with a new medium: [iso.md](iso.md).

**Log in and look:**

    vm() { build/hale-vm -n install "$@"; }
    vm sh -t 300 'systemctl is-system-running --wait'     # "running"
    vm shot login.png                                     # look at it: the name, and the field for the password
    vm type deneme123; vm key enter; sleep 40; vm shot desktop.png

Then [check the system](#check-systemsh). To start the same disk again, with another screen for example, switch it off cleanly and use
`vm start -disk ~/.cache/hale/vm/install.qcow2 -size 1366x768`. At the end:
`vm stop; rm -r ~/.cache/hale/vm/install ~/.cache/hale/vm/install.qcow2`.

## Example: an update

**The signature rule.** `/usr/share/containers/policy.json` (made from `image/signing/policy.jq`) takes an image from `ghcr.io/hale-linux`
only with Hale's signature, whatever its tag. Every other address is taken without one. Three ways, and none weakens the rule:

| | From | To | Signature | Good for |
|---|---|---|---|---|
| A | the published version | the tag `test`, from [level 4](#4-the-image) | checked | what is tagged; the last test before `45` |
| B | an image on this computer | another one; `hale-registry` serves both under an address of its own | not checked | what was built and not published |
| C | an older published version | the published version | checked | the way itself, without building anything |

**Not possible, and not to be made possible:** an unsigned image under `ghcr.io/hale-linux`; signing without the key; an exception or another
key in the rule. A test that passes only with a changed rule has tested nothing.

Take the small medium: only there the `image` of the plan counts. From `source` it is installed, and `target` is the address the machine
follows afterwards. The new image has to be made after the old one, because Hale takes no older one by itself.

| | `source` | `target` | `insecure` |
|---|---|---|---|
| A | `docker://ghcr.io/hale-linux/hale:45` | `ghcr.io/hale-linux/hale:test` | `false` |
| B | `docker://10.0.2.2:5000/hale-linux/hale:45` | `10.0.2.2:5000/hale-linux/hale:45` | `true` |
| C | `docker://ghcr.io/hale-linux/hale@sha256:…` | `ghcr.io/hale-linux/hale:45` | `false` |

* **A:** how old both are says
  `skopeo inspect docker://ghcr.io/hale-linux/hale:test | jq '.Created, .Labels["org.opencontainers.image.version"]'`, and the same with
  `:45`. On 24 December 2026 `test` was the older one.
* **B:** the new image is `/content/out/oci` of a build machine, or the artifact `oci` of a run whose job `build` passed, kept for one day:
  `gh run download RUN -R Hale-Linux/image -n oci -D ~/.cache/hale/oci-new`. The folder holds `index.json`. For the old one, in `tooling`:

      skopeo copy docker://ghcr.io/hale-linux/hale:45 oci:$HOME/.cache/hale/oci-old:hale        # the published version, about 1.5 GB
      build/hale-registry hale-linux/hale=$HOME/.cache/hale/oci-old                             # keeps running: go on in a second terminal

* **C:** the run that published a version has its digest in the log: `gh run view RUN -R Hale-Linux/image --log | grep 'published sha256'`.

The steps, in `tooling`. On 24 December 2026 C passed, from 0.2 to 0.2.1, with a large medium that carried 0.2. With the small medium A and C
were not tried yet; they are read from the code.

1. `vm() { build/hale-vm -n update "$@"; }` and `bash vm/test-install.sh -n update ~/.cache/hale/plan.json`.
2. Only B: let this one machine fetch from here without TLS. The `insecure` of the plan counts only on the medium.

       vm sh 'printf "[[registry]]\nlocation = \"10.0.2.2:5000\"\ninsecure = true\n" > /etc/containers/registries.conf.d/50-test.conf'

3. Log in, and leave traces that have to survive: a file in the home folder, a changed setting, a changed file in `/etc`, an app. When Memo
   changes, a chat too.
4. Only B: end `hale-registry` and start it with the new image **under the same name**:
   `build/hale-registry hale-linux/hale=$HOME/.cache/hale/oci-new`.
5. Take the update like a person, and look at each picture before the next step. In Hale Center Ctrl+2 is the page *Updates*, Enter its
   button:

       vm key meta; sleep 3; vm type "hale mer"; sleep 3; vm key enter                    # "hale cen" in English
       sleep 5; vm key ctrl+2; sleep 3; vm shot updates.png                               # it may have been fetched by itself already
       vm key enter; sleep 20; vm shot found.png                                          # Look for an update
       vm key enter; sleep 5; vm shot approval.png                                        # Download: the approval screen comes
       vm hold enter 2700; sleep 60; vm shot ready.png

   Or like the clock, which asks nobody:
   `vm sh -t 1800 'systemctl start hale-update.service; journalctl -b -u hale-update -o cat | tail -5'`.
6. Restart from inside, so that the new version is put in place, and wait for the new start:

       old=$(vm sh 'cat /proc/sys/kernel/random/boot_id'); vm sh 'systemctl reboot'
       until new=$(vm sh -t 20 'cat /proc/sys/kernel/random/boot_id') && [[ $new != "$old" ]]; do sleep 5; done

7. Check: `vm sh 'bootc status'` (the new digest is booted, the old one is the rollback), the traces of step 3, `check-system.sh`, and the
   thing that was changed in this version.
8. Go back once and forward again: *Go back to it* on the page *Updates*, or `hale rollback` in the terminal; restart; look at the traces
   again.

**A machine that is installed already** changes its address with `vm sh -t 1800 'bootc switch ghcr.io/hale-linux/hale:test'`, and later back
to `:45`. That goes past Hale's own way: no approval, nothing in *History*.

**The rule itself** goes by the name of an image, not by the place it is fetched from. After a change to `image/signing` or to the way
updates are fetched, see that it still refuses. On a machine that follows `ghcr.io/hale-linux/hale:45`, let this name be fetched from here,
where `hale-registry` serves an image without a signature, such as the new one of B:

    vm sh 'printf "[[registry]]\nprefix = \"ghcr.io/hale-linux\"\nlocation = \"10.0.2.2:5000/hale-linux\"\ninsecure = true\n" \
        > /etc/containers/registries.conf.d/50-test.conf; bootc upgrade'        # has to fail, and to speak of a signature

Nobody has tried it in this form; on 24 December 2026 an image without a signature and one signed by a stranger
[were refused](https://github.com/Hale-Linux/hale/blob/main/docs/updates.md#signing).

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

There is **no** ready-made pretended model for a whole test machine. There, `echo '{"mode":"free"}' | /usr/lib/memo/setup`, as the person,
sets Memo up without an account. It then really asks services on the internet: type nothing private.

## What has to be looked at

Turkish and English. Night and day. A small screen (`-size 1366x768`) and a large one with scaling. Long words. Empty lists. No internet
(`-offline`). No Memo. The keyboard alone. 4 GB of memory (`-mem 4096`).

**None of this covers** a real computer: graphics cards, Wi-Fi, Bluetooth, sound that can be heard, sleep, batteries, touch and real
monitors. Neither does it cover *Send* with a real phone, signing in with a real account, and a real Windows beside Hale.

**In the report** stands what was tested, on what, and what was not, tests that were left out included. "It should work" is not a result. A
test that fails is never deleted or loosened to get a green result: either the program is wrong or the test is. Find out which, and say why.

## Being worked on

On 24 December 2026 the branch **`try`** of `tooling` and `image` holds what is not on `main` yet: `vm/test-update.sh`, which does steps 3
and 5 to 7 of the update by itself; ready plans in `vm/plans/`; a `test-install.sh` that asks for the newest image like the pages;
`main=true` for *Release*, which builds the main branches for the tag `test`; and a workflow *Try* that installs and updates on GitHub, with
pictures (its run 51666516005 passed). Have they arrived (`ls tooling/vm`)? Then use them and correct this page.
