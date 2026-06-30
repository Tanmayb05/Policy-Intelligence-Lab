# DevOps Engineering Context: PolicyPilot

## Project Overview

**PolicyPilot** is a full-stack healthcare application unifying insurance payer policies into a queryable system. DevOps focus: containerize, deploy to Railway (primary), support Vercel for frontend, manage AWS S3 integration, CI/CD workflows, and local development tunneling.

Single Node.js process serves React SPA + REST API + MCP server on port 3000. Built for Agents Assemble hackathon (May 2026); production-ready deployment targeting SMB clinics.

---

## Infrastructure Stack

### Container (Docker)
**Dockerfile** (multi-stage build, Node 20 Alpine):

```dockerfile
# Stage 1: Build frontend
FROM node:20-alpine AS frontend-builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install
COPY src/frontend ./src/frontend
COPY vite.config.ts tsconfig.json ./
RUN npm run build:frontend  # outputs to /dist

# Stage 2: Build backend
FROM node:20-alpine AS backend-builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install --production
COPY src/server ./src/server
COPY src/mcp ./src/mcp
COPY src/extraction ./src/extraction
COPY src/storage ./src/storage
COPY src/structuring ./src/structuring
COPY src/types ./src/types
RUN npm run build:backend  # TypeScript → JavaScript (if using tsc)

# Stage 3: Runtime
FROM node:20-alpine
WORKDIR /app
COPY --from=backend-builder /app/node_modules ./node_modules
COPY --from=backend-builder /app/dist ./dist  # compiled backend
COPY --from=frontend-builder /app/dist ./public  # React SPA

# Data directory for policies, patients, evaluations
RUN mkdir -p /app/data

EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/api/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

CMD ["node", "dist/server/index.js"]
```

**Build time**: ~2min (Node modules cached, frontend rebuilt each deploy)  
**Image size**: ~450MB (Node 20 Alpine + node_modules)

### Railway Deployment
**railway.json** (declares deployment config):
```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "dockerfile"
  },
  "deploy": {
    "startCommand": "node dist/server/index.js",
    "restartPolicyType": "always"
  }
}
```

**Environment setup**:
```
PORT=3000  # Railway automatically maps to public domain
GEMINI_KEY_API=<secret>
AWS_ACCESS_KEY_ID=<secret>
AWS_SECRET_ACCESS_KEY=<secret>
DATABASE_URL=<optional Postgres if scaling>
NODE_ENV=production
```

**Deployment script** (`scripts/deploy-railway.sh`):
```bash
#!/bin/bash
set -e
echo "Building Docker image..."
docker build -t policypilot:latest .

echo "Pushing to Railway..."
railway login  # assumes auth token in ~/.railway
railway up --environment production

echo "Health check..."
sleep 5
curl https://policypilot-prod.railway.app/api/health
echo "✅ Deployed successfully"
```

Invoked via: `npm run deploy` (package.json script)

### Frontend Alternative: Vercel
**vercel.json** (optional frontend-only deployment):
```json
{
  "version": 2,
  "builds": [
    {
      "src": "src/frontend/**/*.tsx",
      "use": "@vercel/static-build",
      "config": { "distDir": "dist" }
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ]
}
```

**Use case**: Frontend and backend hosted separately (backend on Railway, frontend on Vercel). Requires CORS headers on backend.

### AWS S3 Integration
**Purpose**: Store policy PDFs, patient documents, backups

**SDK** (`@aws-sdk/client-s3`):
```typescript
const s3Client = new S3Client({ region: 'us-east-1' });

// Upload policy PDF after ingestion
const putCommand = new PutObjectCommand({
  Bucket: process.env.S3_BUCKET || 'policypilot-policies',
  Key: `policies/${policyId}.pdf`,
  Body: pdfBuffer,
  ContentType: 'application/pdf',
  Metadata: { 'payer-id': payerId, 'version': version }
});

await s3Client.send(putCommand);
```

**Costs**: ~$0.023 per GB-month storage, ~$0.0004 per PUT request. ~1000 policies @ 5MB each = ~$115/month storage.

---

## Local Development

### Setup
```bash
git clone https://github.com/user/Policy-Intelligence-Lab
cd Policy-Intelligence-Lab
npm install
cp .env.example .env  # fill in GEMINI_KEY_API, AWS creds
```

### Development Server
**Frontend** (Vite dev server, HMR):
```bash
npm run dev:frontend
# Listens on http://localhost:5173
# Hot module reload on file changes
```

**Backend + MCP** (tsx for TypeScript):
```bash
npm run dev:backend
# Listens on http://localhost:3000
# Auto-restart on file changes (tsx watch)
```

**Together**:
```bash
npm run dev  # runs both in parallel (concurrently)
```

### Local MCP Testing with ngrok
**Problem**: MCP server is stateless HTTP, but local URL `http://localhost:3000/mcp` is not accessible to Claude.ai.

**Solution**: Tunnel via ngrok
```bash
ngrok http 3000
# Output: https://xyz123.ngrok.io (public URL)
```

Point Claude.ai MCP integration to `https://xyz123.ngrok.io/mcp`. Now judges/integrators can test MCP tools against local backend.

### Data Seeding
On startup, backend loads demo policies from `src/data/demo-policies.json`:
```bash
npm run seed
# Loads 5 policies (Aetna, UnitedHealth, etc.) into /data/policies
# Seeds 3 demo patient cases into /data/patients
```

---

## Health Checks & Monitoring

### Endpoints
1. **REST API health**: `GET /api/health`
   ```json
   { "status": "ok", "timestamp": "2026-05-20T10:00:00Z" }
   ```

2. **MCP health**: `GET /health` (MCP spec)
   ```json
   { "status": "operational" }
   ```

Docker HEALTHCHECK uses `/api/health` every 30s. Railway auto-restarts if 3 consecutive checks fail.

### Logging
**Backend logs** to stdout (Railway captures automatically):
```typescript
console.log(`[${new Date().toISOString()}] Server listening on port ${PORT}`);
console.error(`[ERROR] PDF parsing failed for policy_id=${id}`);
```

**Log aggregation** (future): Send logs to Railway's built-in dashboard or external service (e.g., Datadog, LogRocket).

### Metrics
Key metrics to monitor:
- **Uptime**: HEALTHCHECK passes
- **API latency**: Measure `/api/health` response time
- **Errors**: Count 5xx responses, stderr output
- **S3 requests**: Monitor AWS CloudWatch for put/get costs
- **Disk usage**: `/app/data` directory size (policies JSON)

---

## CI/CD Workflow

### GitHub Actions (Proposed)
**`.github/workflows/deploy.yml`**:
```yaml
name: Deploy to Railway
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Node
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm install
      
      - name: Run tests
        run: npm test
      
      - name: Build Docker image
        run: docker build -t policypilot:$GITHUB_SHA .
      
      - name: Login to Railway
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
        run: railway login
      
      - name: Deploy
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
        run: npm run deploy
      
      - name: Health check
        run: |
          sleep 10
          curl https://policypilot-prod.railway.app/api/health || exit 1
```

**Secrets** (GitHub):
- `RAILWAY_TOKEN` — Railway CLI auth token
- (Optional) `GEMINI_KEY_API` — if embedding in build

---

## Interview Talking Points

**Q: Why multi-stage Docker instead of simple Node image?**
A: 
1. **Separation of concerns** — Build tools (npm, TypeScript compiler) not shipped in runtime image
2. **Size reduction** — Removes ~200MB of dev dependencies (node-gyp, build tools)
3. **Security** — Smaller image = fewer CVEs, smaller attack surface
4. **Layer caching** — Frontend changes don't rebuild backend node_modules (parallelizable CI)

For this project: ~450MB final image. Tradeoff vs simplicity — takes 2 min to build vs 30s for simple image.

**Q: How do you handle configuration across dev/staging/prod?**
A: 
- **Environment variables** (.env file, Railway dashboard)
- **Secrets** stored in GitHub/Railway (never in code)
- **Conditional logic** based on `NODE_ENV`:
  ```typescript
  const apiUrl = process.env.NODE_ENV === 'production'
    ? 'https://policypilot-prod.railway.app'
    : 'http://localhost:3000';
  ```
- **Feature flags** (future): If scaling, use LaunchDarkly or similar for A/B testing policy changes

For hackathon: Single production environment. Would add staging before launch.

**Q: How would you handle zero-downtime deployments?**
A: Railway's default behavior:
1. Start new container on fresh port
2. Run health checks
3. When healthy, switch load balancer to new container
4. Kill old container

For stateful applications (we're stateless — policies loaded from disk each request), this works. If we had session state, would need:
- **Blue-green deployment** — Run two production instances, switch traffic via load balancer
- **Graceful shutdown** — Wait for in-flight requests to complete before killing old container (50s timeout)
- **Database migrations** — Run separately before deploy, ensure schema compatible with both old + new code

**Q: How do you monitor and alert on failures?**
A: Current setup:
- Docker HEALTHCHECK (built-in Railway alerting if 3+ consecutive failures)
- GitHub Actions CI (fails if tests or build break)
- Manual curl checks (ad-hoc)

Production setup would add:
- **Uptime monitoring** — Pingdom or UptimeRobot pings `/api/health` every minute
- **Error alerting** — Send errors to Sentry; alert on 5xx rate > 1%
- **Performance alerting** — Alert if `/api/health` latency > 1s
- **Resource alerts** — Alert if CPU > 80%, memory > 80%, disk > 90%

**Q: How do you handle database scaling if moving from file-based to PostgreSQL?**
A: Phased approach:
1. **Phase 1 (current)**: File-based JSON (no ops overhead, scales to ~10K policies)
2. **Phase 2 (100+ clinics)**: Single PostgreSQL instance (RDS on AWS)
   - Connection pooling (PgBouncer) to manage connections
   - Automated backups (daily snapshots)
   - Read replicas for reporting queries
3. **Phase 3 (1000+ clinics)**: Multi-region replication
   - Primary in us-east-1, replicas in eu-west-1, ap-southeast-1
   - Geo-routing: route clinic requests to nearest replica
4. **Monitoring**: pgAdmin for DB admin, Datadog for slow query alerts

**Q: How do you prevent data loss during infrastructure changes?**
A: 
- **File backups**: `/data` directory backed up to S3 daily (AWS Lambda cron job)
- **Database backups**: If moving to Postgres, RDS automated snapshots (30-day retention)
- **Version control**: Policy JSON + schemas in git (can recover from history)
- **Recovery testing**: Monthly restore test from backup to ensure backups work

For hackathon: Demo data only (no real patient data), so data loss acceptable. Production would implement full backup/recovery.

