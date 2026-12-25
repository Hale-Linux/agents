# Working on Hale with AI agents

Everything an AI agent, or a person new to the project, has to know before changing [Hale](https://github.com/Hale-Linux): how the system
works, where a change belongs, how it is tested, and how it reaches the computers of people.

Hale is a desktop Linux that is installed and updated as one image. It is made of 19 repositories and Memo, its assistant, which is a project
of its own.

| Read | When |
|---|---|
| [AGENTS.md](AGENTS.md) | always, first: the rules, the first ten minutes, when work is done, the words |
| [HANDOFF.md](HANDOFF.md) | always, second: where things stand now, and what is open |
| [docs/system.md](docs/system.md) | to understand how the parts work together |
| [docs/repositories.md](docs/repositories.md) | to find where a change belongs, and what depends on it |
| [docs/changes.md](docs/changes.md) | recipes, step by step: settings, colours, texts, designs, wallpapers; the desktop, Hale Center, the toolkit, the small apps; the website, the documents |
| [docs/changes-system.md](docs/changes-system.md) | more recipes: what the assistant may do; packages, services, the kernel; the installer, the boot screen; a new Fedora, a new repository |
| [docs/testing.md](docs/testing.md) | before saying that something works; test machines |
| [docs/releases.md](docs/releases.md) | a new version, of Hale or of one app: numbers, tags, the update, its notes, going back |
| [docs/iso.md](docs/iso.md) | the installation medium: when a new one is needed, and how it is made |
| [docs/memo.md](docs/memo.md) | anything about the assistant Memo |
| [docs/troubles.md](docs/troubles.md) | something fails |

Not here: what people read who use Hale ([hale](https://github.com/Hale-Linux/hale)), what the parts agreed on
([CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md)), and how one program is built and tested (the README of its
repository).

## Giving a task to an agent

Say: "First read AGENTS.md and HANDOFF.md in the repository `Hale-Linux/agents`, then begin." Add what shall be different for the person who
uses Hale; where that belongs, the agent finds here. Without the words "and release it" a change is made, tested and pushed, and then waits:
no computer gets it.

## Türkçe özet

Burası yapay zekâ yardımcılarının Hale üzerinde çalışırken uyacağı kılavuz. Bir yardımcıya iş verirken şunu söylemen yeter: "Önce
`Hale-Linux/agents` deposundaki AGENTS.md ve HANDOFF.md dosyalarını oku, sonra işe başla."

* **Yayımlama kararı senin.** Söylemezsen değişiklik yapılır, denenir ve hazır bekler, kimsenin bilgisayarına gitmez. İstiyorsan "ve
  yayımla" de.
* Yeni bir kurulum ortamı (ISO) neredeyse hiç gerekmez: internet varsa eskisi de en yeni Hale'yi kurar.
* Ne durumdayız, neler denenmedi, senden hangi karar bekleniyor: [HANDOFF.md](HANDOFF.md). Kılavuz İngilizce; istersen yardımcıdan Türkçe
  özetini iste.

## Changing this guide

* Every sentence is true for the code on `main` today. Look it up in the source before you write it, and delete what is no longer true.
* Simple English, short sentences, no advertising. Real file names, commands with their real flags, what one sees when it worked, and what
  to do when not.
* Each topic has one place and the other pages link to it, with relative links. Lines up to about 140 characters, files below 450 lines.
* It is public: no names, e-mail addresses, keys, or paths of somebody's computer.
* A push to `main` is all it takes; there is no tag. Look for dead links before. This prints nothing when all is well:

```bash
python3 - <<'END'
import pathlib, re
text = {p.resolve(): re.sub(r"(?ms)^ *```.*?^ *```", "", p.read_text()) for d in (".", "docs") for p in pathlib.Path(d).glob("*.md")}
name = lambda s: re.sub(r"[^\w\- ]", "", re.sub(r"\[([^]]*)\]\([^)]*\)", r"\1", s).lower()).replace(" ", "-")
heads = {f: [name(h) for h in re.findall(r"(?m)^#+ (.+)", t)] for f, t in text.items()}
for f, t in text.items():
    for to, head in re.findall(r"\]\((?!https?:)([^)#\s]*)#?([^)\s]*)\)", re.sub(r"`[^`\n]*`", "", t)):
        file = (f.parent / to).resolve() if to else f
        if not file.exists() or head and head not in heads.get(file, []): print(f.name, "has a dead link:", to, head)
END
```

## Licence

CC BY-SA 4.0, see `LICENSE`.
