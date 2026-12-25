# Repositories

Hale is 19 repositories of [Hale-Linux](https://github.com/Hale-Linux), and Memo, a project of its own. This file says for each one what is
in it, how it is built and checked and what to watch out for. After that: [where a wish belongs](#where-does-it-belong) and
[what has to follow a change](#what-depends-on-what). How the parts work together on a computer is in [system.md](system.md). What a
*part*, the *medium* and the *release line* are: [AGENTS.md](../AGENTS.md#words).

| Repository | What is in it | Languages | A tag reaches people |
|---|---|---|---|
| [brand](https://github.com/Hale-Linux/brand) | the look in numbers (`tokens.json`), logo, icons, wallpapers, sounds | Go | yes |
| [core](https://github.com/Hale-Linux/core) | `haled`, `hale-session`, `hale-firstboot`, `hale` and **`CONTRACTS.md`** | Go | yes |
| [desktop](https://github.com/Hale-Linux/desktop) | what is on the screen after the login | QML, Go | yes |
| [theme](https://github.com/Hale-Linux/theme) | colour schemes, Plasma style, lock screen, defaults of KDE programs | Go, QML | yes |
| [ui](https://github.com/Hale-Linux/ui) | the toolkit `hale-ui`; login, approval and password window | Rust | yes |
| [center](https://github.com/Hale-Linux/center) | Hale Center | Rust | yes |
| [apps](https://github.com/Hale-Linux/apps) | Send, Free Up Space, Backup, First Steps | Rust | yes |
| [design](https://github.com/Hale-Linux/design) | `hale-design` and the ready designs | Go | yes |
| [terminal](https://github.com/Hale-Linux/terminal) | Alacritty, fish, how sudo asks | Go, fish, shell | yes |
| [boot](https://github.com/Hale-Linux/boot) | boot screen and boot menu | Go, shell, GRUB and Plymouth scripts | yes |
| [guard](https://github.com/Hale-Linux/guard) | the watch inside the kernel | Go, C (eBPF) | yes |
| [memo-package](https://github.com/Hale-Linux/memo-package) | Memo for Hale: build, patches, units, updater | shell, Go, patches | yes |
| [Memo](https://github.com/BugraAkdemir/memo) | the assistant itself | Go, Flutter | yes |
| [image](https://github.com/Hale-Linux/image) | recipe of the system, its signature, **the release line** | shell | yes |
| [tooling](https://github.com/Hale-Linux/tooling) | build scripts, `hale-vm`, tests of whole systems | shell, Go, Python, C | yes |
| [installer](https://github.com/Hale-Linux/installer) | `hale-install` and `hale-installer` | Rust | **no**: only on the medium |
| [iso](https://github.com/Hale-Linux/iso) | the live system of the medium | shell | **no**: only on the medium |
| [hale](https://github.com/Hale-Linux/hale) | documents for people, English and Turkish | Markdown | no: the website shows `main` |
| [hale-linux.github.io](https://github.com/Hale-Linux/hale-linux.github.io) | the website, https://hale.memocpp.com; in the lists below its paths begin with `website` | Go, HTML, CSS | no: `main` is public at once |
| [agents](https://github.com/Hale-Linux/agents) | this guide | Markdown | no: read on GitHub |

**Why yes or no.** `image/release/versions.txt` has one line `name tag commit` for each "yes". Every ten minutes the release line looks in
exactly these repositories for a newer tag `vN.N.N` ([releases.md](releases.md)). A tag in a repository without a line starts nothing.

- `installer` and `iso` exist on the medium only. It is made by hand and rarely ([iso.md](iso.md)); a tag there is a note, nothing more.
- `tooling` has a line although nothing of it is on a Hale computer: the line builds and signs with its scripts, as its last tag has them.
- `image` has two kinds of tags: `v0.2.1` as every repository has it, and `0.2.1`, a release of Hale, which nobody sets by hand.
- In `image` the workflows, `release/`, `signing/` and a raised `VERSION` in `os-release` count from `main` at once, without a tag. What
  goes into the system (`packages/`, `rootfs/`, `build/`, `selinux/`, `parts.txt`) counts from the next tag on. After a release the line
  commits to `main`: pull first.

## Side by side

All repositories are expected beside each other in one folder, as [AGENTS.md](../AGENTS.md#the-first-ten-minutes) fetches them:

| Repository | looks at | for |
|---|---|---|
| `boot`, `desktop`, `terminal`, `theme`, `ui` | `../brand` | comparing the copy of `tokens.json`; without the folder this is left out |
| `design` | `../theme`, `../desktop` | comparing the defaults; **`make check` fails without `../theme`** |
| `installer` | `../memo-package` | comparing the choices for Memo; without the folder this is left out |
| `boot`, `design`, `terminal` | `../brand`; `design` also `../terminal`, `../theme` | `go mod vendor` copies what lies there, committed or not |
| `center` | `../core`, `../ui` | `make real`, `make desktop` |
| `core` | `../memo`, or `MEMO_SOURCE=/whole/path` | whether Memo asks only for actions that `haled` knows |
| `installer` | `../ui/tests/vm`, named with `--harness` | the test in QEMU, `crates/hale-installer/tests/vm/play.py` |
| the website | `../hale` | the documents it shows |

## Commands

`image`, `iso`, `hale`, `agents` and the website have no Makefile. All others have the same targets:

    make build                        # into build/, no root
    make check                        # formatting, lints, tests; no root
    make install DESTDIR=/some/tree   # copies files, starts nothing
    make clean                        # not in design, guard, terminal, tooling

- It worked when `make` returns 0. There is no closing sentence.
- **Never leave `DESTDIR` out.** It is empty by default and `PREFIX` is `/usr`: a bare `make install` writes into the system you work on.
- `install` copies what `make build` has made. Only `desktop` and `theme` build by themselves before it.
- The first run needs the network for Go modules and Rust crates; `center`, `apps` and `installer` fetch the toolkit from GitHub as well.
  `boot`, `design` and `terminal` carry their modules in `vendor/`; `brand`, `theme` and `tooling` have none.
- What cannot be tested on a computer is left out, mostly without failing: [what, and how to see it](testing.md#1-the-part-make-check).
- **Nobody runs `make check` at a push**: do it before every push. The release line does it for a repository with a new tag, without Qt's
  tools and Plasma, and then a fault holds up the release.

| Needed | Version | By |
|---|---|---|
| Go | 1.27; `memo-package` 1.26, `tooling` 1.25, website 1.27.4 | every repository with Go |
| Rust with clippy and rustfmt | 1.90 (edition 2024) | `ui`, `center`, `apps`, `installer` |
| headers of libxkbcommon, libinput, libudev | | `ui`, `installer`; `center` and `apps` only the first; `ui` also libseat, PAM |
| C compiler; clang and llvm-strip | | Rust, `memo-package`, race detector of `core` and `guard`; the last two only `guard` |
| Flutter, headers of GTK 3 | 3.44.6 | `memo-package` |
| qmllint, qmltestrunner, qsb, Plasma's modules | Qt 6.12, Plasma 6.8 | `make check` of `desktop` and `theme` |
| `dbus-daemon` | | tests of `center` and `apps` fail without it, `core` and `desktop` leave some out |

`tooling/colab/toolchains.sh` installs the compilers and headers on a build machine, in the versions that it names (Go 1.27.5, Rust
1.101.0); the tools of Qt and `dbus-daemon` are not in it. How to get such a machine:
[building](https://github.com/Hale-Linux/hale/blob/main/docs/building.md).

### An unpacked image

`TREE=` in the targets below, and `HALE_TREE=` in `theme`, is the root folder of an unpacked Hale image. On a build machine it is
`/content/ram/image` after `tooling/colab/build-image.sh`. Without building anything one takes the published image apart, as root because of
the owners of the files. The first way is for a machine that is thrown away, the second needs skopeo, zstd, and igzip or pigz:

    bash tooling/colab/setup.sh && bash tooling/colab/base.sh ghcr.io/hale-linux/hale:45 /content/hale     # TREE=/content/hale/tree

    skopeo copy --override-os linux --override-arch amd64 docker://ghcr.io/hale-linux/hale:45 dir:layers
    python3 -I tooling/colab/unpack.py layers tree                                                         # TREE=$PWD/tree

## The repositories one by one

Only what is special. The targets above are not repeated.

### brand

- **Folders:** `tokens.json`, read by `tokens.go`; `draw/`, `ring/`, `sky/`, `typeset/` are Go code for `boot` too;
  `internal/{icons,avatars,wallpaper,sounds,logo}` make one kind of thing each. `logo/`, `sheets/`, `sounds/`, `wallpapers/` are made, but
  committed. The README has the five rules of the look and how texts sound.
- **Installs** below `/usr/share`: `hale/tokens.json`, `hale/{logo,sky,avatars}/`, the icon themes `Hale`, `Hale-dark`, `Hale-line` and
  `Hale-line-dark`, the mark in `icons/hicolor` and `pixmaps`, `sounds/Hale`, `wallpapers/Hale*`, the font Schibsted Grotesk.
- **Commands:** `make generate` makes the committed files again; it needs `cjxl` (libjxl) and `oggenc` (vorbis-tools). One kind alone:
  `go run ./cmd/hale-brand generate wallpapers` (or `logo`, `sheets`, `sounds`).
- **Tests:** contrast (text 4.5:1, rings 3:1), drawings, sizes. "run: make generate" means that the committed files no longer fit.
- **Traps:** `tokens.go` refuses a name it does not know. There are 16 profile pictures, the most allowed: a new one replaces an old one.

### core

- **Folders:** `CONTRACTS.md`, which all repositories keep to; `cmd/` the four programs; in `internal/`: `action` what Hale can do, `policy`
  who has to approve, `engine` and `journal` doing, writing down and undoing, `server` socket and bus, `session` the service of the person,
  `words` a plain sentence for each step, `firstboot`, `moment`, `carry`, `restore`, `cli`; `data/` units, D-Bus files, `policy.json`,
  `session.json`; `demo/` stories to work on the desktop without Memo.
- **Installs:** `/usr/bin/hale`, the others in `/usr/libexec/hale/`, their units, `/usr/share/hale/policy.json` and `session.json`.
- **Commands:** `VERSION=` is what `hale version` says, by default the answer of `git describe`.
  `MEMO_ROOT=TREE go test -run Real ./internal/session` tests with the real Memo of an unpacked system. How to play the demo: README.
- **Tests:** every action with right and wrong input, approval, undo, the bus. Some need root or `dbus-daemon`. One needs the source of Memo
  **with** Hale's patches: `make build` in `memo-package` leaves it in `build/memo-v*`; name that folder in `MEMO_SOURCE`.
- **Traps:** the contract comes first. An action is named in several places, see [the lists](#lists-that-have-to-agree). haled recognises
  programs by their paths (`internal/origin`): one that moves out of `/usr/lib/memo/` or `/usr/libexec/hale/` is a stranger to it.

### desktop

- **Folders:** `plasmoids/org.halelinux.{strip,field,panel,flow,clock}` (`panel` is the chat with Memo, `flow` the activity); `module/` what
  all of them share (`Look.qml`, `Words.qml`, `Session.qml`, `Ranking.js`, …); `wallpapers/`; `layout/` the first arrangement;
  `cmd/hale-field` leads KDE's search keys to the field; `defaults/`; `tools/`; `tests/session/` scenes in a real Plasma without a screen.
- **Installs:** `/usr/lib64/qt6/qml/org/halelinux/desktop/`, packages below `/usr/share/plasma/`, `/usr/libexec/hale-field` (not in
  `libexec/hale`), and `hale-strip.service`, which it links to `plasma-workspace.target` itself.
- **Commands:** the pieces of `make check` are `make lint`, `make test` (Go, and QML against the pretended service in `tests/fake-session`)
  and `make session` (scenes in a real Plasma). `tests/session/run.sh -h` explains more.
- **Traps:** without qmllint the check fails, and without Plasma it passes with half of the tests: [what is left
  out](testing.md#1-the-part-make-check). `layout.js` counts for new people only; for everybody else there are `cmd/hale-field/mend.js` and
  `layout/shells/org.kde.plasma.desktop/contents/updates/`. After a change of a shader run `tools/shaders.sh` and commit the `*.qsb`. A
  colour in the QML fails the check. Code files have at most 500 lines, also in `theme`.

### theme

- **Folders:** `tools/` Go programs that write colour schemes, styles and GTK colours from the tokens; `lookandfeel/` night (`gece`), day
  (`gunduz`) and the start picture; `shell/` lock screen and logout; `switcher/` Alt+Tab; `defaults/xdg` settings of KDE programs;
  `defaults/skel` new home folders; `cmd/hale-mood` tells terminal and GTK programs about day and night, and takes to people who have
  settings already what an update changes: values of the looks, KDE's list of applications, KDE's instructions.
- **Installs:** `/usr/share/hale/xdg`, `/etc/skel`, colour schemes, look-and-feel packages, Plasma style, `/usr/libexec/hale/hale-mood` with
  its units, and `/usr/lib/environment.d/60-hale.conf`, which puts `/usr/share/hale/xdg` into the search path.
- **Commands:** `make generate` is the first half of `make build`: settings and colours. `HALE_TREE=TREE make check` also asks whether a
  program in that system knows each setting in `defaults/xdg`. `tests/session/run.sh` plays lock screen, logout and windows (README).
- **Traps:** a default is no command: it does not reach somebody who has chosen something else. What is in `defaults/skel` reaches new
  people only. What has to be copied into the home folder or `/var` is kept up to date by programs of this repository (README, *Settings*).
  "note: dolphinui.rc is from Dolphin …" means: compare the copied toolbar (said only where Dolphin is installed).

### ui

- **Folders:** `crates/hale-ui` the toolkit, `hale-approve`, `hale-greeter` (login, for greetd), `hale-auth` (password window, also as
  `hale-askpass`), `hale-told` (the words of PAM), `hale-ui-demo`; `tests/vm`, `tests/wayland`.
- **Installs:** the programs in `/usr/libexec/hale/`, their units, `/etc/greetd/config.toml`, `/usr/lib/pam.d/hale-approve`.
- **Commands:** `make tokens` copies `tokens.json` from `../brand` (or `BRAND=`). `make pictures` keeps what the tests draw in `tests/out`.
  `make vm…` starts [a real kernel](testing.md#3-on-a-real-kernel), `make desktop TREE=` uses KWin, through proot.
- **Tests** compare with the pictures in `tests/pictures` of each crate. After a wanted change: look, then `HALE_UI_ACCEPT=1 make check`.
- **Traps:** login, approval, installer and password window must never read `~/.config/hale/look.json`: programs of the person can write
  it. Nobody may be locked out: `make vm-login` after changes to the login.

### center

- **Folders:** `src/pages` one file per page, `src/app` the window, `src/bus` questions to the services, `src/model` what they answer,
  `src/report` the problem report and what is taken out of it (`redact.rs`); `tests/world` a computer that is only pretended.
- **Installs** `/usr/bin/hale-center` and its desktop file. Pages: `hale-center status`, `updates`, `look`, `memo`, `history`, `help`.
- **Commands:** `make real CORE=../core` asks a built `core` (proot, root). `make desktop TREE=` runs it in the KWin of an image (proot,
  `../ui`). `HALE_CENTER_OUT=FOLDER make test` keeps every page as a picture. How to open the window without Hale: README.
- **Tests:** every page in both languages, against services that answer, answer nonsense or stay silent. They need `dbus-daemon`.
- **Traps:** it changes nothing itself: `haled` acts, and `hale-design` changes looks. Titles of actions come from `core`. `tests/looks` and
  `tests/world/*.json` are recorded answers of `hale-design`: record them again when their form changes.

### apps

- **Folders:** `crates/{send,space,backup,steps}`, `common`, `apps` the one program with four names; `data/` desktop files, icons, units.
- **Installs** `/usr/bin/hale-{send,space,backup,first-steps}` as **hard links**, desktop files, icons in three themes, and the user units
  `hale-first-steps.service` and `hale-backup-remind.{service,timer}`.
- **Commands:** `make data` checks desktop files, units and icons (python3), `make test` the programs; `make check` does both. `make links`
  asks Flathub about every app in First Steps and needs the network. `HALE_APPS_MOUNT=1` adds tests with file systems (root);
  `HALE_APPS_OUT=FOLDER` keeps the pictures; `tests/browser/run.sh` tries the page of Send in three browsers (node, playwright).
- **Traps:** haled tells the person which app asks by the name of its file: no symbolic links, and `cp -a` for copies. A new app needs its
  name in the Makefile, in `src/main.rs` and `tests/names.rs` of `crates/apps`, and in `image/tests/image.sh`.

### design

- **Folders:** `designs/` the ready ones; in `internal/`: `schema` every field with limits and default, `colour` derives and corrects
  colours, `plan` what is written where, `live` talks to Plasma, `app` the commands; `kwin/hale-gaps` room between windows.
- **Installs** `/usr/bin/hale-design`, `/usr/share/hale/designs/`, the user unit `hale-design.service`, the script for KWin.
- **Commands:** in a real Plasma (README: what `FOLDER` holds):
  `cd ../desktop && bash tests/session/run.sh -b FOLDER ../design/tests/session/design.sh`.
- **Tests:** every ready design, in every order, with a stop at each step; the defaults in `internal/schema/fields.go` against `../theme`.
- **Traps:** `vendor/` holds copies of `brand`, `terminal` and `theme`; a test compares them when these lie beside it. A design must never
  take away field, side panel, activity and the way back.

### terminal

- **Folders:** `alacritty/` settings, `palette/` the sixteen colours (`design` uses it too), `internal/shell/hale.fish` start of fish,
  `fish/` prompt, title and "command not found", `sudo/`, `applications/`.
- **Installs:** `/etc/alacritty/alacritty.toml`, `/usr/share/hale/alacritty/`, `/usr/share/fish/vendor_{conf,functions}.d/`,
  `/etc/sudoers.d/50-hale`, `/etc/profile.d/sudo-hale.sh`, two desktop files.
- **Tests:** colours, `visudo`, `desktop-file-validate`, the prompt in a real fish from 4.3 on (`HALE_FISH=`); what is missing is left out.
- **Traps:** `alacritty.toml` may hold imports only: values in it win over all others. `Alacritty.desktop` carries the key Meta+Return.

### boot

- **Folders:** `internal/{splash,menu,paint,words}` draw the pictures; `grub/`, `dracut/`, `libexec/`, `systemd/` are installed as they are.
- **Installs,** also on the medium: themes for Plymouth and GRUB, `/usr/libexec/hale/{hale-splash,hale-boot-menu}`, a dracut module, GRUB
  snippets for bootupd, and units with links of their own (nothing to enable).
- **Tests:** the pictures fit and can be read; the shell parts against a pretended system, also after a start that failed.
- **Commands:** `make starts TREE= EFI_MODULES=` boots emulated computers with BIOS, UEFI and Secure Boot and looks at the menu.
  `EFI_MODULES` is the folder `x86_64-efi` of the package grub2-efi-x64-modules, `ONLY=` picks tests, pictures are in `build/starts`. Needs
  QEMU, OVMF, grub-mkimage, xorriso, mtools, dosfstools, e2fsprogs. `make fonts MONO=` renews the fonts of the menu (grub-mkfont).
- **Traps:** a mistake here leaves a computer that does not start. After a change to the menu: `make starts`. After one to the question for
  the disk password: an installation with encryption (`tooling/vm/test-install.sh` with `vm/plans/locked.json`, then `test-update.sh`, or the
  job `locked` of *Try*). bootupd writes `/boot/grub2/grub.cfg` once, during the
  installation, so `05_hale.cfg` and `30_uefi-firmware.cfg` reach new installations only; what may change belongs in `grub/hale.cfg`. Words
  are pictures, made from `internal/words`. The package plymouth-plugin-label has to stay in the image, or Plymouth crashes.

### guard

- **Folders:** `internal/kernel/bpf` the programs inside the kernel, `internal/rules` the names, `config`, `watch`, `journal`;
  `data/share/guard.json`; `tests/attempts` tries everything that is on the list.
- **Installs** `/usr/libexec/hale/hale-guard`, its unit, and `/usr/share/hale/guard.json` with `"mode": "watch"`: nothing is refused.
- **Commands:** `make vm TREE=` plays the attempts in QEMU without KVM (python3, mkfs.ext4). On a computer:
  `/usr/libexec/hale/hale-guard check`, `journalctl -t hale-guard`.
- **Traps:** `make check` needs clang too, because the kernel part is built first. The numbers in `internal/rules` and
  `internal/kernel/bpf/guard.h` have to be the same; a test compares them. The programs in the kernel have to stay under the GPL.

### memo-package and Memo

- Patches, a newer Memo and all the rest: [memo.md](memo.md). Memo's own repository is not changed for Hale without the owner.
- **Folders:** `patches/` Hale's changes, made for the commit in `patches/BASE`, and in `patches/tests/` those to Memo's tests;
  `data/setup.json` the choices for a model; `config/config.yaml` first settings; `systemd/`; `share/`; `updater/`; `tests/`.
- **Installs** `/usr/lib/memo/`, `/usr/bin/memo`, `/usr/libexec/hale/hale-memo-update`, a desktop file, units.
- **Commands:** `make build` fetches Memo at `BASE` and applies the patches, or takes `MEMO_SRC=`, a folder that has them. `make check`
  starts what was built: build first, and end any other Memo. `make patches MEMO_SRC=` and `make newer-memo MEMO_SRC=` renew the patches.
  `make install-medium DESTDIR=` installs what the medium needs.
- **Traps:** the release line takes Memo's newest tag, not `BASE`. Patches that fit one need not fit the other.

### image

- **Folders:** `packages/{system,desktop,remove,prune}.txt`, and `accounts.txt` with the numbers of service accounts; `rootfs/` files laid
  over the packages; `build/10-packages.sh` to `40-finish.sh`; `parts.txt` the parts in their order; `selinux/`; `signing/`; `Containerfile`.
- **The release line:** `.github/workflows/` with *Clock*, *Release*, *Publish* and *Try*, and `release/`, where the first lines of each
  script say what it does. How it works: [releases.md](releases.md#from-the-tag-to-the-registry).
- **Tests:** `tests/release.sh` tests the scripts in `release/` and runs anywhere. `tests/image.sh` runs inside the finished system while
  `tooling/colab/build-image.sh` builds it; its part `tests/media.sh` looks at what old media rely on. A whole build that reaches nobody: [testing.md](testing.md#4-the-image).
- **Traps:** a later part replaces files of an earlier one, and of packages. Parts may write below `/usr` and `/etc` only. A preset for a
  unit that does not exist fails the build. `VERSION` in `rootfs/usr/lib/os-release` is raised by hand only for a larger step.

### tooling

- **Folders:** `colab/` for a build machine; `vm/` tests of whole systems (KVM), and ready answers for the installer; `cmd/hale-vm` a test
  machine with keys, pointer and pictures; `cmd/hale-registry` serves an image without publishing it. More in the README.
- **Installs** `hale-registry`, for the large medium only.
- **Traps:** the scripts in `colab/` need root and use fixed folders below `/content`: never run them on your own computer. Another compiler
  in `toolchains.sh` makes other files, and people download programs in which nothing is new: raise them rarely, all at once.

### installer

- **Folders:** `crates/hale-install` the engine (`src/run.rs` the order, `src/layout.rs` the partitions); `crates/hale-installer` the pages
  (`src/pages/`, their order in `src/app/way.rs`, languages and keyboards in `src/places.rs`, translations in `data/lang/`).
- **Installs,** on the medium only: both programs in `/usr/libexec/hale/`, `hale-installer.service`, `/usr/share/hale/apps.json`.
- **Tests:** the engine on a computer in memory, where each command fails once; every page as a picture.
- **Commands:** `make choices` takes over the choices for Memo from `../memo-package`. Pictures of the pages, and playing them in QEMU:
  [the recipe](changes-system.md#change-the-installer).
- **Traps:** a change reaches people only with a new medium. It must never write to a disk the person did not see: do not loosen the rules
  about `mark` (README). A sentence that lacks a language of `data/lang/` fails a test.

### iso

- **Folders:** `packages.txt`, `prune.txt`, `rootfs/`, `grub/grub.cfg`, `build/`. `tests/iso.sh FILE.iso` checks a finished medium.
- **Traps:** `tooling/colab/build-iso.sh` builds it, not a command here. `VERSION` in `rootfs/usr/lib/os-release` is raised by hand.

### hale, website

- **hale:** English in the root and `docs/`, Turkish below `tr/` with the same names. Change both. Only what is true today.
- **website:** published on every push to `main`, every six hours, and with *Run workflow*. **A broken link in `hale` stops that**, so run
  `go test .` in it after a change in `hale`, too. Its files, and how to look at it: [changes.md](changes.md#change-the-website).

## Where does it belong?

| Wish | Repository | Place in it |
|---|---|---|
| a colour, a size, a duration | brand | `tokens.json`, then [the copies](#colours-sizes-durations) |
| the logo; an icon of Hale; a sound; a profile picture | brand | `internal/logo`, `internal/icons/*.txt`, `internal/sounds`, `internal/avatars` |
| one more wallpaper | brand | `internal/wallpaper`, `sky/looks.go`, then [the lists](#lists-that-have-to-agree) |
| the moving sky | desktop | `wallpapers/org.halelinux.wallpaper` |
| what stands on the strip, and where | desktop | `layout/layout-templates`, `cmd/hale-field/mend.js` |
| searching and starting apps; the order of the results | desktop | `plasmoids/org.halelinux.field`, `module/Ranking.js` |
| apps that are pinned at first | desktop | `plasmoids/org.halelinux.field/contents/config/main.xml` |
| the chat with Memo; clock and calendar; the activity | desktop | `plasmoids/org.halelinux.{panel,clock,flow}` |
| a default key | design | `internal/schema/fields.go`, then [the lists](#lists-that-have-to-agree) |
| a ready design; what a design may change | design | `designs/`; `internal/schema` and chapter 8 of the contract |
| a ready design for everybody from the start | not prepared | [two ways, and what to ask](changes.md#add-a-ready-design) |
| when the screen goes off or the computer sleeps | theme | `defaults/xdg/powerdevilrc` |
| when it locks; touchpad and pointer; notices; Alt+Tab | theme | `defaults/xdg/kscreenlockerrc`, `kcminputrc`, `plasmanotifyrc`; `switcher/` |
| any other setting of a KDE program for everybody | theme | `defaults/xdg` |
| buttons and frames of windows; how GTK programs look | theme | `defaults/xdg/{kwinrc,breezerc}`; `tools/gtk` |
| lock screen, logout, picture before the desktop | theme | `shell/contents`, `lookandfeel/common/contents/splash` |
| Dolphin's toolbar; what is in a new home folder | theme | `defaults/kxmlgui5`; `defaults/skel` |
| thin or blurred letters; what all apps from Flathub may do; day and night in the terminal | theme | `defaults/fontconfig`; `defaults/flatpak/global`; `cmd/hale-mood` |
| login; approval; the window that asks for the password | ui | `crates/hale-greeter`, `crates/hale-approve`, `crates/hale-auth` |
| a button, list or text field in our own programs | ui | `crates/hale-ui`, then [the toolkit](#the-toolkit) |
| something new that Memo may do; the sentence for a step | core | `internal/action`, with [the recipe](changes-system.md#add-an-action-for-the-assistant); `internal/words` |
| who has to approve what; protected services | core | `CONTRACTS.md` 3.2, `internal/policy`; `data/share/policy.json` |
| how often computers look for an update; when a download waits | core | `data/systemd/system/hale-update.timer`; `internal/moment` |
| undo, what is written down; the command `hale`; the first start | core | `internal/engine`, `internal/journal`; `internal/cli`; `internal/firstboot` |
| an app for everybody (browser, office, game) | none | Flathub, not the image. On offer in `installer/data/apps.json`, `apps/crates/steps/data/used.json` |
| a wrong or unclear sentence on the screen | the one that writes it | search all repositories for a part of it without names and numbers, which are filled in with `%s`. Titles and rows on the approval screen and in the activity come from `core/internal/action` |
| a page of Hale Center; the problem report | center | `src/pages`; `src/report` |
| Send, Free Up Space, Backup; the table of First Steps | apps | `crates/{send,space,backup}`; `crates/steps/data/used.json` |
| prompt, colours, font of the terminal; the words of sudo | terminal | `fish/`, `palette/`, `alacritty/`; `sudo/`, `internal/shell/hale.fish` |
| picture while starting; disk password; boot menu | boot | `internal/splash`, `internal/words`; `internal/menu`, `grub/hale.cfg` |
| what the assistant is kept away from | guard | `internal/rules`, `internal/kernel/bpf` |
| Memo's answers, tools, window | Memo | [memo.md](memo.md): a patch in `memo-package`, or the owner changes Memo |
| when Memo starts; its first settings; models, providers and assistants on offer | memo-package | `systemd/`; `config/config.yaml`; `data/setup.json`, then `make choices` in `installer` |
| a package of Fedora in or out; a driver | image | `packages/*.txt` |
| a service on or off | image | `rootfs/usr/lib/systemd/{system,user}-preset/40-hale.preset` |
| a new service of our own | the part whose work it does | its unit there, then the preset: [the recipe](changes-system.md#turn-a-service-on-or-off) |
| a kernel argument; a kernel setting | image | `rootfs/usr/lib/bootc/kargs.d/10-hale.toml`; `rootfs/usr/lib/sysctl.d/60-hale.conf` |
| what goes without a password (polkit); SELinux | image | `rootfs/usr/share/polkit-1/rules.d/05-hale.rules`; `selinux/hale.cil` |
| name and version of the system; the keyboard on the screen of a tablet | image | `rootfs/usr/lib/os-release`; `rootfs/usr/share/hale/xdg-touch/kwinrc` |
| how an update is made; the text of its notes | image | `.github/workflows/`, `release/`; `release/notes.sh` |
| a page, a language or a keyboard while installing | installer | `crates/hale-installer/src` |
| partitions and encryption; apps on offer while installing | installer | `crates/hale-install/src/layout.rs`, `storage.rs`; `data/apps.json` |
| Wi-Fi or a disk that is missing **while installing** | iso | `packages.txt`, `build/20-system.sh` (it removes drivers) |
| the front page; the download button | website | `content.go`, `templates/home.html`; `release.go` |
| a document for people | hale | `docs/` and `tr/docs/`; a new one also in `documents` of the website's `main.go` |

A wish that touches the medium (`installer`, `iso`, the menu of `boot`) waits until a new medium is needed anyway: [iso.md](iso.md).

## What depends on what

**A tag on one repository never changes a copy in another.** Each needs its own step, commit and tag. No test compares the copies and lists
below, except where it is said. Paths begin with the repository.

### Colours, sizes, durations

`tokens.json` lies in eight places: in `brand`, copied into `ui`, `desktop` and `theme`, and in `vendor/` of `boot`, `terminal` and `design`
(there twice, because theme's copy comes along). From the folder that holds the repositories, in this order:

    (cd brand && make check)                    # after the change. "run: make generate": do it, look at the pictures, commit
    make -C ui tokens && make -C ui check       # look at the changed pictures, then HALE_UI_ACCEPT=1 make -C ui check
    cp brand/tokens.json desktop/tokens/tokens.json && make -C desktop check
    cp brand/tokens.json theme/tools/tokens/tokens.json && make -C theme check
    (cd boot && go mod vendor && make check)
    (cd terminal && go mod vendor && make check)
    (cd design && go mod vendor && make check)  # last: it copies from brand, theme and terminal
    find . -name tokens.json | xargs sha256sum  # eight files, one number

Then push all seven, and go on with [the toolkit](#the-toolkit) for `center`, `apps` and `installer`. A forgotten copy fails `make check`
in each of them, if the repositories lie side by side: "copy it again", "run 'make tokens'" or "run go mod vendor".

- **A new name** also needs a field in `brand/tokens.go` and in `theme/tools/tokens/tokens.go`, a line in `build.rs` and `src/tokens.rs` of
  `ui/crates/hale-ui`, one in `Names` in `design/internal/colour/derive.go`, and a property in `desktop/module/Look.qml`.
- **Written by hand** and found by no test: one colour in `PlainSky.qml` of the wallpaper in `desktop`, the radius `corner` in
  `boot/internal/menu/menu.go`, `bronze` as `ANSI_COLOR` in `image/rootfs/usr/lib/os-release`, and the accent of the night in one profile
  picture, `brand/internal/avatars/night.go` (a picture, it may stay). The colours in `apps/data/icons/make.sh` are written by hand as well,
  but a test holds them against the toolkit: `icons_have_the_colours_of_the_brand` fails until they are changed there.
- **Tests with real values** change along, such as `theme/tools/tokens/tokens_test.go` and `desktop/tools/tokens/main_test.go`.

### Go code in vendor folders

`boot` keeps a copy of `brand` with its drawing code (`draw/`, `ring/`, `sky/`, `typeset/`), `terminal` one of `brand`, `design` one of
`brand`, of `terminal/palette` and of `theme/tools/{gtk,ink,qml,scheme,tokens}`. After a change there: `go mod vendor` in the repository
with the copy, `make check`, commit. In `boot` and `design` a test notices each old file, in `terminal` only an old `tokens.json`.

### The toolkit

`center`, `apps` and `installer` name one commit of `ui` in their `Cargo.lock`. After a change of `hale-ui` is on `main` of `ui`:

    cargo update -p hale-ui      # in center, apps and installer; writes the newest commit of main into Cargo.lock
    make check                   # then commit Cargo.lock
    grep -h -A2 'name = "hale-ui"' {center,apps,installer}/Cargo.lock    # beside the repositories: who names which commit

- **`installer` compares with kept pictures** and stops when the change can be seen. Look at the `*.diff.png` in
  `crates/hale-installer/tests/pictures`, run `HALE_UI_ACCEPT=1 make check`, then `make check` once more: that takes the `*.diff.png` and
  `*.actual.png` away, which git does not ignore there. Commit the pictures together with `Cargo.lock`.
- **`center` and `apps` keep none**, so `make check` passes whatever they look like: [draw them](testing.md#2-what-it-looks-like) and look.
  `apps` stops only when accent, text or bronze have changed ([its icons](#colours-sizes-durations)).
- Cargo fetches from GitHub; a `ui` that is not pushed does not count. To bring the change to people, tag `center` and `apps`; `ui` needs a
  tag only for what it installs itself. `installer` waits for the next medium.

### Lists that have to agree

- **`core/CONTRACTS.md`:** every repository that the chapter names. Change both sides in the same release.
- **An action of haled:** in `core` `internal/action` (`all` and `kinds.go`), `internal/words`, `internal/memotest` and `CONTRACTS.md` 3.1;
  then, as a patch, three files of Memo: `tools_os.go` and `compact_tools.go` in `internal/agent`, and `internal/mcpserver/system.go`. Core's
  tests name what is missing in `core`, but not in Memo.
- **Tiers and modes of approval:** `CONTRACTS.md` 3.2, `core/internal/policy`, `center/src/model/rules.rs`, `ui/crates/hale-approve`.
- **Fields of a design, limits, defaults:** `design/internal/schema/fields.go`, `CONTRACTS.md` 8, `designParts` in
  `core/internal/action/design.go`, `desktop/module/Design.js`, `ui/crates/hale-ui/src/look.rs`, `theme/defaults/xdg`,
  `hale/docs/design.md`. Design's tests compare the defaults with `theme` and `desktop`.
- **Ready designs:** `design/designs`, `design/tests/session/*.sh`, `design/README.md`, `hale/docs/design.md` in both languages ("eight
  designs"), in the website `content.go`, `assets/looks.css`, `assets/looks/`.
- **The logo:** `brand/logo/`, and the copies in `assets/` of the website (`favicon.ico`, `hale.svg`, `hale-lockup-*.svg`).
- **Buttons:** `ui/crates/hale-ui/src/parts/press.rs`, and drawn by hand in QML: `theme/shell/contents/hale/{Block,Word}.qml` for the lock
  screen and the logout, which people see beside the login screen, and `desktop/module/{Block,Push,TextAction}.qml`. No test compares them.
- **How a date and a time are written:** each part has code of its own, and no test compares them. `desktop/module/Format.js` (strip,
  calendar, chats, activity), `theme/shell/contents/lockscreen/Time.qml`, `date()` in `ui/crates/hale-ui/src/lang.rs` (login),
  `center/src/time.rs`, `apps/crates/common/src/time.rs`, `internal/cli/show.go` and `internal/action/snapshots.go` in `core`,
  `boot/libexec/hale-boot-menu`. Desktop and lock screen go by the region, the others by the language. When one is wrong, look at all.
- **Wallpapers:** `brand/internal/wallpaper/wallpaper.go`, `Pictures.js` in `desktop`, `fields.go` and `pairs_test.go` in `design`.
- **Default keys:** `design/internal/schema/fields.go`, `desktop/layout/layout-templates` and `desktop/cmd/hale-field/mend.js`,
  `terminal/applications/Alacritty.desktop`, `docs/use.md` of `hale` in both languages.
- **Other assistants:** `setup.json` in `memo-package`, `assistants` in `core/internal/engine/engine.go`, `desktop/module/Helpers.js`.
- **The choices for Memo:** `memo-package/data/setup.json` and its copy `installer/data/memo.json`. `make check` in `installer` fails when
  they differ, `make choices` renews the copy. It reaches people with a new medium only.
- **Languages and keyboards of the installer:** `LANGUAGES` and `KEYBOARDS` in `installer/crates/hale-installer/src/places.rs`, `data/lang/`
  beside it, `glibc-langpack-*` in `image/packages/system.txt`, `Keyboards` in `boot/internal/words/words.go`.
- **Folders in which KDE's settings are looked for:** `60-hale.conf` and `00-hale.sh` in `theme/defaults`, repeated in `core`, `center`,
  `apps`, `ui` and `theme/cmd/hale-mood` (search for `XDG_CONFIG_DIRS`).
- **The ring from the boot screen to the desktop,** which must not jump: `boot/internal/splash`, `ui/crates/hale-greeter/src/place.rs`,
  `installer/crates/hale-installer/src/splash.rs`, `theme/lookandfeel/common/contents/splash/Splash.qml`.
- **Shape of the ring, and the sky:** `brand/ring`, `theme/shell/contents/hale/ring.js`, `desktop/module/RingPath.js`; `brand/sky`,
  `ui/crates/hale-ui/src/sky.rs`, the shaders in `desktop`. Ui's tests know some pixels of brand's sky.
- **Services that are switched on:** the two presets in `image/rootfs/usr/lib/systemd/`, and the units that the parts install.
  `image/tests/image.sh` fails when one is missing. `desktop` (`hale-strip.service`), `theme` (`hale-flatpak.service`,
  `hale-instructions.service`) and `boot` link their units themselves.
- **The menu of the medium:** `--class` in `iso/grub/grub.cfg` and `Medium` in `boot/internal/words/words.go`; `calm` in the same `grub.cfg`
  and the kernel arguments that `tooling/vm/test-install.sh` looks for (it stops with "other kernel arguments than expected").
- **The parts:** `image/parts.txt`, `image/release/versions.txt`, the step *Parts* in `release.yml`, `README.md` and `docs/building.md` of
  `hale` in both languages, and this file: [Add a repository to Hale](changes-system.md#add-a-repository-to-hale).
- **Memo's interface, units and paths:** [What must change together](memo.md#what-must-change-together).

### Files of others that Hale copied

| File | From | When it has to follow |
|---|---|---|
| `theme/defaults/kxmlgui5/dolphin/dolphinui.rc` | Dolphin 26.12.0 | `make check` says so; until then a newer Dolphin uses its own |
| `design/tests/testdata/plasma-keys.tsv` | Plasma 6.8 | with a new Plasma; `design/tests/session/keys.sh` compares |
| `terminal/applications/Alacritty.desktop` | the package alacritty | with a new Fedora; nothing compares |
| `boot/grub/30_uefi-firmware.cfg` | bootupd | with a new Fedora; nothing compares |
| `flathub.flatpakrepo` in `image/rootfs/etc/flatpak/remotes.d` and `installer/data` | Flathub | both have to be the same; nothing compares |
| fonts in `brand`, `ui`, `boot`, `website` | Inter, JetBrains Mono, Schibsted Grotesk | when wanted: `ui/scripts/fonts.sh`, `make fonts` in `boot` |
| `guard/tests/vm/machine.py`, `initramfs.py` | `ui/tests/vm` | what may differ is in `own.diff` there; `make check` names more, but passes |

### What installed computers rely on

- **The channel** `ghcr.io/hale-linux/hale:45`. The name never changes, or computers get no more updates. The version of Fedora, also 45, is
  another thing: [Move to a new Fedora](changes-system.md#move-to-a-new-fedora).
- **The key** `image/signing/hale.pub`: never replace it. [Why](releases.md#the-signature).
- **Names** of programs, units, D-Bus services, wallpapers and of the packages `org.halelinux.*` in `desktop` and `theme`. They stand in the
  settings of people and in other repositories. Do not rename one; if you must, search all repositories first.
- **What media rely on** that were made long ago: [iso.md](iso.md#what-must-not-change-in-the-image).
