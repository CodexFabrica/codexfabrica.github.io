---
repo_public: true
published: true
title: "Feder Notes"
parent_group: "feder"
group_order: 2
date: 04-12-2026
dev_stage: "beta"
distribution: "open-source"
product_type: "desktop & web"
layout: page
description: "Lightweight PDF reader, annotator, and editor for research papers and books"
tagline: "Lightweight PDF reader, annotator, and note-taker with expandable margins, LaTeX math, and Acrobat sync"
product_logo: "/assets/images/feder-notes.svg"
repository: "aleaicv/Feder"
desktop_installer_match: "notes"
desktop_installer_exclude: "doc"
tags: [pdf, notes, annotations, latex, research, local-first, open-source]
---

**Feder Notes** is a fast, low-memory desktop PDF reader, annotator, and note-taking workbench built for **research papers, textbooks, and technical documents**. It combines smooth non-destructive editing, expandable 4-sided margins, LaTeX math boxes, and full bidirectional compatibility with **Adobe Acrobat** and standard PDF viewers.

## Architecture: Smooth Editing, Exact PDF Compilation

Traditional PDF editors feel heavy because they mutate binary PDF structures on every click or keep dozens of full-resolution canvases alive in RAM. **Feder Notes** uses a three-layer architecture:

1. **Virtualized LRU Page Renderer**: PDF pages render off the main thread via a PDF.js Web Worker, keeping only viewport-adjacent pages in a strict LRU bitmap cache with selectable quality presets (*Eco*, *Balanced*, *Crisp*).
2. **Canonical PDF-Point Scene Graph (`.fnotes.json`)**: Every highlight, side note, grouped drawing, text/LaTeX box, sticky note, shape, redaction, and 4-sided margin expansion lives in an immutable canonical scene graph with instant undo/redo and automatic local saving.
3. **Lossless Native PDF Compiler & Acrobat Sync**: On export, `pdf-lib` copies original pages losslessly, expands `MediaBox` for added margins, writes native ISO 32000-1 `/Annots` with exact appearance streams, UTF-16BE Unicode text, `/IRT` threaded replies, and `/StateModel (Marked)` review checkmarks. Reopening a PDF edited in **Adobe Acrobat** automatically reconciles live annotations with zero duplicates.

## Core Capabilities

### Text Markup, Side Notes & Review Workflow

- **Text-Anchored Markup**: Highlight, underline, strikethrough, and squiggly markup snapped to PDF text geometry—including automatic Spanish / European & LaTeX accent normalization and clean multi-column line merging.
- **Side Notes (Margin Comments)**: Select text to create margin comment cards anchored with *Vertical Bar*, *Highlight*, *Underline*, or *None* on either the left or right margin.
- **Threaded Replies & Tags**: Add custom user-defined tags, threaded replies, and *Done* checkmarks across notes and visual marks, staying in sync with **Adobe Acrobat**.

### Drawing, Math & Page Editing

- **Grouped Vector Drawing**: Nearby pen and highlighter strokes automatically group into a single movable, resizable drawing note with a per-stroke eraser.
- **Rich Text, LaTeX Math & Cover-and-Edit**: Place formatted text boxes with **KaTeX** inline/display equations or cleanly cover and replace existing PDF text regions.
- **Shapes, Media, Links & Redaction**: Lines, arrows, rectangles, ellipses, images, signatures, clickable URL or internal page links, and blackout/whiteout redaction.

### Expandable 4-Sided Margins & Page Management

- **4-Sided Margin Workspace**: Drag page edges or apply presets to expand **left, right, top, or bottom** margins (plain, lined, or dot-grid) for spacious derivations and side notes.
- **Page Operations & Formatting**: Merge PDFs, split/extract ranges, reorder, rotate, duplicate, crop, insert note pages (*blank*, *lined*, *grid*, *dot*, *Cornell*), and add headers, footers, page numbers, or watermarks.

### Navigation, Search & Feder Docs Integration

- **Collapsible Interface**: Far-left icon rail toggling *Pages*, *Outline*, *Notes*, and *Search* (full-text, case-sensitive, whole-word, and RegExp).
- **Multi-Tab, Split View & Themes**: Multi-document tabs, side-by-side split view, two-page spreads, *Light / Semi-Light / Semi-Dark / Dark* themes, and *Original / Warm Sepia / Smart Dark* paper filters.
- **Export to Feder Docs**: Export highlights, side notes, LaTeX equations, and replies to clean Markdown (`.md`) ready to open directly in **[Feder Docs]({{ '/products/feder-docs/' | relative_url }})**.

## Prerequisites

- **Node.js** (version `18.0` or higher)
- **npm** (included with Node.js)

## Installation

```bash
git clone https://github.com/aleaicv/Feder.git
cd Feder/Feder_NOTES
npm install
```

## Usage

### Web Mode (Local Browser)

Double-click **`FederNotesWebApp.bat`** or run:

```bash
npm run dev
```

### Desktop Mode (Electron)

Double-click **`FederNotesDesktop.bat`** or run:

```bash
npm run electron:dev
```

### Build Desktop Installer (Windows)

Double-click **`BuildDesktop.bat`** or run:

```bash
npm run electron:build
```

## Download Desktop Version

To download the latest release or browse previous versions, visit the [GitHub Releases page](https://github.com/aleaicv/Feder/releases).
