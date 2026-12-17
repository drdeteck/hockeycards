---
name: buy
description: 'Mark a Mario Lemieux (ML66) card as bought: find it in the Mario data, set "inCollection": true and set "price" in CAD. Accepts an eBay/checkout screenshot, an ML66 image filename, a TCDB URL, a card id, or a plain description. Use when the user says "buy", "/buy", "I bought this", "just bought these", or "mark as in collection and set price".'
argument-hint: 'Screenshot, image filename, TCDB URL, card id, or description; optional price (e.g. "C$2.99" or "$4 USD"), or a per-card price plus a lot total'
user-invocable: true
---

# Buy (mark ML66 cards as purchased)

Turn a purchase into data edits: for each card, set `"inCollection": true` and `"price"` (CAD) on the matching card in the Mario datasets. One or many cards per call.

## Data files

- `data/mario-lemieux-data-1985-86-to-1999-00.json`
- `data/mario-lemieux-data-2000-01-to-2009-10.json`
- `data/mario-lemieux-data-2010-11-to-present.json`
- `data/mario-lemieux-data-stickers.json`

Do not run `scripts/validate-ml66-ids.ps1`.

## 1. Extract each card from the input

| Input | What to pull out |
|---|---|
| Screenshot (eBay cart, invoice, order) | One card per line item: title, selected variation ("Card #: ...", "Select Card: ..."), price and its currency, thumbnail look |
| Image filename (`img/cards/ML66/...Fr.jpg`) | Path to grep for in `image_front` / `image_back` |
| TCDB URL | Grep for it in `tcdb_href`; if absent, use the URL slug (year, set, number) as a description |
| Card id (`ml-...`) | Grep `"id": "<id>"` |
| Description | Year, product, subset/parallel, card number |

Price: use the price the user gives, otherwise the item price shown in the screenshot. Shipping is not included. If no price is visible or given, ask.

### Lots (bulk purchases)

A lot is several cards bought together for one total.

- **Per-card price and lot total given:** this is a lot purchase. Use the user's per-card price as is for every card. Don't recompute it by dividing the total by the number of cards in the message: a lot can be entered over several calls, so the message may list only part of it.
- **Only the lot total given:** ask for the total number of cards in the lot before editing anything.
- **No lot total:** it is a normal purchase. Don't add `price_type` or `price_bulk`.

## 2. Find the card

Grep the data files for the `id`, image path, or a regex built from year + product + number (e.g. `"id": "ml-2002-03-spx.*97"`). Then pick the exact entry:

- **Base vs. subset/parallel:** a listing often names a parallel ("Spectrum Silver", "Gold", "Red", "Classics"). Match the subset by name and look at the thumbnail. Don't set the base card when a parallel is named, or the other way around.
- **Similar products:** e.g. Topps vs. Topps Chrome, BAP Memorabilia vs. Signature Series. Go with the listing title.
- **Season:** listings often give a single year or the wrong season. Search both adjacent seasons (`2026` → `2026-27`, also check `2025-26`) before saying a card is missing.
- **Numbers:** sellers write `#3`, `T-15`, `TC10`, or a point value for NNO cards. Compare loosely.
- **Variation in the listing** (e.g. "Scratched"): if the data has only one entry, update it and mention the variation. Don't add `variant_note` unless asked.
- **`card_variation` entries:** a few cards (1990-91 to 1992-93 Upper Deck base, English and French) exist as several entries with the same number, one per back hologram (`hologram-1990-hockey`, `hologram-1990-comic`, `hologram-1990-baseball`, `hologram-1991-text`, `hologram-1992-diamond`, `hologram-1993-text`). Their ids end with that slug. Match the variation from the listing or the back photo; if it can't be told, ask which one.

If two entries still match equally well, ask one short question. If no entry exists, say so and suggest importing it (the `ml66-add-from-tcdb` / `ml66-card-structure` skills). Don't create a card silently.

If the card is already `"inCollection": true`, say so and ask before changing its price.

## 3. Price in CAD

- `C $` / `CA$` / `CAD` means already CAD. Use it as is.
- A bare `$` / `US $` / `USD` means USD. Convert at today's rate:
  `curl -s "https://api.frankfurter.dev/v1/latest?base=USD&symbols=CAD"`
  Multiply, round to 2 decimals, and give the rate in the reply.
- Coupons/discounts: use the price shown, and mention a visible coupon so the user can correct it.
- Lots: convert both the per-card price and the lot total, at the same rate.

## 4. Edit

On the matched card only:
- Set `"inCollection": true` (replace `false`, or add it if missing).
- Set `"price": <number>`. Replace the existing reference price, because `price` means paid price once owned. For a lot, this is the per-card price.
- Lot purchase only: right after `price`, set `"price_type": "bulk"` and `"price_bulk": <lot total>` (replace them if present, add them if missing).
- Keep every other field and the 2-space indentation unchanged. Use `Edit` with enough surrounding context (image path or id) to make the match unique.

Then run a JSON parse check on each edited file:

```powershell
Get-Content -Raw <file> | ConvertFrom-Json | Out-Null; if ($?) { "OK" }
```

## 5. Report

Show a short table: card, where it lives (set → subset), price (and the USD amount and rate if converted). For a lot, also give the lot total. Then add notes only for judgement calls (which parallel, season adjustment, coupon). Don't commit unless the user asks.
