<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

# Bela Live · Git & GitHub for Non-Engineers

> **Bela Li · Plain-Language AI Workshop** — A 90-minute interactive teaching desktop that runs **100% offline** in your browser. Download and double-click `index.html` to start.

![Bela Live interactive Git & GitHub workshop overview](docs/images/desktop.jpg)

When building mini-apps or personal websites with **AI coding agents**, beginners usually hit two walls: breaking v3 while iterating on v5 with no way back, and freezing up at terminal commands and unfamiliar jargon.

**Bela Live** turns a 90-minute Git & GitHub workshop into an interactive, zero-dependency browser desktop — no slides, no backend, no build tools. Starting from the four real questions newcomers ask most, it walks visually through **local version history → 1-second rollback when AI breaks code → the 4 Git areas → branching & merging → zero-CLI workflow with AI agents → presenting a GitHub portfolio**.

**[Download Project ZIP ↗][main-zip]**　·　[3-Step Offline Start](#run-offline--shortcuts)　·　[Screenshots](#interface-walkthrough)　·　[Changelog](#changelog--live-branch-demo)　·　[Demo Branch `feat/readme-showcase`][branch-url]

---

## How It Was Built (5-Stage Engineering Walkthrough)

This repository itself serves as a live example of **AI Agent + Git + GitHub** in practice:

```mermaid
flowchart LR
  S1["01 Pain-Point Discovery<br/>4 real learner questions<br/>6 modular lessons"] --> S2["02 Zero-Dependency Build<br/>Vanilla HTML / CSS / JS<br/>1920x1080 broadcast canvas"]
  S2 --> S3["03 Interactive Pedagogy<br/>Frameless flow diagrams<br/>4-zone cutaway & AI prompts"]
  S3 --> S4["04 Editorial Visual Overhaul<br/>Warm oatmeal, terracotta,<br/>mist blue & blush palette"]
  S4 --> S5["05 Automated QA & Branching<br/>Offline check + 27 screenshots<br/>Feature branch merged to main"]
```

---

## Interface Walkthrough

All six screenshots below were captured automatically on the `1920 × 1080` teaching canvas:

| Module 01 · Real Beginner Question Wall | Module 02 · Vibe-Coding Safety Loop |
| :---: | :---: |
| ![Module 01 beginner question wall](docs/images/qwall.jpg) | ![Module 02 AI workflow pitfalls and rollback loop](docs/images/ai-workflow.jpg) |
| Opens with the four questions beginners hesitate to ask before introducing any jargon. | Build a small slice → commit a checkpoint → let AI iterate → roll back in 1 second if needed. |

| Module 03 · Visible Folder vs. `.git` Vault | Module 04 · `main` & `feature` Branching |
| :---: | :---: |
| ![Module 03 four Git zones cutaway](docs/images/four-zones.jpg) | ![Module 04 branching and merging flow](docs/images/branches.jpg) |
| Visualizes the working directory, hidden `.git` staging/repo vault, and remote GitHub in one diagram. | Keep `main` stable while experimenting safely on a feature branch before merging back. |

| Module 05 · `.gitignore` Plain-Language Guide | Module 06 · Portfolio & Action Checklist |
| :---: | :---: |
| ![Module 05 gitignore visual guide](docs/images/gitignore.jpg) | ![Module 06 final takeaway card](docs/images/finale.jpg) |
| Explains `.gitignore` as blocking API keys and local caches before anything leaves your laptop. | Summarizes 6 core habits and how interviewers actually read a GitHub repository. |

---

## 90-Minute Syllabus (6 Modules)

| # | Module | Interactive Highlights |
| :---: | :--- | :--- |
| **01** | **Meet Git & GitHub** | 4-question wall → "Final_v7" chaos → Git vs. GitHub flow → Linus Torvalds 10-day origin timeline → Octoverse scale chart → 📸 Summary card |
| **02** | **Why Git Matters with AI** | Early init & test-before-commit → 1-second rollback demo → `Discard / Reset / Revert` decision table → 📸 Summary card |
| **03** | **4 Zones & 6 Core Commands** | Working dir vs. `.git` cutaway → interactive 6-command sandbox → live red/green Diff walkthrough → 📸 Summary card |
| **04** | **Branches & Merging** | Why not to break `main` → SVG branch/merge diagram + copyable AI prompts → live merge-conflict vote → 📸 Summary card |
| **05** | **Zero-CLI Workflow** | 3-step **AI Agent + GitHub Web** start → `.gitignore` safety checklist → `Private` sandbox vs. `Public` showcase → 📸 Summary card |
| **06** | **Portfolio & Finale** | Anatomy of a great repo (README / Commits / Issues) → Open-source 4-step flow → 28 real site commits → 🏆 Final card |

### Built-In Broadcast Features
- **Live Pace Timer**: Tracks `current module / 15:00` and `total / 90:00` with pause, reset, and gentle overtime alert.
- **30-Second Catch-Up Card**: Always visible on the home screen so late joiners grasp the lesson immediately.
- **Copyable Plain-Language AI Prompts**: Every technical step includes a collapsible prompt you can paste directly into any AI agent.

---

## Changelog & Live Branch Demo

Click any commit hash below to inspect real incremental changes on GitHub:

| Version | Commit | Branch | Highlights |
| :--- | :---: | :---: | :--- |
| **v2.3 Bilingual README** | *Latest* | `main` | Added full English `README.en.md` with top language switcher, AI assistant quick-open prompt, and repository description. |
| **v2.2 Showcase & Branch Demo** | [`43a22b6`](https://github.com/belalee-ai/bela-know-git-and-github/commit/43a22b6) | `feat/readme-showcase` → `main` | Added Mermaid build diagrams, 7 `1920 × 1080` real screenshots, changelog, and preserved the demo feature branch. |
| **v2.1 Editorial Palette** | [`e4430a7`](https://github.com/belalee-ai/bela-know-git-and-github/commit/e4430a7) / [`87566e2`](https://github.com/belalee-ai/bela-know-git-and-github/commit/87566e2) | `main` | Unified all cards and inline SVGs onto warm oatmeal, terracotta, mist blue, and blush tones. |
| **v2.0 Full Curriculum Overhaul** | [`7671ce8`](https://github.com/belalee-ai/bela-know-git-and-github/commit/7671ce8) | `main` | Rebuilt all 6 interactive modules, added the 4-zone cutaway, Diff sandbox, live timers, and per-module summary cards. |
| **v1.x Offline Foundation** | [`d4aebef`](https://github.com/belalee-ai/bela-know-git-and-github/commit/d4aebef) | `main` | Built the offline Bela OS desktop, dual-screen speaker teleprompter (`notes.html`), and automated verification scripts. |

> **Easter egg**: Open the branch dropdown at top-left to inspect the preserved [`feat/readme-showcase`][branch-url] branch — a live companion example for Module 04!

---

## Run Offline & Shortcuts

### 3-Step Local Launch
1. **[Download and unzip the repository][main-zip]** (or run `git clone https://github.com/belalee-ai/bela-know-git-and-github.git`).
2. **Double-click `index.html`** to open in any modern browser — 100% offline, zero `npm install`, zero local server required.
3. **Dual-screen teleprompter**: Press `N` (or open `notes.html`) on a second display. The `1920 × 1080` canvas reserves `400 × 300` at bottom-right for your webcam.

<details>
<summary><strong>Ask an AI Assistant to Clone & Open It</strong></summary>

```text
Please clone https://github.com/belalee-ai/bela-know-git-and-github.git locally
and open index.html in my browser (no dependencies or dev server needed).
```

</details>

### Classroom Shortcuts

| Key | Action | Key | Action |
| :---: | :--- | :---: | :--- |
| `1`–`6` | Jump to Module 01–06 | `←` / `→` | Previous / Next step |
| `S` | Show module / full summary card | `T` | Open plain-language glossary |
| `Q` | Launch audience poll quiz | `L` | Expand 30-second recap card |
| `N` | Open speaker notes (`notes.html`) | `0` / `Esc` | Home / Close modal |

<details>
<summary><strong>Maintainer Verification & Directory Map</strong></summary>

Run before and after edits (see [AGENTS.md](AGENTS.md)):

```sh
node scripts/check-offline.mjs
node scripts/shoot.mjs
```

- `index.html` / `notes.html` — Main broadcast canvas & second-screen teleprompter
- `js/app.js`, `programs.js`, `notes.js`, `lessons-workshop.js`, `lessons-gallery.js` — Modules, timers, and interactive sandboxes
- `data/` — Case studies, glossary, and Octoverse stats snapshot (`docs/sources.md`)
- `docs/images/` — Automated `1920 × 1080` verification screenshots

</details>

[main-zip]: https://github.com/belalee-ai/bela-know-git-and-github/archive/refs/heads/main.zip
[branch-url]: https://github.com/belalee-ai/bela-know-git-and-github/tree/feat/readme-showcase
