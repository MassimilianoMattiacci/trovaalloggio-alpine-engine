# TrovaAlloggio — Buyer Technical & Commercial Overview

> **Local-First Alpine Ski Travel Arbitrage Engine + Pre-Mined 119 Hidden Gems SQLite Database**

---

## 1. Executive Summary & Real-World ROI

Ski accommodations exhibit extreme price asymmetry between lift-side villages and satellite valley towns just 10–20 minutes away by car. Traditional OTAs search by straight-line radius—frequently mixing inaccessible valleys separated by mountain ridges or winter-closed passes—and completely hide top-value 1-unit private apartments whenever a single weekend sells out.

**TrovaAlloggio** resolves both inefficiencies:
1. It crawls Booking.com by native map coordinates using Playwright Chromium Stealth, resilient multi-selector DOM chains, multilingual review parsing (IT/EN/DE/FR/ES), and Apollo SSR JSON / GraphQL fallbacks (`title`, `score`, `reviews`, `price`, exact **building-level GPS coordinates**), orchestrated with bounded concurrency (`SCRAPER_CONCURRENCY=2`), live progress polling, and partial-result cancellation.
2. It computes **pure dry-asphalt mountain driving times**, inspecting full OSRM road polyline geometry to detect sharp hairpins (*tornanti* ≥ 45°), cumulative angular deflection (`deg/km`), high mountain passes, and winter pass closures.
3. It archives elite village accommodations into a cumulative SQLite catalog (**Hidden Gems**) with **live reverse-calendar availability scanning** (including same-day check-in support) for 2, 3, 4, or 7-night stays, real room-occupancy validation, and honest `unverified` (`⚠️ Verifica su Booking`) status on timeouts or blocks instead of false sold-out flags.

### Verified Case Study: €355 Total vs €614–€1,218 Neighbors
- **Target Search:** Peak winter snow window (**Feb 18–22, 2027 — 4 nights, 2 adults + 1 child age 9**) near **San Martino di Castrozza (Dolomites)**.
- **Result Discovered:** *Appartamento Primiero San Martino di Castrozza* (**9.5/10**, 57+ reviews, private full apartment with kitchen in Fiera di Primiero, ~19.5 min hairpin-adjusted drive to lifts).
- **Price Paid:** **€355 total (€88.75/night)** with deferred free cancellation.
- **Same-Town Comp Set (Booking.com Map):** **€614 to €1,218** for the exact same dates (and €960–€1,500+ lift-side).
- **Net Savings:** **€300–€860+ saved on a single 4-night booking.**

---

## 2. Included Database Snapshot (`data/routing_cache.db`)

Current verified totals in the included SQLite database:
- **119 Certified Hidden Gems** (filtered strictly for rating ≥ `8.0/10`, reviews ≥ `5`, canonical Smart Score ≥ `62.0`, standardized 2-adult rate ≤ `€145/night`, and closest-resort re-attribution across all Dolomite hubs)
- **100 Family-Ready Gems** verified for **3+ guests**
- **3,575 Cached Alpine Driving Routes** (hairpin-calibrated via OSRM `overview=full`)
- **159 Cached Town Geocodes** (Nominatim alpine bounded)
- **12 Multi-Hub Dolomite Ski Areas** in `data/resorts.json`

### Coverage by Ski Area (`hidden_gems`)

| Ski Area (`nearest_resort_id`) | Certified Gems | Avg 2p Rate/Night | Avg Drive Time | Avg Rating |
|---|---:|---:|---:|---:|
| Madonna di Campiglio / Pinzolo / Folgarida (`campiglio_dolomiti_brenta`) | 22 | € 93.8 | 11.9 min | 9.01 |
| Alpe Lusia / Passo San Pellegrino (`alpe_lusia_san_pellegrino`) | 21 | € 111.4 | 14.1 min | 9.06 |
| Val di Fiemme / Obereggen (`val_di_fiemme`) | 21 | € 98.4 | 8.5 min | 9.18 |
| Plan de Corones / Kronplatz (`kronplatz`) | 13 | € 108.4 | 10.8 min | 9.27 |
| Ski Civetta — Alleghe / Zoldo (`ski_civetta`) | 9 | € 110.8 | 12.1 min | 9.14 |
| Val Gardena / Alpe di Siusi (`val_gardena`) | 8 | € 104.5 | 10.9 min | 9.30 |
| Val di Fassa / Carezza (`val_di_fassa`) | 7 | € 108.8 | 7.4 min | 9.23 |
| San Martino di Castrozza / Passo Rolle (`san_martino`) | 6 | € 92.9 | 16.4 min | 9.30 |
| 3 Cime Dolomiti (`tre_cime`) | 5 | € 107.0 | 9.1 min | 9.06 |
| Cortina d'Ampezzo (`cortina`) | 4 | € 105.0 | 11.1 min | 9.00 |
| Alta Badia (`alta_badia`) | 2 | € 114.4 | 10.6 min | 9.10 |
| Paganella Ski (`paganella`) | 1 | € 98.0 | 17.7 min | 9.40 |

### Top 15 Certified Hidden Gems Sample

| # | Property | Town | Closest Resort | Drive | 2p €/Night | Rating (Reviews) | Score | Max Guests |
|---:|---|---|---|---:|---:|---|---:|---:|
| 98 | Appartamento Casa Latemar | Predazzo | Val di Fiemme / Obereggen | 1.2 min | € 59.4 | 9.5 (18) | 91.4 | 4+ |
| 112 | Residence Dolomia | Pozza di Fassa | Val di Fassa / Carezza | 3.7 min | € 81.2 | 9.3 (218) | 87.1 | 4+ |
| 111 | Gassermühle - Studio Appartments | Ega | Val di Fiemme / Obereggen | 6.9 min | € 69.2 | 9.0 (240) | 86.6 | 4+ |
| 110 | Privatzimmer Gassermühle | Ega | Val di Fiemme / Obereggen | 6.9 min | € 56.8 | 9.0 (42) | 83.3 | 3+ |
| 108 | Residence Lastei | San Martino di Castrozza | San Martino / Passo Rolle | 1.2 min | € 98.8 | 9.0 (942) | 83.3 | 4+ |
| 165 | Casa Fiocco di neve | Predazzo | Val di Fiemme / Obereggen | 1.6 min | € 100.4 | 9.7 (18) | 81.3 | 4+ |
| 192 | Casa 33 | Predazzo | Val di Fiemme / Obereggen | 0.9 min | € 94.6 | 8.7 (35) | 81.1 | 4+ |
| 140 | Hölzlhof Apartments | Rasun di Sopra | Plan de Corones | 8.3 min | € 100.2 | 9.7 (111) | 80.9 | 4+ |
| 147 | Mountain Wave | Monclassico | Madonna di Campiglio | 8.0 min | € 75.0 | 9.1 (66) | 78.8 | 2+ |
| 183 | Appartamento in Val di Sole | Commezzadura | Madonna di Campiglio | 5.3 min | € 88.8 | 9.5 (7) | 78.7 | 4+ |
| 113 | Garni Enrosadira | Vigo di Fassa | Val di Fassa / Carezza | 1.0 min | € 89.2 | 8.6 (593) | 78.5 | 3+ |
| 166 | Vacanze la Malga | Predazzo | Val di Fiemme / Obereggen | 1.4 min | € 104.0 | 9.7 (49) | 78.2 | 3+ |
| 179 | Tomasoethof | Castelrotto | Val Gardena / Alpe di Siusi | 9.3 min | € 102.6 | 9.5 (70) | 78.1 | 4+ |
| 144 | Binterhof | Sesto | 3 Cime Dolomiti | 4.1 min | € 84.4 | 8.8 (99) | 78.0 | 3+ |
| 134 | Appartement Alpenblick | Valdaora | Plan de Corones | 4.6 min | € 90.8 | 9.3 (62) | 77.9 | 3+ |

---

## 3. Architecture & Extension Guide

- **Stack:** Python 3.12–3.14 (`FastAPI`, `Uvicorn`, `HTTPX`, `Playwright`, `playwright-stealth`, `Pydantic`), SQLite3, Vanilla JS, Leaflet.js (`OpenStreetMap` / `Esri Topo` / `OpenTopoMap`). **Zero paid API keys required.**
- **Resilient Runtime & Browser Fallback:** `config.launch_resilient_chromium()` automatically falls back from system Chrome to bundled Playwright Chromium, while `start.sh` auto-repairs `venv` across OS Python upgrades and installs Playwright Chromium if no usable browser exists.
- **Live Job Control, Transparency & Safety:** Real-time progress polling (`GET /api/search/progress`), instant `Stop` cancellation preserving partial results (`POST /api/search/cancel`), page-load safety budget, transparent anti-bot/HTTP 429–403 warning banners, and frontend XSS sanitization (`escapeHtml` / `safeUrl`).
- **Affiliate Tagging:** Set `BOOKING_AID` (and optional `BOOKING_AFFILIATE_LABEL`) inside `.env`. All outbound booking links generated by `services/matcher.py`, `services/gems.py`, map popups, and `/api/gems/export` inherit `?aid=...&label=...` automatically via `config.append_affiliate_params()`.
- **Export API & UI:** Click **📥 CSV** / **📥 JSON** inside the dashboard results header to download live searches or filtered Hidden Gems, or request `GET /api/gems/export?format=csv` (or `format=json`).
- **Adding New Ski Regions (Region-Agnostic Core):** The core scraping, routing, and scoring engine works worldwide via global OSRM/Nominatim and Booking map coordinates. To switch from the pre-loaded Dolomites dataset to another ski region, update `ALPINE_LAT_BOUNDS`, `ALPINE_LON_BOUNDS`, `ALPINE_VIEWBOX`, and `WINTER_CLOSED_PASSES` in `config.py`, replace lift hubs in `data/resorts.json`, and optionally adjust the initial Leaflet map center (`setView`) in `static/app.js`.

