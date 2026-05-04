# 🎯 NetAnomaly Deployment Checklist

## Pre-Deployment Prep
- [ ] Push all changes to GitHub
- [ ] Ensure `.env.example` files are in the repo (for reference)
- [ ] Remove any `.env` local files from git (don't push secrets!)
- [ ] Have your Gemini API Key ready
- [ ] Know your Vercel frontend URL

## Account Setup
- [ ] Create [Render.com](https://render.com) account
- [ ] Connect GitHub to Render
- [ ] Have Vercel account info ready

## Backend Deployment (Render)
- [ ] Log into Render dashboard
- [ ] Create new Web Service
- [ ] Connect GitHub repository
- [ ] Configure:
  - [ ] Name: `netscan-backend`
  - [ ] Environment: Node
  - [ ] Build Command: `npm install`
  - [ ] Start Command: `npm start`
  - [ ] Add environment variables (from RENDER_CONFIG.txt)
- [ ] Deploy and verify health endpoint: `/health`
- [ ] Copy the backend URL (e.g., `https://netscan-backend.onrender.com`)

## ML API Deployment (Render)
- [ ] Create new Web Service for ML API
- [ ] Connect same GitHub repository
- [ ] Configure:
  - [ ] Name: `netscan-ml-api`
  - [ ] Environment: Python
  - [ ] Root Directory: `./Nmap_AI/ml_api`
  - [ ] Build Command: `pip install -r requirements.txt`
  - [ ] Start Command: `gunicorn --bind 0.0.0.0:5000 --workers 2 app:app`
  - [ ] Add environment variables (from RENDER_CONFIG.txt)
- [ ] Deploy and verify
- [ ] Copy the ML API URL

## Post-Deployment Configuration
- [ ] Go back to Backend service on Render
- [ ] Update `ML_API_URL` environment variable with the ML API URL
- [ ] Wait for backend to redeploy
- [ ] Update Vercel environment variables with:
  - [ ] `VITE_API_URL` = backend URL
  - [ ] `VITE_ML_API_URL` = ML API URL
- [ ] Redeploy Vercel frontend

## Testing
- [ ] Test backend health: `https://backend-url.onrender.com/health`
- [ ] Test ML API health: `https://ml-api-url.onrender.com/health`
- [ ] Test from frontend: Make a scan request
- [ ] Check logs for errors
- [ ] Verify CORS is not blocking requests

## Troubleshooting
- [ ] Backend logs show correct environment variables
- [ ] ML API logs show it's running
- [ ] Check browser console for CORS errors
- [ ] Verify all URLs are HTTPS
- [ ] Confirm API keys are set correctly

## Optional Enhancements
- [ ] Set up Render email alerts
- [ ] Add custom domain (if you have one)
- [ ] Set up auto-redeploy on git push
- [ ] Monitor service logs regularly
- [ ] Set memory limits on services

## Documentation
- [ ] Share deployment URLs with team
- [ ] Document any custom configurations
- [ ] Keep environment variables documented
- [ ] Update README with deployment info

---

## 🆘 Quick Support
**Backend not responding:**
1. Check Render dashboard for error status
2. View service logs
3. Verify environment variables

**ML API errors:**
1. Check if model file exists in deployment
2. Verify Python dependencies installed
3. Check CORS settings

**Frontend can't reach backend:**
1. Verify VITE_API_URL is set
2. Check browser Network tab (look for CORS errors)
3. Ensure both services are running
