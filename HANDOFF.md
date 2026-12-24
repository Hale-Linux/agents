# Handoff

Where the project stands. **Whoever changes the state updates this page in the same sitting**: correct what is no longer true, do not add a diary.
History is in the commits and in the [releases](https://github.com/Hale-Linux/image/releases).

*Last change: 24 December 2026*

## Now

| | |
|---|---|
| Version | **0.2.1 beta**, being published |
| Channel | `ghcr.io/hale-linux/hale:45` |
| What it is made of | [versions.txt](https://github.com/Hale-Linux/image/blob/main/release/versions.txt) |
| Base | Fedora bootc 45, Plasma 6.8 |
| Memo | 5.3.0 with the patches of `memo-package` |
| Tags | every repository has `v0.2.1` as its first tag |
| Website | https://hale-linux.github.io |

## Branches

`main` is what is released. `brand`, `center`, `core`, `design`, `desktop`, `installer`, `memo-package`, `theme` and `ui` also have a branch
**`wip`**: work for the version after 0.2, mostly widgets that a person can ask the assistant for (chapter 8 of the contract there). It is not
finished and not tested as a whole. Do not tag it and do not merge it without the owner. Repairs go to `main` and are then taken into `wip`.

## Open

1. The automatic release line (`release.yml`) is new. Its first full run, to the tag `test`, has to pass before it is relied upon.
2. Renew the pictures of the website from a present version: the bar in them is an older one.
3. Finish or drop `wip`.
4. Not tested so far: real computers, *Send* with a real phone, a finished sign-in with a real account, an installation beside a real Windows. No
   independent security review.
5. `image` still contains the units of Memo's former update channel (`hale-memo.service`, `hale-memo-update.timer`). The channel has no key and no address
   and is not used: Memo comes with the image.

## Only the owner can do

Give the word for tags and media, keep the signing key, the keys of the storage and the accounts, decide about Memo's own repository.
