# 🚀 Deployment Guide for Other Laptops

## System Requirements

### Python Environment
- **Python Version**: 3.12.7 (recommended)
- **Package Manager**: pip 25.2+
- **Environment**: Use conda/anaconda (recommended) or venv

### Node.js Environment  
- **Node.js Version**: 23.9.0 (or 18.x+)
- **npm Version**: 10.9.2+

## Step-by-Step Setup

### 1. Clone/Extract Project
```bash
# If using git
git clone https://github.com/lazypandaa/net.git
cd net

# If using zip file
unzip AI-RURAL-VOICE-ASSISTANT.zip
cd AI-RURAL-VOICE-ASSISTANT
```

### 2. Backend Setup
```bash
cd backend

# Create virtual environment (if not using conda)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements-working.txt

# Copy environment template
cp .env.example .env

# Edit .env file with your API keys
nano .env  # or use any text editor
```

### 3. Environment Variables (.env file)
```bash
# Azure OpenAI Configuration
AZURE_OPENAI_ENDPOINT=https://azadj-mh00wimr-eastus2.cognitiveservices.azure.com/
AZURE_OPENAI_API_KEY=your_actual_azure_openai_key
AZURE_OPENAI_DEPLOYMENT=gpt35
AZURE_OPENAI_API_VERSION=2024-12-01-preview

# Azure Speech Services
AZURE_SPEECH_KEY=your_actual_azure_speech_key
AZURE_SPEECH_REGION=eastus

# OpenWeather API
OPENWEATHER_API_KEY=your_actual_openweather_key

# MongoDB (already configured)
MONGODB_URL=mongodb+srv://gramvani_user:GramVaani123!@firewall.jchsp.mongodb.net/gramvani?retryWrites=true&w=majority

# JWT Secret
SECRET_KEY=your-secret-key-here-change-in-production

# Server Configuration
HOST=0.0.0.0
PORT=8000
```

### 4. Frontend Setup
```bash
cd ../frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

### 5. Start Backend Server
```bash
cd ../backend

# Start the server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

## API Keys Required

You need to obtain these API keys:

1. **Azure OpenAI API Key**
   - Go to Azure Portal → Cognitive Services → OpenAI
   - Copy the API key

2. **Azure Speech Services Key**
   - Go to Azure Portal → Cognitive Services → Speech
   - Copy the API key

3. **OpenWeather API Key**
   - Go to https://openweathermap.org/api
   - Sign up and get free API key

## Troubleshooting

### Error 500 Issues
- Ensure all API keys are correctly set in `.env`
- Check that MongoDB connection is working
- Verify Python dependencies are installed

### Connection Refused
- Make sure backend server is running on port 8000
- Check firewall settings
- Ensure frontend is pointing to correct backend URL

### Package Installation Issues
```bash
# If pip install fails, try:
pip install --upgrade pip
pip install -r requirements-working.txt --no-cache-dir

# For conda users:
conda install -c conda-forge fastapi uvicorn
```

## Testing the Setup

1. Backend: http://localhost:8000/docs
2. Frontend: http://localhost:5173
3. Test API: http://localhost:8000/api/location

## Production Deployment

For production, update:
- Change `SECRET_KEY` to a secure random string
- Use production MongoDB credentials
- Set proper CORS origins
- Use production-grade WSGI server