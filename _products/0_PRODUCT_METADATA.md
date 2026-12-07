# Product Metadata Guide

This guide defines the available frontmatter options for product Markdown files in the `_products/` directory.

## Core Metadata

| Field | Type | Description |
| :--- | :--- | :--- |
| `title` | String | The official name of the product. |
| `layout` | String | Jekyll layout to use. usually `page`. |
| `description` | String | A brief summary for SEO and meta tags. |
| `date` | String | Publication date in `DD-MM-YYYY` format used for sorting lists. |
| `tagline` | String | A short, catchy phrase displayed on the product card. |
| `product_logo` | Path | Path to the logo image (e.g., `/assets/images/logo.svg`). |
| `repository` | String | GitHub repository identifier (e.g., `aleaicv/Feder`). |
| `tags` | Array | List of topic tags (e.g., `[markdown, writing]`). |
| `published` | Boolean | `true` to build the page, `false` to hide it completely. |
| `repo_public` | Boolean | `true` if the GitHub repo is public (usually updated automatically by scripts). |
| `is_group` | Boolean | Optional. Set `true` on a parent product suite page to group multiple sub-products under one big name. |
| `group_id` | String | Optional. Unique identifier for a product group (e.g., `feder`), matched by children's `parent_group`. |
| `parent_group` | String | Optional. Links a sub-product to its parent group's `group_id` (e.g., `feder`). |
| `group_order` | Number | Optional. Controls the display order of child products inside a product group (`1`, `2`, ...). |
| `desktop_installer_match` | String | Optional. Comma-separated case-insensitive substrings to filter desktop installer assets on a shared GitHub repo (e.g., `doc` or `notes`). |
| `desktop_installer_exclude` | String | Optional. Comma-separated case-insensitive substrings to exclude from desktop installer assets (e.g., `notes` or `doc`). |

---

## 1. `dev_stage` (Lifecycle)
*Indicates where the project is on the timeline.*

* **`concept`**
  * Just an idea or a "whitepaper."
  * *Behavior:* Card hidden from lists.
* **`in-dev`**
  * Active development. Code exists but is unstable.
  * *Behavior:* Card visible but link disabled. "In-Dev" badge shown.
* **`alpha`**
  * Functional but buggy; strictly for internal testing or brave users.
  * *Behavior:* Card visible and clickable (read-only). No download/repo links.
* **`beta`**
  * Feature complete, but in public testing (Early Access).
  * *Behavior:* Card visible. Repo/Download links shown (if open-source).
* **`stable release`**
  * Finished product, ready for production.
  * *Behavior:* Full visibility.

## 2. `distribution` (Access & License)
*Indicates what the user must do to get it.*

* **`open-source`**
  * Free and modifiable (MIT, GPL).
  * *Features:* Shows GitHub Repo link and Releases download link.
* **`freeware`**
  * Free to use, but closed source.
  * *Features:* Shows Download link only (no Repo link).
* **`commercial`** / **`paid`**
  * One-time payment to download.
  * *Features:* Custom purchase flow (implementation dependent).
* **`subscription`**
  * Recurring payment (SaaS).
* **`freemium`**
  * Basic free version + paid "Pro" version.
* **`donationware`**
  * Free, but with suggested donation.

## 3. `product_type` (Nature of the Product)
*Describes what the item actually is.*

* **`suite`**: Grouped product suite containing multiple sub-products.
* **`desktop & web`**: Available as both a local web app and desktop app.
* **`webapp`**: Web application (SaaS).
* **`desktop-app`**: Installable software (.exe, .dmg).
* **`library`**: Code package for developers (Python package, npm module).
* **`service`**: Consulting or manual service.
* **`course`** / **`resource`**: Educational material or templates.
* **`dataset`**: Dataset for research or analysis.

---

## 4. Product Groups (Suites)

To group two or more products under one "big name" (for example, **Feder Docs** and **Feder Notes** under **Feder**):

1. Create a parent product file (e.g., `_products/feder.md`) with `is_group: true` and `group_id: "feder"`.
2. Create each child product file (e.g., `_products/feder-docs.md`, `_products/feder-notes.md`) with `parent_group: "feder"` and `group_order: 1`, `2`, etc.

The Products grid, Homepage, suite hub page, and sub-product suite navigation switcher will automatically render them as a grouped suite.

---

## Example Frontmatter

```yaml
---
layout: page
title: "Feder"
is_group: true
group_id: "feder"
dev_stage: "beta"
distribution: "open-source"
product_type: "suite"
description: "A lightweight, local-first, open-source suite for writing documents and annotating PDFs"
date: 04-12-2026
tagline: "Lightweight, local-first, open-source suite for writing documents and annotating PDFs"
product_logo: "/assets/images/feder.svg"
repository: "aleaicv/Feder"
tags: [markdown, pdf, writing, notes, local-first, open-source]
published: true
repo_public: true
---
```
