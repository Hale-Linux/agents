# The installation medium (ISO)

## Usually none is needed

A medium does not get old. While installing, `hale-install newest` asks the registry for a newer signed system. With internet, a medium that is a
year old installs today's Hale with today's Memo, settings and the newest apps from Flathub. Without internet the large medium installs what it carries.

Make a new one **only** when

* `installer` or `iso` changed in a way people need, such as a fault in the installer or hardware on which the medium does not start,
* the medium would no longer start or trust the newest system: a new signing key, another address, an expired boot signature,
* the owner asks for one.

A new Memo, app, colour, setting or package is **not** a reason: that is a tag.

## Two kinds

| | carries the system | needs internet |
|---|---|---|
| `hale.iso` | no | yes |
| `hale-full.iso` | yes | no, but takes the newest if there is one |

The large one is what people download.

## How it is made

On a thrown-away Ubuntu 24.04 machine as root, such as Google Colab with much memory. Not on the owner's computer, and not on GitHub so far.

1. Publish the system first; the medium should carry what is published.
2. Prepare the machine, build all parts and the image, as in [building](https://github.com/Hale-Linux/hale/blob/main/docs/building.md).
3. Make and check it:

       bash tooling/colab/build-iso.sh --full boot installer tooling
       bash iso/tests/iso.sh /content/out/hale.iso
       bash iso/tests/iso.sh /content/out/hale-full.iso

4. Raise `VERSION` in `iso/rootfs/usr/lib/os-release` to the number of the Hale it carries before building.
5. Install from it in a virtual machine: once with internet, once with `-offline`. Start the result and run `check-system.sh`.
6. `sha256sum`, and name the file `hale-VERSION.iso`.
7. **With the owner's word:** upload it to the project's storage, then set `Version`, `Download`, `Size` and `Sum` in `release.go` of the website. Compare
   the sum of the file downloaded from the public address before telling anybody.
8. End the Colab machine.

ISO files are never put into a git repository or a GitHub release. The keys of the storage are with the owner; they never go into a file that is
committed, a log or the build machine.
