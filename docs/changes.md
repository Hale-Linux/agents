# Recipes

How the changes that come up are made: which files, what stands in them, what to test, which repositories get a tag, and what happens on
computers that have Hale already. Which repository a wish belongs to: [repositories.md](repositories.md#where-does-it-belong). What you may
decide alone: [AGENTS.md](../AGENTS.md#ask-the-owner-before-you).

* **Looks:** [setting of a KDE program](#change-a-setting-for-everybody), [colour or size](#change-a-colour), [text](#change-a-text),
  [ready design](#add-a-ready-design), [wallpaper, sound, icon](#add-a-wallpaper-a-sound-or-an-icon)
* **Programs:** [desktop](#change-the-desktop), [Hale Center](#change-hale-center), [toolkit](#change-the-toolkit),
  [small app](#add-a-small-app-to-hale), [app from Flathub](#offer-an-app-from-flathub)
* **Assistant:** [something it may do](#add-an-action-for-the-assistant), [rule of the guard](#change-a-rule-of-the-guard)
* **System:** [package](#add-or-remove-a-fedora-package), [service](#turn-a-service-on-or-off),
  [kernel, SELinux, firewall](#change-the-kernel-selinux-or-the-firewall), [installer](#change-the-installer),
  [boot screen, boot menu](#change-the-boot-screen-or-the-boot-menu), [new Fedora or Plasma](#move-to-a-new-fedora)
* **Project:** [repository](#add-a-repository-to-hale), [website](#change-the-website), [documents](#change-the-documents)

## How every recipe begins and ends

1. All repositories lie beside each other in one folder ([how](../AGENTS.md#the-first-ten-minutes)): tests compare with their neighbours,
   and most leave that out without a word when one is missing. Paths here begin with the repository; `website` is `hale-linux.github.io`,
   and a document of `hale` always means both languages: the Turkish one is below `tr/`.
2. Make the change, run `make check` in every repository you touched, and **look at the result**: Turkish and English, night and day, a
   small and a large screen. Four have no Makefile: `image` has `bash tests/release.sh`, and `tests/image.sh` runs while an image is built;
   `iso/tests/iso.sh FILE.iso` checks a finished medium; the website and `hale` have `go test .` in the website. Where the pictures are and
   what else to test: [testing.md](testing.md#which-test-for-which-change). When something fails: [troubles.md](troubles.md).
3. Commit and push. That reaches nobody, with three exceptions: a push to the website is public at once, the website takes over the
   documents of `hale` within six hours, and `image` uses its workflows and `release/` from `main`.
4. **Tag** at the end of a recipe names the repositories whose new tags bring the change to people. A tag `vN.N.N` is a release and needs
   the owner's word: [releases.md](releases.md#before-a-tag). Push everything first, then set the tags of one change in one go. Never tag to
   try something. Commits are tried in an image that is built on
   [Google Colab](https://github.com/Hale-Linux/hale/blob/main/docs/building.md).
5. **Existing computers** says what happens where Hale is installed already. Without that word everybody has the change with the restart
   into the new version. The rules behind it: [system.md](system.md#what-reaches-computers-that-already-have-hale).

*A running Hale* is a [test machine](testing.md#test-machines), never somebody's own computer. *An unpacked image* is a folder with the
files of a whole Hale: [how to get one](repositories.md#commands). *The contract* is
[CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md) in `core`.

## Change a setting for everybody

KDE's programs take a key from the first place that has it: `~/.config` (the person, or `hale-design` for a design), `~/.config/kdedefaults`
(Plasma writes there what the look brings, night or day), `/etc/hale/xdg` (whoever looks after that computer; the first start puts
`knighttimerc` there), `/usr/share/hale/xdg-touch` (only with a touch screen: `image/rootfs/usr/share/hale/xdg-touch/kwinrc`),
**`/usr/share/hale/xdg`** (Hale's defaults: `theme/defaults/xdg/`, and one file from `desktop/defaults/xdg/`), then Fedora's.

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
  design chose something else. Step 3 arrives late, when a look is put on again, or never. Step 4 is only for accounts that are made later.
  Never write into home folders to reach people.

## Change a colour

The same for a size, a time or the shape of the ring: all are in `brand/tokens.json`. Below `moods` the palettes `night`, `day` and
`approval` have the same 23 names. Sizes are in `type`, `space`, `radius`, `line` and `ring`, times in `motion`. Commit `87496e9` made the
quiet text of the day darker: `"text3": "#6E685F"` became `"#655F56"`. When only one place shall look different, take another *name* there,
such as `Hale.Look.text2` in QML or `Ink::Text2` in Rust, and leave the value alone.

1. Change the value. `make check` in `brand` measures text (4.5:1) and rings (3:1) in all three palettes. When it says `run: make generate`,
   pictures or sounds follow from it; that needs the programs `cjxl` and `oggenc`. Look at them before you commit.
2. Take it into every copy, as in [Colours, sizes, durations](repositories.md#colours-sizes-durations), which also says what a new *name*
   needs. Tests with values change along: `tokens_test.go` in `brand` and `theme/tools/tokens`, `main_test.go` in `desktop/tools/tokens`.
3. Accept the changed pictures of `ui`, push, and take it into what uses it: steps 3 and 5 of [the toolkit](#change-the-toolkit).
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
| `core` | `text.New("Hizmetler", "Services")`; the steps of Memo are in `internal/words/words.go` |
| `guard` | `Text{"Çekirdeğe kod yükleme", "Loading code into the kernel"}`; its journal is in English |
| `terminal` | `set -q __hale_tr; and set word yönetici` |
| `boot` | **English first**, in `internal/words/words.go`: `{"starting", State, "Starting", "Açılıyor"}` |
| `.desktop` files; `metadata.json` in `desktop` | `Name=Free Up Space`, `Name[tr]=Yer Aç`; `"Name"`, `"Name[tr]"`. All other words as well |
| lists: `used.json`, `apps.json`, the designs | `{"tr": "…", "en": "…"}` |
| the website | `words{"Cam", "Glass"}` in `content.go`, `{{.T "…" "…"}}` in `templates/` |

* The pages of the installer also speak Azerbaijani, French, German and Spanish:
  `installer/crates/hale-installer/data/lang/{az,fr,de,es}.json`, with the English text as the key. A new or changed English text needs its
  line in all four (commit `6cd0e44`); a test names what is missing.
* Search for the old words in all repositories, because tests, scenes and documents name buttons:
  `grep -rnF --exclude-dir={.git,target,vendor,build} 'Free Up Space' .`
* Look at the longest text on the smallest screen: `make pictures` in `ui` (to `tests/out`) and `installer` (to `build/pictures`),
  `HALE_CENTER_OUT=/tmp/center make test` in `center`, `HALE_APPS_OUT=/tmp/apps make test` in `apps`, the scenes of `desktop`.
* **Tag:** the repository. A text of `installer` waits for the next medium.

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

A new *field* is more work: chapter 8 of the contract, `design/internal/schema/fields.go`, `internal/plan/`, and all who read the result:
[Lists that have to agree](repositories.md#lists-that-have-to-agree). Commit `b24bb92` adds the colours of the sky.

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
   `Ring 1.0 Ring.qml`, or `singleton Words 1.0 Words.qml` for something that exists once.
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
`src/app/update.rs`. What changes the computer is a `Deed` (`src/work.rs`). Its sentences (`doing`, `failed`) and what is read again after
it (`touches`) are in `src/app/jobs.rs`, the call itself in `src/bus/`. Hale Center does nothing itself: it asks `haled`, `hale-session` or
`hale-design`. A new kind of change begins there, with chapter 3.3 or 4 of the contract.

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
   such as `.framed()` (commit `dd49814`): without it everything stays as it was.
2. Show it on a page of the demo: `ui/crates/hale-ui-demo/src/pages.rs`.
3. `make check` compares with the pictures in `crates/*/tests/pictures`. When the change is wanted: `make pictures`, look at each changed
   one in `tests/out`, then `HALE_UI_ACCEPT=1 make check`, and commit them.
4. Login, approval and password window are in `ui`, too. After a change that touches them, with an unpacked image:
   `make vm-login TREE=/path/to/image`, then the same with `vm-approve` and `vm-whole`. They never follow a person's design.
5. The others name one commit of `ui` in `Cargo.lock`, so a push alone changes nothing there. In `center`, `apps` and `installer`:
   `cargo update -p hale-ui`, `make check`, look at the pictures, commit `Cargo.lock`. Trying an unpushed `ui` there is not prepared.
- **Tag:** `ui` for login, approval and password window, `center` and `apps` for theirs. `installer` waits for the next medium.

## Add a small app to Hale

Send, Free Up Space, Backup and First Steps are one program with several names. The names are hard links, because `haled` tells the person
which app asks by the name of its file. An app that is large, or not ours, belongs on Flathub. The model is `apps/crates/space`:

1. A crate `apps/crates/NAME/`: `ID` in `src/lib.rs` (`"org.halelinux.space"`), and `main()` in `src/start.rs`, which opens
   `run::Window { title: t("Yer Aç", "Free Up Space"), id: ID, size: SIZE }`. `--help` begins with the name `hale-NAME`, an unknown argument
   is an error. `crates/common` has what all share: `haled`, the bus, portals, the frame of a page.
2. Its name in: `members` and `[workspace.dependencies]` of `Cargo.toml`; `crates/apps/Cargo.toml`; `crates/apps/src/main.rs`
   (`Some("hale-space") => hale_space::main(),`); `crates/apps/tests/names.rs`; `PROGRAMS` in the `Makefile`; and in `image/tests/image.sh`
   the check "the small apps are there by name".
3. In `data/`, named like `ID`: `applications/org.halelinux.space.desktop` (`Keywords` are the words people type when they need it) and
   `icons/org.halelinux.space.svg.in`.
4. Nothing runs while the window is closed. A unit in `data/systemd/` needs the owner, and [a preset](#turn-a-service-on-or-off).
5. The table in the README of `apps`; the README and `docs/apps.md` of `hale`.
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

## Add an action for the assistant

The example is `power_profile` of the tool `sys_kde_control`. All files are in `core` unless another repository is named.

1. **The contract first:** the table in chapter 3.1, the tier by chapter 3.2. What cannot be taken back is `critical`. There is no action
   that runs a given command as root, and none is added.
2. **The action** is a `Def` in one of the lists in `internal/action/` (`desktop.go`, `network.go`, `services.go`, `packages.go`, …):

       {Tool: toolDesktop, Name: "power_profile", Tier: policy.Session, Lane: "power", Args: []Arg{{Name: "profile",
           Required: true, Check: oneOf("power-saver", "balanced", "performance")}}, Plan: powerProfile},

   `Check` knows one way to write a value and refuses all others; more checks are in `check.go`. Actions with the same `Lane` run one after
   the other. A new list has to be named in `all` in `action.go`.
3. **The plan** looks at the computer and changes nothing. It has `Titles` for every point of its life (`Will`, `Doing`, `Done`, `Failed`,
   `Refused`), `Rows` for the approval screen, `Undo`, and `Nothing` when all is so already. Its `Do` does the work, **looks whether it
   worked**, and returns the way back: `Back: back(toolDesktop, "power_profile", map[string]string{"profile": now})`. A failure is
   `problem("…", "…", output)`: Turkish, English, what the program said. Programs are started through `w.Programs` with separate arguments,
   never through a shell. What only takes back something else has `Internal: true`.
4. **The words** of the step in `internal/words/words.go`, at most 32 characters each, first while it runs, then afterwards:
   `"sys_kde_control/power_profile": p("Güç ayarını değiştiriyor", "Güç ayarını değiştirdi", "Changing the power mode", "Changed the power mode"),`
   and its group in `internal/action/kinds.go`, from which Hale Center shows what Memo may do.
5. **Tests** in `internal/action/`. `TestEveryAction` gets a line such as
   `{kde, "power_profile", args{"profile": "power-saver"}, nil, "Güç tasarrufu açıldı", "", "", true},` whose last word says that it can be
   taken back. What is refused stands in `TestImpossible`, wrong values in `TestBadRequests`, what goes wrong in `TestFailures`, and what
   Memo sends in `internal/memotest/memotest.go`. An action without a line there, without words or without a group fails.
6. **Memo's side** is a patch: [memo.md](memo.md#make-change-or-drop-a-patch). In Memo's `internal/agent/tools_os.go` the entry in
   `osToolSpecs` gets the action in `enum`, its arguments, and a phrase in the description, which is all that the model knows.
   `memo-package/patches/0039-*.patch` is an example. In `core`, `MEMO_SOURCE=/path/to/that/clone go test ./internal/action` compares both
   sides; without the source the comparison is skipped.
7. `docs/memo.md` of `hale`. The front page of the website quotes some steps by name (`moments` in `content.go`).
- **Test:** `make check`, then the action itself on a running Hale: ask Memo for it, approve, refuse, take it back in the activity.
- **Tag:** `core` and `memo-package`, together. Commits of `core` to read: `b8ff460`, a small one, and `073ad84`, with a program of its own.

## Change a rule of the guard

`hale-guard` sees what Memo and everything started by it does. It ships with `"mode": "watch"`: it writes down and refuses nothing.
`enforce` for everybody is the owner's decision, and no rule is loosened for Memo's convenience.

* **One more name** is the usual case: `Names` in `guard/internal/rules/names.go`, such as the folder of a browser under `TagBrowser` or a
  file with passwords under `TagSecret`. At most 31 bytes, no `/`, 256 names in all. Commit `0cbcb71`.
* **A new rule** has a number in `enum rule` in `internal/kernel/bpf/guard.h` and the same one in `internal/rules/rules.go`, a line in `All`
  there with both languages, its decision in `what.h` or a hook in `guard.bpf.c` beside `guard.h`, and a line in `TestSameNumbers` in
  `internal/kernel/event_test.go`. Its row goes into the README; `SECURITY.md` of `hale` says what is watched. When the usual sentence in
  the journal does not fit: `listed` in `internal/book/words.go`.
* **Both need an attempt** in `tests/attempts/list.go`: `{"passwords: of Firefox", read(fox + "logins.json"), true, false},`. The first
  word: the guard refuses it. The second: only root could do it anyway. Add one that must go on working, too. The files: `files.go`.
- **Test:** `make check` needs `clang` and `llvm-strip`. `make vm TREE=/path/to/image` plays all attempts in QEMU, without KVM, and ends
  with `0 things that were not as they should be`. On a computer: `journalctl -t hale-guard`. **Tag:** `guard`.

## Add or remove a Fedora package

The lists are in `image/packages/`. `system.txt` and `desktop.txt` install a package with what it requires; what it only recommends does not
come along, so name it too. `remove.txt` takes a package out of Fedora's base; patterns such as `sssd-*` are possible. `prune.txt` takes out
what others brought along as a hard requirement, without asking rpm: nothing that stays may need its files.

1. Apps for people come from Flathub, not from here. What makes the system clearly larger needs the owner.
2. One name in each line. A comment above it says who needs it, as in commit `f6a71d2` for `bubblewrap`; behind the name it does not work.
3. If it brings a service, decide [in the preset](#turn-a-service-on-or-off). If something depends on it, add a line to
   `image/tests/image.sh`, which runs in every build.
4. What people download for it: build before and after, then `python3 tooling/colab/compare-images.py OLD NEW` with the two OCI folders.
- Nothing holds a version: every build takes what Fedora has that day. `/usr/share/hale-packages.txt` in the image has the names. Drivers
  and programs for the time *while* installing are in `iso/packages.txt`.
- **Test:** build the image, then an installation and an update. **Tag:** `image`. **Existing computers:** the files come and go with the
  update. If a new service needs an account of its own or a folder in `/var`, read note 3 in
  [system.md](system.md#what-reaches-computers-that-already-have-hale) first. What a removed package has left in `/var` stays.

## Turn a service on or off

1. The unit comes with a package of Fedora or with a part of ours, where `make install` copies it. It is not enabled there.
2. The decision is one line in `image/rootfs/usr/lib/systemd/system-preset/40-hale.preset`, or in `user-preset/40-hale.preset` for services
   of the person: `enable hale-guard.service`, `disable sshd.service`. What is not named follows Fedora's presets, so name it.
3. Prefer a socket, a timer or a path to a program that is always there (`haled.socket`, `memo.timer`; commits `ac3277d`, `8e86280`). What
   always runs needs the owner, and a number: `tooling/vm/memory.sh`, as root on a running Hale, lists what each program takes.
4. Some units are in no preset, and no line there switches them off: `desktop` and `boot` link theirs below `/usr/lib/systemd` in their
   Makefiles, and `haled.socket` starts four with `Wants=`. Do not add more of these.
- **Test:** `image/tests/image.sh` fails when a unit named with `enable` does not exist or one of ours is not valid. On the started system:
  `systemctl is-enabled NAME` and `systemctl --failed`, both also with `--user`.
- **Tag:** `image`, and the repository of the unit. **Existing computers:** the presets are applied while the image is built
  (`image/build/20-system.sh`), never on the computer. The links that come out are files in `/etc` like others: they come and go with the
  update, except for a unit that was switched on or off by hand there. So test an [update](testing.md#example-an-update), too.

## Change the kernel, SELinux or the firewall

| What | File in `image` | Example |
|---|---|---|
| a kernel argument | `rootfs/usr/lib/bootc/kargs.d/10-hale.toml` | `"rd.emergency=reboot"`, commit `200616f` |
| a setting of the running kernel | `rootfs/usr/lib/sysctl.d/60-hale.conf` | `vm.swappiness = 150` |
| what is in the initramfs | `rootfs/usr/lib/dracut/dracut.conf.d/60-hale.conf` | `omit_drivers+=" … "`; it has to stay below 75 MB |
| SELinux | `selinux/hale.cil` | commit `c324011` |
| what Memo may not do unasked (polkit) | `rootfs/usr/share/polkit-1/rules.d/05-hale.rules` | the list `haleAsks`, commit `7ec65c9` |
| access to devices | `rootfs/usr/lib/udev/rules.d/71-hale-seat.rules` | |

* **SELinux.** `sudo journalctl -b -o cat _TRANSPORT=audit | grep denied` shows what was refused. Allow exactly that and say why in a
  comment, such as `(allow system_dbusd_t unconfined_service_t (fifo_file (read write)))`. Never switch it off or make something permissive.
* **Firewall.** Hale has no rules of its own; `firewalld` runs with the zone of Fedora's package. A port open for everybody is the owner's
  decision. Usually an app asks `haled` for `firewall_add_port`, as Send does for `4253/tcp`: the person approves it and can take it back.
- **Test:** in a test machine, a start, a start that fails, and an update. **Tag:** `image`. **Existing computers:** all of it arrives with
  the update. bootc adds and removes kernel arguments and leaves alone what was added on that computer. Files that are in `/var` already
  keep their old SELinux label; a line `Z PATH` in a file in `/usr/lib/tmpfiles.d` would set the new one at each start (not tried yet). The
  finished policy lies in `/etc/selinux`: where somebody used `semodule`, `semanage` or `setsebool -P`, new rules of Hale do not arrive.

## Change the installer

It is on the medium only. **No tag brings it to people**, and it is rarely reason for a new one: [iso.md](iso.md#when-a-new-one-is-needed).
`hale-install` writes the disk, `hale-installer` shows the pages. They talk in JSON: contract, chapter 5.

**A page**, in `installer/crates/hale-installer`. Commit `645b8e2` adds signing in, with all that belongs to it:

1. `enum Page` and `name()` in `src/pages/mod.rs`; the page itself in `src/pages/NAME.rs`, `appearance.rs` is a short one; its line in
   `content` and its keys in `key`, both in `src/app.rs`.
2. When it comes: `way()` in `src/app/way.rs`. What it refuses: `next()` there. Its row on the last page: `src/pages/summary.rs`.
3. What the person chose: `src/plan.rs`, chapter 5 of the contract, `plan.rs` and `check.rs` in `crates/hale-install/src`, then
   `configure.rs` there. If the first start has to do it: chapter 6 and `core/internal/firstboot`.
4. A state in `STATES` in `tests/pictures.rs`, a place in `tests/flow.rs` and `tests/vm/play.py`, and [six languages](#change-a-text).

**A step of the work**, in `installer/crates/hale-install/src`: `Step`, `Piece` and its seconds in `Shares` in `report.rs`; the call in
`steps()` in `run.rs`; its sentences in `messages.rs` (`disk_ready: "Disk hazır", "The disk is ready";`). Commit `5a7b969` adds one. A
program without which nothing goes on stands in `PROGRAMS` in `run.rs`, and its package in `iso/packages.txt`. A step has to bear being
stopped at any moment, and it never touches a disk that the person did not choose.

- **Test:** `make check`. `make pictures` writes every page to `build/pictures`; after a wanted change
  `HALE_UI_ACCEPT=1 cargo test -p hale-installer --test pictures` replaces the kept ones. `hale-install run --dry-run < plan.json` only
  prints the commands. `play.py` plays the pages in QEMU with an engine that only pretends.
  [An installation](testing.md#example-an-installation) from a new medium comes last.

## Change the boot screen or the boot menu

Nearly all words are pictures, because neither fonts nor languages are there so early. `make build` in `boot` draws them.

* **A text:** `boot/internal/words/words.go`, English first. Commit `3d791a9`. The titles of the versions: `libexec/hale-boot-menu`.
* **A new state of the boot screen:** its text there, what it does in `internal/splash/hale.script`, its name in `libexec/hale-splash` (it
  knows `start`, `preparing`, `updating`, `firmware`, `resetting`, `failed`), and somebody who calls `hale-splash state NAME`. Commit
  `4019f0d` adds the empty battery, which systemd reports by itself.
* **The menu:** looks in `internal/menu/`, behaviour in `grub/hale.cfg`. It stays one single statement: GRUB runs it whole or not at all.
- **Test:** `make check`, look at `build/plymouth` and `build/grub`, and always
  `make starts TREE=/path/to/image EFI_MODULES=/path/to/x86_64-efi`: it starts emulated computers with BIOS, UEFI and Secure Boot; pictures
  are in `build/starts`. A fault here can keep a computer from starting or from asking for its disk password, so try an
  [encrypted installation](testing.md#example-an-installation) too.
- **Tag:** `boot`. **Existing computers:** the boot screen is part of the initramfs and comes with the update. The menu is copied to `/boot`
  ten seconds after the login screen (`hale-boot-good.timer`), so it is the new one from the second start on. `grub/05_hale.cfg` and
  `grub/30_uefi-firmware.cfg` were taken into `grub.cfg` during the installation and never change again: what may have to change belongs
  into `hale.cfg`. The menu of the medium comes with the next medium.

## Move to a new Fedora

**A new Plasma, or anything else, inside the same Fedora** comes by itself with the next release: nothing holds a version, and nothing warns
you. After a large step go through step 3 below. **A new Fedora** is a project of its own, with the owner. Work on branches, and build on
Google Colab.

1. The number stands in `tooling/colab/prepare-base.sh`, `image/Containerfile`, `rootfs/usr/lib/os-release` of `image` and `iso`,
   `image/packages/prune.txt` (`f45-…`), `image/tests/image.sh` (`F45*`), `iso/build/10-packages.sh` (`--releasever=45`),
   `core/data/share/policy.json` (`fedora-toolbox:45`, five times), and in `docs/architecture.md` and `docs/building.md` of `hale`.
   `HALE ?= 45` in `memo-package/Makefile` is something else: the oldest Hale that a new Memo works with.
2. **The address `ghcr.io/hale-linux/hale:45` stays `45`** for as long as computers shall get updates. It is the name of the channel, not
   the version of Fedora. So nothing changes in the workflows, in `tooling/colab/{publish,release}-image.sh`, in the installer or on the
   medium.
3. What depends on Plasma: `make check HALE_TREE=/path/to/image` in `theme` (settings that nobody reads any more), the scenes of `desktop`,
   `theme` and `design` in the new image, the icons that programs ask for in `brand/internal/icons/testdata/asked.txt`, and the
   [files that were copied](repositories.md#files-of-others-that-hale-copied).
4. A package to install that the new Fedora does not have stops the build; the end of `/content/jobs/packages.log` names it.
5. Every level of [testing.md](testing.md#the-levels), above all the update from the published version, the way back, and the question for
   the disk password. Try the oldest medium, too: [iso.md](iso.md#what-must-not-change-in-the-image).
- **Tag:** all that changed, together.

## Add a repository to Hale

The owner creates it. It is public from the first push on.

1. A README, a `LICENSE`, and a `Makefile` with `build`, `check` and `install DESTDIR=… PREFIX=/usr` (contract, chapter 2).
2. `image/parts.txt`: its name, at the place where its layer belongs. A later part may replace files of an earlier one.
3. `image/release/versions.txt`: `NAME - COMMIT`, small letters and `-` only, then all 40 digits. **Without this line no tag of it counts.**
4. `image/.github/workflows/release.yml`: its name in one of the two lines with `parts.sh` in the step *Parts*.
5. New compilers: `tooling/colab/toolchains.sh`.
6. The lists for readers: [repositories.md](repositories.md) and the command that fetches everything in
   [AGENTS.md](../AGENTS.md#the-first-ten-minutes); the README and `docs/building.md` of `hale`.
- **Test:** `bash tests/release.sh` in `image`, without a network; then a whole image on Google Colab.
- **Tag:** first push everything, then the new repository **and** `image`, because `parts.txt` counts from the newest tag of `image`, while
  `versions.txt` and the workflow count from its `main`; also `tooling` after step 5.

## Change the website

Repository `hale-linux.github.io`. **A push to `main` is public about a minute later**, without a tag. Sentences and questions of the front
page are in `content.go`; the pages in `templates/` (`home.html`, `document.html`, `lost.html`, and `parts.html` with head and foot); looks
in `assets/site.css` and `assets/home.css`; version, address, size and sum of the medium in `release.go`, only with the owner.

`go test .` follows every link and heading, `go run .` writes `build/`. Both want `../hale`; elsewhere `HALE_DOCS=FOLDER go test .` and
`go run . -docs FOLDER`. Look at `build/` in a browser, 390, 820 and 1440 pixels wide. The run:
`gh run list -R Hale-Linux/hale-linux.github.io -L 3`. If it fails the old site stays; *Run workflow* under *Actions* tries again.

## Change the documents

They are for people who use Hale, in `hale`: English in the root and in `docs/`, Turkish below `tr/` with the same names. Change both, and
say only what is true today. There is no tag. The website takes them over within six hours, or at once with *Run workflow* there.

* The first lines lead to the other language: `*[Türkçe](../tr/docs/updates.md) · [Overview](../README.md)*`.
* A new one: both languages, the tables in both READMEs, and a line in `documents` in the website's `main.go`, such as
  `{"docs/updates.md", "docs/updates"},`. Without that line the website does not show it.
* Test: `go test .` in the website, with `hale` beside it. A dead link stops every new version of the website.
