# Quick Coolify Setup Guide

## 📦 What Was Done

Your YouTube Transcript API has been converted from a Cloudflare Worker to a Docker-based Node.js application that can be deployed on Coolify.

### New Files Created

- ✅ `server.ts` - Node.js server version using @hono/node-server
- ✅ `Dockerfile` - Multi-stage Docker build for production
- ✅ `docker-compose.yml` - Local testing with Docker Compose
- ✅ `.dockerignore` - Optimize Docker build context
- ✅ `tsconfig.server.json` - TypeScript config for Node.js build
- ✅ `DEPLOYMENT.md` - Comprehensive deployment guide
- ✅ `COOLIFY_SETUP.md` - This file (quick reference)

### Modified Files

- ✅ `package.json` - Added Node.js scripts and dependencies

---

## 🚀 Deploy to Coolify (3 Steps)

### Step 1: Push to Git

```bash
git add .
git commit -m "Add Coolify deployment support"
git push
```

### Step 2: Configure in Coolify

1. **Create New Resource** → **Application**
2. **Source**:
   - Repository: (your Git URL)
   - Branch: `main`
3. **Build Pack**: `Dockerfile`
4. **Port**: `3000`
5. **Health Check Path**: `/health`

### Step 3: Deploy

Click **Deploy** - Coolify will:
1. Pull your code
2. Build Docker image using `Dockerfile`
3. Start container on port 3000
4. Monitor health via `/health` endpoint

---

## 🧪 Local Testing

### Option 1: Docker Compose (Recommended)

```bash
npm run docker:up      # Build and start
npm run docker:logs    # View logs
npm run docker:down    # Stop and remove
```

### Option 2: Direct Node.js

```bash
npm install            # Install dependencies
npm run build          # Build TypeScript
npm start              # Start server
```

### Option 3: Development Mode

```bash
npm run dev            # Hot reload with tsx
```

---

## 📊 Test Your API

### Health Check
```bash
curl http://localhost:3000/health
```

### Fetch Transcript
```bash
curl "http://localhost:3000/?id=Ks-_Mh1QhMc"
```

Expected response:
```json
{
  "videoTitle": "Video Title Here",
  "transcript": [
    {
      "text": "...",
      "offset": 0,
      "duration": 7
    }
  ]
}
```

---

## 🔧 Key Features

### Rate Limiting
- **5 requests per 60 seconds** per IP address
- In-memory store (resets on restart)
- Supports proxy headers: `x-forwarded-for`, `x-real-ip`, `cf-connecting-ip`

### Health Monitoring
- `GET /health` endpoint returns:
  ```json
  {"status": "ok", "timestamp": "2024-11-12T..."}
  ```

### Error Handling
- `400` - Invalid video ID/URL
- `403` - Private/unavailable video
- `404` - No transcript available
- `429` - Rate limit exceeded
- `451` - Region-locked video
- `500` - Server error

---

## 🌐 Environment Variables (Optional)

```env
PORT=3000              # Server port (default: 3000)
NODE_ENV=production    # Environment mode
```

Set in Coolify: **Application → Environment Variables**

---

## 🐛 Troubleshooting

### Build Fails
```bash
# Clear Docker cache
docker system prune -a
docker build --no-cache -t youtube-transcript-api .
```

### Port Conflict
```bash
# Change port
PORT=3001 npm start
```

### Rate Limiting Too Strict
Edit `server.ts`:
```typescript
const RATE_LIMIT_WINDOW = 60 * 1000;  // 60 seconds
const RATE_LIMIT_MAX = 10;             // Increase from 5 to 10
```

---

## 📝 Coolify Configuration Checklist

- [ ] Repository connected
- [ ] Branch: `main`
- [ ] Build Pack: `Dockerfile`
- [ ] Port: `3000`
- [ ] Health Check: `/health`
- [ ] Auto Deploy: Enabled (optional)
- [ ] Domain configured (optional)

---

## 🔄 Original Cloudflare Worker Still Available

The original Cloudflare Worker code (`index.ts`) and configuration (`wrangler.toml`) are preserved.

Deploy to Cloudflare:
```bash
npm run cf:deploy
```

Develop locally on Cloudflare:
```bash
npm run cf:dev
```

---

## 📚 Next Steps

1. **Test locally**: `npm run docker:up`
2. **Push to Git**: `git push`
3. **Deploy on Coolify**: Follow Step 2 above
4. **Monitor**: Check Coolify logs and `/health` endpoint
5. **Configure Domain**: Add custom domain in Coolify (optional)

---

## 💡 Tips

- **Auto-deploy**: Enable in Coolify for automatic deployments on git push
- **Logs**: Use `npm run docker:logs` locally or Coolify UI for production
- **Scaling**: Coolify supports horizontal scaling if needed
- **SSL**: Coolify automatically provisions SSL certificates
- **Monitoring**: Use Coolify's built-in monitoring dashboard

---

## 🆘 Need Help?

- **Coolify Docs**: https://coolify.io/docs
- **Hono Docs**: https://hono.dev
- **Full Guide**: See `DEPLOYMENT.md` for comprehensive documentation

---

**Status**: ✅ Ready to deploy on Coolify!
