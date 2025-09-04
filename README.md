# My Fullstack Demo (React + Express + MongoDB Atlas)

A tiny, deploy-ready full-stack app: Notes list with add and list APIs.

## Stack
- Frontend: React (Vite)
- Backend: Node.js + Express
- Database: MongoDB Atlas

---

## 1) Local Setup

### Prereqs
- Node.js 18+
- A MongoDB Atlas cluster (free)

### Backend
```bash
cd backend
cp .env.example .env
# edit .env and paste your Atlas connection string in MONGO_URI
npm install
npm start
# Server runs on http://localhost:5000
```

### Frontend
Open a new terminal:
```bash
cd frontend
npm install
npm run dev
# App runs on http://localhost:5173 (Vite default)
```

The frontend expects the backend at `http://localhost:5000`. You can change the API base URL in `frontend/src/App.jsx` if needed.

---

## 2) GitHub

From the project root:
```bash
git init
git add .
git commit -m "Full stack demo: React + Express + MongoDB Atlas"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/my-fullstack-demo.git
git push -u origin main
```

---

## 3) Deploy

### Backend on Render
1. Push this repo to GitHub.
2. Create a **Web Service** on https://render.com and connect your repo.
3. Set **Root Directory** to `backend/`.
4. Set the **Start Command** to:
   ```bash
   node server.js
   ```
5. Add environment variable: `MONGO_URI` = your Atlas URI.
6. Deploy. You’ll get a public API URL, e.g. `https://your-app.onrender.com`.

### Frontend on Vercel
1. Go to https://vercel.com and import your GitHub repo.
2. Set **Root Directory** to `frontend/` (Framework: Vite).
3. In `frontend/src/App.jsx`, set `API_BASE` to your Render URL, e.g. `https://your-app.onrender.com`.
4. Deploy.

---

## 4) API

- `GET /api/notes` → list notes
- `POST /api/notes` with `{ "text": "..." }` → add note
- `DELETE /api/notes` → delete all notes (utility)

---

## 5) Troubleshooting
- If `npm` not found: reinstall Node.js from nodejs.org.
- If Mongo connection fails: verify `MONGO_URI` and IP Access List in Atlas (allow your server IP or 0.0.0.0/0 for testing).
- CORS errors in browser: the backend already enables CORS for all origins by default.
