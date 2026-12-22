# Pantry — Deployment, Stack Decision, and Hermes Integration

This document updates PLAN.md with three things:
1. The backend language decision (TypeScript on Node.js).
2. Where the app can run (cloud, local, or hybrid), and what the local version needs.
3. How the Mac mini running Hermes can do work and upload recipes.

---

## 1. Backend decision: TypeScript on Node.js

| Factor | TypeScript / Node.js | C# / .NET |
|---|---|---|
| Language across the stack | One language for backend, worker, and React PWA | Split: C# backend, TS frontend |
| Shared contract | Zod schemas define the API and ingest payloads; the frontend and Hermes use the same types | Needs OpenAPI codegen to share types with the frontend |
| LLM SDKs | Official Anthropic TypeScript SDK | Community SDKs; official support is thinner |
| Recipe/web parsing | Strong npm ecosystem (cheerio, JSON-LD parsing) | Good (AngleSharp), but fewer recipe-specific libraries |
| Speech-to-text | whisper.cpp via binary or Node binding | Whisper.net is excellent |
| Runtime and image size | Smaller slim image, fast iteration | Strong performance, larger image |
| Your familiarity | Choose this if you write TS day to day | Choose this if you know .NET well |

**Recommendation: TypeScript.** The main reason is one language end to end, with shared schemas between the app, the API, the worker, and Hermes. C# would be a reasonable choice if .NET is your strongest language. Either works; this decision affects how much code is shared, not the architecture.

**Node stack**

| Concern | Choice |
|---|---|
| Runtime | Current Node.js Active LTS, pinned in the Dockerfile |
| HTTP framework | Fastify (fast, schema-first) |
| Validation and API types | Zod, with OpenAPI generated from the same schemas |
| ORM and migrations | Drizzle ORM + drizzle-kit (SQL-close, explicit migrations) |
| Database | PostgreSQL 17 |
| Job queue | pg-boss (Postgres-backed; uses `SKIP LOCKED` internally) |
| Frontend | React + Vite + TypeScript PWA |
| Tests | Vitest (unit/integration), Playwright (end-to-end, including camera-free barcode input) |

---

## 2. Deployment modes

Two separate choices: **where the app runs** and **where the LLM runs**.

| Mode | App and data | LLM | Privacy | Running cost | Ops burden | Notes |
|---|---|---|---|---|---|---|
| **A. Fully local** | Ubuntu box | Local CPU model (small, slow) | Everything stays home | Electricity only | Highest (you run the models) | Import quality and speed are limited; see §3.3 |
| **B. Local app + cloud LLM** (recommended start) | Ubuntu box | Claude API | Photos and text sent to Anthropic | Low (API usage per import) | Low to medium | Best quality per dollar; the app and data stay home |
| **C. Cloud-hosted** | VPS (2 vCPU / 4 GB RAM is enough) | Claude API | Data on a VPS provider | Monthly VPS plus API | Low (managed uptime, easy HTTPS) | Exposes your data to a third party; no home network exposure |
| **Hybrid** (add-on) | Any of the above | Hermes on Mac mini does extraction, uploads structured recipes | Depends on Hermes's model | Hardware you already own | Medium | See §5. Works with A, B, or C |

**Recommendation:** Mode B now. The Ubuntu box runs the app, Postgres, and media, so the data stays on your hardware. Only the content that needs LLM processing (a photo, a transcript, a page of text) goes to the API. Move toward A if privacy requirements tighten. Hermes can be added in any mode.

**Cost note:** Per-import API cost is typically cents for a recipe, a receipt, or a page. Check current pricing before committing; it changes.

**Model choice for B:** Sonnet-class model (claude-sonnet-5-5) for vision (photos, receipts, video keyframes) and structuring. A Haiku-class model (claude-haiku-5-5) for cheap cleanup tasks like ingredient normalization. Make the model a config setting, not code.

---

## 3. Local version: the Ubuntu machine

### 3.1 Hardware fit

| Resource | Yours | Assessment |
|---|---|---|
| CPU | i7-6700K, 4C/8T, up to 4.2 GHz | Fine for the app, Postgres, and Jellyfin. It is the bottleneck for any local ML. |
| RAM | 30 GB (≈26 GB free) | Comfortable. Budget in §3.2. |
| GPU | Radeon R9 290X/390X (Hawaii, 4 GB VRAM) | **Not usable for ML.** No CUDA. AMD's ROCm stack no longer supports this generation, so assume CPU-only. Vulkan-based inference (llama.cpp) may work on this card; it is unverified and a stretch experiment, not part of the plan. |
| OS | Ubuntu 26.04.1 LTS, kernel 7.0 | Good. Use Docker Engine from Docker's apt repo. |
| Storage | 228 GB root, 19% used (≈185 GB free) | Enough for years of recipes and media. Use a dedicated `/srv/pantry` directory. |

### 3.2 RAM and CPU budget (estimate)

| Component | RAM (est.) | CPU limit (suggested) |
|---|---|---|
| Postgres 17 | 1–2 GB | 1 core |
| API (Fastify) | 0.3 GB | 1 core |
| Worker (Node) | 1 GB base | 2 cores |
| Whisper (`small` model, when used) | 1–2 GB | shares worker cores |
| Local LLM (7B Q4, Mode A only) | 5–6 GB | shares worker cores |
| Caddy | 50 MB | minimal |
| Jellyfin (existing) | ~1 GB + transcode | **Give Jellyfin priority** |
| OS and headroom | rest | — |

Use Docker `cpus` and `mem_limit` on the worker so an import job can't starve Jellyfin.

### 3.3 What local ML can realistically do on this CPU

These are estimates, not measurements. Benchmark in P1 before committing to a design.

| Task | Local CPU (this box) | Verdict |
|---|---|---|
| Ingredient parsing, text structuring (7B Q4 model) | roughly 3–5 tokens/s | Works for batch jobs. A typical recipe takes minutes. Not interactive. |
| Photo/page vision (small VLM) | minutes per image | Batch only. Quality varies a lot. |
| Speech-to-text (whisper.cpp, `small`) | tens of seconds per minute of audio | Acceptable for background video imports. |
| OCR (Tesseract) | seconds per page | Good for clean printed text. Weak on handwriting and photo-skewed pages. |
| Barcode lookup, DB, API | instant | No issue. |

**Implication:** Mode A works but feels slow. Mode B (cloud LLM) for vision and structuring is the practical choice. Local Whisper and Tesseract are good on this box regardless of mode.

### 3.4 Storage layout

```
/srv/pantry/
  compose/            docker-compose.yml, Caddyfile, .env (not in git)
  pgdata/             Postgres data (or a named volume)
  media/
    recipes/          photos, imported images          (~2–4 MB each)
    cookbook/         page scans, stored as JPEG        (~1–3 MB per page; 500 pages ≈ 1 GB)
    receipts/         receipt photos
    video-keyframes/  temporary; deleted after processing
  backups/            local dumps (copied off-box, see §4)
```

Downloaded videos are temporary. The worker keeps the transcript, caption, and a thumbnail, then deletes the video. This keeps disk use small.

---

## 4. Requirements for the local version

**Hardware and OS**
- [x] Ubuntu 26.04 LTS on the i7-6700K box.
- [ ] Docker Engine and the Compose plugin, from Docker's official apt repository.
- [ ] `unattended-upgrades` enabled for security patches.
- [ ] Time sync (`systemd-timesyncd`) on, so TLS and tokens don't fail on clock skew.
- [ ] UPS recommended (power loss corrupts Postgres if not handled cleanly).

**Network**
- [ ] Static LAN address or DHCP reservation for the Ubuntu box.
- [ ] `ufw` firewall: allow 80/443 from LAN and your Tailscale network only. Deny everything else. Postgres is never exposed outside the Docker network.
- [ ] Remote access: **Tailscale** (recommended). No port forwarding to the internet.
- [ ] Names: a local DNS entry (router or Pi-hole) such as `pantry.home`, or Tailscale MagicDNS.
- [ ] HTTPS on the LAN: Caddy with its internal CA, or Tailscale-issued certificates. Let's Encrypt requires a public domain and is optional.

**Application**
- [ ] Single `.env` for secrets (API keys, DB password, token signing secret). Never committed.
- [ ] Container health checks and `restart: unless-stopped`.
- [ ] Log rotation for Docker (`max-size`, `max-file`).

**Data protection**
- [ ] Nightly `pg_dump` into `/srv/pantry/backups/`, keep 14 days.
- [ ] Nightly copy of `/srv/pantry/media/` and backups **off the box** (the Mac mini, a NAS, or cloud object storage via restic or borg). A backup on the same disk doesn't count.
- [ ] One documented restore test before relying on it.

**Monitoring**
- [ ] Disk usage alert at 80%.
- [ ] Simple uptime check (Uptime Kuma in a container, or a cron job that pings the health endpoint).

**Coexistence with Jellyfin**
- [ ] Jellyfin keeps its existing resources; the worker has CPU and memory limits.
- [ ] Jellyfin's media directories are not mounted into Pantry containers.

---

## 5. Hermes on the Mac mini (hybrid)

### 5.1 Roles Hermes could play

| Role | What Hermes does | Why it helps |
|---|---|---|
| **A. Heavy extractor** | Takes a photo, video, or page; runs its own model (local or API); uploads a structured recipe | Offloads the Ubuntu CPU; the Mac may be much faster at local models |
| **B. Batch importer** | Works through a list of URLs or a folder of scans overnight | Keeps the Ubuntu box quiet during the day |
| **C. Conversational front end** | "What can I make tonight?" using the API | Natural-language interface; no UI work |

Role A is the most useful. Role C works the same way once the API exists.

### 5.2 Mac mini capability (needs your input)

If it's an Apple Silicon Mac mini with 16 GB or more of unified memory, it can run 7–14B models at usable speed through MLX or Ollama. That would make it a much better local extractor than the Ubuntu box. I need the model and memory to confirm.

### 5.3 Ingest API contract (what Hermes uses)

The same API serves the web app, Hermes, and any future client. Hermes is just another client with its own token.

**Authentication**
- API tokens are created in the admin UI, one per client (e.g. `hermes-mac-mini`).
- Each token has a scope list. For Hermes: `ingest:write`, optionally `ingest:autopublish`.
- Tokens are bound to one household, stored hashed, and revocable.
- Requests use `Authorization: Bearer <token>` over HTTPS.

**Endpoints**

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/v1/imports` | Create an import from a URL, text, photo, or video (multipart for media). The server does the extraction. |
| `POST` | `/api/v1/imports/recipes` | Submit a **pre-extracted** recipe as JSON. Validated by the Zod schema. Hermes does the extraction. |
| `GET` | `/api/v1/imports/{id}` | Check status: `queued`, `processing`, `pending_review`, `failed`. |
| `GET` | `/api/v1/foods?q=` | Look up canonical ingredient names so Hermes can match them. |
| `GET` | `/api/v1/health` | Liveness check for Hermes to confirm the server is reachable. |

**Structured recipe payload (example)**

```json
{
  "title": "Sheet-pan lemon chicken",
  "source": { "type": "tiktok", "url": "https://www.tiktok.com/@example/video/123" },
  "servings": 4,
  "times": { "prepMinutes": 10, "cookMinutes": 35 },
  "ingredients": [
    { "raw": "2 lbs chicken thighs", "quantity": 2, "unit": "lb", "food": "chicken thigh" },
    { "raw": "1 lemon, sliced", "quantity": 1, "unit": "each", "food": "lemon", "note": "sliced" }
  ],
  "steps": [
    "Heat oven to 425°F.",
    "Toss chicken with olive oil, salt, and lemon."
  ],
  "tags": ["dinner", "sheet-pan"]
}
```

**Rules**
- Recipes land in `pending_review` unless the token has `ingest:autopublish`. You approve them in the app.
- `Idempotency-Key` header on POST. Retries never create duplicates.
- Rate limit per token (e.g. 60 requests/min) so a bad script can't flood the system.
- Every import stores who sent it (token name) and the raw payload, for audit and re-processing.
- Hermes gets no access to other households, users, or admin functions.

**Network path:** Mac mini → Ubuntu box over Tailscale or the LAN, HTTPS only. The Mac mini is not a server; it only makes outbound calls, so no ports are opened on it.

**Failure behavior:** if the Ubuntu box is down, Hermes queues locally and retries. Nothing in Pantry depends on Hermes being up.

**Open detail:** I haven't seen Hermes's configuration, so I'm assuming it can make HTTPS calls with a bearer token and run a local or API model. Confirm this and tell me what model it can run.

---

## 6. How this changes the roadmap (PLAN.md §10)

| Phase | Change |
|---|---|
| **P0 Foundation** | Add: deploy the Compose stack to the Ubuntu box; set up Tailscale, ufw, backups, and the health endpoint. Done when the box serves HTTPS over the LAN and the first backup restores. |
| **P1 Recipes** | Add: the ingest API and token system (§5.3). Add: benchmark local whisper.cpp and Tesseract on the box, and a local 7B text model, so the Mode A/B decision is based on measured numbers. |
| **P4 Receipts** | Unchanged, with the Claude vision path. |
| **P5 Social video** | Add: the Hermes extraction role as an alternative to the server-side worker, so you can compare. |
| **P6 Cookbook** | Unchanged. Rendering uses headless Chromium (already common in Node), not WeasyPrint. |

**Library mapping (Python → Node, to verify in P1)**

| Need | PLAN.md candidate (Python) | Node candidate |
|---|---|---|
| Recipe page parsing | recipe-scrapers | schema.org JSON-LD parsing with cheerio; evaluate existing recipe-scraper packages in P1 |
| Ingredient line parsing | ingredient-parser | `parse-ingredient` (verify) |
| Unit conversion | pint | `convert-units` plus a per-food conversion table |
| Video download | yt-dlp | yt-dlp binary, called as a subprocess (language-independent) |
| Speech-to-text | faster-whisper | whisper.cpp binary, or a Node binding |
| OCR | PaddleOCR / Tesseract | Tesseract binary (PaddleOCR is Python-only) |
| PDF rendering | WeasyPrint | Headless Chromium `page.pdf()` |

---

## 7. Open questions

1. **Hermes:** what it is (which software, which model, what it can run), and whether it can make outbound HTTPS calls with a token. Changes whether §5 is a role it plays or a separate script.
2. **Mac mini:** chip (Apple Silicon or Intel), and memory. Determines whether it's a good local extractor.
3. **Remote access:** do you want to use Pantry away from home? If yes, I recommend Tailscale.
4. **Privacy:** Mode B (cloud LLM, data stays home) is the recommendation. Confirm, or tell me you want Mode A (fully local) as the default.
