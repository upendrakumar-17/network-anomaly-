# 🚀 NetAnomaly Project - Complete Deployment Guide

## Project Overview
- **Frontend**: React (Vite) - Already on Vercel ✅
- **Backend**: Node.js/Express (API Server) - To Deploy
- **ML API**: Python/Flask (ML Model Server) - To Deploy

---

## ⚡ Quick Start Options

### Option 1: Deploy on Render (RECOMMENDED - Free Tier)
- ✅ Free tier available ($5-7/month for production)
- ✅ Easy GitHub integration
- ✅ Automatic deployments
- ✅ Good for learning/prototyping

### Option 2: Deploy on Railway
- ✅ $5/month free credits
- ✅ Very developer-friendly
- ✅ Good for small projects

### Option 3: Deploy on Vercel (for Backend API routes)
- ✅ Same platform as frontend
- ✅ Serverless functions (best for light load)
- ⚠️ Limited for long-running ML processes

---

## Step 1: Prepare Backend for Deployment

### 1.1 Create Backend Render Configuration

File: `.render/render.yaml` (in backend folder)

```yaml
services:
  - type: web
    name: netscan-backend
    env: node
    plan: free
    buildCommand: npm install
    startCommand: npm start
    envVars:
      - key: NODE_ENV
        value: production
      - key: FRONTEND_URL
        value: https://your-vercel-app.vercel.app
      - key: GEMINI_API_KEY
        scope: secret
```

### 1.2 Ensure Dockerfile is Production-Ready

File: `backend/Dockerfile`

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install --production

# Copy application code
COPY . .

# Expose port
EXPOSE 3001

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3001/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

# Start application
CMD ["npm", "start"]
```

---

## Step 2: Prepare ML API for Deployment

### 2.1 Update ML API for Production

File: `ml_api/app.py` needs updates:

```python
import os
from flask import Flask
from flask_cors import CORS

app = Flask(__name__)

# CORS Configuration
cors_config = {
    "origins": os.getenv("ALLOWED_ORIGINS", "http://localhost:3000").split(","),
    "methods": ["GET", "POST", "OPTIONS"],
    "allow_headers": ["Content-Type"]
}
CORS(app, resources={r"/api/*": cors_config})

# Run on correct port
if __name__ == '__main__':
    port = int(os.getenv('PORT', 5000))
    debug = os.getenv('FLASK_ENV') == 'development'
    app.run(host='0.0.0.0', port=port, debug=debug)
```

### 2.2 Update requirements.txt

Add production server and monitoring:

```
flask>=3.0.0
flask-cors>=4.0.0
joblib>=1.3.0
numpy>=1.24.0
pandas>=2.0.0
scikit-learn>=1.3.0
gunicorn>=21.0.0
python-dotenv>=1.0.0
```

### 2.3 Create ML API Dockerfile

File: `ml_api/Dockerfile`

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Expose port
EXPOSE 5000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1

# Run with gunicorn
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--timeout", "60", "app:app"]
```

### 2.4 Create ML API Render Config

File: `ml_api/.render/render.yaml`

```yaml
services:
  - type: web
    name: netscan-ml-api
    env: python
    plan: free
    buildCommand: pip install -r requirements.txt
    startCommand: gunicorn --bind 0.0.0.0:5000 --workers 2 app:app
    envVars:
      - key: FLASK_ENV
        value: production
      - key: ALLOWED_ORIGINS
        value: https://your-vercel-app.vercel.app,https://backend-url.onrender.com
```

---

## Step 3: Update Frontend Environment Variables

File: `frontend/NMAP_AI_Scanner/.env.production`

```
VITE_API_URL=https://your-backend-url.onrender.com
VITE_ML_API_URL=https://your-ml-api-url.onrender.com
VITE_NODE_ENV=production
```

Update Vite config to use these:

File: `frontend/NMAP_AI_Scanner/vite.config.js`

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    port: 3000,
    proxy: {
      '/api': {
        target: process.env.VITE_API_URL || 'http://localhost:3001',
        changeOrigin: true,
        secure: false,
      }
    }
  },
  define: {
    'process.env': process.env
  }
})
```

---

## Step 4: Deployment Steps

### For Backend on Render:

1. Create [Render account](https://render.com)
2. Connect GitHub repository
3. Create new **Web Service**
4. Select your repository
5. Set build command: `npm install`
6. Set start command: `npm start`
7. Add environment variables:
   - `NODE_ENV=production`
   - `FRONTEND_URL=https://your-vercel-app.vercel.app`
   - `GEMINI_API_KEY=your_gemini_api_key_here` (from Render secrets)
   - `PORT=3001`
8. Deploy!

### For ML API on Render:

1. Create new **Web Service** for ML API
2. Set build command: `pip install -r requirements.txt`
3. Set start command: `gunicorn --bind 0.0.0.0:5000 --workers 2 app:app`
4. Add environment variables:
   - `FLASK_ENV=production`
   - `ALLOWED_ORIGINS=https://your-vercel-app.vercel.app`

---

## Step 5: Update Backend to Call ML API

File: `backend/routes/analysisRoutes.js`

```javascript
const express = require('express');
const router = express.Router();

const ML_API_URL = process.env.ML_API_URL || 'http://localhost:5000';

router.post('/analyze', async (req, res) => {
  try {
    const { scanData } = req.body;
    
    const response = await fetch(`${ML_API_URL}/api/analyze`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(scanData)
    });
    
    const result = await response.json();
    res.json(result);
  } catch (error) {
    console.error('ML API Error:', error);
    res.status(500).json({ error: 'ML Analysis failed' });
  }
});

module.exports = router;
```

---

## Step 6: Final Checklist

- [ ] Backend Dockerfile created/updated
- [ ] ML API Dockerfile created/updated
- [ ] requirements.txt updated with gunicorn
- [ ] Environment variables set on deployment platform
- [ ] Frontend .env.production configured
- [ ] CORS properly configured for frontend domain
- [ ] Backend connected to ML API via environment variable
- [ ] Health check endpoints working
- [ ] Test all API endpoints after deployment

---

## 📚 Useful Links

- [Render Docs](https://render.com/docs)
- [Railway Docs](https://docs.railway.app)
- [Vercel Docs](https://vercel.com/docs)
- [Flask Production Deployment](https://flask.palletsprojects.com/en/stable/deploying/)

---

## 🆘 Troubleshooting

### Backend not connecting to ML API
- Check `ML_API_URL` environment variable
- Ensure both services are running
- Check CORS settings

### ML API not responding
- Check Python dependencies installed correctly
- Verify model file exists in deployment
- Check Gunicorn worker count

### Frontend can't reach backend
- Verify `VITE_API_URL` in frontend
- Check backend CORS `FRONTEND_URL` setting
- Ensure backend is actually running

---

## Next Steps

1. **Choose deployment platform** (Render recommended)
2. **Prepare your GitHub repository**
3. **Add API keys to deployment secrets**
4. **Deploy backend first**
5. **Deploy ML API**
6. **Update frontend environment variables**
7. **Test all endpoints**

Would you like help with any specific step?
