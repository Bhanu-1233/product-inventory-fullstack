# Product Inventory Management System – Skillwise Assignment

Full‑stack implementation using **React (frontend)**, **Node.js + Express (backend)**, and **SQLite**.

## Structure

```text
product-inventory-fullstack/
  backend/   # Node.js + Express + SQLite API
  frontend/  # React UI (Vite)
```

---

## 1. Backend Setup (Node.js + SQLite)

```bash
cd backend
cp .env.example .env
npm install
npm run dev     # or: npm start
```

By default the backend runs at: `http://localhost:4000`

### Important environment variables (`backend/.env`)

```env
PORT=4000
DATABASE_FILE=./database.sqlite
CORS_ORIGIN=http://localhost:5173
```

- `PORT` – which port Express listens on.
- `DATABASE_FILE` – SQLite file path (created automatically if missing).
- `CORS_ORIGIN` – allowed frontend origin(s). You can provide multiple origins separated by commas, e.g.:  
  `CORS_ORIGIN=http://localhost:5173,https://your-frontend.vercel.app`

The database and tables (`products`, `inventory_logs`) are created automatically on first run.

---

## 2. Frontend Setup (React + Vite)

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

By default Vite runs at: `http://localhost:5173`

### Environment variables (`frontend/.env`)

```env
VITE_API_BASE_URL=http://localhost:4000
```

When you deploy the backend (e.g. Render/Railway), update this to your live backend URL, for example:

```env
VITE_API_BASE_URL=https://skillwise-inventory-backend.onrender.com
```

---

## 3. Features Checklist (Assignment)

### Backend

- `POST /api/products/import` – CSV import (new products only, duplicate check by name)
- `GET  /api/products/export` – export all products as CSV
- `GET  /api/products` – list all products (optional category filter)
- `GET  /api/products/search?name=abc` – case‑insensitive search by name
- `POST /api/products` – create a product
- `PUT  /api/products/:id` – update (with validation and name uniqueness)
- `DELETE /api/products/:id` – delete
- `GET  /api/products/:id/history` – inventory logs for that product

Every stock change via `PUT` is logged into `inventory_logs` with:
- `productId, oldStock, newStock, changedBy, timestamp`

### Frontend

- Search bar (hits `/api/products/search`)
- Category dropdown filter (hits `/api/products` with `?category=`)
- Add product modal (inline create)
- Import and Export buttons in header
- Clean table UI:
  - Columns: Image | Name | Unit | Category | Brand | Stock | Status | Actions
  - Color‑coded stock status (In Stock / Out of Stock)
- Inline row editing with Save/Cancel
- Delete action per row
- Right‑side panel showing inventory history for selected product

The layout is fully responsive and should look good on desktop and mobile.

---

## 4. Deployment Hints

### Backend (Render / Railway)

1. Push this repo to GitHub.
2. On Render/Railway create a new Web Service from the `backend` folder.
3. Set build command: `npm install`
4. Set start command: `npm start`
5. Add environment variables in the dashboard:
   - `PORT` – (Render usually injects one; you can just use that or keep 4000)
   - `DATABASE_FILE=./database.sqlite`
   - `CORS_ORIGIN=https://your-frontend.vercel.app`
6. Deploy and note the live backend URL, e.g.: `https://skillwise-inventory-api.onrender.com`

### Frontend (Vercel / Netlify)

1. Create a new project from the same GitHub repo, but root set to `frontend`.
2. Build command: `npm run build`
3. Output directory: `dist`
4. Set environment variable:
   - `VITE_API_BASE_URL=https://skillwise-inventory-api.onrender.com`
5. Deploy and note the live frontend URL, e.g.: `https://skillwise-inventory.vercel.app`

Then send in your email:

- GitHub repo URL
- Frontend URL
- Backend base URL

And you’re done 🚀
