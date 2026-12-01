# 🏔️ TrovaAlloggio — Alpine Isochrone & Ski Resort Smart Arbitrage Engine

> **[English](#-english-overview--indiemaker-ready) | [Italiano](#-panoramica-in-italiano)**

---

## 🇬🇧 English Overview (IndieMaker-Ready)

**TrovaAlloggio** is a local-first travel arbitrage engine built to solve a structural pricing inefficiency in ski and mountain accommodation: booking platforms search by straight-line radius, mixing valley-floor towns, closed mountain passes, and pricey lift-side resorts.

TrovaAlloggio scans Booking.com by native map coordinates, calculates **true alpine driving times (counting sharp hairpins and closing winter passes)**, maps properties to the **closest secondary lift hub** in multi-valley ski areas, and builds a persistent SQLite database of **"Hidden Gems"** to bypass Booking's sold-out visibility bias.

### 🏆 Verified Real-World Case Study (€355 vs €614–€1,218)

During testing for **February 18–22, 2027 (peak winter snow window, 4 nights, 2 adults + 1 child age 9)** near **San Martino di Castrozza (Dolomites)**:
- Resort-side stays cost **€960–€1,500+**.
- Neighboring listings in the exact same valley town (*Fiera di Primiero / Tonadico / Siror*, ~19.5 min hairpin-adjusted drive to lifts) ranged from **€614 to €1,218**.
- TrovaAlloggio surfaced **Appartamento Primiero San Martino di Castrozza** (`9.5/10`, 57+ reviews) at **€355 total (€88.75/night)** with deferred free-cancellation payment—saving **€300–€860+ on a single 4-night trip**, paying for the entire software many times over on day one.

### ⚙️ 4 Core Engineering Assets

1. **Pure Dry-Asphalt Hairpin & Alpine Routing Engine ([`services/routing.py`](services/routing.py))**
   - Queries OSRM full route geometries (`overview=full&geometries=geojson`).
   - Measures cumulative angular deflection (`deg/km`) and sharp turns (`>= 45°`, *tornanti*) to match real Google Maps mountain climb times (e.g., 20–21 min up 26 hairpins where standard routers naively predict 14 min).
   - Blocks seasonally closed winter mountain passes ([`WINTER_CLOSED_PASSES`](config.py): Passo Manghen, Passo delle Erbe, Passo Stalle) and penalizes routes over >2,000m high passes.
   - Local SQLite route + Nominatim geocoding cache ([`data/routing_cache.db`](data/routing_cache.db)).

2. **Multi-Hub Ski Resort Graph ([`data/resorts.json`](data/resorts.json), [`services/orchestrator.py`](services/orchestrator.py))**
   - Pre-configured for **12 major Dolomite ski areas** (~30+ distinct valley lift hubs, such as *Daolasa / Pinzolo* for Madonna di Campiglio, or *Pozza / Campitello* for Sellaronda / Val di Fassa).
   - Automatically matches each property to its true fastest lift hub, even across resort boundaries.

3. **SSR Apollo State & GraphQL Hybrid Scraper ([`services/scraper.py`](services/scraper.py), [`services/orchestrator.py`](services/orchestrator.py))**
   - Uses Playwright Chromium Stealth (`--disable-blink-features=AutomationControlled`) via `launch_resilient_chromium()` (automatic fallback from system Chrome to Playwright Chromium) with dual-pass ordering (`price` & `review_score_and_price`).
   - Extracts building-level GPS coordinates (`lat`, `lon`), address, and real town name directly from Booking SSR `BasicPropertyData` & GraphQL responses, reinforced by multi-selector DOM fallback chains, multilingual review parsing (IT/EN/DE/FR/ES), and Apollo SSR JSON fallback (`title`, `score`, `reviews`, `price`, `lat`, `lon`).
   - Runs with bounded concurrency (`SCRAPER_CONCURRENCY=2`), page-load safety budget, real-time progress bar (`GET /api/search/progress`), instant `Stop` cancellation returning partial results (`POST /api/search/cancel`), transparent anti-bot/rate-limit warnings, and frontend XSS sanitization (`escapeHtml` / `safeUrl`).

4. **"Hidden Gems" Reverse Calendar Engine ([`services/gems.py`](services/gems.py)) + Pre-Populated DB**
   - Great private apartments with 1–2 units disappear completely from search results on sold-out weekends.
   - TrovaAlloggio archives top-rated high-value stays into SQLite (pre-populated with **119 certified gems**, including **100 family-ready 3+ guest gems**, review score `>= 8.0`, reviews `>= 5`, canonical Smart Score `>= 62.0`).
   - Includes a **"⚡ Trova Weekend Liberi" (Scan Availability)** button on every gem card to query live room-occupancy-aware pricing across winter windows (2, 3, 4, or 7 nights), including **same-day check-in** support and honest `unverified` (`⚠️ Verifica su Booking`) status on timeouts/blocks instead of false sold-out labels.

### 💰 Monetization & Distribution Playbooks (Included Out-of-the-Box)

- **Booking.com Affiliate Tagging Ready ([`.env`](.env), [`config.py`](config.py)):**
  - Configure `BOOKING_AID` (and optional `BOOKING_AFFILIATE_LABEL`) in `.env`. Every outbound booking URL in live searches, map popups, gem listings, and availability scans is automatically tagged with `?aid=...&label=...`.
- **1-Click CSV / JSON Export ([`app.py`](app.py) `/api/gems/export`, [`static/app.js`](static/app.js)):**
  - Run scans safely from your local residential IP (avoiding datacenter blocks or expensive proxies), then click **📥 CSV** or **📥 JSON** in the UI (or hit `GET /api/gems/export?format=csv` / `format=json`) to publish curated deal tables directly to a static blog, Substack/Beehiiv newsletter, or Telegram deal channel.
- **Zero-Code Geographic Expansion (Region-Agnostic Core):**
  - While shipped pre-loaded with 12 Dolomite ski areas and 119 certified Gems, the core engine works anywhere via global OSRM/Nominatim and Booking map coordinates: swap `ALPINE_LAT_BOUNDS` / `ALPINE_LON_BOUNDS` / `WINTER_CLOSED_PASSES` in [`config.py`](config.py), replace [`data/resorts.json`](data/resorts.json) hubs, and optionally update the initial Leaflet `setView` in [`static/app.js`](static/app.js) to target the French Alps, Switzerland, Austria, Pyrenees, or Colorado/Utah ski towns.

### 🚀 Quick Start (3 Commands)

```bash
# 1. Configure your Booking Affiliate ID (optional)
cp .env.example .env

# 2. Create virtualenv & install dependencies (Python 3.12–3.14 supported)
python3 -m venv venv && ./venv/bin/pip install -r requirements.txt && ./venv/bin/playwright install chromium

# 3. Launch the web UI + API server (start.sh also self-heals venv & installs Chromium if missing)
./start.sh
```
Open **`http://127.0.0.1:8055`** in your browser. *(You can also run a quick CLI check via `./venv/bin/python cli.py`.)*

---

## 🇮🇹 Panoramica in Italiano

**TrovaAlloggio** è un motore locale di ricerca intelligente per alloggi in montagna progettato per individuare il miglior compromesso (*Smart Trade-Off*) tra **risparmio nei borghi satellite** e **tempo reale di guida stradale** verso gli impianti sciistici.

### ✨ Funzionalità Principali

1. **Zero Borghi Hardcoded, Fallback SSR & Sicurezza ([`services/scraper.py`](services/scraper.py), [`static/app.js`](static/app.js)):**
   - Interroga la mappa nativa di Booking intorno ai multi-hub di ciascun comprensorio ed estrae coordinate GPS esatte dell'edificio e comune reale tramite catene multi-selettore DOM, parser recensioni multilingua e fallback diretto sullo store JSON Apollo SSR.
   - Concorrenza limitata (`SCRAPER_CONCURRENCY=2`), barra progresso live (`GET /api/search/progress`), pulsante **Stop** con recupero immediato dei risultati parziali (`POST /api/search/cancel`), avvisi trasparenti anti-bot e sanitizzazione XSS frontend (`escapeHtml`/`safeUrl`).
2. **Motore Isocrono Alpino con Calcolo Tornanti ([`services/routing.py`](services/routing.py)):**
   - Analizza la geometria stradale completa OSRM misurando curve strette (`>= 45°`) e pendenze/deflessione angolare, bloccando i passi alpini chiusi d'inverno (Manghen, Erbe, Stalle) per restituire tempi identici a Google Maps.
3. **Date Flessibili, Scanner Stagionale & Ponti Gio→Lun:**
   - Supporta ricerche puntuali (±1/±2 giorni, incluso **check-in in giornata**), campionamento su intera stagione (*Esplora Stagione*: ogni 7/10/14 giorni, weekend *Ven→Dom*, *Gio→Dom*, *Gio→Lun 4 notti* o settimane bianche *Sab→Sab*), con badge evidenziato sul miglior affare stagionale.
4. **Registro "Gemme nei Borghi" + Scansione Weekend Inverse ([`services/gems.py`](services/gems.py)):**
   - Database SQLite cumulativo già popolato con **119 gemme certificate** (**100 verificate per famiglie 3+ ospiti** su **12 comprensori dolomitici**) filtrate per voto `≥ 8.0`, recensioni `≥ 5`, Smart Score canonico `≥ 62.0` e vera vicinanza al comprensorio più vicino.
   - Ogni scheda permette di lanciare **⚡ Trova Weekend Liberi** scegliendo periodo (*Dic–Mar*, *Feb–Mar*, *Dicembre*, *Gennaio*, *Date personalizzate*) e durata (*2, 3, 4, 7 notti*), verificando la capienza reale delle camere e distinguendo gli slot incerti (`⚠️ Verifica su Booking`) dai veri esauriti.
5. **Avvio Resiliente, Affiliazione Booking & Esportazione 1-Click CSV/JSON:**
   - `start.sh` auto-ripara il `venv` dopo aggiornamenti di Python (3.12–3.14) e installa Chromium solo se manca un browser utilizzabile (`launch_resilient_chromium()`).
   - Legge `BOOKING_AID` da `.env`, tagga automaticamente ogni link in uscita ed esporta risultati e catalogo Gemme in **CSV** o **JSON** dalla UI o tramite `/api/gems/export`.

### 📁 Struttura del Progetto

- [`app.py`](app.py) — Server FastAPI (`/api/resorts`, `/api/search`, `/api/search/progress`, `/api/search/cancel`, `/api/gems`, `/api/gems/scan`, `/api/gems/export`)
- [`config.py`](config.py) — Configurazione `.env`, `launch_resilient_chromium()`, affiliazione `append_affiliate_params()`, pesi Smart Score, soglie Gemme e passi invernali chiusi
- [`services/scraper.py`](services/scraper.py) — Scraper asincrono Playwright Stealth per Booking.com (multi-selettore + Apollo SSR + rilevamento blocchi)
- [`services/routing.py`](services/routing.py) — Motore isocrono alpino OSRM con analisi geometrica tornanti e cache SQLite
- [`services/matcher.py`](services/matcher.py) — Slot date (incluso check-in odierno), normalizzazione ospiti/prezzo e ricalibrazione Smart Score
- [`services/gems.py`](services/gems.py) — Gestione registro Gemme Nascoste e scansione disponibilità inversa per occupazione con stato `unverified`
- [`services/orchestrator.py`](services/orchestrator.py) — Orchestratore multi-hub asincrono con concorrenza limitata e stato progresso/stop
- [`data/resorts.json`](data/resorts.json) — 12 comprensori dolomitici con multi-hub stradali
- [`templates/index.html`](templates/index.html) & [`static/app.js`](static/app.js) — UI Leaflet + barra progresso/Stop + protezione XSS + esportazione CSV/JSON + pre-impostazione famiglia
