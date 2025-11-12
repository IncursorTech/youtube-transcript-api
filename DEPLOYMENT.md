# Deployment Guide

This project supports both **Cloudflare Workers** and **Coolify** (Docker-based) deployments.

---

## 🐳 Coolify Deployment (Recommended for Self-Hosting)

### Prerequisites
- Coolify instance running
- Git repository connected to Coolify
- Docker support enabled

### Deployment Steps

#### Option 1: Using Coolify UI

1. **Create New Application** in Coolify
2. **Connect Git Repository**
   - Repository URL: Your GitHub/GitLab URL
   - Branch: `main`
3. **Configure Build Settings**
   - Build Pack: `Dockerfile`
   - Dockerfile: `./Dockerfile`
4. **Set Environment Variables** (optional)
   ```
   PORT=3000
   NODE_ENV=production
   ```
5. **Deploy**
   - Coolify will automatically build and deploy using the Dockerfile

#### Option 2: Using Docker Compose Locally

```bash
# Build and run with Docker Compose
npm run docker:up

# View logs
npm run docker:logs

# Stop the container
npm run docker:down
```

#### Option 3: Manual Docker Build

```bash
# Build the image
npm run docker:build

# Run the container
npm run docker:run
```

### Testing Deployment

Once deployed, test with:

```bash
# Health check
curl https://your-coolify-domain.com/health

# Fetch transcript
curl "https://your-coolify-domain.com/?id=dQw4w9WgXcQ"
```

### Coolify Configuration

**Dockerfile Location**: `./Dockerfile`
**Port**: `3000`
**Health Check**: `GET /health`
**Auto-Deploy**: Enabled (on git push)

---

## ☁️ Cloudflare Workers Deployment (Original)

### Prerequisites
- Cloudflare account
- Wrangler CLI configured (`wrangler login`)

### Deployment Steps

```bash
# Deploy to Cloudflare
npm run cf:deploy

# Or for development
npm run cf:dev
```

### Cloudflare-Specific Features
- Rate limiting via Cloudflare Rate Limiter binding
- Edge network performance
- Observability enabled

---

## 🔧 Local Development

### Node.js Server (for Coolify testing)

```bash
# Install dependencies
npm install

# Development with hot reload
npm run dev

# Build for production
npm run build

# Run production build
npm start
```

Access at: `http://localhost:3000`

### Cloudflare Workers (original)

```bash
npm run cf:dev
```

Access at: `http://localhost:8787`

---

## 📊 Differences Between Deployments

| Feature | Cloudflare Workers | Coolify (Docker) |
|---------|-------------------|------------------|
| **Infrastructure** | Cloudflare Edge | Your server |
| **Rate Limiting** | Cloudflare binding | In-memory store |
| **Observability** | Cloudflare Analytics | Docker logs |
| **Cold Start** | ~0ms | ~100-500ms |
| **Cost** | Pay-as-you-go | Fixed server cost |
| **Scalability** | Auto-scale globally | Manual scaling |
| **IP Detection** | `cf-connecting-ip` | `x-forwarded-for` |

---

## 🚀 API Endpoints

### `GET /`
Fetch YouTube video transcript

**Query Parameters:**
- `id` (required): YouTube video ID or URL

**Example:**
```bash
curl "http://localhost:3000/?id=dQw4w9WgXcQ"
```

**Response:**
```json
{
  "videoTitle": "Video Title",
  "transcript": [
    {
      "text": "Hello and welcome...",
      "offset": 0.5,
      "duration": 3.2
    }
  ]
}
```

### `GET /health`
Health check endpoint (Docker/Coolify only)

**Response:**
```json
{
  "status": "ok",
  "timestamp": "2024-11-12T10:30:00.000Z"
}
```

---

## 🔒 Rate Limiting

### Cloudflare Workers
- 5 requests per 60 seconds per IP
- Configured in `wrangler.toml`
- Uses Cloudflare Rate Limiter binding

### Coolify (Docker)
- 5 requests per 60 seconds per IP
- In-memory rate limiting
- Automatic cleanup of expired entries
- Supports multiple proxy headers: `x-forwarded-for`, `x-real-ip`, `cf-connecting-ip`

---

## 🐛 Troubleshooting

### Docker Build Fails
```bash
# Clear Docker cache
docker system prune -a

# Rebuild without cache
docker build --no-cache -t youtube-transcript-api .
```

### Rate Limiting Too Strict
Edit rate limiting constants in `server.ts`:
```typescript
const RATE_LIMIT_WINDOW = 60 * 1000; // 60 seconds
const RATE_LIMIT_MAX = 5; // 5 requests per window
```

### Port Already in Use
Change the port in environment variables:
```bash
PORT=3001 npm start
```

---

## 📝 Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Server port |
| `NODE_ENV` | `production` | Environment mode |

---

## 🔄 Migration from Cloudflare to Coolify

1. Keep both deployments active initially
2. Update DNS to point to Coolify instance
3. Monitor error rates and performance
4. Disable Cloudflare Worker after validation

---

## 📚 Additional Resources

- [Coolify Documentation](https://coolify.io/docs)
- [Docker Documentation](https://docs.docker.com/)
- [Hono Documentation](https://hono.dev/)
- [YouTubeI.js Documentation](https://github.com/LuanRT/YouTube.js)
