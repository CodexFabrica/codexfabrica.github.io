---
repo_public: true
published: true
title: "Feder Docs"
parent_group: "feder"
group_order: 1
date: 04-12-2026
dev_stage: "beta"
distribution: "open-source"
product_type: "desktop & web"
layout: page
description: "A local-first Markdown writing workspace for papers, math, and citations"
tagline: "Local-first Markdown writing workspace for papers, LaTeX math, BibTeX citations, and structured review"
product_logo: "/assets/images/feder-docs.svg"
repository: "aleaicv/Feder"
desktop_installer_match: "doc,feder_desktop,federdesktop"
desktop_installer_exclude: "notes"
tags: [markdown, writing, latex, bibtex, local-first, open-source]
---

**Feder Docs** is a lightweight, local-first, open-source writing workspace built around plain-text Markdown, YAML frontmatter, KaTeX mathematics, and BibTeX references. It runs locally in your browser or as a native Electron desktop application, keeping all your drafts, figures, notes, and citations directly on your filesystem.

**Say goodbye to Overleaf and LaTeX complexity.** Feder Docs combines the simplicity of Markdown with structured academic and technical publishing workflows.

## Key Features

- **5 Focused Writing Modes**: Switch between *Journalist*, *Researcher*, *Engineer*, *Scholar*, and *Scriptwriter* workflows tailored to different document structures.
- **Split Markdown Editor & Live Preview**: Resizable side-by-side panels with multi-tab document management, GitHub Flavored Markdown (GFM), and full inline/display **KaTeX** math rendering.
- **Project Explorer & Asset Management**: Browse project folders (`notes/`, `ideas/`, `figures/`), preview images directly inside tabs, and manage figure uploads and YAML document metadata.
- **Academic Citations & Review Comments**: Import and manage `references.bib` BibTeX entries, insert citations, and organize manuscript feedback with categorized review comment tags (*Methodological*, *Conceptual*, *Clarification*, *Structure*, and more).
- **Visual Knowledge Graphs**: Explore connected notes and ideas through built-in **Notes Graph** and **Ideas Graph** views.
- **Optional AI Writing Assistance**: Bring-your-own-key inline continuations and text improvements using **Gemini**, **OpenAI**, or a fully local **Ollama** instance (keys remain strictly local).
- **Publication Exports**: Export clean **PDF** documents and **LaTeX** source files directly from your Markdown workspace.
- **Consistent Themes**: Switch cleanly between *Light*, *Semi-Light*, *Semi-Dark*, and *Dark* themes.

## Prerequisites

- **Node.js** (version `18.0` or higher)
- **npm** (included with Node.js)

## Installation

```bash
git clone https://github.com/aleaicv/Feder.git
cd Feder/Feder_DOCS
npm install
```

## Usage

### Web Mode (Local Browser)

Double-click **`FederWebApp.bat`** or run:

```bash
npm run dev
```

### Desktop Mode (Electron)

Double-click **`FederDesktop.bat`** or run:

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
