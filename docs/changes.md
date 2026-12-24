# Recipes

Each ends the same way: `make check`, commit, push, and a tag **if the owner wants a release**: [releases.md](releases.md).

## Change a setting for everybody

KDE programs read, first one wins: `~/.config`, `/etc/hale/xdg`, `/usr/share/hale/xdg` (theme, `defaults/xdg/`), `/etc/xdg`. Put the default into
`theme/defaults/xdg`. It reaches people who already use Hale, unless they chose something else themselves. Never write into home folders.

## Change a colour

Edit `brand/tokens.json`, `make generate` if pictures follow from it, `make check` (contrast is tested: text 4.5:1, rings 3:1, night and day). Then
the copies: [What depends on what](repositories.md#what-depends-on-what). Tag `brand` and every repository with a copy together.

## Change a program

Work in its repository. Look at the result in Turkish and English, night and day, on a small and a large window. `center`, `ui`, `installer` and
`apps` draw their pages into pictures during the tests; look at these pictures, do not only trust the exit status.

## Add an action for the assistant

1. Chapter 3.1 and 3.2 of the contract: name, arguments, tier, what is shown for approval, how it is undone.
2. `core/internal`: check the arguments, build the exact command, no shell. Texts in both languages.
3. Tests: allowed, refused, wrong arguments, somebody else's session, undo.
4. If Memo has to know it: a change in `memo-package/patches`.

## Add or remove a Fedora package

`image/packages/`: `system.txt` and `desktop.txt` are installed, `remove.txt` leaves the base, `prune.txt` are files that are deleted. Prefer
Flathub for apps. State the size it adds. If it brings a service, decide in the preset whether it runs. `tests/image.sh` runs in every build.

## Turn a service on or off

Only in `image/rootfs/usr/lib/systemd/system-preset/40-hale.preset`, or `user-preset/40-hale.preset` for services of the person. Presets count for
new installations; for computers that already have Hale look at how `image/build/40-finish.sh` and the unit's own links behave, and test an
**update**, not only a new installation.

## Add a small app to Hale

1. A crate in `apps/crates/`, with `hale-ui`; name, icon and desktop file in both languages; nothing runs while the window is closed.
2. `apps/data/` for the desktop file and units, `apps/Makefile` for installing.
3. A unit that has to run is enabled in `image`.
4. The table in the README of `apps`, and the documents in `hale`.

An app that is large, or not ours, belongs on Flathub, not into the image.

## Add a repository to Hale

1. `Makefile` with `build`, `check`, `install DESTDIR= PREFIX=/usr`; README; `LICENSE`.
2. Its name in `image/parts.txt`, at the place where its layer belongs. Later parts may replace files of earlier ones.
3. A line `name - COMMIT` in `image/release/versions.txt`. **Without it the release line does not see its tags.**
4. Its name in one of the two groups of the step *Parts* in `image/.github/workflows/release.yml`.
5. New compilers in `tooling/colab/toolchains.sh`.
6. Tables in [repositories.md](repositories.md) and in the README of `hale` (both languages), the list in `hale/docs/building.md`.
7. Push `image` with a tag as well: it changed.

## Move to a new Fedora

A project of its own, with the owner. The base is named in `tooling/colab/base.sh` and `image/Containerfile`. The address computers follow is
`hale:45` and **stays `45`** for as long as they shall get updates: the name is the channel, not the Fedora version. Rebuild everything, read the
warnings of `theme` and `desktop` about Plasma, run all levels of [testing.md](testing.md), and test the update from the published version.

## Change the website

Texts in `content.go`, pages in `templates/`, looks in `assets/`, version and download in `release.go`. `go test ./... && go run .`, look at `build/` in
a browser at 390, 820 and 1440 pixels, both languages. **A push to `main` is public within a minute.** The documents shown on the site come from
the repository `hale`.

## Change the documents

In `hale`: English in the root and `docs/`, Turkish below `tr/` with the same names. Change both. Only what is true today.
