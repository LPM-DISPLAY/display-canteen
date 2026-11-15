# DISPLAY Canteen

A portable web-based canteen ordering application (**MVP**) built for an organization's canteen, currently focused on **Roti Bakar** with interactive flavor customization. Customers can order via table/counter QR codes without logging in, tracked by **Name** and **WhatsApp number**, with automated queue-based ready time estimates and a portable admin/cashier dashboard.

---

## Core Features

### Customer App (Mobile-First)
- **Interactive Roti Bakar Customizer**: Visually select and combine up to 2 flavor toppings per item.
- **No-Login Checkout**: Identify orders quickly using only Customer Name and WhatsApp number.
- **Cash & QRIS Payments**: Supports pay-at-counter instructions (Cash) and QRIS payment proof image upload.
- **Live Order Status & Public Queue**: Real-time order status polling page (`/orders/:id`) with estimated ready time (WIB), plus a public queue board (`/queue`).

### Admin / PIC Cashier Dashboard (Desktop-First)
- **Order Kanban Dashboard (`/admin`)**: Monitor incoming orders, inspect and verify QRIS payment proofs, search and filter by payment method, and receive audio chime alerts for new orders.
- **Automated Queue Estimation**: Dynamically calculates `estimated_ready_at` based on active orders when an order moves to `PROCESSING`.
- **Semi-Automated WhatsApp Notification**: One-click `wa.me` link with a pre-filled message template to notify customers when their order is ready for pickup.
- **Sales Recap & CSV Export (`/admin/reports`)**: Revenue summary (Total, Cash, QRIS) and instant `.csv` export for shift handovers.

---

## Order Status Flow

1. `PENDING_PAYMENT` — Order created and awaiting payment.
2. `VERIFYING_PAYMENT` — Customer uploaded QRIS transfer proof; awaiting cashier verification.
3. `PROCESSING` — Payment confirmed; order is being prepared and queue-based ready time is calculated.
4. `READY` — Order is ready for pickup.
5. `COMPLETED` — Order has been picked up by the customer.
6. `CANCELLED` — Order cancelled (by customer while still `PENDING_PAYMENT`, or by cashier).

---

## Tech Stack

| Layer | Technology | Notes |
| :--- | :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite | SPA client using `react-router-dom` v7 |
| **Styling & UI** | Tailwind CSS v3, Inter, Material Symbols Outlined | Follows `DESIGN.md` (Light Mode Only) |
| **Backend** | Python 3.11, FastAPI, Uvicorn | REST API with Pydantic v2 validation |
| **ORM & Migrations** | SQLAlchemy 2, Alembic | Relational models & schema management |
| **Database** | PostgreSQL (Supabase Cloud) | Centralized source of truth across PIC laptops (auto-falls back to local SQLite `canteen_dev.db` when offline) |
| **Storage** | Supabase Storage (`payment-proofs`) | Stores QRIS transfer proofs (auto-falls back to local `backend/uploads/`) |
| **Testing** | Pytest, HTTPX (`TestClient`) | API test suite in `backend/tests/` |
| **Infrastructure** | Docker, Docker Compose, Nginx, Cloudflare Tunnel (`cloudflared`) | Portable runtime with a permanent public URL |

---

## Project Structure

```text
display-canteen/
├── backend/
│   ├── app/
│   │   ├── api/            # FastAPI routers (menus, orders, reports)
│   │   ├── core/           # Config (.env), DB connection, storage client
│   │   ├── models/         # SQLAlchemy models (Menu, Order, OrderItem)
│   │   ├── schemas/        # Pydantic request/response schemas
│   │   ├── services/       # Queue calculation, WA link generator, WIB time utils
│   │   └── main.py         # FastAPI entrypoint
│   ├── tests/              # API tests (pytest)
│   ├── alembic.ini
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/     # UI components (guest, admin, common)
│   │   ├── context/        # CartContext
│   │   ├── pages/          # Customer & admin route pages
│   │   ├── services/       # API client & audio chime
│   │   └── App.tsx
│   ├── nginx.conf          # Reverse proxy for /api and /uploads
│   ├── Dockerfile
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.ts
├── docs/stitch-designs/    # Google Stitch HTML & PNG UI prototypes
├── docker-compose.yml      # Orchestrates backend, frontend, and cloudflared
├── .env.example            # Environment variables template
├── PRD.md                  # Product Requirements Document
├── DESIGN.md               # Design System & UI Guidelines
└── AGENTS.md               # Development guidelines & roadmap
```

---

## Environment Configuration

Copy `.env.example` to `.env` in the repository root and update the values as needed:

```bash
cp .env.example .env
```

Key environment variables:
- `DATABASE_URL` — Supabase PostgreSQL connection string (if unreachable during local development, the backend falls back to `backend/canteen_dev.db` SQLite).
- `SUPABASE_URL` & `SUPABASE_KEY` — Supabase credentials for QRIS proof uploads (if omitted, files are saved locally in `backend/uploads/`).
- `TUNNEL_TOKEN` — Cloudflare Tunnel token so printed QR codes keep pointing to the same public domain regardless of which PIC laptop runs the stack.
- `ADMIN_SECRET_KEY` — Secret key for admin endpoints and dashboard access (default in `.env.example`: `displaycanteen2026`).
- `PORT` & `ALLOWED_ORIGINS` — Backend port and comma-separated CORS allowed origins.

---

## Getting Started

### 1. Run with Docker Compose (Recommended for Operations)

Start the full stack (`backend`, `frontend`, and `cloudflared`) from the repository root:

```bash
docker compose up --build
```

Local access once containers are running:
- **Frontend (Nginx)**: `http://localhost:3000`
- **Backend API Docs (Swagger)**: `http://localhost:8000/docs`
- **Health Check**: `http://localhost:8000/health`

### 2. Local Development (Without Docker)

**Backend** (run from the repository root `display-canteen` so `backend.app` imports resolve properly):

```bash
python -m venv backend/.venv
source backend/.venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.app.main:app --reload --port 8000
```

**Frontend** (in a separate terminal):

```bash
cd frontend
npm install
npm run dev
```

The Vite dev server runs at `http://localhost:5173` and proxies `/api` and `/uploads` requests to `http://localhost:8000`.

### 3. Running Backend Tests

From the repository root `display-canteen`:

```bash
pytest backend/tests/test_api.py
```

---

## Routes & API Endpoints

### Frontend Routes
- `/` — Splash screen
- `/menu` — Roti Bakar customizer & cart
- `/checkout` — Customer checkout & Cash/QRIS payment
- `/orders/:id` — Live order status tracker
- `/queue` — Public queue board
- `/admin` — Admin order Kanban dashboard
- `/admin/reports` — Sales recap & CSV export

### Backend API Endpoints
- `GET /health` — Server health check
- `GET/POST/PUT/DELETE /api/menus` — Menu management
- `POST /api/orders/checkout` — Create a new order
- `POST /api/orders/{order_id}/upload-proof` — Upload QRIS transfer proof
- `GET /api/orders/queue` — Public queue data
- `GET /api/orders/{order_id}` & `POST /api/orders/{order_id}/cancel` — Order details & self-cancellation
- `GET /api/orders` & `PUT /api/orders/{order_id}/status` — Admin order list & status transitions
- `GET /api/reports/dashboard` & `GET /api/reports/export` — Dashboard metrics & CSV download

---

## Related Documentation
- [PRD.md](PRD.md) — Product requirements & business flow
- [DESIGN.md](DESIGN.md) — Design tokens, status badges, and Stitch references
- [AGENTS.md](AGENTS.md) — Architecture rules & development phases
