# Mazzaroth Data — Sovereign Open-Licensed Knowledge Packs

Versioned, provenance-verified JSON corpora, structured indexes, and release pack manifests for **[mazzaroth-launcher](https://github.com/Alartist40/mazzaroth-launcher)** and **[mazzaroth-apps](https://github.com/Alartist40/mazzaroth-apps)**.

> **Zero personal-use-only files are stored in this repository.** Every document carries mandatory provenance (`source`, `publisher`, `license`, `retrieved_date`).

## What Lives in Git (Always Light & Cloneable)
- `content/` — Redistributable `ContentDocument` JSON corpora (`egw`, `egw-devotionals`, `egw-commentaries`, `pathfinder-multilang`, `offgrid`, `gutenberg`, `wikipedia`, `armandoh`, `pd-demo`, `ja`).
- `resources/catalogs/` — Structured JSON catalogs (Strong's lexicon, devotional/commentary indexes, astronomy catalogs).
- `resources/terra-silvae/` — `plants.json` & `index.json` (305 species) + attribution.
- `resources/offgrid/` — Dr. Duke's CC0 herbal tables, KampoDB (298 formulas / 180 crude drugs / 3,002 compounds), Japan flora checklists & MOE 5th Red List JSON.
- `resources/hymnals/index.json` & `resources/gcyouth/{english,spanish}/index.json` — Complete pack indexes.
- `docs/` — Canonical schema, sourcing, licensing, and FAQ registers.

## Heavy Binary Packs (Attach to GitHub Releases — up to 2 GB/file)
Do **not** commit files > 100 MB into git history. Upload these as tagged Release assets on **this single repo** (no need for multiple data repos!):

| Asset Pack | Size | Destination in Mazzaroth |
| --- | --- | --- |
| `mazzaroth.db` | `777 MB` | `data/mazzaroth.db` |
| `world.pmtiles` | `3.2 MB` | `maps/world.pmtiles` |
| `japan.pmtiles` | `1.6 GB` | `maps/japan.pmtiles` |
| `egw-pdfs.tar.gz` | `124 MB` | `resources/pdf/` (122 EGW PDFs) |
| `terra-silvae-images.tar.gz` | `97 MB` | `resources/terra-silvae/images/` (846 photos) |
| `hymnals.tar.gz` | `440 MB` | `resources/hymnals/` (10 hymnals + sheet PDFs) |
| `gcyouth-english.tar.gz` | `877 MB` | `resources/gcyouth/english/` (97 PDFs) |
| `gcyouth-spanish.tar.gz` | `363 MB` | `resources/gcyouth/spanish/` (54 PDFs) |
