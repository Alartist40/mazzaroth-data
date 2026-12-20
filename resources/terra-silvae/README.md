# Terra Silvae — Regional Plant Identification Pack

Offline, JSON-first reference pack for identifying common plants in four
regions: **North America (US)**, **Europe**, **Japan**, and the **Levant**
(Cyprus, Israel, Jordan, Lebanon, Palestine, Syria). Built 2026-12-17.

- **305 species** (80 selected per region, deduplicated globally by accepted
  GBIF species key; 15 species occur in more than one region)
- **846 local photos** (97 MB), resized to fit within 1100×1100 JPEG
- **100 MB total** on disk
- No network access needed at runtime

## Files

```
terra-silvae/
├── index.json          # region lists, counts, sources, licenses, selection rules
├── plants.json         # 305 full plant records
├── images/
│   └── <species-id>/   # 1.jpg … 3.jpg (JPEG, max side 1100 px)
├── ATTRIBUTION.md      # per-image attribution, author, license and source URL
└── README.md
```

`species-id` is a lowercase slug of the scientific name (e.g.
`acer-negundo`, `achillea-millefolium`). Image paths in `plants.json` are
relative to this folder (`images/<species-id>/<n>.jpg`).

## Region coverage

| Region id | Area | Species |
| --- | --- | ---: |
| `north-america` | United States (`country=US`) | 80 |
| `europe` | Europe (`continent=EUROPE`) | 80 |
| `japan` | Japan (`country=JP`) | 80 |
| `levant` | Levant bounding polygon | 80 |

Species were chosen as the most frequently recorded GBIF Plantae species
(accepted `rank=SPECIES`) for each region, capped at 80 per region and
deduplicated by accepted GBIF key. Marine families (Zosteraceae,
Cymodoceaceae, Posidoniaceae, Hydrocharitaceae, Ruppiaceae, Zannichelliaceae,
Potamogetonaceae, Alismataceae, Butomaceae, Juncaginaceae, Scheuchzeriaceae,
Aponogetonaceae) were excluded. Occurrence counts are GBIF record counts, not
a measure of local abundance.

## `plants.json` record

Top level: `{"collection": "Terra Silvae", "retrieved": "2026-12-17",
"species_count": 305, "plants": [...]}`. Each record has:

| Field | Description |
| --- | --- |
| `id` | stable slug (`acer-negundo`) |
| `gbif_key` | accepted GBIF species key |
| `scientific_name`, `canonical_name`, `authorship`, `genus`, `family`, `rank` | taxonomy from GBIF |
| `common_names` | English/common names merged from iNaturalist, PFAF, USDA PLANTS (deduplicated, case-insensitive) |
| `regions` | region id → GBIF occurrence count in that region |
| `gbif_url` | GBIF species page |
| `wikipedia` | `{title, url, extract, original_image}` English Wikipedia intro extract |
| `description` | plain-text intro extract (`null` if no Wikipedia page) |
| `native_range` | `{wcwp_countries: [...], itis_regions: [...]}` — WCVP native countries exposed through GBIF distributions (introduced/invasive/naturalized entries excluded; continent-level placeholders omitted), plus ITIS regions |
| `usda` | USDA PLANTS symbol, synonym symbol, scientific name with author, common name, family (when matched by genus+species) |
| `pfaf` | Plants For A Future fields: common names, family, author, USDA hardiness, known hazards, habitats, range, edibility/medicinal/other-use ratings (0–5), summary, physical characteristics, synonyms, edible/medicinal/other/special uses, cultivation, propagation, other names, native range text, weed potential, conservation status |
| `inat` | iNaturalist taxon id, preferred common name, observation total and the selected photos (id, license, attribution, source/observation URLs) |
| `images` | array of `{path, license, attribution, source, observation_url, photo_id, bytes}` — only photos actually downloaded |
| `licenses` | source/license summary for data, text and images in this record |

`null` values mean the source had no entry for that species (or the name did
not match); do not treat them as errors.

## Sources and licenses

| Source | Used for | License / terms |
| --- | --- | --- |
| [GBIF](https://www.gbif.org/) | species selection (occurrence facets), taxonomy, WCVP native-range distributions | CC BY 4.0; WCVP CC BY 3.0 |
| [iNaturalist](https://www.inaturalist.org/) | research-grade observation photos | per photo: **CC0, CC BY, or CC BY-SA only**; attribution kept per image |
| [Wikipedia (English)](https://en.wikipedia.org/) | intro description extract | CC BY-SA 4.0 |
| [Plants For A Future (PFAF)](https://pfaf.org/) | edible/medicinal/other-use ratings, hazards, habitats, cultivation | CC BY-NC-SA 3.0 — **non-commercial**; attribution required |
| [USDA PLANTS](https://plants.usda.gov/) | symbol, common name, family from `plantlst.txt` | Public domain (US Government work) |

Image licenses in this build: 606 CC BY, 131 CC0, 109 CC BY-SA (846 total).
Every photo is attributed in `ATTRIBUTION.md` with its iNaturalist photo URL
and photographer credit.

## Regenerating

Script: `../tools/terra_silvae_fetch.py` (Python 3, stdlib + `beautifulsoup4`
+ `Pillow`). Raw HTTP responses and species lookups are cached under
`/tmp/opencode/ts_cache` (override with `TS_CACHE`). The build is resumable and
skips already-downloaded images.

```bash
cd /home/xander/Documents/portfolio/documentation/data
python3 tools/terra_silvae_fetch.py --select-only   # print selected species
python3 tools/terra_silvae_fetch.py                 # full build
python3 tools/terra_silvae_fetch.py --limit 10      # small smoke test
```

Photo selection and retries: for each iNaturalist species taxon, observations
are queried with `quality_grade=research` and
`photo_license=cc0,cc-by,cc-by-sa`; up to 3 photos are kept per species.
Images are downloaded from iNaturalist/S3 (large → medium → original
fallback), resized with Pillow, and saved as progressive JPEG. The source
network intermittently stalls large S3 transfers; a short timeout + retries
reduces failures. In this run 291 species had 3 qualifying photos and 2 had 2;
31 individual photo downloads failed (29 species lost one, 1 lost two). Result:
261 species with 3 photos, 31 with 2, 1 with 1, and 12 with none. The pack is
still fully offline and usable; rerun the script to retry missing images into
existing records.

## Current coverage

| Field | Species with data (of 305) |
| --- | ---: |
| Wikipedia intro | 268 |
| PFAF record | 190 |
| USDA PLANTS match | 217 |
| iNaturalist taxon / photos | 299 / 293 |
| WCVP native-range countries | 285 |
| At least 1 local image | 293 |
| 3 local images | 261 |

## Using in Mazzaroth

- Load `index.json` to populate the four region lists and counts, and
  `plants.json` for detail/search.
- Show `common_names`, `scientific_name`, `family`, `description`, and the
  `images` gallery. Render `images` paths relative to `terra-silvae/`.
- When showing PFAF edibility/medicinal ratings, include the PFAF attribution
  and a **not-medical-advice** warning; PFAF content is non-commercial
  (CC BY-NC-SA 3.0). Display `pfaf.known_hazards` prominently when present.
- Suggested search keys: common name, scientific/canonical name, family, region,
  and USDA symbol.
- `ui/src/workspaces/BotanyWorkspace.tsx` currently has a hard-coded 14-entry
  list and a Spanish `TODO`; this pack is intended to replace those entries
  with the JSON-driven catalog (see `../DATA_ORGANIZATION.md` and
  `../MAZZAROTH_DATA_AUDIT.md`).

## Caveats

- Occurrence-based regional lists are biased toward easily observed/
  charismatic species and survey effort; they are not a flora checklist.
- PFAF/USDA names are matched by scientific name against current GBIF
  accepted names; synonyms and missing pages are reported as `null`.
- iNaturalist names can lag botanical synonyms, so 6 species have no resolved
  iNaturalist taxon and 12 have no photo after license/research-grade filters.
- This pack is for reference/education; always confirm identification and
  edibility with local expertise before use.
