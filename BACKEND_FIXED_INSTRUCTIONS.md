# Backend Fixed - Complete Instructions

## ✅ Issues Fixed

### 1. **Dependency Issues**
- **Problem**: `fuzzywuzzy` and `python-Levenshtein` required Rust compiler
- **Fix**: Replaced with Python's built-in `difflib.SequenceMatcher`
- **Files Modified**:
  - `backend/requirements.txt` - Removed problematic dependencies
  - `backend/services/graph_service.py` - Replaced fuzzywuzzy with SequenceMatcher

### 2. **Missing Dependencies**
- **Problem**: Backend dependencies were not installed
- **Fix**: Updated `requirements.txt` to use flexible version constraints (>=)
- **Status**: ✅ All dependencies now installed successfully

### 3. **Import Errors**
- **Problem**: Missing `Any` and `Tuple` type imports in `simple_recipe_service.py`
- **Fix**: Added proper type imports
- **File**: `backend/services/simple_recipe_service.py`

### 4. **Performance Issues**
- **Problem**: Slow repeated API calls to TheMealDB
- **Fix**: Implemented in-memory caching with 5-minute TTL
- **File**: `backend/services/simple_recipe_service.py`

## 📁 Backend File Structure

```
backend/
├── main.py                          ⭐ MAIN ENTRY POINT (FastAPI app)
├── run.py                           ⭐ STARTUP SCRIPT (Run this!)
├── requirements.txt                 📦 Dependencies (Fixed)
├── .env                            🔐 Environment variables
├── models/
│   ├── __init__.py
│   └── recipe_models.py            📋 Pydantic models
├── services/
│   ├── __init__.py
│   ├── simple_recipe_service.py    🔥 MAIN SERVICE (TheMealDB)
│   ├── recipe_service.py           🎯 Recipe orchestrator
│   ├── free_recipe_apis.py         🌐 API integrations
│   ├── graph_service.py            📊 Graph theory (Fixed)
│   └── algorithm_service.py        🧠 Algorithm demos
└── utils/
    ├── __init__.py
    └── logger.py                   📝 Logging config
```

## 🚀 How to Run Backend

### Method 1: Using run.py (Recommended)
```bash
# From project root
cd backend
python run.py
```

### Method 2: Direct uvicorn
```bash
# From backend directory
cd backend
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Method 3: Using main.py directly
```bash
# From backend directory
cd backend
python main.py
```

## ✅ Verification Steps

1. **Check if backend is running**:
   - Open browser: `http://localhost:8000`
   - Should see: `{"message": "FlavorGraph API is running!", "version": "1.0.0"}`

2. **Check API documentation**:
   - Open: `http://localhost:8000/api/docs`
   - Should see interactive Swagger UI

3. **Test health endpoint**:
   - Open: `http://localhost:8000/api/health`
   - Should see: `{"status": "healthy", "services": {...}}`

## 🔧 Key Backend Files Explained

### ⭐ **main.py** - The Core Application
- Initializes FastAPI app
- Sets up CORS for frontend (localhost:3000)
- Defines all API endpoints:
  - `POST /api/recipes/suggest` - Get recipe suggestions by ingredients
  - `GET /api/recipes/search` - Search recipes by name or ingredients
  - `GET /api/health` - Health check
  - `GET /api/algorithms/demo` - Algorithm demonstration
- **This is the main file but you DON'T run it directly**

### ⭐ **run.py** - The Startup Script
- **THIS IS WHAT YOU RUN**: `python run.py`
- Configures uvicorn server
- Loads environment variables
- Starts the FastAPI application from main.py
- Enables hot-reload in debug mode

### 🔥 **simple_recipe_service.py** - Main Recipe Logic
- Connects to TheMealDB API (free, no key needed)
- **Indian Recipe Priority**: Boosts Indian recipes in search results
- **Ingredient Matching**: Maximizes recipes based on available ingredients
- **Caching**: 5-minute cache for faster repeated searches
- Methods:
  - `search_by_ingredients()` - Find recipes by ingredients
  - `search_by_name()` - Find recipes by name
  - `get_random_recipes()` - Get random recipes

### 🎯 **recipe_service.py** - Recipe Orchestrator
- Coordinates between different services
- Calls `simple_recipe_service` for actual recipe fetching
- Implements algorithm demonstrations
- Provides performance metrics

### 📊 **graph_service.py** - Graph Theory
- Uses NetworkX for ingredient relationships
- **Fixed**: Replaced fuzzywuzzy with built-in SequenceMatcher
- Finds ingredient substitutions
- Calculates ingredient similarity

## 🌐 API Endpoints

### 1. Recipe Suggestions (Used by Frontend)
```
POST http://localhost:8000/api/recipes/suggest
Body: {
  "available_ingredients": ["chicken", "tomato", "onion"],
  "max_recipes": 12
}
```

### 2. Recipe Search (Used by Frontend)
```
GET http://localhost:8000/api/recipes/search?query=biryani&limit=12
GET http://localhost:8000/api/recipes/search?ingredients=chicken,rice&limit=12
```

### 3. Health Check
```
GET http://localhost:8000/api/health
```

## 🔍 Troubleshooting

### Issue: "Module not found" errors
**Solution**: Install dependencies
```bash
cd backend
pip install -r requirements.txt
```

### Issue: "Port 8000 already in use"
**Solution**: Kill existing process or change port
```bash
# Windows: Find and kill process on port 8000
netstat -ano | findstr :8000
taskkill /PID <process_id> /F

# Or change port in run.py (line 16)
port = int(os.getenv("PORT", 8001))  # Changed to 8001
```

### Issue: Backend starts but frontend can't connect
**Solution**: Check CORS settings in main.py (line 39)
```python
allow_origins=["http://localhost:3000", "http://127.0.0.1:3000"],
```

### Issue: "No recipes found"
**Solution**: Check internet connection (TheMealDB requires internet)

## 📝 Environment Variables

Create `.env` file in backend directory:
```env
# Optional - for Spoonacular API (not required)
SPOONACULAR_API_KEY=your_key_here

# Server config
HOST=0.0.0.0
PORT=8000
DEBUG=True
```

## 🎯 What Each File Does

| File | Purpose | Run It? |
|------|---------|---------|
| `run.py` | Start the backend server | ✅ YES |
| `main.py` | FastAPI application definition | ❌ NO (imported by run.py) |
| `simple_recipe_service.py` | TheMealDB integration | ❌ NO (imported by main.py) |
| `recipe_service.py` | Recipe orchestration | ❌ NO (imported by main.py) |
| `graph_service.py` | Graph algorithms | ❌ NO (imported by main.py) |
| `algorithm_service.py` | Algorithm demos | ❌ NO (imported by main.py) |
| `quick_test.py` | Testing script | ⚠️ Optional (for testing) |
| `verify_setup.py` | Setup verification | ⚠️ Optional (for testing) |

## 🚀 Quick Start (Complete Flow)

```bash
# 1. Install backend dependencies
cd backend
pip install -r requirements.txt

# 2. Start backend (keep this terminal open)
python run.py

# 3. In a NEW terminal, start frontend
cd ..
npm run dev

# 4. Open browser
# Frontend: http://localhost:3000
# Backend API: http://localhost:8000/api/docs
```

## ✅ Success Indicators

When backend is running correctly, you should see:
```
🍳 Starting FlavorGraph Backend Server...
📍 Server will run on: http://0.0.0.0:8000
📚 API Documentation: http://0.0.0.0:8000/api/docs
🔄 Debug Mode: True
INFO:     Started server process [12345]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

## 🎉 Summary

- **Main file to run**: `backend/run.py`
- **Command**: `python run.py` (from backend directory)
- **All errors fixed**: Dependencies, imports, performance
- **Indian recipes prioritized**: In simple_recipe_service.py
- **Caching enabled**: Faster repeated searches
- **No API key needed**: Uses free TheMealDB API

Your backend is now ready to run! 🚀
