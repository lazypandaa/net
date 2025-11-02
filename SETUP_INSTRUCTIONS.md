# 🚀 Complete Setup Instructions

## Quick Start (Copy & Paste)

### 1. Backend Setup
```bash
cd backend
pip install -r requirements-working.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 2. Frontend Setup (New Terminal)
```bash
cd frontend
npm install
npm run dev
```

## Environment Files Already Configured

✅ **Backend `.env`** - All API keys included  
✅ **Frontend `.env`** - API URL configured  
✅ **MongoDB** - Database connection ready  
✅ **Azure Services** - Speech & OpenAI configured  

## Default URLs
- **Frontend**: http://localhost:5173
- **Backend**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs

## Supported Languages
- English (en)
- Hindi (hi) 
- Marathi (mr)
- Bengali (bn)
- Tamil (ta)
- Telugu (te)

## Features Ready
- ✅ Voice Recognition
- ✅ Text-to-Speech
- ✅ Weather Information
- ✅ Crop Prices
- ✅ Government Schemes
- ✅ User Authentication
- ✅ Multi-language Support

## Troubleshooting

### If Backend Fails to Start:
```bash
pip install --upgrade pip
pip install -r requirements-working.txt --no-cache-dir
```

### If Frontend Fails:
```bash
npm install --force
npm run dev
```

### Test Backend:
Visit: http://localhost:8000/api/location

## System Requirements
- Python 3.8+
- Node.js 16+
- Internet connection for APIs