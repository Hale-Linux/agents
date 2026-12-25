# The installation medium (ISO)

A small system on a USB stick that puts Hale on a disk. It is needed once per computer; everything after that comes as an update:
[releases.md](releases.md).

## In short

* **A new medium is almost never needed.** With internet even a medium that is a year old installs today's Hale, with today's Memo,
  programs, settings and apps. For all of these a tag is enough.
* Old media stay in use and cannot be repaired. So the image has to go on fitting them:
  [What must not change in the image](#what-must-not-change-in-the-image).
* Making one takes a machine with much memory, some commands, and tests in a virtual machine: [Making one](#making-one). Giving it to people
  needs the owner's word.

## Where this stands

25 December 2026:

* **The website offers the large medium of 0.2.3.** It was tried from its public address: with and without internet, in Turkish and English,
  and through its pages with an old BIOS, with UEFI and with Secure Boot.
* It lies in a storage of the owner, at `https://haledata.memocpp.com/`; the owner joined that name to it on 25 December. The storage also has
  an address of the kind `*.r2.dev`. **Do not hand that one out:** lines in Turkey cut it often (8 of 12 connections that morning).
  `hale.memocpp.com` is the website: do not use it for files.
* The media of 0.2 and 0.2.1 were made without the part `memo-package-medium`. On them nobody can sign in to a subscription for Memo during
  the installation: the page is there and fails at once. After the first login it works. Since then `build-iso.sh` and `iso.sh` refuse such
  a medium, and the installer promises only what its medium can do.
* Media are made by hand, with [one command](#making-one); no workflow does it. That an old one still installs the newest Hale is tried before each release by the workflow
  [*Try*](testing.md#on-github-try), with the large medium of 0.2.1.

## When a new one is needed

| What changed | New medium? | Why |
|---|---|---|
| Memo, a program, a colour, a setting, a package, a service, the kernel | no | it is in the image, and that comes from the registry |
| a new version of an app such as Firefox | no | the installer fetches apps from Flathub |
| pages and texts of the installer, the offered apps, the choices for Memo | rarely | built into the medium; it can wait for the next one |
| a fault in `installer` or `iso` that makes installations fail | yes | a medium that is out cannot be repaired |
| computers on which it does not start, or finds no disk or network | yes | its kernel, drivers and firmware do not change any more |
| Secure Boot no longer accepts its boot loader | yes | shim and GRUB are on the medium |
| the signing key, the registry's address, or another point listed below | yes, but avoid it | old media cannot install the new system |
| the large one is old, and somebody installs without internet | no | that person gets the newest system with the first update |

And when the owner asks for one. If you are not sure: take the oldest medium that people have, install from it with internet, and see:
[Try it](#5-try-it).

## Two kinds

| | `hale.iso`, small | `hale-full.iso`, large |
|---|---|---|
| Size | about 0.4 GB, at most 450 MiB | about 2 GB, at most 2400 MiB |
| Carries the system | no | yes, in the folder `/images/hale` |
| Internet | needed, about 1.5 GB | not needed; with it the newest system is taken |

Everything else on them is the same. Both start from USB and CD, with UEFI, Secure Boot and an old BIOS. The large one is meant for people.

## What an old medium does

1. It starts its own small system, with its own kernel, and shows the pages of the installer that was built into it.
2. With internet the large one asks the registry while the person answers the pages (`hale-install newest`, at most 20 seconds). It compares
   the digest and the time of `ghcr.io/hale-linux/hale:45` with the image it carries. A newer one is installed, and its own is the spare if
   the download fails. The summary says which one it is: *The newer version from the internet* or *The version on this stick*. The small one
   has no image and always takes the one from the registry.
3. It checks the signature with the key that is on the medium, before anything is written to the disk.
4. It makes the partitions, lets `bootc install` write the image, adds the boot arguments and the person's answers, and calls some programs
   *of the new system*.
5. At the first start the **new** system reads what the **old** medium has left.

When the newer system cannot be installed, the media after 0.2.1 take their own: at once when `bootc` failed, with *Try again* when a later
step did. The person can also choose it in the summary. **The media of 0.2 and 0.2.1 give up** when the newer system was unpacked and fails
after that; there only a start without internet helps. So the list below counts above all for them.

| As old as the medium | As new as today, with internet |
|---|---|
| kernel, drivers and firmware while installing | the system with its kernel, Hale's programs, Memo, the settings |
| the pages, the list of apps, the choices for Memo | the apps themselves, from Flathub |
| the partitions, the boot arguments, the key | the engine for models on the computer |

Without internet the large one installs what it carries, and so does a medium without `/usr/share/pki/containers/hale.pub` (those from
before 0.2). That is no error: the first update brings the rest.

## What must not change in the image

Whoever changes one of these in `core`, `image`, `boot` or `memo-package` has to think of the media that are out there. The interface is in
chapters 5 and 6 of [CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md). The rule for all of them: **formats only
grow.** New fields may come. Old ones keep their name, their type and their meaning, and where one is missing the first start has a sensible
answer.

What can be seen in the finished system is checked by `image/tests/media.sh` in every build that has all parts: the drivers and programs for
the password of an encrypted disk, the keyboards for that password and for the login, the first start, the names of accounts, the kernel and
the boot loaders at their places, the keys in `kargs.d`, composefs, `custom.cfg`, both signatures of shim, the key, and `bootupctl`,
`setfiles`, `hale-boot-menu` and the setup of Memo as the installer calls them. When a line fails, repair the image and not the line. It
cannot see the address, the time, the signature, the layers, the meaning of the fields in `firstboot.json`, or the end of Flathub's key.

* **The address `ghcr.io/hale-linux/hale` and the tag `45`** are built into every installer. They stay for good, also with another Fedora.
* **The signing key, and the place of the signature.** An old medium refuses an image that is signed in another way:
  [the signature](releases.md#the-signature).
* **The time in the image** (`created`). An image without it, or with an older one, is not taken as newer.
* **`/etc/hale/firstboot.json`**, which the medium writes and `hale-firstboot` reads (`core/internal/firstboot/plan.go`). Unknown fields are
  ignored. A missing or useless value is replaced: `look` by `night`, the host name by `hale`, and an unknown keyboard by the usual one of
  the language; then the person cannot type the password. But if a field has another *type*, or the name or the password hash cannot be used,
  **no account is made**, and the screen says "Install Hale again". So never turn a word into a list. Another number in `version` is only
  noted and helps nobody. `hale-firstboot.service` has to stay enabled.
* **The names of accounts.** A system account or group in the image must not have a name that a person could have chosen: then no account is
  made. The list is `TAKEN` in `installer/crates/hale-install/src/check.rs`. The media of 0.2 and 0.2.1 do not see it, later ones refuse
  such a system. The list has been the same on all media, and `image/tests/media.sh` has a copy: a name that is not in it stops the build. One
  that nobody would call himself can be added there; any other has to go.
* **`/usr/lib/memo/setup`**: the modes (`free`, `key`, `subscription`, `local`, `agents`, `later`) and the ids in `setup.json`. When a mode
  is gone, the installation goes on, but Memo is not set up. An id that is gone counts as not chosen, and the rest is kept (after 0.2.1).
* **Programs that the medium calls in the new system**: `/usr/libexec/hale/hale-boot-menu prepare DIR LOCALE`,
  `/usr/libexec/hale/hale-memo-update --root DIR`, `/usr/lib/memo/setup engine --data DIR`. They keep their names and arguments. A failure
  is only written to the log. `hale-memo-update` may go, every medium does without it.
* **The form of the image.** The medium unpacks it with the `skopeo`, `ostree` and `bootc` of the day it was made, and its own
  `/usr/lib/ostree/prepare-root.conf` says how the root is put together (composefs). Layers with another compression than zstd, or something
  that only a newer `bootc` understands, can be too much for it. So is a key other than `kargs` and `match-architectures` in
  `/usr/lib/bootc/kargs.d/`. After such a change try the oldest medium. The other way round, a medium with another `bootc` has to be tried
  with an installation next to another system that fails after unpacking: what is left then must not hinder the second attempt.
* **Flathub's address and key** in `/etc/flatpak/remotes.d/flathub.flatpakrepo`: media after 0.2.1 take them from there, older ones bring
  their own. The file has to keep `Version=1` and a `GPGKey=` that can be read. The key of today [ends on 14 June 2027](../HANDOFF.md#open).
* **The files for starting**: `bootupd`, `EFI/fedora/` with `shimx64.efi`, `grubx64.efi` and `grub.cfg`, `/boot/grub2/grub.cfg`, the entries
  in `/boot/loader/entries`. The installer checks them at the end, and **the installation fails** when one is missing. Leave them to Fedora
  and bootc. On an old BIOS the installer does not look for the boot loader itself: without `/usr/lib/bootupd/updates/BIOS.json` it would
  report success, and the computer would not start.
* **Both signatures of shim**, Microsoft's of 2011 and the one of 2023: with only the newer one, older computers with Secure Boot do not start,
  and installed computers get a new shim as well. The certificate of 2011 ended in June 2026, so a coming shim of Fedora may lack it, and then
  **every build stops** at *old and new computers accept shim with Secure Boot*, the weekly one included. The way out is tried and stands
  beside that check: two lines at the end of `image/build/10-packages.sh` that stay with the last one that has both (16.1-7 on 25 December
  2026), then a tag in `image`.
* **The boot arguments**: the initramfs has to understand `rootflags=`, `rd.luks.name=…=hale-root`, `rd.luks.options=`,
  `rd.vconsole.keymap=`, `rd.locale.LANG=` and `plymouth.use-legacy-input`. Otherwise an encrypted disk does not open, or its password is
  typed with the wrong keyboard. A keyboard that is added to `KEYBOARDS` in the installer's `places.rs` goes into `keyboards` in
  `image/tests/media.sh`, too.
* **The places into which the medium writes**: `/etc/hale/firstboot.json`, networks in `/etc/NetworkManager/system-connections`,
  `/etc/fstab`, `/var/home`, `/boot/grub2/custom.cfg`. The new system has to go on reading them, and `hale-firstboot.service` has to go on
  starting when its file is there.
* **The size.** The medium takes a disk or a free place from 30 GB on, makes a `/boot` of 2 GiB in it, and counts on 12 GB for two versions
  of the system. `image/tests/image.sh` keeps the initramfs below 100 MB.

The other direction counts too: a **new** medium may install an **old** image, for example the one it carries, a year later. So the
installer needs an answer for a program that only a newer image has.

## Making one

**In one go**, after [Before](#before) and on [a new machine](#1-a-machine-and-the-sources):

    git clone https://github.com/Hale-Linux/tooling /content/tooling && bash /content/tooling/colab/medium.sh

It makes both kinds out of the published Hale, with `installer` and `iso` from `main`. Those of 0.2.2 and 0.2.3 were made like this, in eight minutes.
At the end it says twice `all checks passed`, and the sizes and sums. Then go on with [Try it](#5-try-it). Steps 1 to 4 are the same one by one,
for when something fails or the image is not a published one. They run as root in the terminal of the build machine.

### Before

* The owner has asked for it, and the Hale that it shall carry is published.
* `installer` and `iso` are finished on `main` and pushed, with `make check` in `installer`. Three things in `installer` do not come by
  themselves; commit and push what they change:

      cargo update -p hale-ui                                                 # the toolkit as it is now
      make choices && git diff data/memo.json                                 # the choices for Memo, a copy from ../memo-package
      cargo test -- --ignored flathub                                         # are the offered apps still on Flathub?

* The number of the medium is raised by hand in `iso/rootfs/usr/lib/os-release`, on `main`: `VERSION="0.2.3 (Kurulum)"` and
  `PRETTY_NAME="Hale 0.2.3"`. It is the number of the Hale that the large one carries.

### 1. A machine and the sources

Ubuntu 24.04, root, thrown away afterwards: a Google Colab machine with 8 cores and 50 GB of memory, because `/content/ram` lies in memory.
(With less memory a folder on the disk takes that place, before `setup.sh`: `mkdir -p /content/ram && mount --bind /content/ram /content/ram`.
The release line builds the image like that with 16 GB; no medium was made that way yet.) Never do this on the owner's computer: the scripts
use fixed paths below `/content` and install packages.

**The machine is a session in the owner's Google account** and uses up computing time that the owner pays for, so ask first. How an agent
gets into it: the owner opens a notebook and its terminal, or Google's program `colab` does it (`google-colab-cli`; `command -v colab` shows whether
it is there): `colab new -s NAME --high-mem`, `colab ssh -s NAME -- COMMAND`, and `colab stop -s NAME` at the end. `rsync` through that `ssh`
carried 2 GB in both directions.

    mkdir -p /content/src && cd /content
    git clone https://github.com/Hale-Linux/image line
    bash line/release/fetch.sh line/release/versions.txt /content/src          # all that the published Hale is made of
    for name in iso installer; do git clone https://github.com/Hale-Linux/$name /content/src/$name; done

`ls /content/src` then shows 17 folders. When `fetch.sh` stops, its last line says at which repository or patch.

### 2. Compilers and parts

    cd /content/src
    bash tooling/colab/setup.sh                                                # ends with "ready: skopeo …"
    bash tooling/colab/toolchains.sh                                           # ends with "ready: go1…, rustc …, clang …"
    MEMO_SRC=/content/src/memo bash tooling/colab/parts.sh brand boot installer tooling memo-package

It prints one line per part with its size. `NAME FAILED:` comes with the end of `/content/jobs/part-NAME.log`. Of `memo-package` the medium
gets only what signing in needs; `parts.sh` puts that into `/content/parts/memo-package-medium`.

### 3. The system for the large one

**The published image**, as it is in the registry:

    skopeo copy --preserve-digests docker://ghcr.io/hale-linux/hale:45 oci:/content/out/oci:hale
    jq -r '.manifests[0].digest' /content/out/oci/index.json                   # the one that Sign and publish printed for this Hale

The large medium then carries exactly what computers get, and it finds nothing newer until the next release.

**Or an image that you build**, only when you also publish this very image by hand:
[releases.md](releases.md#publish-an-image-that-was-built-elsewhere). Built again from the same sources, an image has another digest and a
later date than the published one: whoever installs from such a medium runs, until the next release, an image that nobody else has.

    number=0.2.2                                                               # the Hale it becomes
    sed -i -e "s/^VERSION=.*/VERSION=\"$number\"/" -e "s/^PRETTY_NAME=.*/PRETTY_NAME=\"Hale $number\"/" image/rootfs/usr/lib/os-release
    MEMO_SRC=/content/src/memo bash tooling/colab/parts.sh core desktop ui theme terminal center guard design apps
    bash tooling/colab/build-image.sh                                          # near the end: "image sha256:…  layers …"

The result is `/content/out/oci`. A `FAIL` comes from `image/tests/image.sh` and names the reason; the logs are `packages.log` and
`initramfs.log` in `/content/jobs`.

### 4. The medium

    bash tooling/colab/build-iso.sh --full                                     # twice "all checks passed", and "done" at the end

It makes both and looks through each one with `iso/tests/iso.sh FILE.iso`. Without `--full` it makes only the small one, and step 3 is not
needed.

| What you see | Way out |
|---|---|
| `the part NAME is missing` | `parts.sh NAME` first; `memo-package-medium` comes from `parts.sh memo-package` |
| `/content/ram/base is incomplete, remove it first` | an earlier try was cut off: `rm -rf /content/ram/base`, run it again |
| it stops while installing packages or at the settings | read the end of `/content/jobs/live-packages.log` or `live-system.log` |
| `FAIL  size is at most …` | a package brought much along, see `/content/ram/live/usr/share/hale-packages.txt`; then `iso/prune.txt` |
| `FAIL  can sign in to a subscription`, `it says: …` | the program of `memo-package-medium` does not run with the libraries of the medium |

Give the large one its name and a sum without a path, and take the files off the machine, which deletes everything when it ends:

    cd /content/out && mv hale-full.iso hale-0.2.3.iso && sha256sum hale-0.2.3.iso | tee hale-0.2.3.iso.sha256

### 5. Try it

In [test machines](testing.md#test-machines), on a computer with KVM and 4 GB of free memory. The repositories lie side by side.

    make -C tooling build && mkdir -p ~/.cache/hale/iso
    cp hale-0.2.3.iso ~/.cache/hale/iso/hale-full.iso && cp hale.iso ~/.cache/hale/iso/

**Without the pages.** `plan.json` holds the answers of a person; `tooling/vm/plans/` has four. What each field allows, what the script prints
and how to look at the result: [an installation](testing.md#example-an-installation). A new medium has to pass these:

| Try | How; each time with a new disk |
|---|---|
| the large one without internet | `bash tooling/vm/test-install.sh -i ~/.cache/hale/iso/hale-full.iso plan.json -offline` |
| the large one with internet | the same without `-offline`: the second line says `same`, or `newer` when a newer Hale is out by now |
| the small one, which installs the published system | `bash tooling/vm/test-install.sh plan.json`, with the registry as [`source`](testing.md#other-images) |
| an old BIOS | `-bios` at the end of the first command |
| Secure Boot | `-secureboot` there; it needs a file once, and `hale-vm` says how to make it |
| in English | with the plan `en.json` |
| an encrypted disk | with the plan `locked.json`; `test-update.sh` types the passphrase |
| next to another system | `-p tooling/vm/windows-disk.sh` and the plan `beside.json`, with internet ([how](testing.md#example-an-installation)) |

Each time log in, look at the desktop, and run [check-system.sh](testing.md#check-systemsh): it has to end with `all checks passed`.

**With the pages.** That is how people install, and `test-install.sh` does not show them. The most important property of a medium is that it
takes a newer system from the internet, and this shows only when it is older than the published Hale. So keep the media, and try the oldest
one that people have as well:

    tooling/build/hale-vm -n pages start -mem 3072 -disk "$HOME/.cache/hale/vm/pages.qcow2:40G" -iso OLD.iso -disk-first
    tooling/build/hale-vm -n pages shot page.png                               # then key enter, key tab, type TEXT … page by page

On the summary the row *System* has to say *The newer version from the internet*. `hold enter 2700` begins the installation (two seconds are
needed), and `hale status` in a terminal of the installed system shows the number. Go through the pages of the new medium the same way, once
in Turkish and once in English.

Report what was not tried. A virtual machine has no Wi-Fi, no real graphics card, and none of the odd firmware of real computers.

### 6. Give it to people

Only with the owner's word, and by the owner where keys are needed.

1. The owner uploads the file to the storage. Its keys never go into a file that is committed, a log or the build machine. A medium never
   goes into a git repository or a GitHub release.
2. Fetch it from the public address and compare the sum, before anybody is told. Do not ask for the name before the file is there: Cloudflare
   remembers its 404 for some minutes.
   `curl -fL -o check.iso https://haledata.memocpp.com/hale-0.2.3.iso && sha256sum check.iso`
3. The website: `release.go` in the repository `hale-linux.github.io`. All pages take it from there.

       Version:  "0.2.3",                                      // shown until GitHub has named the newest one; Stage stays "beta" until the owner says otherwise
       Download: "https://haledata.memocpp.com/hale-0.2.3.iso", // the button Download Hale appears as soon as this is not empty
       Size:     words{"2,01 GB", "2.01 GB"},                  // Turkish and English; a GB is 1,000,000,000 bytes
       Sum:      "64 hexadecimal digits",

   `go test . && go run .` with the repository `hale` beside it, and look at `build/` in a browser. **A push to `main` is public within a
   minute.** Whether `Version` goes up with later releases of Hale, too: [ask](releases.md#4-a-larger-step-hale-03).
4. `docs/install.md` and `tr/docs/install.md` in `hale` name the sizes; correct them if they changed. Say in [HANDOFF.md](../HANDOFF.md)
   which medium is out.
5. Tag `iso` and `installer` at the commits that were used, so that this medium can be made again. These tags start nothing.

Leave the file of the medium before in its place for a while: people are downloading it. How long, and where old media are kept for tests,
is not decided. **That of 0.2.1 has to stay** as long as *Try* fetches it before every release: its address stands in
`image/.github/workflows/try.yml`, as `MEDIUM`. When that name does not answer, the step asks the storage's own `*.r2.dev` address, so leave
that one switched on. **Without the file no Hale comes out any more:** the trial fails twice, and the issue names the step *The medium*. When nobody has that medium any more, put the oldest one there that people still have; it counts from `main` at once.

### 7. Clean up

* End the Colab machine: *Runtime*, *Disconnect and delete runtime*, or `colab stop -s NAME`. It costs as long as it runs. See that it is
  gone.
* Stop the test machines that you started, and delete their disks and folders: `~/.cache/hale/vm/install*` and `~/.cache/hale/vm/pages*`.
  Leave those of others alone; the machine `try` belongs to the owner.

## Installing without the pages

The medium can work through a plan by itself, for tests and for many computers: `hale.auto=PLAN` as a boot argument, where `PLAN` is a path
or an address, and `hale.auto.end=restart` or `poweroff`. The format is that of `plan.json`; without `image` the one of the medium is taken.
More in the README of [installer](https://github.com/Hale-Linux/installer). Such a plan holds a password: never commit one with a real
password.
