# 🚀 FlavorGraph - Final Deployment Guide

## ✅ ALL ISSUES RESOLVED - READY TO DEPLOY

---

## 🎯 How Backend Works (Simple Explanation)

### You Only Run ONE File: `run.py`

When you run `python run.py`, here's what happens automatically:

```
run.py (YOU RUN THIS)
   ↓
   Imports and starts → main.py (FastAPI app)
   ↓
   main.py automatically imports:
   ├── models/recipe_models.py (Data structures)
   ├── services/recipe_service.py (Main orchestrator)
   │   ↓
   │   └── Imports → services/simple_recipe_service.py (TheMealDB API)
   ├── services/graph_service.py (Ingredient relationships)
   ├── services/algorithm_service.py (Algorithm demos)
   └── utils/logger.py (Logging)
```

**You DON'T need to run other Python files manually!** They are all imported automatically when `run.py` starts.

---

## 🔧 Step-by-Step: Start Backend

### 1. Open Terminal in Backend Folder
```bash
cd C:\Users\mahendrareddy\Downloads\FlavourGraph-main\backend
```

### 2. Run the Backend
```bash
python run.py
```

### 3. You Should See:
```
🍳 Starting FlavorGraph Backend Server...
📍 Server will run on: http://0.0.0.0:8000
📚 API Documentation: http://0.0.0.0:8000/api/docs
🔄 Debug Mode: True
INFO:     Started server process [XXXX]
INFO:     Waiting for application startup.
2025-XX-XX XX:XX:XX - __main__ - INFO - Starting FlavorGraph API...
2025-XX-XX XX:XX:XX - __main__ - INFO - 🚀 Initializing Advanced Recipe Service...
2025-XX-XX XX:XX:XX - __main__ - INFO - Building ingredient relationship graph...
2025-XX-XX XX:XX:XX - __main__ - INFO - Graph built with XX nodes and XX edges
2025-XX-XX XX:XX:XX - __main__ - INFO - FlavorGraph API started successfully!
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000
```

### 4. Test It Works
Open browser: `http://localhost:8000/api/docs`

You should see the interactive API documentation (Swagger UI).

---

## 🌐 Start Frontend (In Another Terminal)

### 1. Open New Terminal in Project Root
```bash
cd C:\Users\mahendrareddy\Downloads\FlavourGraph-main
```

### 2. Start Frontend
```bash
npm run dev
```

### 3. Open Website
```
http://localhost:3000
```

---

## 📁 What Each Backend File Does

| File | Purpose | Do You Run It? |
|------|---------|----------------|
| **run.py** | **START SCRIPT** - Launches the entire backend | ✅ **YES - RUN THIS!** |
| main.py | FastAPI app definition, API endpoints | ❌ NO (imported by run.py) |
| models/recipe_models.py | Data structures (Recipe, Ingredient, etc.) | ❌ NO (imported by main.py) |
| services/simple_recipe_service.py | **MAIN LOGIC** - Fetches recipes from TheMealDB | ❌ NO (imported by recipe_service.py) |
| services/recipe_service.py | Orchestrates recipe fetching | ❌ NO (imported by main.py) |
| services/graph_service.py | Ingredient relationship graph | ❌ NO (imported by main.py) |
| services/algorithm_service.py | Algorithm demonstrations | ❌ NO (imported by main.py) |
| utils/logger.py | Logging configuration | ❌ NO (imported by main.py) |

**IMPORTANT**: All these files work together automatically when you run `run.py`. You don't run them separately!

---

## 🔍 How the Backend Processes Requests

### Example: User Searches for "chicken recipes"

1. **Frontend** sends request → `GET http://localhost:8000/api/recipes/search?query=chicken`

2. **run.py** (already running) receives it through uvicorn

3. **main.py** routes it to the correct endpoint function

4. **recipe_service.py** processes the request

5. **simple_recipe_service.py** calls TheMealDB API

6. TheMealDB returns recipes

7. **simple_recipe_service.py** formats and caches results

8. Response flows back: simple_recipe_service → recipe_service → main.py → Frontend

**All this happens automatically!** You just keep `run.py` running.

---

## ✅ Verification Checklist

### Backend Running Successfully:
- [ ] Terminal shows "FlavorGraph API started successfully!"
- [ ] No error messages in terminal
- [ ] Can open `http://localhost:8000/api/docs`
- [ ] Can see API documentation page

### Frontend Connected:
- [ ] Frontend running on `http://localhost:3000`
- [ ] Dashboard shows "API Connected" badge (green)
- [ ] Can search for recipes
- [ ] Recipes appear with images

---

## 🚨 Common Issues & Solutions

### Issue 1: "ModuleNotFoundError: No module named 'uvicorn'"
**Solution:**
```bash
cd backend
pip install -r requirements.txt
```

### Issue 2: "Address already in use" (Port 8000)
**Solution:**
```bash
# Windows - Kill process on port 8000
netstat -ano | findstr :8000
taskkill /PID <number> /F

# Then restart
python run.py
```

### Issue 3: Backend starts but no recipes appear
**Solution:**
- Check internet connection (TheMealDB needs internet)
- Check browser console for errors (F12)
- Verify backend URL in frontend: `http://localhost:8000`

### Issue 4: "CORS error" in browser console
**Solution:**
Already fixed in `main.py` line 39:
```python
allow_origins=["http://localhost:3000", ...]
```

---

## 🎯 Files You Can DELETE (Not Needed)

These files are NOT needed for deployment:
- `backend/quick_test.py` (testing only)
- `backend/verify_setup.py` (testing only)
- `backend/fix_and_run.bat` (not needed, use run.py)
- `backend/start_backend.bat` (not needed, use run.py)
- `backend/install_dependencies.bat` (not needed)
- `test_frontend_backend.py` (testing only)
- All `.md` documentation files except README.md

---

## 📦 Deployment Ready Files

### Backend (Keep These):
```
backend/
├── run.py                    ⭐ START THIS
├── main.py                   ⭐ Core app
├── requirements.txt          ⭐ Dependencies
├── .env                      ⭐ Config
├── models/
│   └── recipe_models.py      ⭐
├── services/
│   ├── simple_recipe_service.py  ⭐ Main logic
│   ├── recipe_service.py         ⭐
│   ├── graph_service.py          ⭐
│   ├── algorithm_service.py      ⭐
│   └── free_recipe_apis.py       ⭐
└── utils/
    └── logger.py             ⭐
```

### Frontend (Keep These):
```
├── app/                      ⭐ Next.js pages
├── components/               ⭐ UI components
├── lib/                      ⭐ Utilities
├── public/                   ⭐ Static files
├── styles/                   ⭐ CSS
├── package.json              ⭐ Dependencies
├── next.config.mjs           ⭐ Config
├── tailwind.config.js        ⭐ Styling
└── tsconfig.json             ⭐ TypeScript
```

---

## 🚀 Production Deployment

### Backend Deployment (Choose One):

#### Option 1: Railway.app (Recommended)
1. Create account on railway.app
2. Connect GitHub repo
3. Set root directory: `/backend`
4. Railway auto-detects Python and runs: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Get deployment URL: `https://your-app.railway.app`

#### Option 2: Render.com
1. Create account on render.com
2. New Web Service → Connect repo
3. Root Directory: `backend`
4. Build Command: `pip install -r requirements.txt`
5. Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

#### Option 3: Heroku
1. Create `Procfile` in backend/:
   ```
   web: uvicorn main:app --host 0.0.0.0 --port $PORT
   ```
2. Deploy via Heroku CLI

### Frontend Deployment:

#### Vercel (Recommended for Next.js)
1. Create account on vercel.com
2. Import GitHub repo
3. Vercel auto-detects Next.js
4. Set environment variables:
   - `NEXT_PUBLIC_API_URL=https://your-backend-url.railway.app`
5. Deploy!

---

## 🎉 Final Commands Summary

### Local Development:

**Terminal 1 (Backend):**
```bash
cd C:\Users\mahendrareddy\Downloads\FlavourGraph-main\backend
python run.py
```

**Terminal 2 (Frontend):**
```bash
cd C:\Users\mahendrareddy\Downloads\FlavourGraph-main
npm run dev
```

**Open Browser:**
- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:8000/api/docs`

---

## ✅ Success Indicators

### Backend is Working When:
✅ Terminal shows "Application startup complete"
✅ No red error messages
✅ Can open API docs at localhost:8000/api/docs
✅ Health check returns: `{"status": "healthy"}`

### Frontend is Working When:
✅ Shows "API Connected" green badge
✅ Can search for recipes
✅ Recipe cards appear with images
✅ No CORS errors in browser console (F12)

---

## 🎯 You're Ready When:

1. ✅ Backend runs without errors: `python run.py`
2. ✅ Frontend runs without errors: `npm run dev`
3. ✅ Can search recipes on localhost:3000
4. ✅ Recipes appear with images and details
5. ✅ Indian recipes appear first in results

**Your website is now production-ready!** 🚀

---

## 💡 Key Points to Remember:

1. **Only run `run.py`** - it imports everything else automatically
2. **Keep both terminals open** - backend and frontend need to run simultaneously
3. **Backend must start first** - frontend needs backend API
4. **Internet required** - TheMealDB API needs internet connection
5. **All files work together** - don't run individual service files

---

## 📞 Quick Reference

| What | Command | Directory |
|------|---------|-----------|
| Start Backend | `python run.py` | `/backend` |
| Start Frontend | `npm run dev` | `/` (root) |
| Install Backend Deps | `pip install -r requirements.txt` | `/backend` |
| Install Frontend Deps | `npm install` | `/` (root) |
| View API Docs | Open browser | `http://localhost:8000/api/docs` |
| View Website | Open browser | `http://localhost:3000` |

---

**🎉 Your FlavorGraph website is ready to deploy!**
