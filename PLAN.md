# Pantry — Project Plan (working name)

A self-hosted home kitchen app that combines Mealie (recipes, meal planning, grocery lists) and Grocy (inventory, stock ledger, barcode workflow), plus new capabilities: importing recipes from social video and photos, and scanning receipts and cookbook pages.

Packaged as a Docker image and installed on a Linux server with `docker compose up -d`.

---

## 1. Goals and non-goals

**Goals**
1. Plan dinners for the week on a calendar.
2. Import recipes from a URL, a TikTok/Instagram/Facebook video, or a photo/scan.
3. Generate a grocery list from the ingredients a plan needs, minus what's already at home.
4. Track household inventory with locations, quantities, and expiry dates.
5. Add stock by scanning a barcode or a receipt.
6. For any recipe, show what's available at home and what's missing.
7. Later: scan a cookbook page and produce a clean, printable recipe.

**Non-goals (for v1)**
- Multi-tenant SaaS. This is for one household (a few user accounts) on one server.
- Native mobile apps. A mobile-friendly PWA covers the phone-in-the-kitchen use case.
- Nutrition tracking beyond basic per-serving values from Open Food Facts.
- Grocery store ordering or price comparison.

---

## 2. Feature → component mapping

| # | Feature | Main components | Key technology |
|---|---|---|---|
| 1 | Weekly meal planning | `meal_plan` module, calendar UI | Postgres, React calendar |
| 2a | Import from a URL | Import pipeline (scraper) | `recipe-scrapers`, JSON-LD / schema.org parsing |
| 2b | Import from TikTok/IG/FB video | Import pipeline (video) | `yt-dlp`, `ffmpeg`, `faster-whisper`, vision LLM on keyframes |
| 2c | Import from photo/scan | Import pipeline (OCR) | Vision LLM (or Tesseract/PaddleOCR fallback) |
| 3 | Grocery list from ingredients | Planner → ingredient aggregator | `pint` for unit conversion, per-food conversion table |
| 4 | Inventory | `inventory` module, stock ledger | Postgres ledger table, FIFO/expiry views |
| 5a | Barcode scan | Browser camera scanner, product lookup | `BarcodeDetector` API with `@zxing/browser` fallback, Open Food Facts |
| 5b | Receipt scan | Receipt pipeline | Vision LLM extraction, fuzzy product matching (`pg_trgm`) |
| 6 | "What can I make?" | Matcher service | SQL set comparison (recipe ingredients vs. stock) |
| 7 | Cookbook scan → printable | Cookbook pipeline, PDF renderer | Vision LLM, WeasyPrint (HTML → PDF) |

---

## 3. Architecture

```mermaid
flowchart LR
  subgraph Clients
    PWA["Phone / desktop PWA<br/>React + Vite + TypeScript"]
  end

  subgraph Host["Linux server (Docker Compose)"]
    PROXY["Caddy<br/>HTTPS + routing"]
    API["app: API<br/>FastAPI"]
    WORKER["worker<br/>import, OCR, transcription, receipts"]
    DB[("PostgreSQL 17<br/>data + job queue")]
    MEDIA[("media volume<br/>photos, scans, video, PDFs")]
  end

  subgraph External["External services (optional / pluggable)"]
    LLM["LLM provider<br/>Claude API (default) or Ollama"]
    OFF["Open Food Facts<br/>barcode lookup"]
    UPC["UPCitemdb<br/>fallback barcode lookup"]
    WEB["Recipe sites / social video<br/>yt-dlp"]
  end

  PWA -- HTTPS --> PROXY
  PROXY --> API
  PROXY --> PWA
  API --> DB
  API --> MEDIA
  API -- enqueue jobs --> DB
  WORKER -- dequeue jobs --> DB
  WORKER --> MEDIA
  WORKER --> LLM
  WORKER --> WEB
  API --> OFF
  API --> UPC
```

**Component responsibilities**

- **Web (PWA):** all screens. Camera barcode scanning runs in the browser, so the phone does the camera work and the server does lookups.
- **API (Fastify):** REST/JSON, auth, CRUD, meal planning, inventory ledger, grocery list generation, "what can I make" matching. Stays fast: anything slow becomes a job.
- **Worker:** a separate process from the same image. It runs long or flaky work: fetching pages, downloading video, transcribing audio, running OCR and LLM extraction, rendering PDFs. Jobs are retried with backoff and their status is visible in the UI.
- **PostgreSQL:** system of record, full-text search (`tsvector`), fuzzy matching (`pg_trgm`), and a job queue table (`SELECT … FOR UPDATE SKIP LOCKED`). This keeps the stack to three containers plus the proxy. Redis can be added later if the queue becomes a bottleneck.
- **Media volume:** binary files (photos, scans, downloaded video, generated PDFs) live on disk. The database stores only paths and metadata.
- **LLM layer:** a single provider interface with two implementations: Claude API (recommended default, for vision and structuring quality) and Ollama (local, for privacy). Every LLM result is stored with the raw input so it can be re-run or corrected.

---

## 4. Data model (core tables)

| Area | Tables | Notes |
|---|---|---|
| Accounts | `household`, `user`, `membership` | Household is the tenant boundary. All data is scoped to a household. |
| Ingredients | `food`, `food_alias`, `unit`, `food_unit_conversion` | Canonical ingredient ("chicken thigh"). Conversions like "1 can tomatoes = 400 g" are per food. |
| Recipes | `recipe`, `recipe_ingredient`, `recipe_step`, `recipe_import` | `recipe_import` keeps source URL/type, raw payload (JSONB), and LLM/OCR output for auditing. |
| Products | `product` | What you actually buy: UPC/EAN, brand, size, `food_id`, default location, minimum stock. |
| Inventory | `location`, `stock_entry`, `stock_transaction` | Ledger design (as in Grocy): stock is derived from transactions (purchase, consume, transfer, waste, adjust), giving history and undo. |
| Planning | `meal_plan_entry`, `shopping_list`, `shopping_list_item` | Entries link date + slot + recipe + servings. List items record their source (plan or manual). |
| Receipts | `receipt`, `receipt_line` | Raw line text, matched product, status (unmatched / confirmed). |
| Cookbook | `cookbook`, `cookbook_page`, `printable_collection` | Page images stay on disk; extracted text and recipes are rows. |

**Key queries that drive the features**

- *Grocery list:* sum `recipe_ingredient` quantities across planned entries (converted to a base unit per food) minus current stock per food. Positive remainder → shopping list.
- *What can I make:* per recipe, count ingredients with stock ≥ needed. Sort by % available, with a boost for ingredients expiring soon.
- *Expiry:* a view over `stock_entry` ordered by `best_before`.

---

## 5. Database recommendation

**Recommendation: PostgreSQL 17**

| Option | Verdict | Why |
|---|---|---|
| **PostgreSQL 17** | ✅ Recommended | Relational fit for ingredients, stock, and plans. JSONB keeps raw imports. Built-in full-text search and `pg_trgm` for fuzzy product/ingredient matching. `SKIP LOCKED` gives a reliable job queue without another service. Strong backup tooling (`pg_dump`). |
| SQLite | ⚠️ Acceptable fallback | Zero-service install and simplest backup (one file). Weaker with concurrent writes from API and worker, and weaker JSON and search tooling. Good only if you're sure it will stay single-user. |
| MySQL / MariaDB | ❌ Not recommended | Works, but JSON and full-text support is weaker for this workload. No advantage here. |
| MongoDB | ❌ Not recommended | Stock ledgers and ingredient relations are relational. Document storage makes the matching queries harder. |

**Supporting decisions**
- **Media** (photos, scans, video, PDFs): filesystem volume, not in the database. Easy to back up with `rsync`/`tar`, and it can move to S3-compatible storage (MinIO) later without schema changes.
- **Migrations:** Alembic with SQLAlchemy 2.x.
- **Future option:** `pgvector` for "find recipes similar to this" or semantic search. Not needed for v1.

---

## 6. Import pipeline

All imports create a `recipe_import` record and a job. The user sees status and reviews the result before it is saved.

**2a. URL**
1. Fetch the page. Try schema.org `Recipe` JSON-LD first (most recipe sites have it). The `recipe-scrapers` library covers hundreds of sites.
2. If that fails, fall back to LLM extraction from cleaned page text.
3. Parse each ingredient line into quantity, unit, and food (`ingredient-parser`), then match it to existing `food` rows.

**2b. TikTok / Instagram / Facebook video**
1. `yt-dlp` pulls metadata (caption, description) and the media file.
2. `ffmpeg` extracts audio and sampled keyframes.
3. `faster-whisper` transcribes speech locally.
4. The vision LLM reads keyframes for on-screen text (ingredient lists often appear as overlays).
5. The LLM merges caption, transcript, and on-screen text into a structured recipe. The user reviews it.

Caveats:
- Facebook and Instagram often need login or block automated downloads. Plan for a **fallback**: paste the caption/text, or upload screenshots.
- Platform sites change often, so expect periodic `yt-dlp` updates. Keep it pinned and update on a schedule.
- Use it for personal import of content you have access to.

**2c. Photo / scan of a recipe**
1. Upload photo(s). Pre-process: deskew, contrast.
2. Vision LLM extracts title, ingredients, steps.
3. Fallback when offline or privacy-constrained: PaddleOCR or Tesseract, then LLM text structuring.

**5a. Barcode → product**
1. Browser scans the code (`BarcodeDetector` where supported, `@zxing/browser` otherwise; iOS Safari support is limited, so the ZXing fallback matters).
2. API looks up Open Food Facts, then UPCitemdb. Results are cached in `product`.
3. Unknown code: the user names the product once, and it's saved for next time.

**5b. Receipt → stock purchases**
1. Upload a photo. The vision LLM extracts store, date, line items, quantities, and prices.
2. Each line is fuzzy-matched to an existing product (`pg_trgm`). Unmatched lines are highlighted.
3. User confirms. Confirmed lines create `purchase` transactions. Corrections teach aliases.

**7. Cookbook page → printable recipe (later phase)**
1. Scan each page, then crop to recipes (LLM-assisted), then extract text.
2. Store page images and structured recipes. Favorites go into a `printable_collection`.
3. Render with an HTML template → PDF via WeasyPrint. It's lighter than headless Chromium.

---

## 7. Tech stack

| Layer | Choice | Reason |
|---|---|---|
| Backend | TypeScript on Node.js, Fastify, Zod, Drizzle ORM | One language across API, worker, and PWA; shared schemas for the API and Hermes. See DEPLOYMENT.md §1. |
| Frontend | React + Vite + TypeScript, PWA (installable) | Mature ecosystem, works on phone and desktop. |
| Database | PostgreSQL 17 | See §5. |
| Jobs | pg-boss (Postgres-backed queue), worker process | Fewer moving parts than Celery + Redis. |
| Media / import | `recipe-scrapers`, `yt-dlp`, `ffmpeg`, `faster-whisper`, `pint`, `ingredient-parser` | Mature open-source libraries. |
| OCR (fallback) | PaddleOCR or Tesseract | Works without an LLM. |
| LLM | Claude API (default), Ollama (local option) behind one interface | Quality where it matters; privacy option. |
| Barcodes | `BarcodeDetector` + `@zxing/browser`; Open Food Facts, UPCitemdb | Free data sources. |
| PDF | WeasyPrint | Print-ready recipes without a browser engine. |
| Reverse proxy | Caddy | Automatic HTTPS, very simple config. |
| Auth | Local accounts (argon2 password hashing) + session cookies; OIDC optional later | One household, minimal setup. |

---

## 8. Docker image and Linux deployment

**Image design**
- One application image, built with a multi-stage Dockerfile:
  1. Node stage builds the frontend.
  2. Node slim stage installs the backend and copies in the built frontend.
- The same image runs as the **API** and the **worker**, with different commands. This keeps builds and versions in sync.
- The worker image adds `ffmpeg` and optional OCR packages (built as a separate target to keep the API image small).
- Images are published to GitHub Container Registry (GHCR) by CI on tag. You can also build locally on the server.

**Compose sketch** (`docker-compose.yml`)

```yaml
services:
  proxy:
    image: caddy:2
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    depends_on: [app]
    restart: unless-stopped

  app:
    image: ghcr.io/<your-user>/pantry:latest
    command: node dist/server.js
    env_file: .env
    volumes:
      - media:/data/media
    depends_on:
      db: { condition: service_healthy }
    restart: unless-stopped

  worker:
    image: ghcr.io/<your-user>/pantry:latest
    command: node dist/worker.js
    env_file: .env
    volumes:
      - media:/data/media
    depends_on:
      db: { condition: service_healthy }
    restart: unless-stopped

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: pantry
      POSTGRES_USER: pantry
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U pantry -d pantry"]
      interval: 10s
    restart: unless-stopped

volumes:
  pgdata:
  media:
  caddy_data:
```

Optional service for local LLMs: `ollama` (GPU passthrough if available).

**Install on the Linux server**
1. Install Docker Engine and the Compose plugin.
2. Create `/opt/pantry/` with `docker-compose.yml`, `Caddyfile`, `.env` (secrets, LLM API key, domain), and a DB password file.
3. `docker compose up -d`. Migrations run on app start (`alembic upgrade head`).
4. Create the first admin user from the setup page.

**Updates:** `docker compose pull && docker compose up -d`.

**Backups (required before real use)**
- Nightly `pg_dump` to a backup folder, keep 14 days.
- Nightly `tar` or `rsync` of the media volume.
- Copy backups off the server (another disk, NAS, or cloud bucket). Test a restore once.

**Resource expectations:** API and Postgres are light (about 1–2 GB RAM). Whisper and local OCR/LLMs are the heavy parts. Cloud LLM keeps the server small.

---

## 9. Security and privacy

- All traffic over HTTPS through Caddy. The API is not exposed directly.
- Passwords hashed with argon2. Sessions in HTTP-only, secure cookies. CSRF protection on mutating requests.
- Every query is scoped by `household_id`. Enforce it in one data-access layer and test it.
- Secrets (LLM key, DB password) come from `.env` or Docker secrets, never committed to the repo.
- **Privacy:** recipe photos and receipts may contain personal information. With the Claude API default, that content goes to Anthropic. The Ollama option keeps it on your server. Make this an explicit setting.
- Rate-limit import endpoints so a bad script can't drain the LLM budget. Track LLM usage per job.

---

## 10. Roadmap

| Phase | Scope | Done when |
|---|---|---|
| **P0 Foundation** | Repo, Docker image, Compose stack, Postgres + Alembic, auth, PWA shell, CI | `docker compose up` gives a working login page over HTTPS |
| **P1 Recipes** | Manual recipes, URL import (JSON-LD + LLM fallback), search, tags, photos | Import 10 real recipe URLs successfully |
| **P2 Inventory & barcodes** | Products, locations, stock ledger, barcode scan + Open Food Facts lookup, expiry view | Scan 20 grocery items and see them in stock |
| **P3 Planning & shopping** | Weekly calendar, grocery list from plan minus stock, "what can I make?", cook action (consumes stock) | Plan a week → get a correct, deduplicated shopping list |
| **P4 Receipts** | Receipt photo → extract → match → confirm → stock purchases | One real receipt imported with ≥90% lines matched |
| **P5 Social video import** | yt-dlp + Whisper + keyframe LLM pipeline with fallbacks | Import 5 TikTok/IG videos (FB via fallback) |
| **P6 Cookbook scan** | Page scan, recipe extraction, favorites, printable PDF | A favorite recipe prints cleanly as a PDF |

Each phase ships working software on its own, so you can use the app while later phases are built.

---

## 11. Decisions made in this plan (my calls, to confirm)

1. **Backend TypeScript on Node.js (Fastify), frontend React PWA.** One language end to end; see DEPLOYMENT.md §1. The Python library names in §2 and §6 map to Node equivalents in DEPLOYMENT.md §6.
2. **PostgreSQL 17**, with a Postgres-backed job queue. Keeps the stack small.
3. **One image, two roles (API and worker).**
4. **Claude API as the default LLM**, with Ollama as the local option. Behind one interface.
5. **Ledger-based inventory** (Grocy-style), so stock changes have history and can be undone.
6. **Household-scoped multi-user** from day one. Cheap to build early, painful to add later.

## 12. Open questions

Both questions are now partly answered in DEPLOYMENT.md. The server has 30 GB RAM and no usable GPU, so local vision is batch-only, and the recommended mode is B (local app, Claude API for vision). Still open: the Hermes and Mac mini details in DEPLOYMENT.md §7.
