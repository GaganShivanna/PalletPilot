# PalletPilot

Turn a short video of a liquidation pallet into a reviewable resale inventory. An iOS app uploads the clip; a FastAPI backend finds the products in it, identifies them, and drafts a listing for each one.

## Architecture

```mermaid
flowchart TB
    V["Pallet video"] --> APP["SwiftUI iOS app<br/>upload, progress, inventory, export"]
    CSV["Optional manifest CSV"] -->|"API upload"| API
    APP <-->|"REST and server-sent events"| API["FastAPI backend"]
    API --> JOB["Job pipeline<br/>one job per video"]
    JOB --> PROV["AI provider layer<br/>chosen by AI_PROVIDER"]
    PROV --> MOCK["Mock provider<br/>default, fully offline"]
    PROV --> META["Hosted SAM and Muse Spark<br/>need MUSE_API_KEY"]
    JOB --> DB[("SQLite<br/>jobs, pallets, items, events")]
    JOB --> FILES["Local files<br/>videos, frames, crops"]

    classDef own fill:#dbeafe,stroke:#2563eb,color:#0f172a
    classDef other fill:#f1f5f9,stroke:#64748b,color:#0f172a
    class APP,API,JOB,PROV,MOCK own
    class V,CSV,META,DB,FILES other
```

## From video to inventory

```mermaid
flowchart TB
    A["Sample frames<br/>2 to 5 per second, 300 at most"] --> B["Find products<br/>SAM segmentation"]
    B --> C["Identify each product<br/>Muse Spark, with retries"]
    C --> D["Compare with the manifest<br/>if one was uploaded"]
    D --> E["Pick a product photo<br/>falls back to the video crop"]
    E --> F["Draft listing and price estimate"]
    F --> G["Save item and send listing.ready"]
    G -->|"next product"| C
    G --> H["Person reviews and edits<br/>in the app"]
    H --> I["CSV export"]

    classDef own fill:#dbeafe,stroke:#2563eb,color:#0f172a
    classDef other fill:#f1f5f9,stroke:#64748b,color:#0f172a
    class A,B,C,D,E,F,G own
    class H,I other
```

Every item starts as `needs_review`. If one product fails to identify, the job carries on with the rest.

## Quick start

Backend (Python 3.13). The default provider is `mock`, so no API key is needed:

```bash
cd backend
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/uvicorn app.main:app --reload
```

The API runs on `http://127.0.0.1:8000`, with interactive docs at `/docs`.

iOS app: open `ios/PalletPilot.xcodeproj` in Xcode, choose an iPhone simulator (iOS 17 or later) and press Run. [`ios/README.md`](ios/README.md) walks through the full demo.

To use the hosted models, copy `backend/.env.example` to `backend/.env`, then set `AI_PROVIDER=real`, `MUSE_API_KEY`, and `SAM_CONCEPTS` (one to five product types to look for).

## API

| Endpoint | Purpose |
| --- | --- |
| `POST /pallets` | Create a pallet |
| `POST /jobs` | Upload a video and start processing |
| `GET /jobs/{id}` | Job status |
| `GET /jobs/{id}/events` | Live progress as server-sent events |
| `GET /pallets/{id}/items` | Inventory for a pallet |
| `GET /items/{id}`, `PATCH /items/{id}` | Read or edit one item |
| `GET /pallets/{id}/export` | CSV export |

The full contract is in [`docs/openapi.json`](docs/openapi.json).

## Repository layout

| Path | Contents |
| --- | --- |
| [`backend/app/routes`](backend/app/routes) | HTTP endpoints |
| [`backend/app/services`](backend/app/services) | Pipeline, frame sampling, pricing, listings, exports |
| [`backend/app/providers`](backend/app/providers) | Mock, SAM and Muse Spark adapters |
| [`ios/PalletPilot`](ios/PalletPilot) | SwiftUI app |
| [`docs`](docs) | API contract, AI integration notes, current status |

## Tests

```bash
cd backend
.venv/bin/python -m pytest -q
```

## Current limits

- Prices are rough placeholders by category, not market data. Items without a known category have no price.
- Generated product photos are not implemented; the app uses crops from the video.
- Detection accuracy has not been tuned broadly. See [`docs/CURRENT_STATUS.md`](docs/CURRENT_STATUS.md).
