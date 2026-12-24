# How Hale works

The exact interfaces are in [CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md). This page gives the picture.

## One image

Hale is **one image**, like a container image, that a computer starts from (Fedora bootc). Fedora's packages, Hale's programs, all settings and
Memo are inside. There is no package-by-package update: a computer downloads the next image, puts it beside the running one and starts it at the
next restart. The version before stays and can be chosen again.

* `/usr` is the image and cannot be changed while the system runs. A repair always goes through a repository, never onto a computer.
* `/etc` holds what was changed on this computer. Changed files stay as they are; the others follow the new image.
* `/var` and the home folders are never touched by an update.
* Each repository becomes **a layer of its own**, so a changed setting is a download of a few MB. A new Fedora base is a large one.
* Apps are Flatpaks from Flathub. They update on their own and are not part of the image.

So defaults belong below `/usr/share/hale`, `/usr/share/hale/xdg` or the usual place in `/usr`. Whatever is written into the home of a new user
(`/etc/skel`, first start) **does not reach people who already have Hale**. If a change has to reach them, use a default they inherit, or a
step that runs at login and respects what they changed (`hale-design refresh` is the example).

## What runs

| Program | Repository | Runs as | What it does |
|---|---|---|---|
| `haled` | core | root | performs typed actions, asks for approval, journal, undo, restore points |
| `hale-session` | core | person | the only thing the desktop talks to: state, chats, requests |
| `hale-firstboot` | core | root, once | makes the person and settings from what the installer left |
| `hale` | core | person | the same from a terminal |
| `hale-approve` | ui | root | the approval screen, outside the desktop, straight on the display |
| `hale-greeter` | ui | own user | login screen, started by greetd |
| `hale-auth` | ui | person | password window for polkit, `sudo -A`, ssh |
| `hale-guard` | guard | root, eBPF | watches Memo and all it starts, inside the kernel |
| `hale-center` | center | person | Hale Center: updates, look, Memo, history, help |
| `hale-design` | design | person | changes the look from a small JSON, with undo |
| `hale-mood` | theme | person | tells terminal and GTK about night and day |
| `hale-field` | desktop | person | leads from Plasma's search window to the field |
| `hale-send`, `-space`, `-backup`, `-first-steps` | apps | person | the small apps; run only while open |
| `memo` | memo-package | person | the assistant, `memo.service`, 15 s after login if set up |
| `hale-install`, `hale-installer` | installer | root, medium only | engine and pages of the installer |

```text
 desktop ──► hale-session ──► Memo ──► haled ──► hale-approve ──► the person's keyboard
              session bus             /run/hale/sysd.sock   /run/hale/approve.sock
 hale-center ───────────────────────► haled  (system bus)
 hale-guard (kernel) watches Memo and everything it starts
```

Every part must survive the absence of the others: without Memo the field still opens apps, without `haled` the desktop still works.

## Who has to approve

| Tier | Example | Normal mode |
|---|---|---|
| `read` | status, logs | runs |
| `session` | install an app, sound, display, look | runs |
| `system` | services, firewall, update | asks: hold Enter |
| `critical` | cannot be undone, protected parts | asks for the password |

The table for all modes and every action is in chapter 3 of the contract. A new action needs a tier, a text in both languages that shows exactly
what will happen, a way to take it back or the tier `critical`, and tests for refusal as well as for success.

## Where things are on a computer

| | |
|---|---|
| `/usr/share/hale/` | shipped defaults | 
| `/etc/hale/` | changes on this computer, such as `policy.json` |
| `/var/lib/hale/` | state and journal |
| `/run/hale/` | sockets |
| `/usr/libexec/hale/` | programs started by the system |
| `/usr/lib/memo/`, `~/.memo` | Memo, and a person's data of it |

Services are enabled **only** in `image` (`40-hale.preset`, for the system and for the person), never by a part.

## From the switch to the desktop

Firmware → shim and GRUB → Plymouth with the ring (repository `boot`) → on the first start `hale-firstboot` → `greetd` with `hale-greeter` →
Plasma with Hale's strip, field and sky → `hale-session` → Memo.
