# Repositories

| Repository | What is in it | Language | A tag makes an update |
|---|---|---|---|
| [brand](https://github.com/Hale-Linux/brand) | `tokens.json` (every colour, size, time), logo, icons, wallpapers, sounds | Go | yes |
| [core](https://github.com/Hale-Linux/core) | `haled`, `hale-session`, `hale-firstboot`, `hale`, **CONTRACTS.md** | Go | yes |
| [desktop](https://github.com/Hale-Linux/desktop) | strip, field, side panel, activity, calendar, live sky, widgets | QML, Go | yes |
| [theme](https://github.com/Hale-Linux/theme) | colour schemes, Plasma style, lock screen, defaults of KDE programs | Go, QML | yes |
| [ui](https://github.com/Hale-Linux/ui) | the toolkit `hale-ui`; approval, login, password window | Rust | yes |
| [center](https://github.com/Hale-Linux/center) | Hale Center | Rust | yes |
| [apps](https://github.com/Hale-Linux/apps) | Send, Free Up Space, Backup, First Steps | Rust | yes |
| [design](https://github.com/Hale-Linux/design) | `hale-design` and the ready designs | Go | yes |
| [terminal](https://github.com/Hale-Linux/terminal) | Alacritty, fish, sudo's questions | Go | yes |
| [boot](https://github.com/Hale-Linux/boot) | boot screen and boot menu | Go | yes |
| [guard](https://github.com/Hale-Linux/guard) | the watch inside the kernel | Go, C (eBPF) | yes |
| [memo-package](https://github.com/Hale-Linux/memo-package) | build, units and Hale's changes to Memo | shell, patches | yes |
| [Memo](https://github.com/BugraAkdemir/memo) | the assistant, a project of its own | Go, Flutter | yes |
| [image](https://github.com/Hale-Linux/image) | recipe of the system: packages, services, order, signature, **the release line** | shell | yes |
| [tooling](https://github.com/Hale-Linux/tooling) | build scripts, `hale-vm`, tests of whole systems | shell, Go | yes |
| [installer](https://github.com/Hale-Linux/installer) | `hale-install` and `hale-installer` | Rust | **no**, only on the medium |
| [iso](https://github.com/Hale-Linux/iso) | the live system of the medium | shell | **no**, only on the medium |
| [hale](https://github.com/Hale-Linux/hale) | documents, English and Turkish | Markdown | no |
| [hale-linux.github.io](https://github.com/Hale-Linux/hale-linux.github.io) | the website; publishes itself on every push to `main` | Go | no |
| agents | this guide | Markdown | no |

Repositories are expected **side by side in one folder**: `…/core`, `…/brand`, `…/ui` and so on. Several `make check` look at `../brand`.

    mkdir hale && cd hale
    for r in agents apps boot brand center core design desktop guard hale image installer iso memo-package terminal theme tooling ui; do
        git clone https://github.com/Hale-Linux/$r
    done

## Where does it belong?

| I want to change | Repository |
|---|---|
| a colour, a size, a duration, the logo, a wallpaper, a sound | brand, then its [copies](#what-depends-on-what) |
| the bar, the menu (field), the chat panel, the clock | desktop |
| how windows, buttons and KDE programs look; a KDE setting for everybody | theme |
| login, approval or password screen; a control used by our own programs | ui |
| what Memo may do to the system, updates, undo, first start | core, contract first |
| Hale Center | center |
| a ready design, or what a design can change | design (and chapter 8 of the contract) |
| a package of Fedora, a service that is on or off, a kernel setting | image |
| which files the terminal reads, its prompt | terminal |
| what is shown while the computer starts | boot |
| the pages or steps of installing | installer |
| hardware support or packages of the medium | iso |
| what the assistant itself does | Memo, see [memo.md](memo.md) |

## What depends on what

A tag on the left alone does **not** change what is on the right. The right side needs its own step, commit and tag.

| Changed | Who has a copy | Step there |
|---|---|---|
| `brand/tokens.json` | `ui/crates/hale-ui/tokens.json` | `make tokens` |
| | `desktop/tokens/tokens.json` | copy the file, `make build`; `make check` compares |
| | `theme/tools/tokens/tokens.json` | the same |
| Go code of `brand` | `boot`, `terminal`, `design` (folder `vendor/`) | `go mod vendor` with `brand` beside it, `make check` |
| Go code of `theme` | `design` (`vendor/`) | the same |
| `ui` (toolkit `hale-ui`) | `center`, `apps`, `installer` pin a commit in `Cargo.lock` | push `ui`, then `cargo update -p hale-ui`, `make check` |
| `core/CONTRACTS.md` | everybody named in the chapter | change both sides in one release |
| Fedora's Dolphin | a copied toolbar in `theme` | `make check` says when |

When one change needs several repositories: push everything first, then set all tags within a few minutes. The line takes all new tags it finds in
one run. A safe order is: the side that understands both old and new first.

## Every repository has the same three commands

    make build                        # into build/, no root
    make check                        # formatting, lints, tests; no root, no network
    make install DESTDIR=/some/tree   # copies files, starts nothing

`image`, `iso` and `hale` have no Makefile. The website: `go test ./... && go run .` writes `build/`.
