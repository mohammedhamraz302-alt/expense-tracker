# Expense Tracker & Budget Manager

Production-ready full-stack expense tracking app with JWT auth (email/password + Google OAuth), budgets, charts, reports, CSV/PDF export, and deployment-ready configs.

## Tech Stack
- Frontend: React + Vite + Tailwind CSS + Chart.js + Framer Motion
- Backend: Node.js + Express.js + MongoDB Atlas (Mongoose)
- Auth: JWT access + refresh tokens, bcrypt, Google OAuth
- Security: Helmet, CORS, rate-limit, validation/sanitization
- Deploy: Vercel (frontend) + Render (backend)

## Folder Structure
```text
expense/
  backend/
  frontend/
  README.md
  postman_collection.json
  DEPLOYMENT.md
```

## Quick Start (Local)
1. Clone and open this repo.
2. Backend:
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```
3. Frontend (new terminal):
```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```
4. Open `http://localhost:5173`

## Environment Variables
Backend `.env` (copy from `backend/.env.example`):
- `PORT=5000`
- `MONGO_URI=`
- `JWT_ACCESS_SECRET=`
- `JWT_REFRESH_SECRET=`
- `JWT_ACCESS_EXPIRES=15m`
- `JWT_REFRESH_EXPIRES=7d`
- `CLIENT_URL=http://localhost:5173`
- `GOOGLE_CLIENT_ID=`
- `GOOGLE_CLIENT_SECRET=`
- `GOOGLE_CALLBACK_URL=http://localhost:5000/auth/google/callback`

Frontend `.env`:
- `VITE_API_BASE_URL=http://localhost:5000`
- `VITE_GOOGLE_AUTH_URL=http://localhost:5000/auth/google`

## API Overview
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/refresh`
- `POST /auth/logout`
- `GET /auth/google`
- `GET /auth/google/callback`
- `GET /api/expenses`
- `POST /api/expenses`
- `PUT /api/expenses/:id`
- `DELETE /api/expenses/:id`
- `GET /api/budgets`
- `POST /api/budgets`
- `PUT /api/budgets/:id`
- `GET /api/reports/:month`
- `POST /api/uploads`
- `GET /api/tips`

Swagger UI: `http://localhost:5000/docs`

## One-Click Deploy
Frontend (Vercel):
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=<YOUR_REPO_URL>&root-directory=frontend)

Backend (Render):
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=<YOUR_REPO_URL>)

Heroku option:
```bash
cd backend
heroku create your-expense-api
heroku config:set MONGO_URI=... JWT_ACCESS_SECRET=... JWT_REFRESH_SECRET=...
git subtree push --prefix backend heroku main
```

## Seed Sample Data
```bash
cd backend
npm install
cp .env.example .env
npm run seed
```

## Screenshots
Add your captures after running locally:
- `docs/screenshots/dashboard.png`
- `docs/screenshots/reports.png`
- `docs/screenshots/mobile.png`

Example placeholders:
![Dashboard](docs/screenshots/dashboard.png)
![Reports](docs/screenshots/reports.png)
![Mobile](docs/screenshots/mobile.png)

## Live Demo
- Frontend: `<VERCEL_URL>`
- Backend: `<RENDER_URL>`

## Notes
- Receipt uploads are stored in backend `/uploads` and saved as URL in DB.
- AI-like budget tips are generated from current spending trends.
