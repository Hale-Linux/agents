# Testing

Test at the level where the mistake would show, and always the levels below it.

| Level | Command | Needed when |
|---|---|---|
| 1. The part | `make check` in the repository | always |
| 2. What it looks like | pictures of the tests, or the desktop in a virtual machine | anything visible |
| 3. The part on a real kernel | `make vm…` in `ui`, `guard`, `boot`; see their Makefiles | login, approval, guard, boot |
| 4. The image | *Release* on GitHub with the tag `test` | packages, services, several repositories |
| 5. A new installation | `tooling/vm/test-install.sh` | installer, iso, first start |
| 6. An update | install the published version, then update | services, `/etc`, anything that moves or renames files |
| 7. The installed system | `tooling/vm/check-system.sh` inside it | after 5 and 6 |

## Level 4: a whole image that reaches nobody

    gh workflow run release.yml -R Hale-Linux/image -f tag=test -f anyway=true
    gh run list -R Hale-Linux/image -w release.yml

It builds the **newest tags**, not the newest commits, and publishes to `ghcr.io/hale-linux/hale:test`. To try commits without a tag, build on a
Colab machine: [building](https://github.com/Hale-Linux/hale/blob/main/docs/building.md).

## Virtual machines

`tooling/build/hale-vm` (after `make build`) uses a machine like a person:

    hale-vm -n NAME start …            # its help lists the options
    hale-vm -n NAME shot picture.png   # look at the picture
    hale-vm -n NAME key ctrl+alt+t
    hale-vm -n NAME stop

`tooling/vm/try.sh` opens Hale in a window for trying by hand; that machine (`try`) belongs to the owner, leave it alone.

`tooling/vm/test-install.sh PLAN.json` installs without clicking. The plan is what the pages would have asked: chapter 5 of the contract.

## An update

1. Install the version that is published now, make a file in the home folder, change a setting.
2. Publish the new one to `test` or serve it from this computer with `hale-registry`.
3. Take the update as a person does: Hale Center, *Updates*, approve, restart.
4. Check: version, the file, the setting, `check-system.sh`, SELinux denials, failed units, crashes, and that the version before can be chosen.

## What has to be looked at

Turkish and English. Night and day. A small screen (1366×768) and a large one with scaling. Long words. Empty lists. No internet. No Memo.
Keyboard only. 4 GB of memory.

## Honest reports

Write what was tested and on what. A virtual machine is not a real computer: graphics, Wi-Fi, sound, sleep and real phones are not covered by it. A
test that was skipped is named. A test that fails is never deleted or loosened to get a green result.
