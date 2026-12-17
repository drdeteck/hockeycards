# GitHub Copilot Instructions — Hockey Cards Collection

This is a static single-page web application for browsing and tracking a personal hockey card collection. There is **no backend, no build step, and no package manager**. All code runs in the browser.

---

## Technology Stack

- **UI Framework:** [Knockout.js](https://knockoutjs.com/) 3.5.0 — MVVM data-binding for all dynamic UI
- **CSS Framework:** Bootstrap 4.4.1 — responsive grid and base styles
- **Utilities:** jQuery 3.4.1, Underscore.js 1.8.3
- **Routing:** Hash-based URL routing (e.g. `#McD91-92`, `#McD91-92/Mc-1`)
- **Data storage:** Plain JSON files loaded via `fetch()` in `app.js` — no database, no API
- **Hosting:** GitHub Pages (static files only, Jekyll disabled via `.nojekyll`)
- **JavaScript style:** ES5, no modules, no transpiler, no bundler

All dependencies are loaded from CDN. There is no `package.json` or `node_modules`.

## Import workflow

- Do not run `scripts/validate-ml66-ids.ps1` during card imports or data edits unless the user asks; it is the user's manual validation tool, not part of the import workflow.
- Import work should be done by directly editing the relevant JSON data file, then performing a simple JSON parse check only if needed.

---

## File & Folder Paths

### Data Files (`/data/`)

Each dataset is a JSON file loaded at runtime from `app.js`:

| File | Root Shape | Contents |
|------|-----------|----------|
| `data/mcdonalds-data.json` | set map (`{ [set_key]: Set }`) | McDonald's sets 1991–92 through 1998–99 (~325 cards) |
| `data/mario-lemieux-data-1985-86-to-1999-00.json` | metadata + `sets` object | Mario Lemieux cards from 1985–86 through 1999–00 |
| `data/mario-lemieux-data-2000-01-to-2009-10.json` | metadata + `sets` object | Mario Lemieux cards from 2000–01 through 2009–10 |
| `data/mario-lemieux-data-2010-11-to-present.json` | metadata + `sets` object | Mario Lemieux cards from 2010–11 to present |
| `data/mario-lemieux-data-stickers.json` | metadata + `sets` object | Mario Lemieux sticker cards (all years) |
| `data/mario-lemieux-data-chase.json` | metadata + `sets` object | Mario Lemieux cards not yet owned or confirmed (Chase list) |
| `data/96-97-cc-data.json` | set map (`{ [set_key]: Set }`) | 1996–97 Upper Deck Collector's Choice (412 cards) |
| `data/single-cards.json` | set map (`{ [set_key]: Set }`) | Rookies & singles collections |

### JSON Formatting Convention

- Use valid JSON only — no comments, trailing commas, or JavaScript assignments
- Use **2-space indentation** for all JSON files in `/data/`
- Use standard spacing with one space after `:`
- Keep Mario `sets` ordered by `set_year_label`, then `set_name`, then `set_key`
- **Always use a hockey season year span, never a single year.** Hockey card sets are labeled with a season (e.g. `"2013-14"`), even when the manufacturer/TCDB lists a single calendar year (e.g. `"2013"`). If a single year is encountered when importing a card (TCDB, checklist, etc.), convert it to a span before writing any field: the single year is always the **first** year of the span (e.g. `2013` → `"2013-14"`, not `"2012-13"`). Apply this to `set_year_label`, `set_year_start`/`set_year_end`, `set_display_name`, `set_key`, subset `set_key`/`set_display_name`, card `id`, and image filenames. This keeps single years and spans from both appearing across pages for the same product line.

### Image Files (`/img/cards/`)

Card images are stored in subfolders named after the set key:

```
img/cards/
├── McD91-92/      ← McDonald's 1991-92
├── McD92-93/      ← McDonald's 1992-93
├── McD93-94/      ← McDonald's 1993-94
├── McD94-95/      ← McDonald's 1994-95
├── McD95-96/      ← McDonald's 1995-96
├── McD96-97/      ← McDonald's 1996-97
├── McD97-98/      ← McDonald's 1997-98
├── McD98-99/      ← McDonald's 1998-99
├── ML66/          ← All Mario Lemieux cards (multi-year, multi-brand)
│   ├── Stickers/  ← Mario Lemieux sticker images (source: mario-stickers)
├── CC96-97/       ← 1996-97 Collector's Choice (partial)
└── Singles/       ← Rookie & other individual cards
```

Each card has a front image and a back image. Paths are stored directly in the card object (e.g. `"image_front": "img/cards/McD91-92/56699-Mc-1Fr.jpg"`). Empty string means no image yet.

- Build each image filename in this order: season label, set name, optional set variation, optional subset, collector number, and card player's name, followed by `Fr.jpg` for the front or `Bk.jpg` for the back. Join the season, set/variation, collector number, and player name with single hyphens. When a subset exists, put the literal `---` between the set/variation and subset; otherwise omit it. For example: `1994-95-Pinnacle---Gamers-GR8-Mike-ModanoFr.jpg`.
- Sanitize the season, set/variation, subset, collector number, and player name by trimming whitespace, removing diacritics, replacing `&` with `and`, removing apostrophes and quotation marks, replacing runs of non-alphanumeric characters with a hyphen, collapsing repeated hyphens, and trimming hyphens from each part. Always use the card player's name, not a hard-coded player name.

### Placeholder Chase Images

- Any image filename that ends with `-placeholder` (before `Fr/Bk` and extension) is a temporary, non-official Chase image.
- `-placeholder` images are intended to stay in `data/mario-lemieux-data-chase.json` entries.
- If a card is moved from Chase into a regular dataset (`1985-86-to-1999-00`, `2000-01-to-2009-10` or `2010-11-to-present`), refresh/replace placeholder images with official images and update `image_front`/`image_back` paths accordingly.

---

## Information Architecture

The hierarchy is: **Set → Subset → Card**

```
Dataset (JSON root object)
└── sets: { [set_key]: Set }
    └── Set
        ├── cards: Card[]          ← base/regular cards
        └── subsets: Subset[]      ← insert sets, parallels, holograms
            └── Subset
                └── cards: Card[]
```

- A **Set** is a complete card release (e.g. "1991-92 McDonald's Upper Deck All-Stars")
- A **Subset** is a secondary set within a parent set (e.g. "Wayne Gretzky Teammates" inserts inside McDonald's 1998-99)
- A **Card** is an individual collectible card

### URL Routing

| URL Pattern | Meaning |
|-------------|---------|
| `#McD91-92` | View set `McD91-92` |
| `#McD91-92/Mc-1` | View card `Mc-1` in set `McD91-92` |
| `#McD98-99/WayneGretzkyTeammates/T12` | View card `T12` in subset `WayneGretzkyTeammates` of set `McD98-99` |
| `#1990-91-upper-deck/59-hologram-1990-hockey` | View the `hologram-1990-hockey` variation of card `59` (cards with `card_variation` only) |

---

## Data Schema

### Set Object

```js
{
  "set_key":          "McD91-92",                          // unique identifier
  "set_name":         "Upper Deck McDonald's All-Stars",   // brand/product name
  "set_year_label":   "1991-92",                           // display year
  "set_year_start":   1991,
  "set_year_end":     1992,
  "set_display_name": "1991-92 Upper Deck McDonald's All-Stars",
  "set_category":     "Upper Deck",                        // used for menu grouping
  "set_total_cards":  25,
  "set_tcdb_href":    "https://www.tcdb.com/...",          // optional external link
  "cards":            [ /* Card[] */ ],
  "subsets":          [ /* Subset[] — optional */ ]
}
```

For the Mario Lemieux dataset, the root object also includes dataset-level metadata:
```js
{
  "dataset":      "mario-lemieux",
  "version":      "0.14.1",
  "player":       "Mario Lemieux",
  "updated_at":   "2026-03-13",
  "image_folder": "img/cards/ML66",
  "sets": { /* ... */ }
}
```

Mario Lemieux set keys have **no prefix** (e.g. `"1985-86-o-pee-chee"`), not `"ml-1985-86-o-pee-chee"`.

### Subset Object

```js
{
  "set_key":          "McD98-99-WayneGretzkyTeammates",    // "{parentKey}-{subsetName}"
  "set_name":         "Wayne Gretzky Teammates",
  "set_display_name": "Wayne Gretzky Teammates",
  "cards":            [ /* Card[] */ ]
}
```

### Card Object

```js
{
  // --- Identity ---
  "id":               "ml-1985-86-opc-9",    // unique card id (required in every dataset)
  "base_number":      "9",                   // card number as printed; used as the canonical key
  "name":             "Mario Lemieux",       // player name

  // --- Card details ---
  "team":             "Pittsburgh Penguins",
  "variant_note":     "Rookie",              // optional: variant label (e.g. "Rookie", "French")
  "card_variation":   "hologram-1990-hockey", // optional, rare: lowercase slug for a physical variation of the same number (see below)

  // --- Images ---
  "orientation_front": "portrait",           // "portrait" | "landscape" | "square"
  "orientation_back":  "portrait",
  "image_front":      "img/cards/ML66/1985-86-O-Pee-Chee-9-Mario-Lemieux-FR.jpg",
  "image_back":       "img/cards/ML66/1985-86-O-Pee-Chee-9-Mario-Lemieux-BK.jpg",

  // --- External links ---
  "tcdb_href":        "https://www.tcdb.com/...",   // optional: Trading Card Database link

  // --- Serial numbering ---
  "serial_total":        299,                   // optional: integer denominator of the print run (the "/299" part)

  // --- Collection tracking ---
  "inCollection":     true,                  // true = owned; false or absent = not owned
  "price":            32.09,                 // optional: paid price when inCollection:true, otherwise market/reference price (float)
  "price_type":       "bulk",                // optional: only when the card was bought as part of a lot
  "price_bulk":       120.00                 // optional: total paid for the whole lot (float); only with price_type "bulk"
}
```

**Key fields for collection features:**
- `inCollection` — boolean; drives the "in collection" badge/filter
- `price` — float; paid price when `inCollection` is `true`, otherwise market or reference price; displayed on card detail view and used for collection value calculations
- `price_type` / `price_bulk` — optional, set together on cards bought as part of a lot: `"price_type": "bulk"` and `price_bulk` = the lot total (float, CAD). `price` then holds the per-card price as the user gave it, not recomputed from the lot total, since a lot can be entered over several imports. A normal single purchase has neither field. The app does not read these fields yet.
- `base_number` — canonical card identifier used in URLs and data lookups
- `image_front` / `image_back` — relative paths from repo root; empty string if image not yet added
- `card_variation` — rare. Use only when the same card number exists in several physical variations that are tracked separately (today: back holograms on 1990-91, 1991-92 and 1992-93 Upper Deck base, English and French). Each variation is its own card entry with the same `base_number`, and the slug is appended to the `id` (`ml-1990-91-upper-deck-59-hologram-1990-hockey`) and to the card route (`#1990-91-upper-deck/59-hologram-1990-hockey`). A route with only the number opens the first variation. Variations may share the same images. Hologram slugs in use: `hologram-1990-hockey`, `hologram-1990-comic`, `hologram-1990-baseball`, `hologram-1991-text`, `hologram-1992-diamond`, `hologram-1993-text`.
- `variant_status` — optional, rare. Set to `"unconfirmed"` on a `card_variation` entry that is listed but not confirmed to exist (today: 1990-91 Upper Deck French #59, #144, #305 `hologram-1990-baseball`). The app appends ", unconfirmed" to the variation label.
- `serial_total` — use for serial-numbered cards (e.g. `/299`) and set it to the plain integer run size. Do **not** use `variant_note` or `serial_number` for serial numbers — there is no tracking of the specific numbered copy pulled (e.g. "1541/1996"), only the run size.

---

## App Architecture Notes

- **`app.js`** contains the entire application: Knockout ViewModel, routing logic (`BuildCardRoute`, `CardRouteParts`), and helper functions (`FindCardInData`)
- **`window.HCHB`** is the global namespace for all app code
- Data files are loaded asynchronously via `fetch` in `app.js` during `HCHB.App.Init()`
- Mario data is loaded from three runtime JSON files (`1985-86 to 1999-00`, `2000-01 to 2009-10`, and `2010-11 to present`) and merged in memory before collections are built
- All UI is rendered via Knockout `data-bind` attributes and `<script type="text/html">` templates in `index.html`
- Keep UI behavior in Knockout bindings and the ViewModel; avoid direct DOM manipulation.
- `self.HandleRouteChange` processes hash navigation, and `self.MenuRows` builds navigation from the loaded collection data.
- Follow the CSS custom-property conventions in `styles/style.css`; avoid inline styles unless necessary.
- For local browser testing on Windows, run `.\_serve.ps1` and open `http://localhost:8080/`. This serves the static files; no build or dependency installation is needed.
- Card front/back flipping is done with CSS 3D transforms (see `styles/card-detail.css`)
- No local storage, no cookies, no user accounts — collection state is entirely defined in the data JSON files
