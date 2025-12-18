# Deployment Strategy

**Last Updated:** [Date]

---

## Overview

This document outlines how to deploy the application from development to production.

**Environments:**
1. Development (local)
2. Staging (pre-production testing)
3. Production (live users)

---

## Development Environment

### Prerequisites
- Node.js 18+ (or your backend language)
- npm/yarn/pnpm
- Docker (for local database)
- Git

### Setup Steps

#### 1. Clone Repository
```bash
git clone https://github.com/yourusername/your-repo.git
cd your-repo
```

#### 2. Install Dependencies
```bash
# Frontend
cd frontend
npm install

# Backend
cd ../backend
npm install
```

#### 3. Environment Variables
Create `.env` files:

**Frontend (.env.local):**
```env
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_STRIPE_KEY=pk_test_xxx
```

**Backend (.env):**
```env
DATABASE_URL=postgresql://user:pass@localhost:5432/myapp
JWT_SECRET=your-dev-secret-key-change-in-production
SENDGRID_API_KEY=SG.xxx
PORT=3001
NODE_ENV=development
```

#### 4. Database Setup
```bash
# Start PostgreSQL with Docker
docker-compose up -d

# Run migrations
npm run db:migrate

# Seed data (optional)
npm run db:seed
```

#### 5. Run Development Servers
```bash
# Terminal 1: Frontend
cd frontend
npm run dev  # Runs on http://localhost:3000

# Terminal 2: Backend
cd backend
npm run dev  # Runs on http://localhost:3001
```

---

## Staging Environment

### Purpose
- Test production builds before going live
- QA and user acceptance testing
- Performance testing

### Hosting
**Platform:** [Vercel / Netlify / Railway / Your choice]

**URLs:**
- Frontend: `https://staging.yourdomain.com`
- Backend: `https://api-staging.yourdomain.com`

### Deployment Process

#### Automatic Deployment
- Push to `develop` branch triggers staging deployment
- GitHub Actions runs tests first
- If tests pass, deploy to staging

#### Manual Deployment
```bash
# Deploy frontend
cd frontend
vercel --prod  # or your hosting command

# Deploy backend
cd backend
railway up  # or your hosting command
```

### Environment Variables (Staging)
```env
# Same structure as production but with staging values
DATABASE_URL=postgresql://[staging-db-url]
JWT_SECRET=[different-from-production]
NODE_ENV=staging
```

---

## Production Environment

### Hosting Architecture

```
[Users]
   ↓
[CDN / Edge Network]
   ↓
[Load Balancer]
   ↓
[Frontend Servers] ←→ [Backend API Servers]
                           ↓
                      [Database]
                           ↓
                      [Redis Cache]
```

### Frontend Deployment

**Platform:** Vercel (recommended) / Netlify / Cloudflare Pages

**Build Command:**
```bash
npm run build
```

**Deploy Command:**
```bash
vercel --prod
```

**Custom Domain:**
- `https://yourdomain.com`
- Automatic HTTPS (Let's Encrypt)
- CDN edge caching

**Environment Variables:**
```env
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
NEXT_PUBLIC_STRIPE_KEY=pk_live_xxx
NODE_ENV=production
```

---

### Backend Deployment

**Platform:** Railway / Render / DigitalOcean / AWS

**Deployment Methods:**

#### Option 1: Git Push Deployment (Railway/Render)
```bash
git push railway main
# Automatically builds and deploys
```

#### Option 2: Docker Container
```dockerfile
# Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3001
CMD ["npm", "start"]
```

```bash
# Build and deploy
docker build -t myapp-backend .
docker push registry.yourdomain.com/myapp-backend:latest
```

**Environment Variables:**
```env
DATABASE_URL=postgresql://[production-db]
JWT_SECRET=[strong-production-secret]
SENDGRID_API_KEY=[production-key]
PORT=3001
NODE_ENV=production
CORS_ORIGIN=https://yourdomain.com
```

---

### Database Deployment

**Platform:** [Supabase / PlanetScale / Neon / AWS RDS]

**Initial Setup:**
1. Create production database instance
2. Run migrations: `npm run db:migrate`
3. **DO NOT** seed with test data
4. Set up automated backups (daily)
5. Enable point-in-time recovery

**Connection Pooling:**
- Use connection pooler (PgBouncer) for serverless
- Prevents connection limit issues

**Backup Strategy:**
- Automated daily backups (retained 30 days)
- Weekly full backups (retained 90 days)
- Test restore process monthly

---

## CI/CD Pipeline

### GitHub Actions Workflow

**File:** `.github/workflows/deploy.yml`

```yaml
name: Deploy

on:
  push:
    branches:
      - main        # Production
      - develop     # Staging

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm ci
      - run: npm run test
      - run: npm run lint

  deploy-frontend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          vercel-args: '--prod'

  deploy-backend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - # Backend deployment steps
```

---

## Deployment Checklist

### Pre-Deployment
- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] Environment variables configured
- [ ] Database migrations ready
- [ ] Backup of current production data
- [ ] Deployment window scheduled (if needed)

### During Deployment
- [ ] Run database migrations
- [ ] Deploy backend first
- [ ] Deploy frontend second
- [ ] Verify deployment health
- [ ] Check error monitoring (Sentry)

### Post-Deployment
- [ ] Smoke tests (critical flows work)
- [ ] Check analytics (no spike in errors)
- [ ] Monitor performance metrics
- [ ] Announce deployment in team chat
- [ ] Update version number/changelog

---

## Rollback Strategy

### If Deployment Fails

**Quick Rollback (Vercel):**
```bash
vercel rollback [deployment-url]
```

**Manual Rollback:**
1. Revert git commit: `git revert HEAD`
2. Push to trigger re-deploy: `git push`
3. If database migration issue: restore from backup

**Communication:**
- Notify team immediately
- Post status update (status page)
- Document root cause

---

## Monitoring & Health Checks

### Health Check Endpoints

**Backend:** `GET /health`
```json
{
  "status": "ok",
  "timestamp": "2025-01-20T10:30:00Z",
  "uptime": 86400,
  "database": "connected",
  "redis": "connected"
}
```

**Frontend:** Load homepage, check for errors

### Monitoring Tools

**Uptime Monitoring:**
- UptimeRobot (free tier)
- Ping `/health` every 5 minutes
- Alert if down for > 2 minutes

**Error Tracking:**
- Sentry (captures exceptions)
- Alert on critical errors immediately
- Review warnings daily

**Performance:**
- Vercel Analytics (frontend)
- Response time monitoring (backend)
- Database query performance

**Logs:**
- Application logs (Vercel/Railway built-in)
- Structured logging (JSON format)
- Log retention: 30 days

---

## Scaling Strategy

### When to Scale

**Indicators:**
- Response time > 1 second (p95)
- CPU usage > 70% sustained
- Memory usage > 80%
- Database connections near limit
- Error rate increasing

### Horizontal Scaling

**Frontend:**
- Automatically scaled by Vercel/Netlify
- CDN handles traffic spikes

**Backend:**
- Add more server instances
- Use load balancer to distribute
- Stateless design (sessions in Redis)

**Database:**
- Read replicas for read-heavy queries
- Connection pooling
- Query optimization before scaling

---

## Security in Production

### Required Security Measures
- ✅ HTTPS only (redirect HTTP → HTTPS)
- ✅ Security headers (Helmet.js)
- ✅ CORS properly configured
- ✅ Rate limiting enabled
- ✅ DDoS protection (Cloudflare)
- ✅ Environment variables secured (not in code)
- ✅ Database credentials rotated quarterly
- ✅ Dependency updates (Dependabot)

### SSL/TLS Certificates
- Automatic via Vercel/Netlify/Let's Encrypt
- Auto-renewal (no manual work)

---

## Disaster Recovery

### Backup Locations
- Database: Daily automated backups
- Code: Git repository (GitHub)
- Environment config: Encrypted vault

### Recovery Time Objective (RTO)
- Target: 1 hour from incident to restored service

### Recovery Point Objective (RPO)
- Target: Max 24 hours of data loss (daily backups)

### DR Drill
- Run restore test quarterly
- Document restore process
- Update procedure as needed

---

## Cost Optimization

### Free Tier Usage (MVP)
- Vercel: Free for personal projects
- Railway: $5 starter plan
- Supabase: Free tier (500MB DB)
- SendGrid: Free (100 emails/day)
- Sentry: Free tier (5k events/month)

**Total MVP Cost: ~$5-10/month**

### Scaling Costs
- Monitor usage against free tier limits
- Upgrade only when necessary
- Use caching to reduce database load
- Optimize images to reduce bandwidth

---

## Deployment Commands Quick Reference

```bash
# Development
npm run dev

# Build for production
npm run build

# Run tests
npm run test

# Database migrations
npm run db:migrate

# Deploy to staging
git push origin develop

# Deploy to production
git push origin main

# View logs (production)
vercel logs
railway logs
```

---

## Troubleshooting

### Common Issues

**Issue:** Build fails on deployment
- **Fix:** Check build logs, ensure dependencies in package.json
- **Fix:** Verify environment variables set correctly

**Issue:** Database connection fails
- **Fix:** Check DATABASE_URL is correct
- **Fix:** Verify database is accessible from deployment platform
- **Fix:** Check connection pool limits

**Issue:** CORS errors in production
- **Fix:** Add production frontend URL to CORS whitelist
- **Fix:** Verify CORS_ORIGIN environment variable

---

## Future Enhancements

### Planned Improvements
- [ ] Blue-green deployments (zero downtime)
- [ ] Automated integration tests in CI
- [ ] Performance regression testing
- [ ] Canary releases (gradual rollout)
- [ ] Infrastructure as Code (Terraform)

---

## Notes

- Always test in staging before production
- Keep deployment documentation up to date
- Document any manual steps needed
- Maintain runbooks for common issues
