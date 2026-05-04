# 🚀 QUICK START: Deploy Your Project in 5 Steps

**Status**: Frontend ✅ Already on Vercel | Backend & ML API ⏳ Ready to Deploy

---

## 📍 What Was Prepared For You

✅ Production Dockerfiles created for both backend and ML API
✅ Updated requirements.txt with Gunicorn for ML API
✅ Environment variable templates (.env.example files)
✅ Comprehensive deployment guide (DEPLOYMENT_GUIDE.md)
✅ Step-by-step Render configuration guide
✅ Deployment checklist for reference

---

## ⚡ 5-Minute Quick Start (Using Render)

### Step 1: Deploy Backend (5 mins)
1. Go to [Render.com](https://render.com) and login
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub repo
4. Fill form:
   - **Name**: `netscan-backend`
   - **Environment**: Node
   - **Build**: `npm install`
   - **Start**: `npm start`
5. Add Environment Variables:
   ```
   NODE_ENV=production
   FRONTEND_URL=https://your-vercel-app.vercel.app
   GEMINI_API_KEY=your_key_here
   ```
6. Click **Deploy** ✅

### Step 2: Deploy ML API (5 mins)
1. Click **"New +"** → **"Web Service"** again
2. Use same GitHub repo
3. Fill form:
   - **Name**: `netscan-ml-api`
   - **Environment**: Python
   - **Root Directory**: `./Nmap_AI/ml_api`
   - **Build**: `pip install -r requirements.txt`
   - **Start**: `gunicorn --bind 0.0.0.0:5000 --workers 2 app:app`
4. Add Environment Variables:
   ```
   FLASK_ENV=production
   ALLOWED_ORIGINS=https://your-vercel-app.vercel.app
   ```
5. Click **Deploy** ✅

### Step 3: Update Backend (2 mins)
1. Wait for ML API to deploy
2. Copy ML API URL from Render dashboard
3. Go back to Backend service → **Environment**
4. Add new variable: `ML_API_URL=https://your-ml-api-url.onrender.com`
5. Service auto-redeploys ✅

### Step 4: Update Frontend (2 mins)
1. Go to Vercel dashboard
2. Go to project → **Settings** → **Environment Variables**
3. Add:
   ```
   VITE_API_URL=https://netscan-backend.onrender.com
   VITE_ML_API_URL=https://netscan-ml-api.onrender.com
   ```
4. Trigger redeploy or re-run build ✅

### Step 5: Test (1 min)
1. Visit your Vercel frontend URL
2. Try a scan - it should work!
3. Check browser console for errors
4. Check Render logs if issues

---

## 📋 Key Files Created

| File | Purpose |
|------|---------|
| `DEPLOYMENT_GUIDE.md` | Detailed deployment guide |
| `DEPLOYMENT_CHECKLIST.md` | Step-by-step checklist |
| `RENDER_CONFIG.txt` | Quick Render configuration |
| `backend/Dockerfile.prod` | Production backend container |
| `ml_api/Dockerfile` | ML API container |
| `backend/.env.example` | Backend environment template |
| `ml_api/.env.example` | ML API environment template |
| `frontend/.env.production` | Frontend production config |

---

## 🔑 Important: Get Your API Keys

### Gemini API Key
1. Go to [Google AI Studio](https://aistudio.google.com/apikey)
2. Create new API key
3. Copy and save it (you'll need it for deployment)

### Already Have?
- ✅ Vercel account (frontend deployed)
- ✅ GitHub repository
- ✅ Gemini API key

---

## 💡 Cost Estimates

| Service | Free Tier | Paid Tier |
|---------|-----------|-----------|
| Render Backend | Free (512MB RAM) | $7/month |
| Render ML API | Free (512MB RAM) | $7/month |
| Vercel Frontend | ✅ Free | Paid plans |
| **Total** | **FREE** | **$14+/month** |

---

## 🆘 Common Issues & Solutions

### "Backend can't reach ML API"
→ Check `ML_API_URL` environment variable is set correctly

### "Frontend can't reach backend"
→ Verify `VITE_API_URL` in Vercel environment variables

### "CORS Error"
→ Check `FRONTEND_URL` in backend matches your Vercel URL

### "Build failed on Render"
→ Check the **Logs** tab in Render dashboard for details

---

## ✅ What's Next

1. **Choose your deployment platform** (Render recommended - easiest)
2. **Deploy backend first** (it's simpler)
3. **Deploy ML API second** (note the URL)
4. **Update backend with ML API URL**
5. **Update frontend with both URLs**
6. **Test and verify everything works**

---

## 📞 Need Help?

- **Render Support**: https://render.com/docs
- **Deployment Issues**: Check `DEPLOYMENT_GUIDE.md`
- **Configuration Help**: See `RENDER_CONFIG.txt`
- **Progress Tracking**: Use `DEPLOYMENT_CHECKLIST.md`

---

## 🎉 You're Ready!

Everything you need is prepared. The deployment process is straightforward - mostly copying configuration to Render.com. Follow the 5 steps above and your project will be live in ~30 minutes! 🚀
