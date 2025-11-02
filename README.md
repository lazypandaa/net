# 🌾 Gram Vaani - AI Voice Assistant

## Quick Setup

### 1. Backend Setup
```bash
cd backend
cp .env.example .env
# Edit .env with your API keys
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 2. Frontend Setup (New Terminal)
```bash
cd frontend
npm install
npm run dev
```

## Environment Variables Required

Create `backend/.env` file with:
- `AZURE_OPENAI_API_KEY` - Your Azure OpenAI API key
- `AZURE_SPEECH_KEY` - Your Azure Speech Services key  
- `OPENWEATHER_API_KEY` - Your OpenWeather API key

## Troubleshooting

### Error: `net::ERR_CONNECTION_REFUSED`
**Solution:** Backend server is not running
1. Open terminal in `backend` folder
2. Run: `uvicorn main:app --reload --host 0.0.0.0 --port 8000`
3. Wait for "Application startup complete"
4. Then start frontend

### Error: `password cannot be longer than 72 bytes`
**Solution:** Use shorter passwords (under 72 characters)

### Error: MongoDB connection failed
**Solution:** Check internet connection and MongoDB Atlas access

### Error 500 on other laptops
**Solution:** Make sure to:
1. Copy `.env.example` to `.env`
2. Fill in your actual API keys in `.env`
3. Install Python dependencies: `pip install -r requirements.txt`

## Required Services
- MongoDB Atlas (cloud database)
- Azure OpenAI API
- Azure Speech Services
- OpenWeather API

## Default URLs
- Frontend: http://localhost:5173
- Backend: http://localhost:8000