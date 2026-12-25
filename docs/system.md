# How Hale works

Read this before you change a piece: what the parts are, how they meet, and what happens on a computer that is in use. The exact interfaces
are in [CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md) of `core`, called *the contract* here. Which repository
holds what: [repositories.md](repositories.md). How a version goes out: [releases.md](releases.md).

[One image](#one-image) · [How an update happens](#how-an-update-happens) ·
**[What reaches computers that already have Hale](#what-reaches-computers-that-already-have-hale)** · [What runs](#what-runs) ·
[Who talks to whom](#who-talks-to-whom) · [Who has to approve](#who-has-to-approve) · [How Memo is confined](#how-memo-is-confined) ·
[How the look is made](#how-the-look-is-made) · [From the switch to the desktop](#from-the-switch-to-the-desktop) ·
[Where things are](#where-things-are-on-a-computer) · [Texts in two languages](#texts-in-two-languages) · [Memory](#memory)

**The names you meet first.** `haled` is the service that runs as root; it alone changes the system, for people and for Memo. `hale-session`
runs once for each person who is logged in; the desktop talks to it. *Memo* is the assistant. *Hale Center* is the window for updates,
history, looks and what Memo may do, `hale` the command for a terminal. The *strip* is the bar of the desktop, the *field* is where one
types (Meta key), the *side panel* is the chat. The *ring* is Hale's sign; on the desktop it shows what Memo is doing.

## One image

Hale is **one image** that a computer starts from (Fedora bootc, built on ostree; for x86-64 only). Fedora's packages, Hale's programs, all
defaults and Memo are in it. No package is updated alone: a computer downloads the next image and starts it at the next restart.

```text
 quay.io/fedora/fedora-bootc:45      Fedora's base
  + image/packages/*.txt             packages taken away and added
  + the parts, one over the other    brand core desktop ui theme boot terminal center guard memo-package design apps
  + image/rootfs, image/build/*.sh   Hale's settings of the system, what is switched on, signature rule, initramfs
  = ghcr.io/hale-linux/hale:45       signed; the channel that every computer follows
```

* A **part** is a repository named in `image/parts.txt`, in the order in which they are laid over each other. What counts is what its
  `make install` puts into an empty folder: below `/usr` and `/etc` only, all of it owned by root. A file with extended attributes
  (`setcap`) stops the build. `image/rootfs` comes after the parts and wins over them.
* **Each part has layers of its own**, and so has `image/rootfs`: one for every file from 4 MiB on, one for all the others together. Fedora's
  packages are up to 200 more. A computer fetches the layers that it does not have, so for one changed file the whole layer that it is in
  (the log of the build names the sizes). Every release takes Fedora's packages as they are on that day, so an update is usually larger than
  what you changed. From 0.2.2 to 0.2.3 it was 149 MB, because every large file got its layer then. A trial an hour later, with the comments
  of one small script changed, was one layer of 11 KB.
* `/usr` cannot be changed on a running computer. A repair goes through a repository, never onto a computer. After 0.2.1 `rpm-ostree
  install` is locked as well (`/etc/rpm-ostreed.conf`): with a package added that way, bootc refuses every new version.
* Two versions are on the disk: the one that runs and the one before. While a new one waits for the restart there are three.
* The number that people see is `VERSION` in `/usr/lib/os-release`, also on the image as `org.opencontainers.image.version`.
* Disk: Btrfs for the system and the home folders, ext4 for `/boot`, an EFI partition, LUKS if it was wanted.

Not in the image:

| What | Where | Who updates it |
|---|---|---|
| apps | `/var/lib/flatpak`, from Flathub | the person, in Discover. **Nothing in Hale does it by itself today** |
| the engine for models on this computer | `/var/lib/memo` or `~/.memo` | Memo |
| models, chats and settings of Memo | `~/.memo` | Memo |
| the installer and the live system | the medium | only a new medium: [iso.md](iso.md) |

## How an update happens

### By itself

| | Who | What |
|---|---|---|
| 1 | `hale-update.timer` | 5 to 15 minutes after the start, then about an hour after each round. Time asleep does not count |
| 2 | `hale-update.service` | runs `/usr/bin/hale _prepare` as root |
| 3 | `hale _prepare` | may it look? If not, it writes `not now: …` and ends well |
| 4 | `haled`, `bootc_check` | `bootc upgrade --check` fetches a description only, some 50 kB. Nothing new: the end, no line in the history. A new one, but no good moment to download it: `there is a new version, but not now: …`, and Hale Center offers it |
| 5 | `haled`, `bootc_upgrade` | `bootc upgrade --download-only` in a unit `hale-job-bootc-upgrade-….service`, with the lowest priority |
| 6 | `haled` | is it the announced digest (fingerprint)? Then `bootc upgrade --from-downloaded`: *staged*, it waits for a restart |
| 7 | the person | restarts when they like. Nothing restarts a computer by itself, and until then nothing has changed |

* **It does not look** when `updates` is `off`, `/etc/hale/policy.json` is damaged, or there is no internet. **It looks, but downloads
  nothing by itself** while the connection costs by the byte (metered, says NetworkManager), or while the battery is discharging and below
  50 %; 0.2 and 0.2.1 do not even look then. If the server does not answer, the next round tries again.
* **No approval is asked for this, in no mode.** Root asks, and nobody is there to answer (`decide` in `core/internal/engine/job.go`). What
  protects the computer is the signature: `/usr/share/containers/policy.json` refuses everything from `ghcr.io/hale-linux` that was not
  signed with the key of `/usr/share/pki/containers/hale.pub`.
* What was not built after the present version is never installed by itself, and neither is what somebody took back or went back from.
* **The person is told once for each version** by `hale-session` in the name of Hale Center, "The system update is ready", also at the login
  when it got ready before (up to 0.2.1 only while somebody was logged in). A click on the message opens the page Updates, its button
  *Restart* opens Plasma's question before a restart, and Hale Center when there is no such question to be had. The button came with 0.2.3.
  Hale Center always shows the update, with *Restart* on the pages Status and Updates and *Cancel* on Updates. The strip says nothing.
* A newer version takes the place of one that waits. **Versions in between are skipped**: a computer can come from any older version.
  **Everybody gets a version at once**: there is no group that tries it first.
* To switch it off on one computer: `{ "updates": "off" }` in `/etc/hale/policy.json`. There is no button for it. The updater of Fedora's
  base, `bootc-fetch-apply-updates.timer`, stays switched off: it would restart the computer by itself.
* The code, in `core`: `cmd/hale/main.go` (moment), `internal/cli/act.go`, `internal/action/system.go`, `internal/session/flow.go`; for the
  message `internal/session/tell.go` and `center.go`.

### When a person asks for it

`hale update`, or *Look for an update* and *Download* in Hale Center. It is the same action, now of the [tier](#who-has-to-approve)
`system`: for administrators, who in the normal mode hold Enter on the approval screen. If the server has only an older version than the
present one, it is `critical`: password.

The approval counts for exactly the version that was shown. If the server has another one by then, the person is asked again.

### The restart

```text
 going down   hale-carry.service              haled carry: people and settings go into the /etc of the other versions
              hale-splash-update.service      the boot screen says that the system is being updated
              ostree-finalize-staged.service  makes the /etc of the new version and its boot entry; then, by a
                                              drop-in of boot, hale-boot-menu titles gives the entries readable names
 coming up    the new version                 its tmpfiles.d, its units, later its programs at login
              hale-boot-good.service          when the login screen is shown: this start went well
```

Switching off and on again is the same as a restart. **Cutting the power is not**, and neither is killing a virtual machine: then the last
step never ran, the old version starts, and the timer prepares the update again.

### Going back

| How | What happens |
|---|---|
| Hale Center, `hale rollback` | tier `system`: `haled carry`, then `bootc rollback`. Drops a waiting update. Counts from the next restart |
| `hale undo` of the update | before the restart the staged version is dropped, after it the version before is chosen |
| second entry of the boot menu | for a version that does not start. Esc or F8 in the first second opens the menu. Counts for one start |

After the first two ways the version that was left does not come back by itself, but the next newer one comes
(`/var/lib/hale/unwanted-version` names one that was dropped). **The boot menu decides nothing for later**: the next start takes the newest
version again. *Stay with this version* in Hale Center, or `hale rollback`, lets the older one stay.

**Up to 0.2.1 this is not so.** What counts is the `haled` of the version that *runs*, so of the older one. After going back, cancelling or
a start from the boot menu that one finds no later version, and after the boot menu `hale rollback` mixes the two versions up. What to do on
such a computer: [troubles.md](troubles.md#a-computer-that-does-not-start).

The older version comes with its own `/usr` and its own `/etc`, as that was when it ran last. Without help an old password would count
again. So `haled carry` writes into it, from the present `/etc`: the people (root and numbers from 1000 on) with passwords and groups, and
what was changed here of `hale/`, host name, language, keyboard, time zone, networks, firewall, `ssh`, `sudoers`, `crypttab`, `fstab` and
the automatic login (exact list: chapter 3.2 of the contract). It runs at every shutdown (`hale-carry.service`), at once when people,
passwords or the rules change (`hale-carry-now.path`), and before `bootc rollback`, which is not done when it fails.

`/var` and the home folders are the same for all versions. **An older program finds files that a newer one wrote**: only add to a format.

**No update comes?** What to look at: [troubles.md](troubles.md#updates-on-a-computer).

## What reaches computers that already have Hale

Most mistakes are made here: a change looks right on a new installation and never arrives on computers that are updated. ostree decides
about `/etc`, not our code ([bootc about it](https://bootc.dev/bootc/bootc-filesystem.7.html)): while going down it takes the `/etc` of the
new version and lays over it each file that differs between this computer's `/etc` and the one its version brought.

| You change | Arrives | Because |
|---|---|---|
| anything below `/usr`: programs, units, QML, `/usr/share/hale`, kernel | yes | `/usr` is replaced as a whole |
| a file in `/etc` that is as the image brought it | yes | new, changed and removed ones; other rights or another owner are a change too |
| a file in `/etc` changed on that computer (or on all, see below) | **no** | all of it stays, deleted stays deleted, nobody says so |
| `40-hale.preset` in `image` | yes | (1) |
| kernel arguments, `/usr/lib/bootc/kargs.d/10-hale.toml` | yes | bootc adds and removes the difference |
| the boot menu, `boot/grub/hale.cfg` and its looks | yes | `hale-boot-good.service` copies them to `/boot/grub2` |
| `boot/grub/05_hale.cfg`, `boot/grub/30_uefi-firmware.cfg` | **no** | they went into `grub.cfg` once, while installing |
| the loader itself, shim and GRUB | yes | Fedora's `bootloader-update.service`, at the start; tried with a shim that only bootupd's notes called older. On an EFI partition that Hale shares with another system it replaces `EFI/BOOT` as well: [open point 5](../HANDOFF.md#open) |
| something in `/var` of the image | **no** | `/var` is filled once, while installing |
| a new package of Fedora, `image/packages/*.txt` | yes | its accounts and its folders in `/var` as in (3) |
| a rule in `/usr/lib/tmpfiles.d` | yes | it is read at each start; but see (2) |
| an account in `/etc/passwd`, a group in `/etc/group` | **no** | every computer has changed these files (3) |
| `/etc/skel` (`theme/defaults/skel`) | **no** | it is only for accounts that are made afterwards |
| `hale-firstboot` | **no** | it has run already; new installations get it with the image |
| a setting of KDE in `theme/defaults/xdg` | yes | unless the person chose something else, or the look brings it (4) |
| the same for people who have a design | yes | `hale-design refresh` at login; a field that they chose stays |
| a value in `theme/lookandfeel/*/contents/defaults` | yes | at the next login, unless it is no longer the one Hale brought (4) |
| an instruction of KDE for settings that people have already, `/usr/share/kconf_update/*.upd` | yes | once for each person, at the first login with it (5) |
| the layout of the strip, `desktop/layout/layout-templates` | **no** | it is used once for each person and each new screen |
| a ready design, `design/designs` | half | it is offered at once; whoever wears it has a copy, and keeps that until they choose it again |
| `core/data/share/policy.json` | yes | except for keys in `/etc/hale/policy.json`; Hale writes only `mode` there |
| a rule in `image/selinux/hale.cil` | yes | but files that are in `/var` already keep the label they had |
| `installer`, `iso` | **no** | only with a new medium |

1. Presets are applied while the image is built (`image/build/20-system.sh`), never on the computer. The links in
   `/etc/systemd/{system,user}/*.wants` are files of the image like others: one that was made or removed on that computer stays so. **But a
   unit that the image had switched on looks the same whether somebody uses it or not**, and `systemctl enable` on it leaves no trace. So a
   new `disable` takes it from everybody. To spare those who use it, a unit has to find them once by something that they left behind
   ([rule 3](#where-to-put-a-change-so-that-it-arrives)), for Bluetooth a paired device in `/var/lib/bluetooth`. The same is true for a
   setting of KDE: it writes down only what differs from the default.
2. A `C` line copies only where nothing is yet, so a later change of the file reaches nobody who has the copy. Better is a link into
   `/usr`, as in `hale-flatpak.conf` of `theme` for the rights that all Flatpaks have in common.
3. **Accounts:** files belong to numbers, and a package takes whatever number is free. So the numbers are fixed in
   `image/packages/accounts.txt`, which is `/usr/lib/sysusers.d/00-hale.conf` in the image; `systemd-sysusers` makes the account on each
   computer. **Folders in `/var`** need a line in `image/rootfs/usr/lib/tmpfiles.d/hale-var.conf`. For those of packages the build adds what
   is missing by itself (`lint.sh`). What to do for a new package: [the recipe](changes-system.md#add-or-remove-a-fedora-package).
4. When a look is put on, Plasma copies what it brings (colours, icons, pointer, window frames) into `~/.config/kdedefaults`, which wins
   over `/usr/share/hale/xdg`. Before each session `hale-mood looks` takes over there what an update has changed. It leaves alone what is
   not the value that Hale had brought (`~/.local/state/hale/look-values`).
5. When a new version of Plasma or of a program needs other settings, it brings such an instruction. KDE finds new ones by the dates of the
   files, and in an installed Hale everything below `/usr` is from 1970, so by itself it carries out none. `hale-instructions.service` of
   `theme` compares their Ids with KDE's notes in `~/.config/kconf_updaterc` at each login and gives KDE the files that have new ones. What
   0.2 to 0.2.2 had counts as done (`theme/cmd/hale-mood/first/kconf_updaterc`, a list that does not change any more), and for a new
   account everything does.

**Changed on every computer**, by the installer, the first start or systemd: `passwd`, `shadow`, `group`, `gshadow`, `subuid`, `subgid`,
`hostname`, `locale.conf`, `vconsole.conf`, `localtime`, `machine-id`, `X11/xorg.conf.d/00-keyboard.conf`, `hale/xdg/knighttimerc`, often
`fstab`, and with the automatic login `greetd/config.toml` and `plasmalogin.conf.d/50-hale.conf`.

### Where to put a change so that it arrives

1. **A default** goes below `/usr`, to a place that the program itself reads after `/etc/hale` and `~/.config`. A program that keeps a
   choice writes only what differs, never a copy of the defaults, as `design.json` and `/etc/hale/policy.json` do.
2. **Something that has to be there** in `/var` or `/run`: `tmpfiles.d`, `StateDirectory=` in the unit, or the program makes it.
3. **Something that has to change once on the computer**: a unit at the start that finds out by itself whether there is something to do, and
   that bears to run twice and to lose the power in the middle, like `hale-boot-good.service` or `hale-flatpak.service`. Hale has no
   general way for this.
4. **Something in a home folder**: never from an update, never as root. Only at login, as the person, and only what Hale wrote itself:
   * `hale-design refresh` knows what it wrote. A value that somebody has changed since then is not its own any more.
   * `hale-mood looks`: see (4).
   * `hale-mood instructions`: see (5). It carries out an instruction of ours as well: a file in `/usr/share/kconf_update` that begins with
     `Version=6`, with an Id that nobody has seen yet, and `ScriptArguments=` before `Script=`. Without `Version=6` KDE passes over it in
     silence, and it counts as done. A correction needs a new Id. A new account never gets it, so what it sets has to be in the defaults too.
   * `hale-field --mend` puts back missing parts of the strip. Whoever arranged a desktop without the strip keeps it.
   * Plasma runs each script in `/usr/share/plasma/shells/org.kde.plasma.desktop/contents/updates/` once per person (`hale-desktop.js` is
     ours). **A change of the layout for people who are there needs a script with a new name.**
5. **A rule for SELinux** belongs into `image/selinux/hale.cil`. The finished policy lies in `/etc/selinux`, so one `semodule`, `semanage`
   or `setsebool -P` on a computer keeps all later versions of it away.

**Always try the way from the published version to yours**, not only a new installation: [how](testing.md#example-an-update).
`sudo ostree admin config-diff` lists what differs on a computer (M changed, A added, D deleted), `/usr/etc` has the files of the image.

## What runs

For the computer, as root:

| Unit | Program | From | When |
|---|---|---|---|
| `haled.service` | `haled` | core | with the first request; leaves when nobody is logged in and nothing happened for 3 minutes |
| `hale-approve.service` | `hale-approve` | ui | always; starts `hale-approve-screen` when it is needed |
| `hale-guard.service` | `hale-guard` | guard | always |
| `greetd.service` | `hale-greeter` | ui | the login screen, as the user `greetd` |
| `hale-update.timer` | `hale _prepare` | core | every hour |
| `hale-carry.service`, `hale-carry-now.path` | `haled carry` | core | while going down; when people or rules change |
| `hale-restore.service` | `haled restore` | core | at the start, if a home folder shall go back to a restore point |
| `hale-firstboot.service` | `hale-firstboot` | core | as long as `/etc/hale/firstboot.json` is there: the first start |
| `hale-apps.service` | `hale-firstboot apps` | core | until the apps chosen while installing are there |
| `hale-splash*.service`, `hale-boot-good.service` | `hale-splash`, `hale-boot-menu` | boot | around the start and the end |
| `hale-flatpak.service` | `ln` | theme | at the start, on computers that have the copy of 0.2.1 |
| `hale-memo.service`, `hale-memo-update.timer` | `hale-memo-update` | memo-package | **does nothing**, see below |
| `hale-installer.service` | `hale-installer`, `hale-install` | installer | on the medium only |

For each person who is logged in:

| Unit | Program | From | When |
|---|---|---|---|
| `hale-session.service` | `hale-session` | core | always |
| `memo.service` | `memo-backend --headless` | memo-package | 15 s after login if it was set up (`memo.timer`), or when asked |
| `memo-agents.timer` | `memo-backend mcp follow` | memo-package | for a moment every minute: connects new agents such as Codex |
| `hale-auth.service` | `hale-auth` | ui | always: password window for polkit, `sudo -A`, ssh |
| `hale-mood.path`, `.service` | `hale-mood` | theme | at login and when the colours change; ends at once. `hale-mood looks` runs before the session, without a unit |
| `hale-instructions.service` | `hale-mood instructions` | theme | once at login, after the window manager; the rest of Plasma waits for it, 10 seconds at most |
| `hale-design.service` | `hale-design refresh` | design | once at login |
| `hale-strip.service` | `hale-field --mend` | desktop | once at login |
| `plasma-krunner.service` | `hale-field` | desktop | in the place of Plasma's search window: opens the field; leaves after a minute |
| `hale-first-steps.service` | `hale-first-steps --once` | apps | once in the life of an account |
| `hale-backup-remind.timer` | `hale-backup --remind` | apps | once a day, for people who have made a backup |

Without a unit, only while they are open: `hale`, `hale-center`, `hale-send`, `hale-space`, `hale-backup`, `memo gui`.

* The system starts programs from `/usr/libexec/hale/` (`hale-field` from `/usr/libexec/`), people from `/usr/bin/`. Memo: `/usr/lib/memo/`.
* Read the unit before you change what a program may do: its limits and locks are there. `haled` itself writes to `/var/lib/hale` and
  `/etc/hale` only. Programs that change more, such as bootc and flatpak, run in units of their own, `hale-job-NAME-….service`.
* `hale-memo-update` could bring a newer Memo without a new image. The image has neither the key nor the address for it, and no longer
  switches its units on: [memo.md](memo.md#the-former-update-channel).

**How a unit is switched on** (contract, chapter 2). With a line `enable …` in one of the two files `40-hale.preset` of `image`; such a unit
can be switched off on a computer with `systemctl disable`. Only what belongs to something else is linked to it below `/usr/lib/systemd` by
the part that brings it, and `systemctl mask` is all that stops it there: `hale-splash*.service` and `hale-boot-good.service` of `boot`,
`hale-strip.service` of `desktop`, `hale-flatpak.service` and `hale-instructions.service` of `theme`. `haled.socket` starts four with a
line `Wants=`: `haled-approve.socket`, `hale-restore.service`, `hale-carry.service` and `hale-carry-now.path`.

**Every part must survive the absence of the others.** Without Memo the field still opens apps, without `haled` the desktop still works,
without the guard the computer starts. Test it: stop the other side and look at yours.

## Who talks to whom

```text
 keys and pointer                                                     Ctrl+Alt+Shift+Esc, Enter held down, password
      │                                                                                    │
 strip, field, side panel ──Session1──► hale-session ──HTTP, key──► Memo               hale-approve
 Hale Center, First Steps ──Session1──►      │                       │                     │
                                         System1          /run/hale/sysd.sock    /run/hale/approve.sock
                                             ▼                       ▼                     ▼
 hale, Hale Center, small apps ──System1──► haled ◄──────────────────┴─────────────────────┘
                                             └──► systemd, bootc, flatpak, hale-design …
 hale-guard, inside the kernel, watches memo.service and everything that was started from it
```

| Door | Chapter | Who may come, and how the other side knows them |
|---|---|---|
| session bus `org.halelinux.Session1` | 4 | the person's programs. **The only thing the desktop talks to** |
| system bus `org.halelinux.System1` | 3.3 | everybody; `haled` decides, by the number that the bus gives it |
| `/run/hale/sysd.sock`, HTTP and JSON | 3.1 | everybody, meant for Memo; `haled` decides, by the number that the kernel gives it |
| `/run/hale/approve.sock`, a JSON object per line | 3.4 | root only: `hale-approve` |
| Memo's address on `127.0.0.1` | 7 | whoever has the key in `$XDG_RUNTIME_DIR/memo/token`; others get 401 |
| `hale-design`, JSON on stdin and stdout | 8 | a program that runs as the person; it refuses root |
| polkit | | asks the person through `hale-auth`, for programs that are not ours |
| `/run/hale/guard.json` and the journal | | the guard only tells, it listens to nobody |

**What is trusted.** The number of the person, as the kernel says it, and that they sit at this computer. All else is only shown: names,
reasons, `approved: true`. "Memo" stands on the approval screen only for a program below `/usr/lib/memo/` in that person's `memo.service`;
an unknown program is shown with its path. The code is `core/internal/origin`.

**Memo gets less than the person.** At Session1 it may not allow, take back or look into chats: it does not answer its own questions. A
command that Memo started and that goes to `haled` itself is refused, because it has Memo's tools to ask with.

## Who has to approve

| Tier | Examples | `locked` | `hybrid`, the normal mode | `autonomous` |
|---|---|---|---|---|
| `read` | status, lists | runs | runs | runs |
| `session` | install an app, sound, display, look | hold Enter | runs | runs |
| `system` | services, firewall, update; can be taken back | refused | hold Enter | runs |
| `critical` | cannot be taken back, or touches something protected | refused | password | password |

* The table counts for people and for Memo alike. `system`, `critical`, apps and the system's logs are for administrators (group `wheel`).
* What an action touches can make it stricter, never milder: `/usr/share/hale/policy.json` lists units that nobody may stop, in no mode.
* Everybody can lower the mode at once (`hale lock`). Raising it needs the password.
* A request waits for 5 minutes. What was refused is not asked again for a minute.

The way of one request, "turn Bluetooth off and on again" in the field:

1. The field calls `Ask`. `hale-session` starts `memo.service` if it sleeps and hands the sentence over.
2. Memo chooses the tool `sys_systemd_manage`, action `restart`, and sends it to `/run/hale/sysd.sock`.
3. `haled` finds out who asks, checks the arguments and makes a plan: the tier, what will happen (words and exact command), the way back.
4. The tier is `system`, so the request waits. The strip says "Waiting for you".
5. The person presses Ctrl+Alt+Shift+Esc or *Open the screen*. `hale-approve` takes a terminal of its own, away from the desktop, and reads
   the keyboard itself. No program of the desktop can draw on it or press its keys.
6. They hold Enter. The approval carries the hash of what was shown. `haled` makes the plan again; if anything differs, it asks again.
7. `haled` does it, writes the result and the way back into its journal, and tells the desktop.

Chapters 3.1 to 3.4 of the contract have every action, field and limit. **There is no action that runs a given command as root, and there
will be none.** What a new action needs: [the recipe](changes-system.md#add-an-action-for-the-assistant).

## How Memo is confined

Memo runs as the person and may read their files: that is what it is for. Several walls keep it away from the system. Never weaken one to
make something work ([AGENTS.md](../AGENTS.md#security-never-weaken-these)).

* **No more rights.** `NoNewPrivileges=yes` in `memo.service`: `sudo` and the like do not work, for Memo and for all that it starts.
* **Only `haled`** changes the system for it, with typed actions, a plan, an approval and a journal.
* **polkit.** Fedora lets the person at the computer change networks, erase a stick or switch off without a question. A program that has
  given up gaining rights, as Memo and every sandboxed app have, needs an administrator's password for that (`05-hale.rules` in `image`).
* **The approval screen** is outside the desktop and takes real keys only; the person's programs cannot make any (`71-hale-seat.rules`).
* **Other assistants**, such as Claude or Codex, that answer in Memo's chats run in `bubblewrap` with Landlock. They see `/usr`, `/etc`, a
  home of their own and what the person gave them, not the other files, `/run`, `/var` or the buses. Where that is not possible they are not
  started. More in the README of [memo-package](https://github.com/Hale-Linux/memo-package).
* **A key** stands before Memo's own door: `$XDG_RUNTIME_DIR/memo/token`, new at every start.
* **A smaller share** (`memo.slice`): last for processor and disk, slowed down from 60 % of the memory on, early to go when it runs out.
* **`hale-guard`** sees inside the kernel what Memo and its children do, and compares it with a list: disks, `/boot`, accounts, Hale's own
  state, keys, passwords, the kernel, other programs, keyboards.

**The guard only watches, unless somebody says otherwise.** `/usr/share/hale/guard.json` has the mode `watch`: it writes down and refuses
nothing. `{ "mode": "enforce" }` in `/etc/hale/guard.json` refuses. It cannot see what other programs do at Memo's request, such as
`systemd-run --user`. The list and its limits are in the README of [guard](https://github.com/Hale-Linux/guard).

## How the look is made

```text
 brand/tokens.json ──copies──► ui        toolkit hale-ui: approval, login, installer, Hale Center, small apps
 night, day, approval          theme     colour schemes, Plasma style, window frames, lock screen, GTK
                               desktop   strip, field, side panel, sky
                               boot, terminal, design    (with brand's Go code)

 ~/.config/hale/design.json ──hale-design──► ~/.config/hale/look.json     Hale's desktop and windows
 what the person chose                  └──► settings of KDE, terminal, GTK
```

* **Values come from `tokens.json` only.** The copies do not renew themselves: [What depends on what](repositories.md#what-depends-on-what).
* **Night is the default.** The person chooses night, day or by the clock, in the installer or later. Plasma does the switching, with the
  looks `org.halelinux.gece.desktop` and `org.halelinux.gunduz.desktop` (Turkish for night and day) and the times in `knighttimerc`.
* `hale-mood` hears of it and tells the programs that do not follow KDE: the terminal, GTK, the line around windows.
* **A setting of KDE** is looked up in this order, the first one wins: `~/.config`, `~/.config/kdedefaults` (what the look brought),
  `/etc/hale/xdg` (the owner of the computer), `/usr/share/hale/xdg-touch` (only with a touch screen), `/usr/share/hale/xdg` (**Hale's
  defaults**), `/etc/xdg`, Fedora's. `/usr/lib/environment.d/60-hale.conf` says so.
* **A design** is what a person asked for, such as a strip on top and other colours. `hale-design` works out the finished values, corrects
  colours that could not be read, notes what was there before, and can take every change back. Memo reaches it through `haled`, Hale Center
  directly. Rules and protected parts: chapter 8 of the contract. Files and commands: the README of
  [design](https://github.com/Hale-Linux/design).

| Who | Night and day from | A person's design from |
|---|---|---|
| strip, field, side panel, sky | `Mood` of Session1 | `Look` of Session1 |
| Hale Center, small apps | `kdeglobals` | `look.json` |
| KDE programs | Plasma | schemes and values in the home folder |
| terminal | `~/.local/state/hale/alacritty.toml`, by `hale-mood` | the same file |
| login screen | `/var/lib/hale/mood/NAME`, by `haled` | never |
| approval, installer, lock screen, password window | night, day or `approval` of the tokens | **never** |

The last two lines are on purpose: any program of the person can write a design, and what asks for a password must not look as it wants.

## From the switch to the desktop

1. **Firmware, shim, GRUB.** No menu is shown; Esc or F8 within the first second opens it. The menu comes by itself if the installer found
   another system, such as Windows without BitLocker. *If the last start did not reach the login*, it comes as well, waits 8 seconds
   and starts the newest version again; the one before is a key away. *Without a usable `hale.cfg`* the newest version starts at once.
2. **Kernel and initramfs**, with Plymouth and the theme `hale`: the ring closes, and an encrypted disk asks for its password. *If no system
   is found*, the computer restarts after 45 seconds and the menu comes. No shell is opened.
3. **The system.** Before the login run `hale-restore` and, on the first start, `hale-firstboot`. *If the account cannot be made*, the boot
   screen says so, the next start tries again. Other failures: `journalctl -u hale-firstboot`. Losing the power is safe.
4. **The guard.** The login waits for it, 15 seconds at most.
5. **Login.** `greetd` starts `hale-greeter`. *If it falls three times within 10 minutes, finds no display or shows nothing for 90 seconds*,
   `plasmalogin.service` takes over, KDE's login; if that fails, a login in text. Ctrl+Alt+F3 always has one.
6. **Desktop.** Plasma with Hale's strip, field and sky. After an update KDE's new instructions for the settings of the person come first,
   10 seconds at most (`hale-instructions.service`). *If a part of the strip is missing*, `hale-strip.service` puts it back.
7. **The person's services**: `hale-session`, `hale-auth`, `hale-mood`, `hale-design refresh`. *If `hale-auth` keeps falling*, KDE's
   password window takes its place (`hale-auth-spare.service`). *Without `hale-session`* the field still opens apps and the ring is off.
8. **Memo**, 15 seconds after the login, if it was set up.

`hale-boot-good.service` notes in `/boot/grub2/grubenv` that this start went well, and without that note the next one shows the menu. A start is
good when `hale-greeter` says in the journal that the login screen is shown. Without that screen, because nobody is asked for a password or
KDE's has taken its place, a person has to stay for a minute or switch off from the desktop. (Up to 0.2.2 a timer asked after ten seconds only
whether the login service runs, so a black screen counted as good.) So never change the sentences that `hale-greeter` writes there without
`went_well` in `boot/libexec/hale-boot-menu`. **Be careful with everything that runs `Before=display-manager.service`: what holds it up brings
the menu to every computer.**

## Where things are on a computer

| Place | What | Who writes it |
|---|---|---|
| `/usr/share/hale/` | defaults: `policy.json`, `guard.json`, `session.json`, `tokens.json`, `xdg/`, `designs/`, pictures. `versions.txt`: what this Hale is made of (after 0.2.1) | the image |
| `/usr/libexec/hale/`, `/usr/lib/memo/` | programs that the system starts, Memo | the image |
| `/etc/hale/` | what was decided here: `policy.json`, `guard.json`, `xdg/` | `haled`, the owner |
| `/var/lib/hale/` | `journal.jsonl`, `snapshots/`, `restore.json`, `unwanted-version`, `apps.json`, `mood/`, `boot/` | Hale's services |
| `/run/hale/` | the sockets, `guard.json`; gone after a restart | `haled`, `hale-guard` |
| `~/.config/hale/` | `design.json` (what was chosen), `look.json` (what came out), `designs/` | `hale-design` |
| `~/.local/state/hale/` | what programs remember: `design/`, `look/`, `requests/`, `alacritty.toml`, `backup.json` | Hale's programs |
| `~/.memo/` | Memo's settings, chats, memory | Memo only |

The journal of `haled` goes on in `journal.1.jsonl` and `journal.2.jsonl`, 2 MB each. `snapshots/` holds at most 10 restore points of homes.

Logs are in the journal of systemd (300 MB at most, dumps of crashes 500 MB). Which command shows what:
[Looking at an installed system](troubles.md#looking-at-an-installed-system). The installation has a log of its own,
`/run/hale/install.log` on the medium and then `/var/log/hale-install.log`.

People who ask for help can let Hale Center write a report (page Help): a file among their documents, without the texts of apps and Memo.
Nothing is sent anywhere. What to do with what you find: [troubles.md](troubles.md).

## Texts in two languages

Turkish and English stand **side by side in the code**, each written for itself. A text in only one language is a fault. How that looks in
each kind of file: [Change a text](changes.md#change-a-text).

* Turkish is shown for `tr`, English for everything else: the first of `LC_ALL`, `LC_MESSAGES` and `LANG` that is set, and when that is a
  real language, `LANGUAGE` goes before it: there KDE's settings write what a person has chosen. The toolkit `hale-ui` follows this rule
  since commit `51b5149`, and so does every program on `main`; Hale Center and the small apps of 0.2.1 do not read `LANGUAGE` yet. The
  approval screen goes by `/etc/locale.conf`.
* The pages of the installer speak German, French, Spanish and Azerbaijani as well. Until a new sentence is translated there it stays
  English, and a test fails.
* Boot screen and boot menu show pictures of words, drawn while building: there are no fonts yet when they run.
* Tests in `core` refuse exclamation marks, "please", names of internal parts and a missing language: [AGENTS.md](../AGENTS.md#style).

## Memory

**4 GB must be enough, 8 GB are recommended.** No budget for each program is written down. What there is are the limits in the units:

| Always there | Slowed down from | Ended at |
|---|---|---|
| `hale-guard` | 96 MB | 192 MB |
| `haled`, while somebody is logged in | 64 MB | 256 MB |
| `hale-session`, one per person | 64 MB | 256 MB |
| `hale-approve`, `hale-auth` (one per person) | none | none |
| Memo and all that it runs, if it was set up | 60 % of the memory | none |

* A model on this computer is loaded with the first question and let go after a quarter of an hour without one.
* Swap lives compressed in memory (zram, as large as the memory, 8 GB at most), and `systemd-oomd` is on.
* Helpers start when they are needed: the on-screen keyboard (about 180 MB) with a touch screen, Xwayland with the first X11 program.
* **Before you add something that stays in memory:** can it be a timer, a path unit, a socket, or a program that ends? `hale-mood` and
  `hale-field` do it like that. A service that always runs needs the owner's word.
* Measure on a running Hale, as root: `tooling/vm/memory.sh` lists the programs by their share of the memory. What Hale 0.2.1 takes as a
  whole: [check-system.sh](testing.md#check-systemsh).
