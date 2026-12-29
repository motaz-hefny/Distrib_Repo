# MoTekLab MetaForge — Universal Distribution & Updates

[![Latest Release](https://img.shields.io/badge/release-v1.2.0-rose.svg)](https://github.com/motaz-hefny/Distrib_Repo/releases/tag/v1.2.0)
[![License: Proprietary](https://img.shields.io/badge/license-Freeware-blue.svg)](https://moteklab.com)
[![Platform: Linux](https://img.shields.io/badge/platform-Linux-orange.svg)](#installation-options)

**MoTekLab MetaForge** is a free, privacy-first, lightweight Linux-native media metadata tagger and library organizer built with **Tauri v2**, **Rust**, and **Svelte 5**. Inspired by tools like MetaX, it inspects, fetches, edits, embeds, and renames movies, TV series, and personal video archives completely locally—without mandatory account registrations, hardcoded developer keys, or cloud telemetry.

---

## What's New in v1.2.0 (incl. v1.1.0–v1.1.2)

- **Crash-Safe MP4 Nero `chpl` Chapter Writing (v1.2.0):** Writes chapters (100-ns ticks, max 255, UTF-8 safe) directly into `.mp4`, `.m4v`, and `.m4a` via the atomic `apply_moov_transform` engine while preserving `udta.meta`, `covr`, `mvhd`, `trak`, and `mvex`.
- **Fast Scene Detection with Live Progress, Cancel & Sensitivity Slider (v1.1.1–v1.2.0):** Fixed ffmpeg 5/6/7 `lavfi.scd.score`/`time` parsing, added `scale=320:-2,scdet=threshold=...` + `-an -sn -dn` for 5–15× faster scans, live progress bar + Cancel button, and a `Sens` slider (`4–35`, default `12`).
- **ChapterDB Plex Archive, Preview, Export & Cache Refresh (v1.1.0–v1.2.0):** Searches 85,554+ sets from `chapterdb.plex.tv`, previews chapter tables before applying, exports to `.xml` or OGM `.txt`, and adds **Preferences → Cache** stats + atomic **Refresh ChapterDB Archive**.
- **Native `.xml` File Picker & Drag-and-Drop (v1.1.1–v1.1.2):** Native `.xml` picker (`Import XML…`) plus OS drag-and-drop intercepted via `tauri://drag-drop` with auto-switch to the **Chapters** tab.
- **Security Hardening & Dependency Upgrades (v1.1.0):** Upgraded `quick-xml` (`0.43`) and transitive Rust crates (**0 security vulnerabilities** across 514 crates), patched critical `vite` RCE via `npm audit fix`, hardened IPC URL/path/image validation, updater allowlist, and `HelpViewer` markdown escaping.
- **Strict Movie vs. TV Isolation & Double-Confirmed Wipe All Metadata (v1.1.0):** Enforced strict Movie/TV filtering across all providers with UI badges; added invariant-compliant **Wipe All Metadata** with a 2-step confirmation dialog (350 ms Step 2 guard).
- **Bilingual About & Help Docs (v1.1.0–v1.2.0):** Added `English | العربية` toggle in `AboutDialog` and bilingual `chapters.md` Help guides.
- **Full Technical Write-Up:** [MoTekLab MetaForge v1.2.0 Release Guide](https://www.moteklab.com/blog/moteklab-metaforge-v1-2-0-security-chapters-release)

## Previous Highlights (v1.0.1 & v1.0.0)

- **1-Click In-App Updater from `Distrib_Repo` (v1.0.1):** Live download progress bar with package header verification and zero privilege escalation — AppImage builds atomically self-update in place with a 1-click Restart button, while `.deb`/`.rpm` installs download and open directly in your native software installer (Discover / GNOME Software / GDebi), with multi-app `Distrib_Repo` release filtering.
- **crash-safe, instant MP4 tagging engine (v1.0.0):** Completely replaced legacy in-place MP4 writes with a multi-strategy engine (`unchanged`, bounded `patch`, two-stage crash-safe `eof_relocate`, and verified `rewrite`). Tags a 1.09 GB movie over SMB3 in **446 ms** (55x faster, zero `mdat` bytes copied or shifted) and local TV episodes in **16–25 ms**, backed by kernel `statfs().f_type` network filesystem detection, `fsync()` + fresh-FD verification, and `$XDG_STATE_HOME/moteklab_metaforge/writes.jsonl` audit journaling.
- **Multi-Source TV Episode Enrichment & In-Memory Poster Cache (v1.0.0):** Automatic TMDB episode fallback (`EPISODE_CACHE`) when TVmaze lacks episode summaries/stills, plus a bounded `POSTER_CACHE` so multi-episode batches download the show poster once over HTTP instead of once per episode.
- **MKV Network Durability & UI Responsiveness (v1.0.0):** Post-write `sync_all()` + size verification for `mkvpropedit` (~60 ms on SMB/CIFS/NFS), single-pass `ffprobe` JSON inspection, and removal of background settings polling.

## Previous Highlights (v0.10.x)

- **In-App Release Update Center & Startup Notification (v0.10.2):** Built-in background update check on launch that highlights the **About** button with a notification dot whenever a newer release is published, plus a manual **Check for Updates** button with live status, direct release notes link, and a 1-click copy button for `sudo apt update && sudo apt upgrade`.
- **Fuzzy Typo Tolerance & Punctuation Invariance (v0.10.1):** Bounded Damerau-Levenshtein fuzzy matching and alphanumeric token normalization automatically bridge minor typos, missing apostrophes, hyphens, and dotted acronyms (e.g., `Greys Anatomy` matches `Grey's Anatomy`, `Spiderman` matches `Spider-Man`, `Agents of SHIELD` matches `Marvel's Agents of S.H.I.E.L.D.`), while keeping short words strict to prevent false matches.
- **Two-Tier TV Series Year Matching (v0.10.1):** Intelligently distinguishes between reboots sharing a name (strictly filtering *Dark Matter 2024* from *Dark Matter 2015* when a premiere year matches `target ± 1`) and long-running series (preserving *Grey's Anatomy 2005* even when an episode file is dated `2026`).
- **OMDb Apostrophe Fallback & Wikipedia Latency Cut (v0.10.1):** Automatic possessive retry for OMDb queries missing apostrophes, and Arabic Wikipedia queries are skipped on non-Arabic searches to cut latency and avoid rate limits.

## Core Highlights from v0.10.0

- **Instant In-Place Atomic MP4 Tagging:** Native `mp4ameta` in-place atomic atom writing for `.mp4` and `.m4v` files—tag multi-gigabyte videos in milliseconds without remuxing or copying the entire file on disk.
- **Media Server `.nfo` XML Exporter (Kodi / Jellyfin / Emby):** Standards-compliant `<movie>` and `<episodedetails>` XML `.nfo` generation with full cast, crew, studios, genres, plots, and unique ID cross-references (`imdb`, `tmdb`, `tvdb`), on-demand or automatically on write.
- **Concurrent Multi-Source Search Engine:** Parallel query execution via `futures::future::join_all`, reducing multi-provider search latency by ~85%.
- **Enhanced TV Filename & Folder Parser:** Automatically extracts show title, release year, season, and episode from complex filenames and parent folder names (e.g., `Arcane (2021)/...`).
- **Strict Movie vs. TV Isolation:** Prevents TV series results from polluting movie searches and vice-versa across Wikipedia, Wikidata, and TMDB.
- **Chapter Management & Interval Generator:** Read, edit, import (XML/sidecar), fetch from Apple Chapters & ChapterDB, detect scenes, or auto-generate evenly spaced "Every X min" chapters.
- **Batch Queue & Smart File Renaming:** Multi-select queue with per-file Movie/TV badges, batch rename overrides (`AUTO`, `ON`, `OFF`), and customizable naming templates.
- **Title Localization & Full Arabic / RTL Support:** Toggle between English and Original Title as the primary tag, with `<bdi>` bidirectional text isolation and a dual-language (English / Arabic) built-in help viewer.
- **Hot-Reload API Keys & Local Keychain Security:** Zero hardcoded developer keys; optional user keys reload instantaneously without restarting the app.

---

## Installation Options

### 1. APT Repository (Recommended — Debian / Ubuntu / Linux Mint / Pop!_OS)

Add the official MoTekLab distribution repository for seamless installation and automatic updates:

```bash
echo "deb [trusted=yes] https://motaz-hefny.github.io/Distrib_Repo/debian stable main" | sudo tee /etc/apt/sources.list.d/moteklab-metaforge.list
sudo apt update
sudo apt install moteklab-metaforge
```

To upgrade whenever a new version is released:

```bash
sudo apt update && sudo apt upgrade moteklab-metaforge
```

### 2. Standalone Package Downloads

All binaries are published directly on the [MoTekLab Releases Page](https://github.com/motaz-hefny/Distrib_Repo/releases/tag/v1.0.1):

| Package Format | Target Operating System | Installation Command |
|---|---|---|
| **`.deb`** | Ubuntu / Debian / Mint (amd64) | `sudo dpkg -i moteklab_metaforge_1.0.1_amd64.deb` |
| **`.rpm`** | Fedora / RHEL / openSUSE (x86_64) | `sudo rpm -i moteklab_metaforge-1.0.1-1.x86_64.rpm` |
| **`.AppImage`** | Universal Linux (x86_64) | `chmod +x moteklab_metaforge_1.0.1_amd64.AppImage && ./moteklab_metaforge_1.0.1_amd64.AppImage` |

---

## Metadata Engines Supported

MetaForge provides keyless out-of-the-box querying without requiring any user registration:
- **Wikidata & Wikipedia REST API** (Keyless, global & multilingual)
- **TVmaze** (Keyless TV show and episode-level metadata)
- **Elcinema.com** (Keyless Arabic cinema & TV series engine)
- **Apple TV / iTunes** (Keyless catalog & high-resolution artwork)
- **TheMovieDB (TMDB)** (Optional user API key)
- **TheTVDB (TVDB v4)** (Optional user API key)
- **OMDb / IMDb** (Optional user API key)
- **Apple Chapters & ChapterDB** (Automated chapter mark lookups)

---

## Quick Links

- [Distribution Hub Main Index](../README.md)
- [Download Latest Binaries (v1.0.1)](https://github.com/motaz-hefny/Distrib_Repo/releases/tag/v1.0.1)
- [v1.0 Release Guide (MoTekLab Blog)](https://www.moteklab.com/blog/moteklab-metaforge-crash-safe-mp4-engine)
- [Official Website & Guides (MoTekLab)](https://www.moteklab.com)
- [MetaForge Download Portal](https://www.moteklab.com/download/metaforge)
