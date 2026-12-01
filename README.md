# Historia

Full-stack, Dockerized e-commerce price and inventory monitoring platform. Historia runs a containerized Node.js and Playwright scraping backend alongside a React dashboard, indexing multi-page product catalogs into PostgreSQL for sub-50ms search, executing unattended 2-hour variant price checks, and maintaining a complete per-attempt scrape audit trail with interactive trend charts and CSV export.

## Key Engineering Highlights

| Challenge | Solution | Result |
|---|---|---|
| **Reproducible browser runtime** | Dockerized Node.js backend packaging Playwright Chromium and OS-level shared libraries | Eliminates host dependency drift across local machines and cloud runtimes |
| **Multi-page catalog ingestion** | Concurrent bounded HTTP fetching (`Axios` + `Cheerio`) with automatic Playwright fallback for JS-rendered pages | Syncs 48 pages (~960 products) in **~30s** vs. 5+ min with headless browser crawling |
| **Search latency** | Pre-synced PostgreSQL `products` table with `pg_trgm` extension and GIN trigram index (`idx_products_name_trgm`) | Indexed `ILIKE` search returns in **< 50ms** without blocking live scrapes |
| **Randomized store pagination** | Canonical `store_product_id` extraction paired with `ON CONFLICT (store_product_id) DO UPDATE` upserts | Fully resilient to dynamic page shuffling and DOM reordering |
| **Async client-side pricing** | Playwright automation (`productPageScraper.js`) selecting variants, triggering dynamic price actions, and waiting on DOM/network settlement | Reliable price and stock extraction on JS-hydrated product pages |
| **Intermittent 5xx & DNS outages** | Exponential backoff with jitter, atomic DB lease locks (`is_locked`, `locked_at` with TTL), and per-attempt logging | Zero overlapping cron runs; dashboard and historical charts stay online during upstream outages |
| **Sleep-safe scheduling** | External cron calling `POST /api/scrape/run` (authenticated via `x-cron-secret`) with immediate `202 Accepted` async execution | Reliable 2-hour unattended runs on cold-starting cloud instances |

## Tech Stack

| Layer | Technologies |
|---|---|
| **Containerization** | Docker (Node.js + Playwright Chromium runtime) |
| **Frontend** | React 18, Vite, CSS Modules, Lucide React, Recharts |
| **Backend API** | Node.js, Express |
| **Ingestion & Scraping** | Playwright (Chromium), Axios, Cheerio |
| **Database** | PostgreSQL 15 (Supabase) with `pg_trgm`, `pgcrypto`, Row Level Security (RLS) |
| **Scheduling & Ops** | External Webhook Cron (`cron-job.org`), REST API |

## System Architecture

```mermaid
flowchart TD
    User([User Browser]) -->|HTTPS| Frontend[React + Vite SPA]
    Cron[External Cron\nEvery 2 Hours] -->|POST /api/scrape/run\nx-cron-secret| Backend

    Frontend -->|REST API| Backend

    subgraph Docker Container
        Backend[Express.js API Server]
        CatalogService[Hybrid Catalog Sync]
        Scraper[Playwright Chromium Engine]
        Logger[Structured Logger & Error Classifier]
        Backend --- CatalogService & Scraper & Logger
    end

    Backend --> DB[(PostgreSQL / Supabase)]
    Scraper -->|Dynamic Variant & Price Scrape| Store[Target Storefront]
    CatalogService -->|Concurrent 48-Page Sync| Store

    subgraph Database Tables
        T1[(products\nGIN Trigram Index)]
        T2[(tracked_items\nTTL Lease Locking)]
        T3[(scrape_runs\nBatch Metadata)]
        T4[(scrape_attempts\nAudit Log & History)]
    end

    DB --- T1 & T2 & T3 & T4
```

## Database Schema & Security

Schema definitions live in [`backend/src/db/schema.sql`](backend/src/db/schema.sql).

* **`products`**: Normalized catalog entries (`id`, `store_product_id`, `name`, `product_url`, `metadata_json`, timestamps) indexed with `idx_products_name_trgm` for fast fuzzy and substring matching.
* **`tracked_items`**: Monitored product and variant combinations (`product_id`, `selected_option_label`, `selected_option_key`, `is_active`, `scrape_interval_minutes`, `is_locked`, `locked_at`) with atomic lease locking to prevent duplicate concurrent scrapes.
* **`scrape_runs`**: Batch execution records (`triggered_at`, `finished_at`, `run_status`, `total_items`, `successful_items`, `failed_items`).
* **`scrape_attempts`**: Granular per-attempt audit trail (`tracked_item_id`, `scrape_run_id`, `attempt_number`, `outcome` [`success` | `retried` | `failed`], `price`, `stock_status`, `error_message`, `duration_ms`).
* **Row Level Security (RLS):** Enabled across all tables to block unauthorized client access via public keys; the backend authenticates server-side using `SUPABASE_SERVICE_ROLE_KEY`.

## API Reference

### System & Catalog
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Service health, DB connectivity, and catalog status |
| `GET` | `/api/products/search?q=:query` | Indexed trigram search across cached catalog (`< 100ms`) |
| `GET` | `/api/products/options?url=:itemUrl` | Extracts available product variants/options |
| `POST` | `/api/products/sync-catalog` | Triggers background catalog sync across all pages |

### Tracking, History & Export
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/tracked-items` | Lists monitored items with latest price, stock, and run status |
| `POST` | `/api/tracked-items` | Registers a product + variant for monitoring |
| `PATCH` | `/api/tracked-items/:id` | Updates active status or scrape interval |
| `DELETE` | `/api/tracked-items/:id` | Removes an item from tracking |
| `POST` | `/api/tracked-items/:id/scrape-now` | Runs an immediate on-demand scrape |
| `GET` | `/api/tracked-items/:id/history` | Returns successful price/stock time-series data |
| `GET` | `/api/tracked-items/:id/logs` | Returns full attempt audit log (`success`, `retried`, `failed`) |
| `GET` | `/api/export/csv` | Exports full scrape history in RFC-4180 CSV format |
| `POST` | `/api/scrape/run` | Executes scheduled batch scrape (requires `x-cron-secret` header) |

## Docker Setup

The backend is containerized so Node.js, Playwright, Chromium, and all required system libraries run identically across local development and cloud deployments without baking secrets into the image.

```bash
# 1. Create the runtime environment file
cp backend/.env.example backend/.env

# 2. Build the backend image
docker build -t historia-backend ./backend

# 3. Run the container with runtime environment variables
docker run --rm -p 8080:8080 --env-file backend/.env historia-backend
```

Verify the container is healthy:
```bash
curl http://localhost:8080/api/health
```

## Local Setup (Without Docker)

### Prerequisites
* Node.js `>= 18.0.0`, npm `>= 9.0.0`
* PostgreSQL 15 instance (or Supabase project)

### 1. Database Initialization
Run [`backend/src/db/schema.sql`](backend/src/db/schema.sql) in your PostgreSQL/Supabase SQL editor and ensure Row Level Security (RLS) is enabled.

### 2. Backend
```bash
cd backend
cp .env.example .env
```

Configure `backend/.env`:
```env
PORT=8080
CORS_ORIGINS=http://localhost:5173
SUPABASE_URL=[https://your-project.supabase.co](https://your-project.supabase.co)
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
STORE_BASE_URL=[https://your-target-storefront.example.com](https://your-target-storefront.example.com)
CRON_SECRET=your-secret-token
SCRAPER_HEADLESS=true
```

Install dependencies, Chromium binaries, and start the server:
```bash
npm install
npx playwright install --with-deps chromium
npm run dev
```

### 3. Frontend
```bash
cd frontend
cp .env.example .env
```

Set `VITE_API_BASE_URL=http://localhost:8080` in `frontend/.env`, then start Vite:
```bash
npm install
npm run dev
```

## Scheduled Execution & Deployment

* **Backend (Docker):** Deploy the backend container image on any Docker-compatible host (such as Render) with the required environment variables injected at runtime.
* **Frontend:** Deploy `frontend/` as a static Vite build with `VITE_API_BASE_URL` pointing to the backend URL.
* **Unattended Cron:** Configure a 2-hour schedule (`0 */2 * * *`) to send `POST <BACKEND_URL>/api/scrape/run` with header `x-cron-secret: <CRON_SECRET>` and a 60s timeout. The endpoint immediately returns `202 Accepted` and processes the batch asynchronously.

## CSV Export Format

`GET /api/export/csv` exports one row per scrape attempt with UTC ISO-8601 timestamps, leaving `price` and `stock` empty on failed attempts for transparent auditability:

```csv
store_product_id,product_name,selected_option,scraped_at,price,stock,outcome
2104,"Wireless Noise-Canceling Headphones","128GB Black",2026-09-28T08:00:00.000Z,249.99,"In Stock",success
2104,"Wireless Noise-Canceling Headphones","128GB Black",2026-09-28T10:00:00.000Z,259.99,"In Stock",success
1042,"Smart Fitness Tracker","Standard Kit",2026-09-28T12:00:00.000Z,,,failed
```

## CLI Utilities

```bash
npm run catalog:sync    # Full multi-page catalog sync into PostgreSQL
npm run scrape:once     # Execute one scheduled-style scrape cycle
npm run scrape:headed   # Run Playwright in visible browser mode for local debugging
```

## License

MIT License
