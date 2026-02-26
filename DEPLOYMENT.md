# Deployment Guide (Vercel + Render + MongoDB Atlas)

## 1. MongoDB Atlas Setup
1. Create a cluster at https://www.mongodb.com/atlas.
2. Create DB user and password.
3. Allow network access (`0.0.0.0/0` for demo, restrict for production).
4. Copy connection string and set as `MONGO_URI`.

Screenshot placeholder: `docs/screenshots/atlas-cluster.png`

## 2. Backend Deploy (Render)
1. Push repo to GitHub.
2. In Render, create **Web Service** from repo.
3. Root directory: `backend`.
4. Build command: `npm install`.
5. Start command: `npm start`.
6. Add env vars from `backend/.env.example`.
7. Set `CLIENT_URL` to your Vercel frontend URL.

Screenshot placeholder: `docs/screenshots/render-service.png`

## 3. Frontend Deploy (Vercel)
1. Import same repo into Vercel.
2. Root directory: `frontend`.
3. Framework: Vite.
4. Add env vars:
   - `VITE_API_BASE_URL=https://<render-backend>.onrender.com`
   - `VITE_GOOGLE_AUTH_URL=https://<render-backend>.onrender.com/auth/google`
5. Deploy.

Screenshot placeholder: `docs/screenshots/vercel-project.png`

## 4. Google OAuth Setup
1. Go to Google Cloud Console -> Credentials.
2. Create OAuth client (Web app).
3. Add authorized redirect URI:
   - Local: `http://localhost:5000/auth/google/callback`
   - Prod: `https://<render-backend>.onrender.com/auth/google/callback`
4. Add `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` in backend env.

## 5. Post-Deploy Validation
1. Register/Login via UI.
2. Add expense and upload receipt.
3. Set budgets and verify alerts at 90%+.
4. Open reports and export CSV/PDF.
5. Verify `/docs` swagger endpoint.

## Optional: Zip for Submission
```bash
powershell Compress-Archive -Path backend,frontend,README.md,DEPLOYMENT.md,postman_collection.json -DestinationPath expense-app.zip -Force
```
