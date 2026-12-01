# Bharat Darshan — Tourism Explorer

**Poore India (28 states + 7 union territories)** ke curated tourist places ki static website.
Koi runtime API nahi — data build time par JSON mein generate hota hai. State registry:
`scripts/india.py` (single source of truth).

State/UT list ka single source of truth `scripts/india.py` hai — 28 states + 7 UTs
ke slug, bbox, center, ISO code aur Nominatim aliases isi file me hain. Naye seed
files `python scripts/seed_all_india.py` se banaye jaate hain (maujood files overwrite nahi hoti).

> **Note:** build/refresh scripts (`scripts/`), `refresh_tourism.bat` aur
> `.github/workflows/` repo root me hain. Yeh `tourism/` folder standalone
> website hai — ise akela bhi host kar sakte hain.

```
tourism/
├── index.html          # main app (filters, tags, search, map, modal, 35 state/UT)
├── explore.html        # state → district → category directory (generated)
├── states/             # 35 static, SEO-friendly state guide pages (generated)
├── photos/             # locally cropped photos (watermark hata kar, hashed names)
├── plan.html           # India trip planning guide
├── coverage.html       # auto coverage report + heatmap
├── credits.html        # attribution + licenses (zaroori!)
├── manifest.webmanifest / sw.js / icon.svg   # PWA + offline support
├── css/style.css
├── js/app.js / js/pwa.js
└── data/
    ├── index.json      # 35 states/UTs + counts + districts
    ├── manifest.json   # last updated, counts, checksums
    ├── changelog.json  # kya add/remove/update hua
    ├── coverage.json   # coverage audit summary (coverage.html ke liye)
    ├── rajasthan.json
    ├── ...
    └── puducherry.json # har state/UT ka apna JSON
```

## Local run

`file://` se JSON load nahi hota (browser security). Server chalao:

```bash
# repo root se
python -m http.server 8080 --bind 127.0.0.1
# phir kholo: http://127.0.0.1:8080/tourism/
```

Windows par repo root ka `refresh_tourism.bat` data refresh ke liye hai; website chalane ke liye
upar wala `python -m http.server` command use karo. Standalone Desktop copy ke liye
`C:\Users\vn\OneDrive\Desktop\quick-wizard\tourism` kholo.

## Photo watermark removal (free)

Build time par `scripts/photo_privacy.py` har photo ke Commons credit se photographer ka naam
OCR (Tesseract — open source, no API key) se dhoondhta hai. Naam milte hi us text ka hissa
crop (edge watermark) ya blur (beech ka text) karke local copy `tourism/photos/` me save hoti
hai. Credit + CC license link UI aur JSON me waisa hi rahta hai. Ek baar process hone ke baad
`scripts/photo_ocr_cache.json` se dobara download/OCR nahi hota.

## Auto refresh (naye places + data update)

```bash
python scripts/refresh.py                    # discover + build + validate + audit + publish
python scripts/refresh.py --no-discover      # sirf rebuild (data refresh)
python scripts/refresh.py --offline          # cache se, network nahi
python scripts/refresh.py --sync-desktop     # Desktop copy bhi update
python scripts/refresh.py --per-state 6      # har state me max 6 naye places
python scripts/refresh.py --discover-limit 5 # max naye places (total)
python scripts/refresh.py --no-audit         # coverage step skip
python scripts/refresh.py --pr               # direct commit ke jagah PR banayein
python scripts/refresh.py --gaps             # khaali districts me targeted discovery (sab states)
python scripts/refresh.py --gaps --gap-rotate 6  # roz 6 states (default CI setup)
python scripts/discover_gaps.py --per-state 2 --write --rotate 6   # sirf gap discovery
```

`refresh.py` kya karta hai:

1. **discover** — multi-source discovery (`scripts/discover.py`), 4 layers:
   - **category** — Wikipedia categories (`scripts/discover_sources.json`)
   - **sparql** — Wikidata SPARQL: state bbox me temple/fort/lake/waterfall/cave/museum/
     palace/stepwell etc. (P31 type whitelist)
   - **geo** — Wikipedia geosearch: har existing place + district HQ ke 10 km andar
   - **osm** — OSM Overpass (`--osm`, optional; public API kabhi-kabhi 502 deta hai)

   Har candidate gates se guzarta hai: coordinates → state bbox → Nominatim state
   verification → district (hint → Nominatim → Wikidata P131 → infobox → nearest 15 km)
   → reusable Commons photo license. Same jagah ke 700 m andar alag naam wale candidates
   duplicate nahi hote — woh parent place ke **sub-spot** ban jaate hain
   (`scripts/seed/merged.json`, modal me "Aas-paas ke spots").
1b. **gap discovery** (`--gaps`, CI me default on) — `scripts/discover_gaps.py`: coverage
   audit ke `missingDistricts` me se sirf un district HQ ke 10 km andar dhoondhta hai.
   Final district bhi khaali district hona chahiye — galat district assign hone se bachao.
   `--rotate 6` har din 6 naye states chunta hai (`scripts/gaps-progress.json`), to poora
   India ~6 din me cycle ho jata hai aur roz network load bhi control me rehta hai.
2. **build** — `scripts/build_dataset.py` (enrich + license pass). Har place ke liye
   6 nearest places ka `nearby` graph (60 km tak) bhi banta hai, jo modal me clickable
   dikhta hai.
3. **validate** — `build_dataset.py --check`; fail ho to pichhla data wapas
   (`scripts/cache/last_good`)
4. **safety gate** — agar places 5% se zyada kam ho jayein to publish nahi hota
5. **audit** — `scripts/coverage_audit.py`: districts (Wikipedia reference list),
   category × district matrix, grid cells, aur review-queue ke notable gaps.
   Output: `scripts/coverage-report.json`, `scripts/coverage-report.md`,
   `tourism/data/coverage.json` (site par `coverage.html`).
6. **license recheck** — `scripts/license_recheck.py`; kisi photo ki license ab reusable na ho to `scripts/license-issues.json` me warning (publish block nahi karta)
7. **pages** — `tourism/explore.html` + `tourism/states/<slug>.html` (35 SEO state guides)
8. **manifest** — `tourism/data/manifest.json` (counts, checksums, last change)
9. **changelog** — `tourism/data/changelog.json` (kya add/remove/update hua)
10. optional **Desktop sync**

Naya place site par `Naya` badge ke saath aata hai (90 din tak) aur detail modal
me `Auto-discovered` ka note hota hai.

## Aur features (crowd nahi, andar chhupe)

| Feature | Kahan hai | Kaam |
|---|---|---|
| **State guide pages** | `explore.html` me har state ke paas "State guide →" | 35 static SEO pages, apna URL, must-visit list |
| **Multi-photo gallery** | place modal me photo strip | Wikipedia article ki 3 tak extra CC-license photos; thumb click se hero badalta hai |
| **Local names** | modal + search | Wikidata labels se हिंदी/तमिल/तेलुगु/बंग्ला jaise naam; search me bhi kaam karte hain |
| **Smart tags** | toolbar me "🎯 Tags se filter" | UNESCO, Heritage, Wildlife safari, Trekking, Family friendly, Monsoon, Free entry, Photogenic, Naya |
| **Coverage heatmap** | `coverage.html` | 0.5° grid par circles — kahan data kam hai |
| **Official links + issue report** | modal me "Official links & madad" | Wikidata, OSM, Commons, Incredible India aur prefilled GitHub issue |
| **PWA / offline** | browser install prompt | ek baar visit kiye hue state offline bhi chalte hain; install link footer me tabhi dikhta hai |
| **PR mode** | `refresh.py --pr` | seedDirect commit ke jagah PR; review ke baad merge |
| **Gap discovery** | `refresh.py --gaps` | khaali districts ke HQ ke paas targeted search; coverage % badhana |

Sab advanced controls `<details>` ya modal ke andar hain — main grid par koi naya clutter nahi.

### Photo nahi mili? Review queue

Jis candidate ke paas Wikipedia/Wikidata entry hai lekin reusable Commons photo
nahi milti (ya district confirm nahi hota), woh publish nahi hota —
`scripts/seed/review-queue.json` me chala jata hai. Wahan se manually verify karke
seed me add kar sakte hain. Coverage page inhi gaps ko "review queue" ke roop me
dikhata hai. Accepted hone par entry queue se khud hat jaati hai.

### Kab-kab chalayein

| Tarika | Command |
|---|---|
| Manual (one-click) | `refresh_tourism.bat` (repo root) |
| Weekly (Windows) | `powershell -ExecutionPolicy Bypass -File scripts\install_schedule.ps1` |
| GitHub Actions | `.github/workflows/tourism-refresh.yml` (har din 02:30 UTC / 08:00 IST, gap discovery default on, manual dispatch bhi) |

Action/manual run ke baad commit hone par static host (Cloudflare Pages) site
khud rebuild kar deta hai. Koi runtime API call nahi — build time par JSON.

### Kisi place ko dobara auto-add hone se rokna

Uski slug `scripts/seed/ignored.json` me daal do:

```json
{ "rajasthan": ["some-place-slug"] }
```

## Data build (manual)

```bash
python scripts/build_dataset.py                 # poora India (28 states + 7 UTs)
python scripts/build_dataset.py --state rajasthan
python scripts/build_dataset.py --offline       # cache se (network nahi)
python scripts/build_dataset.py --check         # validation report
```

Pipeline:

1. `scripts/seed/*.json` — curated + auto-discovered entries
2. Wikipedia API — coordinates, photo, article link
3. Wikidata — fallback coordinates / image
4. Photon (OSM) / Nominatim — final coordinate fallback
5. Wikimedia Commons — fallback photo + license
6. Validation — bbox check, duplicates, missing fields
7. **License pass** — har photo (aur extra gallery photos) ka license verify; non-free/unknown photos hide
8. **Enrichments** — Wikidata labels se `localNames`, category/article se `tags`,
   official/community `links`, aur article ki additional Commons photos `gallery` me

## Discovery + coverage (manual)

```bash
python scripts/discover.py                      # report only (dry-run)
python scripts/discover.py --write              # seed/merge/review files update
python scripts/discover.py --state chhattisgarh --per-state 6
python scripts/discover.py --sources category,sparql,geo
python scripts/discover.py --osm                # OSM Overpass bhi (optional)

python scripts/coverage_audit.py                # coverage report
python scripts/coverage_audit.py --state rajasthan --offline
```

Discovery output:

| File | Kaam |
|---|---|
| `scripts/seed/<state>.json` | publish hone wale naye places |
| `scripts/seed/merged.json` | ek hi destination ke andar ke chhote spots (parent ke `nearbySpots`) |
| `scripts/seed/review-queue.json` | photo/license/district missing — manual review |
| `scripts/discovery-report.json` | har run ka accepted/rejected/merged detail |

Overpass public servers busy ho sakte hain (502) — isliye `--osm` optional hai;
default discovery Wikidata + Wikipedia se chalti hai.

## Licenses

| Source | License | Requirement |
|---|---|---|
| OpenStreetMap (coordinates, basemap) | ODbL 1.0 | "© OpenStreetMap contributors" + share-alike |
| Wikipedia | CC BY-SA 4.0 | attribution + license link |
| Wikidata | CC0 1.0 | none |
| Wikimedia Commons photos | CC BY / CC BY-SA / CC0 / PD | author + license + file link (detail modal me) |
| Leaflet | BSD-2-Clause | license notice |
| markercluster | MIT | license notice |
| Fonts (Google Fonts) | SIL OFL | license notice |

Har photo ka credit + license place detail modal mein dikhta hai. Website par sirf
reusable-license photos rakhi jaati hain. Full details: `tourism/credits.html`.

## Add a place

`scripts/seed/<state>.json` mein entry add karo:

```json
{
  "name": "Place name",
  "wiki": "Exact Wikipedia title",
  "district": "District",
  "category": "Fort",
  "desc": "2-3 line Hinglish description…",
  "best": "Oct–Mar",
  "highlights": ["Point 1", "Point 2", "Point 3"]
}
```

Agar Wikipedia/Wikidata par coordinates na milen, toh `lat` aur `lon` manually daal do —
seed ki value ko highest priority milti hai.

Phir `python scripts/build_dataset.py --state <slug>` chalao.
