# InsightPilot Deployment

InsightPilot is deployed using **Vercel** for the frontend and **Render** for the backend.

## Live Links

- **Frontend:** https://insight-pilot-ashen.vercel.app/
- **Backend API:** https://insightpilot-api-liyw.onrender.com
- **API Documentation:** https://insightpilot-api-liyw.onrender.com/docs

## Backend – Render

1. Create a Web Service using the GitHub repository.
2. Set the root directory to `backend`.
3. Configure:

| Setting | Value |
|---|---|
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |

4. Add environment variables:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
ALLOWED_ORIGINS=http://localhost:3000,https://insight-pilot-ashen.vercel.app
```

## Frontend – Vercel

1. Import the GitHub repository into Vercel.
2. Set the root directory to `frontend`.
3. Add the environment variable:

```env
NEXT_PUBLIC_API_URL=https://insightpilot-api-liyw.onrender.com
```

4. Deploy the application.

## Local Development

**Backend:**
```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

Create `.env` in `backend/` and `.env.local` in `frontend/` using the environment variables above, with the appropriate local API URL.

For local development, the frontend runs at `http://localhost:3000` and the backend at `http://127.0.0.1:8000`.
