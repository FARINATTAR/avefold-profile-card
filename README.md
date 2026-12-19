# Farin's Desk — Interactive Developer Profile Card

> **A little corner of my workday.** An illustrated, single-file interactive developer identity built for the **AveFold Software Engineer Practical Assignment** using **OpenAI Codex**.

[![Single File](https://img.shields.io/badge/Architecture-Single%20index.html-3f6672?style=flat-square)](#architecture)
[![Stack](https://img.shields.io/badge/Built%20With-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS-1b2735?style=flat-square)](#tech-stack)
[![Theme](https://img.shields.io/badge/Theme-Light%20%26%20Dark%20Mode-b67c50?style=flat-square)](#features)
[![Responsive](https://img.shields.io/badge/Responsive-Desktop%20%26%20Mobile-3d704b?style=flat-square)](#accessibility--responsiveness)

---

## Overview

Instead of a static profile card, **Farin's Desk** turns a personal developer card into an explorable workspace. Every object on the desk is interactive—revealing live project demos, published IEEE research, milestones, and engineering field notes—all packed into **one zero-dependency `index.html` file**.

---

## Features

### 1. Central Profile Card
- **Identity:** Farin Attar · *Software Engineer · AI & Full Stack* · Pune, Maharashtra, India
- **Core Skills:** `Python` · `JavaScript` · `SQL`
- **Quick Links:** Direct links to [GitHub](https://github.com/FARINATTAR), [LinkedIn](https://linkedin.com/in/farinattar), and the interactive **VideoVCS** showcase.

### 2. Dual-Trigger Light & Dark Mode
- Toggle themes via the **top-right header button**, the **illustrated desk lamp**, or the **mobile action bar**.
- **Zero-flash initialization:** An inline script in `<head>` reads `localStorage` (with `prefers-color-scheme` fallback) before first paint and keeps `<meta name="theme-color">` synced.
- Transforms the entire scene from daytime sunlight, drifting clouds, and warm wood to a moonlit skyline with a glowing desk lamp.

### 3. Interactive Desk Objects & Modals
| Desk Object | Panel | Highlights |
| :--- | :--- | :--- |
| **Monitor / Keyboard** | **VideoVCS** | Interactive NLE-style horizontal timeline diff & version control demo |
| **Books** | **Research Journal** | IEEE INDIACom-2026 papers (**VoiceMed** & **VideoVCS**) with IEEE Xplore & repo links |
| **Trophy** | **Milestones** | Anthropic *Claude Certified Developer*, Ignition HackVerse 2026, NES Innovation Awards, LPF Scholar |
| **Plant / Coffee Mug** | **Field Notes** | Interactive 3-tab workbench (`How I explore`, `What I build`, `Where I've worked`) & focus pills |

### 4. VideoVCS Interactive Timeline Demo
- **NLE-Style Horizontal Tracks:** `V2 B-Roll`, `V1 Main`, and `A1 Audio` with color-coded diff states (`Added`, `Removed`, `Trimmed`, `Moved`) and CSS audio waveforms.
- **Version Switcher:** Switch between `v3 · Final Cut`, `v2 · Client Feedback`, and `v1 · Rough Assembly` with live **AI Changelog** updates.
- **Interactive Controls:** `Add sample clip` (gap-aware placement), `Move selected earlier` (collision-safe), `Remove selected`, `Diff: On/Off`, `Undo`, `Restore this version`, and `Reset`—plus a direct link to [vvcs.tech](https://vvcs.tech).

---

## Accessibility & Responsiveness

- **Responsive Breakpoints:** Adapts smoothly from wide desktop (`1200px+`) down to tablet and compact mobile (`380px`) with a dedicated mobile quick-action grid.
- **Keyboard Friendly:** Full `Tab` navigation across desk objects and modal controls, `Escape` to close active dialogs, and automatic focus restoration.
- **Reduced Motion:** Respects `@media (prefers-reduced-motion: reduce)`.

---

## Run Locally

No build step or package installation required.

**Option 1 — Open directly:**
Open `index.html` in any modern browser.

**Option 2 — Serve locally with Python:**
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

---

## Tech Stack

- **Markup & Graphics:** Semantic HTML5 + custom inline SVG illustrations
- **Styling:** Modern CSS3 with custom properties, `Plus Jakarta Sans`, `Inter`, and `JetBrains Mono`
- **Interactivity:** Vanilla ES6+ JavaScript (`IIFE`, `'use strict'`, `localStorage` with safe fallback)

---

## Links & Publications

- **GitHub:** [github.com/FARINATTAR](https://github.com/FARINATTAR)
- **LinkedIn:** [linkedin.com/in/farinattar](https://linkedin.com/in/farinattar)
- **VideoVCS Live:** [vvcs.tech](https://vvcs.tech)
- **VoiceMed (IEEE INDIACom-2026):** [IEEE Xplore 11526452](https://ieeexplore.ieee.org/document/11526452)
- **VideoVCS (IEEE INDIACom-2026):** [IEEE Xplore 11526692](https://ieeexplore.ieee.org/document/11526692)
