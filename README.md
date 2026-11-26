# Turkey Amateur Radio Repeaters

A static, open-source repeater database for Turkey — searchable, filterable, and exportable.  
Live site: **https://repeaters.aprsagent.com/**

---

## Features

- Live search and filter by band, city, status — filters are shareable via URL (`?band=VHF&city=İzmir&tab=map`)
- Interactive map (Leaflet, lazy-loaded on first use)
- "Nearest" button: sorts repeaters by distance from your location
- EN / TR language toggle; light theme by default, dark one click away and remembered - the
  system setting is not followed, as on every aprsagent.com site
- CSV export (filtered or full)
- Client-side RepeaterBook CSV import (session only)
- Installable PWA — works fully offline (service worker caches app + data)
- Manually maintained database; a GitHub Action rebuilds the published payload on demand
- No login required, no backend, hosted free on GitHub Pages
- Part of the [aprsagent.com](https://aprsagent.com/#tools) tool family: shared look from
  `docs/assets/family.css`, a copy of the family standard at 1.0 with 1.1's `.legal` fix; the
  1.3 theme button sits in the page's own style. Change the standard first, then copy it here,
  instead of editing the copy in place

---

## Data Sources

The database was originally aggregated from several Turkish amateur radio sources. Automated
scraping has since been removed and **the database is now maintained by hand** - corrections and
additions live in `data/overrides.json` and are applied on every rebuild.
[RepeaterBook](https://www.repeaterbook.com/row_repeaters/index2.php?state_id=TR) CSV can be
imported manually for corrections and additions.

The `source` and `last_seen` fields on each record reflect where an entry originally came from
and when it was last confirmed; they are not refreshed automatically.

---

## Quick Start

### 1. Install dependencies

```bash
pip install -r scripts/requirements.txt
```

### 2. Rebuild repeater data

```bash
python scripts/scrape.py
```

This writes `docs/data/repeaters.json` and the compact `docs/data/repeaters.min.json`
the site actually loads (regenerate it alone with `python scripts/build_compact.py`).
Serve `docs/` locally (e.g. `python -m http.server --directory docs`) to view.

>  `.github/workflows/update-data.yml` performs the same rebuild on GitHub, but it is
> **manual-only** (`workflow_dispatch`) - there is no schedule. Nothing updates on its own.

### 3. (Optional) Import a RepeaterBook CSV

Download CSV from RepeaterBook → Turkey filter, then:

```bash
python scripts/merge_repeaterbook.py path/to/export.csv
```

Then re-run `scrape.py` to rebuild the JSON.

### 4. Deploy

```bash
git add docs/data/repeaters.json docs/data/repeaters.min.json
git commit -m "Update repeater data YYYY-MM-DD"
git push
```

GitHub Pages serves the `docs/` folder automatically.

---

## Repository Structure

```
turkey-repeaters/
├── docs/                  # GitHub Pages root
│   ├── index.html         # Website
│   ├── assets/family.css  # aprsagent.com family look (a copy, see above)
│   └── data/
│       ├── repeaters.json     # Generated data file (commit after update)
│       └── repeaters.min.json # Compact copy the site loads
├── scripts/
│   ├── scrape.py          # Rebuild repeaters.json and apply data/overrides.json
│   ├── merge_repeaterbook.py  # Import RepeaterBook CSV into overrides
│   └── requirements.txt
├── data/
│   └── overrides.json     # Manual corrections & RepeaterBook imports
├── CHANGELOG.md
└── README.md
```

---

## Repeater JSON Schema

Each record in `repeaters.json` contains:

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique ID (`AT_`, `AK_`, `RB_` prefix = source) |
| `callsign` | string | Amateur callsign |
| `city` | string | Province / city |
| `district` | string\|null | District (ilçe) |
| `location` | string | Site name |
| `frequency` | float | TX frequency (MHz) |
| `offset` | float | Offset in MHz (−0.600 VHF, −7.600 UHF) |
| `tone` | float\|null | CTCSS tone (Hz) |
| `band` | string | VHF / UHF / APRS / ECHO |
| `mode` | string | FM / DMR / C4FM / D-STAR / NXDN |
| `status` | bool | true = On-Air |
| `licensed` | bool\|null | Licensed repeater |
| `power_w` | int\|null | Power (Watts) |
| `altitude_m` | int\|null | Altitude (metres) |
| `lat` / `lon` | float\|null | GPS coordinates |
| `ta_region` | string | TA0–TA9 region code |
| `source` | string | Origin website |
| `last_seen` | string | Date of last scrape |

---

## Export Formats

All formats are available via the Export Wizard on the site:

- **Generic CSV** — spreadsheet-compatible; UTF-8 with BOM, so Excel shows Turkish letters
- **CHIRP CSV** — import into CHIRP software
- **Anytone CPS CSV** — Anytone D890UV channel list

CHIRP and Anytone channels are analog FM, so DMR / NXDN / D-STAR-only and cross-band
repeaters are left out of those two, and the wizard says how many. C4FM repeaters stay:
they usually pass analog FM too.
- **GPX** — GPS waypoints (exact or approximate coords)
- **KML** — Google Earth / Maps layer

---

## Trademarks and disclaimer

Brand, product, organisation and company names in this project are trademarks or registered
trademarks of their respective owners and are used only for identification.

APRS® is a registered trademark of APRS Software and Bob Bruninga, WB4APR (SK), who created APRS
and gave the hobby the protocol. RepeaterBook, EchoLink, CHIRP, AnyTone, Google Earth,
OpenStreetMap and other names may also be trademarks or registered trademarks of their owners.
This project is not affiliated with, endorsed, approved or sponsored by any organisation or
manufacturer named.

- Information is compiled from Turkish amateur radio sources, RepeaterBook and volunteer reports.
  Transcription errors are possible and sources may change without notice; check the primary
  source before relying on it.
- Repeater details (frequency, offset, tone, status) change and rely on volunteer reports; confirm
  with the local club or repeater keeper before transmitting. Staying within your licence and the
  band plan is your responsibility.
- External links lead to third-party sites; this project is not responsible for their content.
- Information is provided "as is", without any warranty of accuracy, completeness or fitness for a
  particular purpose, and no liability is accepted for any damage arising from its use.

The same text is on the site under **About → Trademarks / Disclaimer** (`#legal`), in English and
Turkish.

---

## License

Code: MIT. Data: for personal use only. Neither licence grants any rights in the trademarks
named above.
