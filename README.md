<p align="center">
  <img src="assets/icons/icon-512.webp" width="96" alt="Heft icon">
</p>

<h1 align="center">Heft</h1>

<p align="center"><strong>See where your disk space went.</strong><br>
A fast, minimalist disk usage analyzer for macOS, with ranked bars instead of treemaps and plain-language advice on what's safe to remove.</p>

<p align="center">
  <a href="https://factoriato.com/heft/"><strong>Website</strong></a>
</p>

---

> ### ⬇️ [Download Heft for Mac](https://github.com/factoriato/heft-page/releases/latest/download/Heft.dmg)
> Free, for macOS 13 or later, Apple Silicon and Intel. Heft isn't notarized by Apple yet: the first time you open it, allow it in **System Settings › Privacy & Security › Open Anyway**. All versions are on the [Releases](https://github.com/factoriato/heft-page/releases) page. A Windows version will follow later.

---

<p align="center">
  <img src="assets/screens/explore.png" alt="Heft Explore view: a disk strip, ranked folder columns and a detail panel explaining that Xcode DerivedData is safe to remove" width="900">
</p>

## What Heft does

- **Ranked columns, not treemaps.** Every folder is listed from biggest to smallest, each with a proportional bar, in Finder-style columns you can read in seconds.
- **Plain-language insights.** Heft recognizes Xcode caches, old iPhone backups, simulators, `node_modules`, Docker data, installers left in Downloads and more. It labels each one *Safe to remove*, *Worth a look* or *Keep*, and explains why.
- **Largest files** across the whole disk, filtered by type, size and age.
- **Safe by design.** Nothing is deleted without your confirmation, everything goes to the Trash, and system folders are protected.
- **Fast and private.** A native Rust scanner (about 1.2 million files in ~10 seconds on Apple Silicon). Everything runs on your Mac and nothing is uploaded.

### Heft Pro

| | Free | Pro |
|---|:---:|:---:|
| Scan any drive or folder, Explore, Largest files | ✓ | ✓ |
| Insights with safety levels | ✓ | ✓ |
| Move to Trash (one item at a time) | ✓ | ✓ |
| **Cleanup Plan:** review, then clean up in one step | | ✓ |
| **Changes:** what grew since your last scan | | ✓ |
| Growth history per folder | | ✓ |
| Duplicate finder | | ✓ |
| One-click cleanup from insights, CSV/JSON export | | ✓ |
| **Price** | Free | **$5 one-time** |

Pro is a single one-time purchase: no subscription and no expiration, and all future updates are included. All Pro features run locally, with no account and no server.

## Screenshots

| Insights | Changes (Pro) |
|---|---|
| ![Insights](assets/screens/insights-crop.png) | ![Changes](assets/screens/changes-crop.png) |
| **Cleanup Plan (Pro)** | **Duplicates (Pro)** |
| ![Cleanup Plan](assets/screens/cleanup-crop.png) | ![Duplicates](assets/screens/duplicates-crop.png) |

## About this repository

This repository hosts Heft's public website, served at [factoriato.com/heft](https://factoriato.com/heft/) (the server's deploy script copies it into the factoriato.com site) and also published by GitHub Pages, whose copy redirects to factoriato.com. The Buy Heft Pro button uses the shared checkout scripts at `factoriato.com/buy/` (config and Paddle settings live in the factoriato repository). The app itself is developed in a separate repository; its releases (the DMG and the auto-update files) are published as [releases of this repository](https://github.com/factoriato/heft-page/releases) so they can be downloaded publicly.

© 2026 Monkiato. All rights reserved.
