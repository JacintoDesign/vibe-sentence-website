# 3 AM in Tokyo — 最終電車 (Last Train)

> *You are somewhere between here and where you meant to be.*

An atmospheric, single-page editorial web experience set at 3:17 AM in Shinjuku, Tokyo, after the departure of the last train. Built around neon reflections on wet pavement, late-night urban solitude, and the quiet interval before dawn.

The project demonstrates how high-fidelity atmosphere, editorial prose, dynamic canvas effects, and Japanese typography can be achieved in a **pure zero-dependency static architecture** guided by a comprehensive suite of planning and specification documents.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technical Architecture](#technical-architecture)
- [The Planning Documents Suite](#the-planning-documents-suite)
  - [Document Hierarchy & Workflow](#document-hierarchy--workflow)
  - [1. PRD.md — Product Requirements Document](#1-prdmd--product-requirements-document)
  - [2. DESIGN_STANDARD.md — Visual & Design System](#2-design_standardmd--visual--design-system)
  - [3. SITE_CONTRACT.md — Architecture & Behavior Spec](#3-site_contractmd--architecture--behavior-spec)
  - [4. CONTENT_MODEL.md — Editorial Copy & Vocabulary](#4-content_modelmd--editorial-copy--vocabulary)
  - [5. CLAUDE.md — Agent & Developer Guardrails](#5-claudemd--agent--developer-guardrails)
  - [Quick Decision Matrix](#quick-decision-matrix)
- [Design System & Tokens](#design-system--tokens)
  - [Color Palette](#color-palette)
  - [Typography Hierarchy](#typography-hierarchy)
  - [Spacing Scale](#spacing-scale)
- [Getting Started & Local Development](#getting-started--local-development)
- [Deployment & Performance](#deployment--performance)
- [Repository Structure](#repository-structure)

---

## Overview

The site is an editorial piece designed to evoke a specific emotional state: standing on a deserted Tokyo street corner in the rain at 3 AM. It is not a template, portfolio, or commercial pitch; every layout choice, line of prose, animation timing curve, and color token serves this singular mood.

### The Scene

- **Location:** Shinjuku-ku, Tokyo
- **Time:** 03:17 JST
- **Status:** Last train departed (23:51 Chūō Line), next train arriving ~04:43
- **Atmosphere:** Rain, 9°C, glowing neon signs bleeding into wet asphalt

---

## Key Features

- **Multi-Layer Atmospheric Compositing:**
  - **Layer 1 — Canvas Rain Engine:** Procedural 2D canvas simulation rendering 180 falling raindrops with randomized velocity, length, opacity, and slight wind drift, running smoothly on `requestAnimationFrame`.
  - **Layer 2 — SVG Noise Grain:** Embedded inline SVG `feTurbulence` filter producing fine photographic grain across the viewport.
  - **Layer 3 — Neon Puddle Reflections:** Radial gradient overlays simulating neon light pooling on wet streets (`--reflection-pink`, `--reflection-cyan`).
  - **Layer 4 — Editorial Content:** Strict typographic and grid layout.
  - **Layer 5 — Custom Dual Cursor:** A 6px cyan focal dot paired with a 28px outer inertia ring that tracks the pointer using mathematical easing (`rx += (mx - rx) * 0.12`) and expands to 48px with a pink hue when hovering over interactive elements.
- **Narrative Section Flow:**
  1. **Hero:** Time stamp (`03:17`), location indicator, editorial headline with stroked cyan outline accent, vertical Japanese kanji column (`深夜の街`), and live status bar with transit timetable info.
  2. **The Street:** Evocative observational prose alongside a flickering izakaya neon sign card (*居酒屋やまもと* — Izakaya Yamamoto, Est. 1978).
  3. **Three Pillars:** The philosophy of the nocturnal interval:
     - *01: Solitude as signal* (Pink accent)
     - *02: Reflection as truth* (Cyan accent)
     - *03: Waiting as practice* (Amber accent)
  4. **Manifesto:** Full-width centered quotation framed by traditional Japanese brackets (`「 」`).
  5. **Contact & Dispatch:** Late-night atmospheric contact module framed around morning dispatches.
  6. **Footer:** Logotype mark (*夜の都市* — City of Night), navigation anchors, and timestamped copyright.
- **Micro-Interactions & Ambient Motion:**
  - Pulsing status indicators and ambient breathing gradient bleeds.
  - Neon sign tube flicker keyframes calibrated to realistic gas-discharge intervals.
  - Smooth reveal transitions via `IntersectionObserver` on scroll.
  - Single-pixel horizontal reflection strips between sections representing wet pavement puddles.
- **Accessibility & Resilience:**
  - Fully functional without JavaScript (native cursor restores, content remains completely legible).
  - Respects `prefers-reduced-motion` (freezes rain canvas, zeroes animation and transition durations).
  - High contrast ratios meeting WCAG AA standards (4.5:1 minimum on body text).
  - Proper ARIA semantics (`aria-hidden="true"` on decorative kanji, marks, and icons).

---

## Technical Architecture

The project adheres to strict minimal-footprint, zero-dependency constraints:

- **Single-File Distribution:** All HTML structure, CSS custom properties and styles, inline SVG filters, canvas rendering logic, and interactive JavaScript live in a single [`index.html`](file:///Users/jacinto/Desktop/Code/tokyo-test/index.html) file.
- **Zero Build Pipeline:** No Node.js runtime, bundler (Vite, Webpack), preprocessor (Sass, PostCSS), or external JavaScript frameworks (React, Vue) are used or required.
- **Standard Web APIs:** Written purely in modern HTML5, CSS3 Custom Properties, and ES6+ JavaScript.
- **Lightweight Footprint:** Total uncompressed size fits within a strict 500 KB budget (excluding Google Fonts CDN assets).
- **Public Font CDN:** Typography is served via Google Fonts with `preconnect` optimizations:
  - *Noto Serif JP* (Weights 200, 300, 400)
  - *Space Mono* (Weights 400, 700)
  - *Zen Kaku Gothic New* (Weights 200, 300)

---

## The Planning Documents Suite

A distinguishing aspect of this codebase is its **rigorous, document-driven design and engineering system**. Rather than relying on implicit decisions or ad-hoc styling, the implementation of [`index.html`](file:///Users/jacinto/Desktop/Code/tokyo-test/index.html) is governed by four primary specification documents, each addressing a distinct layer of the product lifecycle.

```
┌─────────────────────────────────────────────────────────────┐
│                           PRD.md                            │
│           Vision, Personas, Scope, Constraints, QA          │
└──────────────────────────────┬──────────────────────────────┘
                               │ guides
            ┌──────────────────┴──────────────────┐
            ▼                                     ▼
┌──────────────────────────────┐     ┌────────────────────────┐
│      DESIGN_STANDARD.md      │     │    SITE_CONTRACT.md    │
│  Visual Rubric, Color Tokens,│     │ Layout Order, Layer    │
│  Typography, Spacing, Motion │     │ Stack, Behaviors, DOM  │
└──────────────┬───────────────┘     └────────────┬───────────┘
               │                                  │
               │         ┌────────────────────────┘
               │         │ provides copy & labels
               ▼         ▼
┌─────────────────────────────────────────────────────────────┐
│                      CONTENT_MODEL.md                       │
│    Canonical Field Values, Translations, Copy Constraints   │
└──────────────────────────────┬──────────────────────────────┘
                               │ implements
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                         index.html                          │
│          Living Implementation (HTML + CSS + JS)            │
└─────────────────────────────────────────────────────────────┘
```

---

### 1. [PRD.md](file:///Users/jacinto/Desktop/Code/tokyo-test/PRD.md) — Product Requirements Document

**Primary Role:** Product strategy, scope boundary enforcement, and acceptance criteria.

The PRD establishes *why* the project exists, who it is for, and what technical and design constraints must never be violated.

- **Vision & Tone:** Establishes the emotional target — placing the visitor on a wet Tokyo street at 3 AM — and dictates that every feature must advance that feeling.
- **User Personas:**
  - *The Nocturnal Drifter:* Design-conscious individuals browsing late at night who judge experiences by mood, aesthetic resonance, and shareability.
  - *The Creative Director / Client:* Evaluators looking for intentionality, craft, taste, and proof that design choices were deliberate rather than defaulted.
- **Feature Prioritization (MoSCoW):**
  - *Must-Have:* Single-file zero-dependency HTML, 5-section narrative flow, canvas rain engine, custom cursor, SVG grain, responsive typography, Lighthouse Performance ≥ 90.
  - *Should-Have:* Flickering neon sign card, hover states on pillars with accent glows, atmospheric background photography layer.
  - *Nice-to-Have:* Visitor local time synchronization, optional ambient rain audio toggle, CSS parallax depth.
- **Technical & QA Floor:** Mandates zero backend, zero build step, no private API calls, full non-JS readability, and strict WCAG AA contrast compliance.

> **Consult `PRD.md` when:** Determining whether a proposed feature belongs in scope, making trade-offs between complexity and performance, or validating release criteria.

---

### 2. [DESIGN_STANDARD.md](file:///Users/jacinto/Desktop/Code/tokyo-test/DESIGN_STANDARD.md) — Visual & Design System

**Primary Role:** Aesthetic governing principle, design tokens, and sensory guidelines.

The Design Standard establishes the visual law of the project based on a single core test: *“Does this belong on a wet Tokyo street at 3 AM?”*

- **The Light-Source Philosophy:** Neon accents are not treated as arbitrary brand colors; they represent physical distant light sources within the scene:
  - *Pink (`--neon-pink`):* The nearest sign — powers CTAs, key word highlights, and hero glow.
  - *Cyan (`--neon-cyan`):* Mid-distance illumination — powers the cursor, focus rings, and Pillar 02.
  - *Amber (`--neon-amber`):* Far-distance warmth — powers izakaya accents and Pillar 03.
  - *Violet (`--neon-violet`):* Doorway canopy neon — structural accent for the sign card top border.
- **Strict Color Rules:** Prohibits mixing multiple neon accents on a single component; backgrounds only step inward from deep void (`--void` `#06080f`) to asphalt (`--asphalt` `#0d1117`) to lifted card surfaces (`--wet-stone` `#141820`).
- **Typographic Scale:** Specifies weights, fluid `clamp()` formulas, line-heights, and letter-spacings for all three typefaces, including rules for vertical Japanese writing (`writing-mode: vertical-rl`).
- **Spacing System:** Defines an 8px modular scale (`--space-1` to `--space-16`) and section padding rhythms.
- **Motion & Physics:** Defines transition durations (`--duration-fast`, `--duration-slow`, `--duration-reveal`), easing curves, and keyframe specifications for neon flickering and breathing glows.
- **Accessibility Standards:** WCAG AA contrast floors and flicker rate safety rules (all animations flash < 3 times per second).

> **Consult `DESIGN_STANDARD.md` when:** Selecting CSS color values, writing animations, modifying typography, setting margins/paddings, or evaluating visual balance.

---

### 3. [SITE_CONTRACT.md](file:///Users/jacinto/Desktop/Code/tokyo-test/SITE_CONTRACT.md) — Architecture & Behavior Spec

**Primary Role:** Structural layout contract, component inventory, and runtime behavior specification.

The Site Contract acts as the technical bridge between design intent and code implementation. It prescribes the DOM hierarchy, layer compositing, and interactive JavaScript rules.

- **Page Structure & Render Order:** Defines the 6 discrete zones in order of DOM rendering (Document Metadata, Hero, The Street, Three Pillars, Manifesto, Contact, Footer) separated by single-pixel reflection strips.
- **Global Layer Stack (Z-Index Hierarchy):**
  | Layer | Element | Z-Index | Role |
  |:-----:|:--------|:-------:|:-----|
  | 1 | `#rain-canvas` | `1` | Fullscreen background rain particles |
  | 2 | `body::before` | `2` | SVG noise grain overlay (`pointer-events: none`) |
  | 3 | `body::after` | `2` | Puddle reflection gradients |
  | 4 | `.page` | `3` | All interactive DOM content and text |
  | 5 | `#cursor`, `#cursorRing` | `9998–9999` | Custom pointer elements |
- **Content Inventory & Field Constraints:** A tabular catalog of every element, listing field names, target tags, character limits, and semantic roles.
- **Interactive Behaviors:**
  - *Custom Cursor Physics:* Dot tracks 1:1; lagging ring interpolates using `rx += (mx - rx) * 0.12` via `requestAnimationFrame`. Expands and turns pink over anchors/inputs.
  - *Scroll & Reveal:* Native smooth scrolling (`scroll-behavior: smooth`), no scroll hijacking; entrance animations orchestrated via `IntersectionObserver`.
  - *Load Staggers:* Staggered CSS keyframe animations for hero elements (`fadeUp` and `fadeLeft` on stamp, kanji, headline, and status bar).
- **Responsive Layout Contract (Breakpoint ≤ 900 px):**
  - Collapses multi-column desktop grids to single-column stacks.
  - Hides decorative vertical kanji (`.kanji-col`) and manifesto quotation marks (`「 」`).
  - Ensures touch target compliance (minimum 44 × 44 px).

> **Consult `SITE_CONTRACT.md` when:** Writing or refactoring HTML elements, implementing JavaScript event listeners, adjusting responsive breakpoints, or configuring z-indexes.

---

### 4. [CONTENT_MODEL.md](file:///Users/jacinto/Desktop/Code/tokyo-test/CONTENT_MODEL.md) — Editorial Copy & Vocabulary

**Primary Role:** Canonical source of truth for all text, Japanese terminology, and metadata.

The Content Model ensures that all editorial writing maintains a consistent literary voice and that Japanese typography is culturally accurate and correctly contextualized.

- **Canonical Copy Dictionary:** Contains the complete verbatim text for every section, from the hero headline (*"You are somewhere between here and where you meant to be."*) to the Three Pillars and Manifesto.
- **Japanese Terminology & Kanji Meanings:**
  - `最終電車` (*Saishū densha*) — Last train
  - `深夜の街` (*Shinya no machi*) — City in the dead of night
  - `深夜 三時十七分` (*Shinya san-ji jū-nana-fun*) — Deep night, 3:17 AM
  - `居酒屋やまもと` (*Izakaya Yamamoto*) — Izakaya Yamamoto (Est. 1978)
  - `都市の間奏曲` (*Toshi no kansōkyoku*) — Intermezzo of the city
  - `夜の都市` (*Yoru no toshi*) — City of night
- **Document Metadata & Social Previews:** Exact values for `<title>`, `<meta name="description">`, `og:title`, and `og:description`.
- **Timetable & Realism Data:** Realistic Tokyo transit schedules (Chūō Line departure at 23:51, first morning train at 04:43).

> **Consult `CONTENT_MODEL.md` when:** Updating copy, translating Japanese phrases, adjusting editorial tone, or updating SEO/OpenGraph tags.

---

### 5. [CLAUDE.md](file:///Users/jacinto/Desktop/Code/tokyo-test/CLAUDE.md) — Agent & Developer Guardrails

**Primary Role:** Quick-reference context file for AI assistants (like Claude, Gemini, Antigravity) and human contributors.

- Provides high-level project identity, stack constraints, and a quick-lookup index of all supporting documents.

---

### Quick Decision Matrix

When contributing or modifying the project, use this matrix to determine which document to reference:

| If you are... | Read First | Secondary Reference |
|:--------------|:-----------|:--------------------|
| Wondering if a new feature or dependency is allowed | [`PRD.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/PRD.md) | [`CLAUDE.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/CLAUDE.md) |
| Choosing colors, font sizes, margins, or animation timing | [`DESIGN_STANDARD.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/DESIGN_STANDARD.md) | [`SITE_CONTRACT.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/SITE_CONTRACT.md) |
| Editing HTML markup, z-indexes, or writing JS interactions | [`SITE_CONTRACT.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/SITE_CONTRACT.md) | [`DESIGN_STANDARD.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/DESIGN_STANDARD.md) |
| Writing or editing prose, Japanese kanji, or SEO copy | [`CONTENT_MODEL.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/CONTENT_MODEL.md) | [`SITE_CONTRACT.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/SITE_CONTRACT.md) |
| Onboarding an AI coding assistant to the project | [`CLAUDE.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/CLAUDE.md) | [`README.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/README.md) |

---

## Design System & Tokens

### Color Palette

The color system is organized into semantic layers defined as CSS custom properties in `:root`:

```css
:root {
  /* Surfaces & Backgrounds */
  --void:      #06080f;   /* Primary dark canvas */
  --asphalt:   #0d1117;   /* Mid-layer background */
  --wet-stone: #141820;   /* Lifted surface for cards & hovers */

  /* Atmospheric Overlays */
  --fog:   rgba(180, 200, 230, 0.06);   /* Dividers, card borders */
  --mist:  rgba(180, 200, 230, 0.12);   /* Interactive element borders */
  --rain:  rgba(180, 200, 230, 0.03);   /* Rain canvas drop base */

  /* Typography Contrast */
  --text-primary: rgba(220, 230, 245, 0.92); /* Headlines & body */
  --text-dim:     rgba(180, 200, 230, 0.55); /* Sub-copy & prose */
  --text-ghost:   rgba(180, 200, 230, 0.18); /* Labels, kanji, counters */

  /* Neon Light Sources */
  --neon-pink:   #ff2d6b;   /* Foreground sign (CTAs, key highlights) */
  --neon-cyan:   #00e5ff;   /* Mid-distance sign (cursor, focus, Pillar 02) */
  --neon-amber:  #ffaa00;   /* Warm distance sign (izakaya heading, Pillar 03) */
  --neon-violet: #c44dff;   /* Doorway neon (sign card border only) */

  /* Ambient Reflections */
  --reflection-pink: rgba(255, 45, 107, 0.15);
  --reflection-cyan: rgba(0, 229, 255, 0.10);
}
```

### Typography Hierarchy

| Role | Font Family | Weight | Treatment / Sizing |
|:-----|:------------|:------:|:-------------------|
| **Hero Time Stamp** | Space Mono | `700` | `clamp(3.5rem, 8vw, 7rem)`, line-height `0.9` |
| **Hero Headline** | Noto Serif JP | `300` | `clamp(1.8rem, 3.5vw, 3rem)`, `here` outlined cyan |
| **Section Headings** | Noto Serif JP | `200–300` | `clamp(2rem, 4vw, 3.5rem)` |
| **Vertical Kanji** | Noto Serif JP | `200` | `clamp(5rem, 12vw, 10rem)`, `writing-mode: vertical-rl` |
| **Manifesto Quote** | Noto Serif JP | `200` | `clamp(1.4rem, 3vw, 2.4rem)`, framed by `「 」` |
| **Prose Paragraphs** | Space Mono | `400` | `0.75rem` (12px), line-height `2.0` |
| **Eyebrows & Labels**| Space Mono | `400` | `0.6rem` (~10px), uppercase, tracking `0.2em` |
| **Kanji Sub-labels** | Zen Kaku Gothic New | `200` | Thin, tracking `0.3em`, ghost opacity |

### Spacing Scale

All layout spacing strictly adheres to an 8px modular scale:

```css
--space-1:   8px;   --space-4:  32px;   --space-10:  80px;
--space-2:  16px;   --space-6:  48px;   --space-12:  96px;
--space-3:  24px;   --space-8:  64px;   --space-16: 128px;
```

---

## Getting Started & Local Development

Because this project is completely self-contained with zero build tools, you can view and edit it immediately without installing any dependencies.

### 1. Direct Browser Opening

Double-click [`index.html`](file:///Users/jacinto/Desktop/Code/tokyo-test/index.html) or open it directly in any modern browser:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

### 2. Local HTTP Server (Recommended)

Running a local development server ensures consistent font loading, asset resolution, and canvas behavior:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Node.js (npx)
npx serve .

# Using PHP
php -S localhost:8000
```

Then visit [http://localhost:8000](http://localhost:8000) in your browser.

---

## Deployment & Performance

### Zero-Configuration Deployment

The entire website is deployable by hosting the single [`index.html`](file:///Users/jacinto/Desktop/Code/tokyo-test/index.html) file (and accompanying imagery such as `tokyo.png` if referenced) on any static web host:

- **GitHub Pages:** Enable GitHub Pages in repository settings pointing to the root of the `main` branch.
- **Netlify:** Drag and drop the repository folder directly into the Netlify dashboard.
- **Vercel:** Run `vercel` or link the repository with zero configuration needed.
- **Cloudflare Pages / AWS S3:** Deploy the root directory as static assets.

### Performance Benchmarks

In alignment with [`PRD.md`](file:///Users/jacinto/Desktop/Code/tokyo-test/PRD.md) section 6:
- **Lighthouse Performance:** ≥ 90 on simulated mobile devices.
- **Lighthouse Accessibility:** ≥ 80 on mobile and desktop.
- **Total Uncompressed Size:** < 500 KB (excluding web fonts).
- **Graceful Degradation:** Content fully accessible without JavaScript.

---

## Repository Structure

```
.
├── CLAUDE.md             # Developer & AI assistant working instructions
├── CONTENT_MODEL.md      # Canonical copy dictionary, kanji definitions & metadata
├── DESIGN_STANDARD.md    # Design system, color tokens, typography & motion spec
├── PRD.md                # Product requirements, personas, scope & success criteria
├── README.md             # Project overview, architecture & documentation guide
├── SITE_CONTRACT.md      # DOM architecture, z-index stack, layout & interaction contract
├── index.html            # The complete site (HTML5, embedded CSS3, Vanilla JS, Canvas)
└── tokyo.png             # Atmospheric photography asset
```

---

## License & Attribution

Crafted for atmospheric exploration. Typography provided by the [Google Fonts](https://fonts.google.com/) library (*Noto Serif JP*, *Space Mono*, and *Zen Kaku Gothic New* under the SIL Open Font License).
