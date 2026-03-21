# CLAUDE.md — EOL LINE Manual Operation Guide

## Project Overview

Interactive step-by-step procedure app for LG Energy Solution EOL LINE (End-of-Line) battery assembly operators. Provides guided workflows for 6 industrial machines: LOADER, DSF 1, DSF 2, TAPING, INSPECTOR, and PACKER.

## Architecture

This is a **single-file static web application** — no build system, no package manager, no dependencies.

- **`index.html`** — Main application (~1,100 lines). Contains all HTML, CSS, and JavaScript inline.
- **`loader-manual-guide-v2.html`** — Duplicate of `index.html` (latest version).
- **`loader-manual-guide.html`** — Original loader-only version (legacy).

All logic lives in a single `<script>` tag. No external JS libraries — pure vanilla ES6+ JavaScript.

## Tech Stack

- Vanilla HTML / CSS / JavaScript (ES6+)
- Google Fonts (Share Tech Mono, Barlow Condensed, Barlow) via CDN
- No TypeScript, no framework, no bundler, no Node.js

## Code Structure (inside index.html)

| Section | Description |
|---------|-------------|
| `<style>` block | CSS with custom properties, dark theme, responsive design, mode-specific colors |
| Data constants (`SINGLE`, `DOUBLE`, `PNP`, etc.) | Step/phase definitions for each machine mode |
| State globals (`machine`, `mode`, `phaseIdx`, `stepIdx`) | Application state |
| `setMachine()` / `setMode()` | State transition functions |
| `renderProgress()` / `renderCards()` / `renderNav()` | DOM rendering functions |
| `nextStep()` / `prevStep()` / `jumpToPhase()` | Navigation functions |

## Key Conventions

- **No build step** — open `.html` files directly in a browser to run.
- **No tests** — manual testing only.
- **Dark mode** color scheme (GitHub-inspired) with machine/mode-specific accent colors.
- **Mobile-first** responsive design optimized for touch interaction on factory floors.
- **Inline everything** — all CSS, JS, and data live in the single HTML file.
- Decorative ASCII comment borders (`═══`) separate code sections.

## Development Workflow

1. Edit `index.html` directly.
2. Open in a browser to verify changes.
3. Keep `loader-manual-guide-v2.html` in sync if both files should match.
4. No linting, formatting, or CI pipeline exists.

## Deployment

Static hosting — the `.gitignore` references `.vercel`, suggesting Vercel deployment. No CI/CD config files exist; deployment is manual.

## Machine Data Model

Each machine has an array of **phases**, each phase containing:
```
{ id, label, group, note?, steps: [{ label, action, then, note?, seq? }] }
```

Action types map to CSS color classes: `FW` (green), `STOP` (red), `UP` (blue), `DOWN` (orange), etc.

## LOADER Modes

The LOADER machine has 7 sub-modes: SINGLE, DOUBLE, PNP, REVERSER, CONVEYOR, NG PNP, OUT PNP — each with its own color theme and step data.
