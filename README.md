# fake-news-detector-
# AI Fake News Detector - Backend

This Flask backend provides endpoints for text fake news detection using a Hugging Face model.

Quick start

1. Create a virtual environment and activate it.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Configure `.env` with your `MONGO_URI` and `JWT_SECRET`.

4. Run the app:

```bash
python app.py
```

The server listens on port 5000 by default and allows CORS from http://localhost:5173.
# AI Fake News Detector - Frontend

This is the React + Vite frontend for the AI Fake News Detector project.

Features:
- Login / Signup (JWT)
- Analyze text or image via backend
- History, Profile, Settings
- Dark / Light theme

Setup

1. Install dependencies:

```powershell
cd frontend; npm install
```

2. Start dev server:

```powershell
npm run dev
```

Backend

Make sure the Flask backend is running on `http://localhost:5000` and supports the documented routes.

Environment

- Edit `.env` to change `VITE_API_BASE_URL` if needed.
