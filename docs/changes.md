# Recipes

How the changes that come up are made: files, tests, tags, and what happens on computers that have Hale already. Which repository a wish
belongs to: [repositories.md](repositories.md#where-does-it-belong). What to ask first: [AGENTS.md](../AGENTS.md#ask-the-owner-before-you).

* **Looks:** [setting of a KDE program](#change-a-setting-for-everybody), [colour or size](#change-a-colour), [text](#change-a-text),
  [ready design](#add-a-ready-design), [wallpaper, sound, icon](#add-a-wallpaper-a-sound-or-an-icon)
* **Programs:** [desktop](#change-the-desktop), [Hale Center](#change-hale-center), [toolkit](#change-the-toolkit),
  [small app](#add-a-small-app-to-hale), [app from Flathub](#offer-an-app-from-flathub)
* **Words for people:** [website](#change-the-website), [documents](#change-the-documents)
* **The system** has [a page of its own](changes-system.md): what the assistant may do, the guard, Fedora's packages, services, the
  kernel, SELinux, the firewall, the installer, the boot screen and the boot menu, a new Fedora, a new repository.

## How every recipe begins and ends

1. All repositories lie beside each other in one folder ([how](../AGENTS.md#the-first-ten-minutes)): tests compare with their neighbours,
   and most leave that out without a word when one is missing. Paths here begin with the repository; `website` is `hale-linux.github.io`,
   and a document of `hale` always means both languages: the Turkish one is below `tr/`.
2. Make the change, run `make check` in every repository you touched, and **look at the result**: Turkish and English, night and day, a
   small and a large screen. Without a Makefile: `bash tests/release.sh` in `image`, `tests/iso.sh FILE.iso` in `iso` for a finished
   medium, `go test .` in the website, also for `hale`. Where the pictures are and what else to test:
   [testing.md](testing.md#which-test-for-which-change). When something fails: [troubles.md](troubles.md).
3. Commit and push. That reaches nobody, with three exceptions: a push to the website is public at once, the website takes over the
   documents of `hale` within six hours, and `image` uses its workflows and `release/` from `main`. So what `hale` and the website say about
   a change waits on a branch there and goes to `main` when the version is out: people must not read about something that their computer
   does not have. Name this branch in the report and in HANDOFF.md.
4. **Tag** at the end of a recipe names the repositories whose new tags bring the change to people. A tag is a release and needs the
   owner's word: [releases.md](releases.md#before-a-tag). Never tag to try something: `main` is tried with
   [a trial](releases.md#a-trial-with-the-tag-test), a branch [on a Colab machine](testing.md#4-the-image).
5. **Existing computers** says what happens where Hale is installed already. Without that word everybody has the change with the restart
   into the new version. The rules behind it: [system.md](system.md#what-reaches-computers-that-already-have-hale).

*A running Hale* is a [test machine](testing.md#test-machines), never somebody's own computer. *An unpacked image* is a folder with the
files of a whole Hale: [how to get one](repositories.md#an-unpacked-image). *The contract* is `CONTRACTS.md` in `core`.

## Change a setting for everybody

KDE's programs take a key from the first place that has it: [the order](system.md#how-the-look-is-made). Hale's defaults come from
**`theme/defaults/xdg/`** and one file in `desktop/defaults/xdg/`, both installed below `/usr/share/hale/xdg`. What counts only with a touch
screen is in `image/rootfs/usr/share/hale/xdg-touch/kwinrc`.

1. Find file, group and key. On a running Hale: `touch /tmp/now`, change the setting, then `find ~/.config -newer /tmp/now -type f`.
2. Write it into `theme/defaults/xdg/FILE`, below a comment that says why. Commit `3d2cfc2` adds `Show welcome view for new window=false` to
   the group `[General]` of `kwriterc`.
3. Style, colour scheme, icons, pointer, window frame, window switcher and start picture belong to the look. Change **both**
   `theme/lookandfeel/gece/contents/defaults` (night) and `theme/lookandfeel/gunduz/contents/defaults` (day). In `defaults/xdg` they lose.
4. What KDE reads from the home folder only, such as the places in Dolphin, is in `theme/defaults/skel/`.
5. If a design can change the same thing, its default stands in `design/internal/schema/fields.go` too. `make check` in `design` compares.
- **Test:** `make check` in `theme` and `design`. KDE says nothing about a key that no program knows; `make check HALE_TREE=/path/to/image`
  in `theme` looks for it in an unpacked image and says `nobody reads "…"`. To try a file before there is an image, put it into
  `/etc/hale/xdg/` of a running Hale and log in again. What a program gets:
  `kreadconfig6 --file kwriterc --group General --key "Show welcome view for new window"`.
- **Tag:** `theme`, and `design` if it changed. **Existing computers:** from the first login after the update, unless the person or their
  design chose something else; for step 3 `hale-mood looks` sees to that. Step 4 is only for accounts that are made later. Never write into
  home folders to reach people.

## Change a colour

The same for a size, a time or the shape of the ring: all are in `brand/tokens.json`. Below `moods` the palettes `night`, `day` and
`approval` have the same 23 names. Sizes are in `type`, `space`, `radius`, `line` and `ring`, times in `motion`. Commit `87496e9` made the
quiet text of the day darker: `"text3": "#6E685F"` became `"#655F56"`. When only one place shall look different, take another *name* there,
such as `Hale.Look.text2` in QML or `Ink::Text2` in Rust, and leave the value alone.

**The accent is more than one name.** `accent` is for lines, marks, the focus and icons; `accentText` is for links and words, and the only
one that the terminal and the editor take. At night both have the same value, and no test says so: change them together. Something else are
`bronze` (the logo, what the pointer is over in KDE, the ring at the login by night), `selection` (bronze seen through), `sky` and `base` of
`approval` (the ground of the approval screen, solid bronze so that nobody takes it for a window) and `sky.night.warmEdge` (the light in the
sky). Leave these alone unless the owner means them too. On the boot screen only the bar of the menu and the caret in the field for the disk
password have the accent.

1. Change the value. `make check` in `brand` measures text (4.5:1) and rings (3:1) in all three palettes. When it says `run: make generate`,
   pictures or sounds follow from it; that needs the programs `cjxl` and `oggenc`. Look at them before you commit.
2. Take it into every copy, as in [Colours, sizes, durations](repositories.md#colours-sizes-durations), which also says what a new *name*
   needs. A copy that was forgotten fails `make check` there. Tests with values change along: `tokens_test.go` in `brand` and
   `theme/tools/tokens`, `main_test.go` in `desktop/tools/tokens`.
3. Accept the changed pictures of `ui`, and take them into what uses it: steps 3 and 5 of [Change the toolkit](#change-the-toolkit).
- **Tag:** `brand`, `desktop`, `theme`, `ui`, `boot`, `terminal`, `design`, `center`, `apps`, together. **Existing computers:** everybody
  gets it, except for colours that a person's design sets. The installer has it with the next medium.

## Change a text

Both languages stand side by side in the code. They are written separately, not translated word by word; how they sound is in
[AGENTS.md](../AGENTS.md#style) and in the README of `brand`. Whoever does not use Turkish sees English.

| Where | How it looks |
|---|---|
| `ui`, `center`, `apps`, `installer` | `t("Güncellemeler", "Updates")`; the same word in both: `same("Memo")` |
| `desktop` | `module/Words.qml`: `readonly property string ready: say("Hazır", "Ready")` |
| `theme`: lock screen, logout | `Look.say("Kapat", "Shut down")` in `shell/contents/` |
| the approval screen | what is always there: `ui/crates/hale-approve/src`; what will happen, and whether it can be undone: `core/internal/action` |
| `core` | `text.New("Hizmetler", "Services")`; the steps of Memo are in `internal/words/words.go` |
| `guard` | `Text{"Çekirdeğe kod yükleme", "Loading code into the kernel"}`; its journal is in English |
| `terminal` | `set -q __hale_tr; and set word yönetici` |
| `boot` | **English first**, in `internal/words/words.go`: `{"starting", State, "Starting", "Açılıyor"}` |
| `.desktop` files; `metadata.json` in `desktop` | `Name=Free Up Space`, `Name[tr]=Yer Aç`; `"Name"`, `"Name[tr]"`; all words |
| lists: `used.json`, `apps.json`, the designs | `{"tr": "…", "en": "…"}` |
| the website | `words{"Cam", "Glass"}` in `content.go`, `{{.T "…" "…"}}` in `templates/` |

* The pages of the installer also speak Azerbaijani, French, German and Spanish:
  `installer/crates/hale-installer/data/lang/{az,fr,de,es}.json`, with the English text as the key. A new or changed English text needs its
  line in all four (commit `6cd0e44`); a test names what is missing.
* Search for the old words in all repositories, because tests, scenes and documents name buttons:
  `grep -rnF --exclude-dir={.git,target,vendor,build} 'Free Up Space' .`
* Look at the longest text on the smallest screen: [the pictures and scenes](testing.md#2-what-it-looks-like). **Tag:** the repository.

## Add a ready design

One file: `design/designs/NAME.json`. Shortened from `kutup.json`:

    {"title": {"tr": "Kutup", "en": "Arctic"},
     "about": {"tr": "Buz halesi, kar ve soğuk mavi, …", "en": "A halo of ice, snow and cold blue, …"},
     "design": {"version": 1, "name": "Kutup", "look": "day", "colors": {"day": {"ground": "#E5EBF2", "accent": "#2F6394"}},
                "wallpaper": {"kind": "picture", "name": "HaleFrost"}, "strip": {"position": "top", "height": 48}}}

1. `hale-design schema` lists every field with its limits. Write only what shall differ from Hale. Try the inner part on a running Hale:
   `jq .design NAME.json | hale-design apply`, and go back with `hale-design undo`.
2. `make check` refuses a design that has to be corrected, that sets keys, the size of text or pointer or the apps on the strip, that has
   long dashes in its words, or whose ground is nearly that of another one.
3. Pictures of it in a real Plasma: `design/tests/session/pictures.sh`, played from the folder `desktop` as *Build and test* in the README
   of `design` says. Add its name to **two lists that are written by hand**: `names=(…)` there and `for name in …` in `design.sh` beside it.
4. The README of `design` and `docs/design.md` of `hale` name or count the designs. The front page of the website only if wanted: `looks` in
   `content.go`, colours in `assets/looks.css`, a real picture (1600x900) as `assets/looks/NAME.webp`.
- **Tag:** `design`. **Existing computers:** it is offered after the update; nobody's design changes. Whoever wears a ready design has a
  copy of it: a later change, such as commit `355b2ca`, reaches them only when they choose it again.

**One of them for everybody from the start is not prepared.** What a new person sees is Hale itself: `tokens.json`, `theme/defaults/xdg`,
`theme/lookandfeel` and the strip of `desktop`. The installer asks only for night, day or by the clock. Nothing loads a design by itself, and
`hale-design refresh` at login leaves the look of whoever never had a design alone. So ask the owner which way is meant:

* **Change Hale itself.** Take the values of the design over as [colours](#change-a-colour) and
  [settings](#change-a-setting-for-everybody). Everybody who changed nothing has them, at the login and on the lock screen too. Place and
  height of the strip reach only new people; for the others see *Existing computers* in [the desktop](#change-the-desktop).
* **Load the design once,** at a login. Chapter 8 of the contract speaks against it: `design.json` holds what the person chose and nothing
  else. So the contract changes first. `hale-design load` overwrites what somebody chose, so it is only for whoever has no
  `~/.local/state/hale/design/ledger.json` **and** changed nothing in KDE's settings. A ready design also sets night or day, which the person
  chose while installing. Login, lock and approval keep Hale's look, and after *Back to the default* it must not come again.

A new *field* is more work: chapter 8 of the contract, `design/internal/schema/fields.go`, `internal/plan/`, and all who read the result
([the list](repositories.md#lists-that-have-to-agree)). Commit `b24bb92` adds the colours of the sky.

## Add a wallpaper, a sound or an icon

All of them are drawn by the program of `brand`; files made elsewhere have no place there. After the update everybody has them.

* **Wallpaper.** A line in `Packages` in `brand/internal/wallpaper/wallpaper.go`, such as
  `{"HaleFrost", "Hale, frost", "Hale, ayaz", true, sky.Frost}`, and its drawing in `brand/sky/looks.go`.
  `go run ./cmd/hale-brand generate wallpapers` writes it for night and day (needs `cjxl`; at most 900 kB for each picture). Its name for
  people is in `Pictures.js` in `desktop/wallpapers/org.halelinux.wallpaper/contents/ui/`: `HaleFrost: ["Ayaz", "Frost"]`. For designs:
  `wallpaper.name` in `design/internal/schema/fields.go`, and the list in `design/internal/app/pairs_test.go`. Commits `3971956` and
  `179d5fe` of `brand` show the first half. **Tag:** `brand`, `desktop`, `design`.
* **Sound.** An entry in `All` in `brand/internal/sounds/sounds.go`: the name that Plasma plays, further names, seconds, loudness, and
  strikes with time, tone, strength, length and side, such as
  `{"device-added", []string{"power-plug"}, .6, soft - 1, []strike{{0, d5, .7, .22, -.2}, {.09, a5, .7, .45, .2}}, nil},`. Then
  `go run ./cmd/hale-brand generate sounds` (needs `oggenc`), and listen. At most 2.5 seconds, peak at most −6 dB. **Tag:** `brand`.
* **Icon.** A drawing on a grid of 24 in `brand/internal/icons/drawings-{actions,status,things}.txt`, such as
  `tablet = s [5 3 14 18 1.600] M11 18h2` (the signs are explained at the top of `drawings-status.txt`), and the names under which programs
  ask for it in `names.txt`: `tablet: tablet input-touchscreen`. `make check` wants it inside the grid and in use. When it hides more names
  of KDE's icons than before, a test stops: look, then `UPDATE=1 go test ./internal/icons`. `go run ./cmd/hale-brand generate sheets`, and
  look at `brand/sheets/`. **Tag:** `brand`. The icons of our small apps are in `apps/data/icons/`.
* **Picture for people.** `brand/internal/avatars/avatars.go`. 12 to 16 are allowed and 16 are there, so a new one takes the place of an old
  one. Whoever has chosen the old one keeps it. **Tag:** `brand`.

## Change the desktop

In `desktop/plasmoids/org.halelinux.*`: `strip`, `clock` (with the calendar, Meta+C), `field` (apps, files and questions to Memo, Meta),
`panel` (the side panel, Meta+M), `flow` (the activity, Meta+A). The living wallpaper is `desktop/wallpapers/org.halelinux.wallpaper`. What
all share is in `desktop/module`: `Look.qml` colours and sizes, `Words.qml` texts, `Session.qml` the service.

1. The QML is in `contents/ui/`. Colours and sizes come from `Look`, texts from `Words`, as in
   `Hale.Push { text: Hale.Words.toToday; onTriggered: month.home() }`. A new file in `module/` needs a line in `module/qmldir`:
   `Ring 1.0 Ring.qml`, or `singleton Words 1.0 Words.qml` for something that exists once. Small decisions, such as how the strip writes the
   date, are functions in `module/*.js` with a test in `tests/qml/tst_*.qml`: `clock()` in `Format.js`, `test_clock` in `tst_format.qml`.
   Every region can be tried there, with `Qt.locale("en_GB")`; the scenes know `tr`, `en` (`en_US`), `de` and `fr`.
2. The desktop talks to `org.halelinux.Session1` and to nothing else. Something new there begins with chapter 4 of the contract, then
   `core/internal/session`, and `desktop/tests/fake-session`, which plays the service in the tests.
3. A new part of the strip is a line in `layout/layout-templates/org.halelinux.strip.layout/contents/layout.js`, such as
   `place("org.halelinux.flow", "Meta+A");`. A default key also stands in `design/internal/schema/fields.go`.
4. Apps that are there at first: `launchers` (strip) and `favorites` (field) in `plasmoids/org.halelinux.field/contents/config/main.xml`.
- **Test:** `make check` plays the scenes of `tests/session/scenes/` in a real Plasma without a screen. Where that is not possible it says
  `the scenes in tests/session were NOT played` and still ends well: say so in your report. Some alone, in an unpacked image, with pictures
  in `build/session`: `bash tests/session/run.sh -r /path/to/image -s 1366x768 -l en -m day panel buttons`. A new button gets its lines in
  `buttons.sh`, which presses them with the pointer and the keys.
- **Tag:** `desktop`, and `core` or `design` if they changed. **Existing computers:** changed QML from the first login on, and `launchers`
  for whoever never changed them. But **the strip is laid out once for each person**, and `favorites` are read once: steps 3 and 4 are for
  new people. For the others there are two ways. A part that nobody may be without goes into `wanted` in `cmd/hale-field/mend.js`; it is
  added at the next login where a strip is. Everything else needs a script with a **new name** in
  `layout/shells/org.kde.plasma.desktop/contents/updates/`: Plasma runs each file there once for each person, so a change in
  `hale-desktop.js` does nothing for those who have it behind them. Leave people alone who have no strip.

## Change Hale Center

**A button** stands in `center/src/pages/NAME.rs`. The main one of a page is
`action(t("Raporu hazırla", "Make the report"), Msg::Collect).whole().node()`, another one
`link(t("Yeniden hazırla", "Make it again"), Msg::Collect).framed().id("again").node()`. What a click means is a `Msg`, handled in
`src/app/update.rs`. What changes the computer is a `Deed`: its name and the call it makes (`act`) are in `src/work.rs`, its sentences
(`doing`, `failed`) and what is read again after it (`touches`) in `src/app/jobs.rs`. Commit `0c11a22` adds one, *Stay with this version*.
Hale Center does nothing itself: it asks `haled`, `hale-session` or `hale-design`. A new kind of change begins there, with the contract.

**A page** touches these places. Commit `d8711c0`, the page *Look*, shows them all:

1. `src/app/mod.rs`: `enum Page`, `ALL` with its number, `title()`, `code()`, and the keys Ctrl+1 to Ctrl+6 that open the pages.
2. `src/pages/NAME.rs` with `draw` and `actions`, both named in `src/pages/mod.rs`. What it asks for first: `look_at_page` in `update.rs`.
3. `HELP` in `src/main.rs`; `Actions=` and `[Desktop Action NAME]` in `data/*.desktop`; the README; `docs/use.md` of `hale`.
4. A file in `tests/`, played with the pretended computer of `tests/world/`. `tests/window.rs` names the pages, too.
- **Test:** `make check`. `HALE_CENTER_OUT=/tmp/center make test` keeps a picture of every page in both languages, by night and by day,
  small and large. `make real CORE=../core` goes against a built `core`, on a build machine. **Tag:** `center`.

## Change the toolkit

`ui/crates/hale-ui` draws Hale Center, the small apps, the installer, and the login, approval and password windows. It has a guide with an
example: `cargo doc -p hale-ui --open`.

1. A control is a file `src/parts/NAME.rs`: a builder that becomes a `Node`; `toggle.rs` is a short one, used as
   `toggle("take settings", t("…", "…"), is_on, Msg::Settings)`. Name it in `src/parts/mod.rs` and in the `prelude` of `src/lib.rs`.
   `pressable` gives it focus, keys and pointer, values come from `src/tokens.rs`. Another look for a control that is there is a method,
   such as `.framed()` (commit `dd49814`): without it everything stays as it was. **The button** is in `src/parts/press.rs` and has four
   looks that share no drawing, so what shall look different everywhere is changed in each:

   | In the code | How it looks | Where |
   |---|---|---|
   | `action(…)` | a block that stands on the line | login, password window, installer |
   | `action(…).whole()` | filled, round on all sides | Hale Center, small apps |
   | `link(…)` | coloured words | login, password window, installer, *Back* in the small apps |
   | `link(…).framed()` | with a frame | Hale Center, small apps |

   The approval screen has no buttons, only keys (`key_cap`). The desktop, the lock screen and the logout
   [draw their own](repositories.md#lists-that-have-to-agree).
2. Show it on a page of the demo: `ui/crates/hale-ui-demo/src/pages.rs`.
3. `make check` compares with the pictures in `crates/*/tests/pictures`. When the change is wanted: `make pictures`, look at each changed
   one in `tests/out`, then `HALE_UI_ACCEPT=1 make check`, and commit them.
4. Login, approval and password window are in `ui`, too. After a change that touches them, with an unpacked image:
   `make vm-login TREE=/path/to/image`, then the same with `vm-approve` and `vm-whole`. They never follow a person's design.
5. The others name one commit of `ui`, so a push alone changes nothing there. What to do in `center`, `apps` and `installer`:
   [the toolkit](repositories.md#the-toolkit). Trying an unpushed `ui` there is not prepared.
- **Tag:** `ui` for login, approval and password window, `center` and `apps` for theirs. `installer` waits for the next medium.

## Add a small app to Hale

Send, Free Up Space, Backup and First Steps are one program with several names. The names are hard links, because `haled` tells the person
which app asks by the name of its file. An app that is large, or not ours, belongs on Flathub. The model is `apps/crates/space`:

1. A crate `apps/crates/NAME/`: `ID` in `src/lib.rs` (`"org.halelinux.space"`), and `main()` in `src/start.rs`, which opens
   `run::Window { title: t("Yer Aç", "Free Up Space"), id: ID, size: SIZE }`. `--help` begins with the name `hale-NAME`, an unknown argument
   is an error. `crates/common` has what all share: `haled`, the bus, portals, the frame of a page. What a person writes with it belongs
   into a folder they can see, such as *Documents*: Backup leaves hidden folders out unless *Files and app settings* is chosen, and
   `~/.local/state` always. None of our apps keeps such texts yet, so propose the place to the owner.
2. Its name in: `members` and `[workspace.dependencies]` of `Cargo.toml`; `crates/apps/Cargo.toml`; `crates/apps/src/main.rs`
   (`Some("hale-space") => hale_space::main(),`); `crates/apps/tests/names.rs`; `PROGRAMS` in the `Makefile`; and in `image/tests/image.sh`
   the check "the small apps are there by name". Then run `cargo check` once: it writes the new crate into `Cargo.lock`, which is committed
   too. `make` works with `--locked` and stops without it.
3. In `data/`, named like `ID`: `applications/org.halelinux.space.desktop` (`Keywords` are the words people type when they need it) and
   `icons/org.halelinux.space.svg.in`. Draw the icon like this one: one group with `@WIDTH@` (only the first in a line is filled in), and in
   it something of the class `ColorScheme-Text` with `@TEXT@` and something of the class `ColorScheme-Accent` with `@ACCENT@`. `make check`
   wants both colours and no other.
4. Nothing runs while the window is closed. A unit in `data/systemd/` needs the owner, and
   [a preset](changes-system.md#turn-a-service-on-or-off).
5. `tests/window.rs` after the model: every button pressed, and every page in the ways of `every_way()` in `crates/common/src/testing.rs`,
   which are both languages, night and day, the smallest window, large and wide letters, and designs of people. Without it there are no
   pictures.
6. The README of `apps`; the README and `docs/apps.md` of `hale`. The first and the last say *four* apps. If people look for it under another
   name, it gets a line of the kind `here` in [First Steps](#offer-an-app-from-flathub); OneNote and Notepad stand there already.
- **Test:** `make check`; `HALE_APPS_OUT=/tmp/apps make test` keeps a picture of every page. `HALE_APPS_MOUNT=1 make check` adds real file
  systems: as root, on a machine that is thrown away.
- **Tag:** `apps` and `image`. **Existing computers:** it stands in the menu after the update and is not pinned.

## Offer an app from Flathub

**In First Steps**, which asks what somebody used before: `apps/crates/steps/data/used.json`. A line in `used`, and each app that it names
once in `apps`, as `"com.google.Chrome": {"name": "Chrome"}`:

    {"id": "chrome", "name": {"tr": "Chrome", "en": "Chrome"}, "kind": "same",
     "line": {"tr": "Aynı program burada da var. …", "en": "The same program is here, too. …"},
     "also": "google tarayıcı browser internet", "apps": ["com.google.Chrome"]}

* `kind` is `same` (the same program is here) or `other` (another one does the job), both with `apps`, the best first; `web` (it works in
  the browser: its address in `web`, no `apps`); `here` (Hale brings something along: `run` with name and program); `none` (it does not run,
  and nothing takes its place: neither `apps` nor `web`). The line says honestly what does not work.
* `make check` holds the rules; `make links` asks Flathub whether all are still there (network).
* **Tag:** `apps`. **Existing computers:** it is in First Steps after the update; the window opens by itself only once for each account.

**During the installation:** `installer/data/apps.json`. 28 to 36 apps, sorted by group, 3 to 6 in each; only Firefox is `selected`.

* `line` has 20 to 100 characters, ends with a full stop, has `’` and never `'`, and needs its words in four more languages, too:
  [texts](#change-a-text).
* `download` and `installed` are `download_size` and `installed_size` from `https://flathub.org/api/v2/summary/ID`. `needs` names the
  runtime first, such as `org.freedesktop.Platform//25.08`; everything in it stands in `shared` with its size. Put the date into `checked`.
* `make check`, and `cargo test -- --ignored flathub`, which asks Flathub about every app.
* **It reaches people with the next medium only**, and is no reason to make one: [iso.md](iso.md#when-a-new-one-is-needed).

## Change the website

Repository `hale-linux.github.io`. **A push to `main` is public about a minute later**, without a tag. Sentences and questions of the front
page are in `content.go`; the pages in `templates/` (`home.html`, `document.html`, `lost.html`, and `parts.html` with head and foot); looks
in `assets/site.css` and `assets/home.css`; version, address, size and sum of the medium in `release.go`, only with the owner. The number
of the newest Hale comes by itself (`assets/version.js`).

`go test .` follows every link and heading, `go run .` writes `build/`. Both want `../hale`; elsewhere `HALE_DOCS=FOLDER go test .` and
`go run . -docs FOLDER`. Look at `build/` in a browser, 390, 820 and 1440 pixels wide. The run:
`gh run list -R Hale-Linux/hale-linux.github.io -L 3`. If it fails the old site stays; *Run workflow* under *Actions* tries again.

**Its address is https://hale.memocpp.com**; `hale-linux.github.io` leads there. The name stands in the DNS of the owner at Cloudflare, as a
`CNAME` to `hale-linux.github.io` behind Cloudflare's proxy, and in this repository under *Settings, Pages, Custom domain*. Do not clear it
there: anybody on GitHub could claim it then, and the old address would be the only one. What the proxy means:

* Cloudflare gives the certificate. GitHub gets none of its own, so *Enforce HTTPS* stays off, and the old address leads to `http://`. The
  first script in `templates/parts.html` goes on to `https://`.
* Browsers keep a style sheet or a script for four hours. So `asset` in `main.go` puts a number behind the name that changes with the
  file: always write `{{asset "NAME"}}`. Pictures have no such number. One that must be seen at once needs a new name.

## Change the documents

They are for people who use Hale, in `hale`: English in the root and in `docs/`, Turkish below `tr/` with the same names. Change both, and
say only what is true for the published version; the rest [waits on a branch](#how-every-recipe-begins-and-ends). There is no tag. The
website takes them over within six hours, or at once with *Run workflow* there.

* The first lines lead to the other language: `*[Türkçe](../tr/docs/updates.md) · [Overview](../README.md)*`.
* A new one: both languages, the tables in both READMEs, and a line in `documents` in the website's `main.go`, such as
  `{"docs/updates.md", "docs/updates"},`. Without that line the website does not show it.
* Test: `go test .` in the website, with `hale` beside it. A dead link stops every new version of the website.
