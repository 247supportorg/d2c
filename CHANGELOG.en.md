# Changelog

This file keeps a running, chronological record — in plain ol' American English with a New York state of mind — of every change made to the **d2c** project, starting from the very first commit.

The format takes a page from [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Version numbers get tied to tags as things move along.

---

## [Unreleased] — 2026-12-11

The early days: no app code yet, just the groundwork — docs, config, and licensing. Straight up, this is the "get the paperwork in order before we build" stage.

### Added

- **README.md** — A full write-up, in Turkish, laying out what the project's all about. It covers a Go-based backend that aims to watch every last bit of data flowing across the internet (network traffic, disk traffic, admin tools, monitoring rigs like Zabbix/Prometheus, social media feeds, chat bots, and Forgejo + Woodpecker CI/CD) from one single dashboard. Includes the features, the target architecture, the tech picks, install/usage flow, roadmap, and a contributing guide.
- **.gitignore** — Ignore rules for both **Go** and **Emacs** dev setups:
  - Go: build output and binaries (`*.exe`, `*.so`, `*.dll`, `*.test`, etc.), coverage output (`*.out`), local build dirs (`/bin/`, `/build/`, `/dist/`), Delve debugger output (`__debug_bin*`), and profile/trace files (`*.prof`, `*.pprof`, `*.trace`).
  - Emacs: compiled Lisp (`*.elc`, `*.eln`), native-comp cache, lock and auto-save files (`.#*`, `#*#`), backup files (`*~`), desktop/session/history files, and TRAMP history.
  - Plus rules for OS/editor cruft (`.DS_Store`, `Thumbs.db`, `.vscode/`, `.idea/`) and env/secret files (`.env`, with `.env.example` kept out of the ignore list).
  - `go.sum` is deliberately *not* ignored — it's meant to be committed.

### Added (Licensing)

- **LICENSE** — The project got licensed under the **MIT License**. Copyright: *Copyright (c) 2026-2027 Masscollabs Services*.
- **README.md** — The "License" section swapped the old "license will be added later" line for the full MIT license text.

### Added (Docs & Changelog)

- **CHANGELOG.md** — A Turkish-language changelog recording everything done since the first commit.
- **README.en.md** — An American English translation of `README.md`, written with a New York accent and a casual, street-smart tone. Same structure, same tech content; the license text stayed word-for-word since it's legal boilerplate.
- **CHANGELOG.en.md** — This American English changelog, mirroring `CHANGELOG.md` entry for entry.

---

## Commit Log

| Date | Commit | What Went Down |
|------|--------|----------------|
| 2026-12-11 | `2eafa78` — *ilk* | Kicked the repo off; added `README.md` and `.gitignore`. |
| 2026-12-11 | `8928016` — *lisans* | Added `LICENSE` (MIT) and updated the README's license section. |
| 2026-12-11 | `bca3363` — *ChangeLog eklendi* | Added `CHANGELOG.md`. |
| 2026-12-11 | `71e2616` — *NewYorkUS* | Added `README.en.md` and `CHANGELOG.en.md`. |

---

## Notes

- This record starts at the repo's first commit (`2eafa78`) and gets updated with every commit after it.
- As new changes roll in, file them under the right heading — **Added**, **Changed**, **Fixed**, **Removed**, **Security** — so the story stays easy to follow.
