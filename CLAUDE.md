# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single-file personal portfolio website for Mykhailo Yehorin. The entire site lives in `index.html` — no build tooling, no bundler, no package manager.

## Development

Open `index.html` directly in a browser. No server needed for local development; all assets load from CDNs.

External dependencies (CDN-loaded, no local copies):
- **Google Fonts** — Playfair Display, Syne, DM Sans
- **Tabler Icons** (`ti ti-*`) — icon font used throughout

## Architecture

Everything is in one file with three logical sections:

**CSS** (top of file) — Only structural/reusable styles are in `<style>`. Color values are intentionally kept out of CSS and managed entirely through JS theme objects instead (see below).

**HTML** — Layout built with CSS Grid. Each element has a unique `id` so the theme system can target it by reference. Sections: nav → hero → three pillars → work → status bar → projects → interests → education → contact → footer. Work and project rows call `openModal(key)` on click.

**JavaScript** (bottom of file) — Three responsibilities:
1. **Modal system** — `details` object holds all work/project content. `openModal(key)` renders the modal with theme-aware inline styles. `closeModal()` and `handleBackdropClick()` handle dismissal.
2. **Theme system** — Two token objects `L` (light) and `D` (dark) define every color used in the page. `apply(t)` iterates over element IDs and applies colors imperatively via `el.style.color/background/borderColor`. `toggleTheme()` switches between them and updates the button icon/label. `apply(L)` is called on load.
3. **Helper functions** — `sc(ids, c)` sets color, `sbg(ids, c)` sets background, `stag(ids, bg, c, b)` sets background + color + borderColor on tag/badge elements.

## Key patterns

- **Adding a new content item** (e.g. a new work entry): add an entry to the `details` object, add the HTML row with appropriate `id` attributes following the existing `wr*`/`wl*`/`wd*` naming convention, then register all new element IDs in `apply()` under the correct theme token.
- **Changing a color**: edit the token in both `L` and `D` objects, not inline in HTML.
- **Dark mode for modal content**: `openModal()` reads the current `dark` flag and builds inline styles from the same `D`/`L` tokens — keep this in sync when adding new modal content.
