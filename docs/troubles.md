# When something fails

## Building

| What you see | Cause and way out |
|---|---|
| `make check` in `ui`, `desktop`, `theme` speaks of `tokens.json` | the copy is older than `brand`: [repositories.md](repositories.md#what-depends-on-what) |
| `center`, `apps` or `installer` do not see a change in `ui` | `Cargo.lock` pins a commit: push `ui`, `cargo update -p hale-ui` |
| Go says `inconsistent vendoring` | `go mod vendor`, with `brand` and `theme` beside the repository |
| `parts.sh` ends with an error | `/content/jobs/part-NAME.log`; on GitHub in the artifact `logs` |
| the build on GitHub runs out of memory or disk | parts are built in two groups; keep them that way. The step *Make room* frees the disk |
| `does not fit: …` | Hale's changes and a new Memo: [memo.md](memo.md) |
| `start.sh: the system did not start` | `start.log` in the artifact `logs` holds the messages of the machine |

## Releases

| What you see | Cause and way out |
|---|---|
| a tag, but no run builds | not `vN.N.N`; or the repository is not in `versions.txt`; or an issue about the same versions is open; or the clock has not come yet |
| built, but computers do not see it | up to an hour; *Look for an update* in Hale Center. Is `updates` switched off in `/etc/hale/policy.json`? |
| a computer refuses the image | the signature. Never work around it: find out who signed what |
| the update came, a setting did not | the person had changed it, or it was written into the home folder only for new users: [system.md](system.md#one-image) |
| `installer` was tagged, nobody has it | it is only on the medium: [iso.md](iso.md) |

## On an installed system

    hale --help                        # what the command can tell
    bootc status                       # running, next and previous image
    systemctl --failed; systemctl --user --failed
    journalctl -b -p err
    ausearch -m avc -ts boot           # SELinux; needs root
    journalctl -u haled -b
    systemctl --user status hale-session memo

* A repair on the computer itself is gone with the next image. Find the repository.
* A SELinux denial is a fault in our policy (`image/selinux`) or in the program. The answer is never "permissive".
* Boot menu: the version before is the second entry.

## Things that cost us time

* systemd sockets, presets and links behave differently in a new installation and in an update. Test both.
* `/etc` files changed on a computer never follow the image again. Ship defaults in `/usr`.
* Plymouth crashes without `plymouth-plugin-label`, and the question for the disk password goes with it.
* The initramfs has to be made after the files of `boot` are in place.
* Some folders of the owner have non-ASCII letters in their path. Quote paths.
