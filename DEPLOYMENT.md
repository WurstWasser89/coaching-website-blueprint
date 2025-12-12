# Deployment Guide

Complete deployment documentation including CI/CD, hosting, domains, analytics, and monitoring.

---

## Overview

### Deployment Stack

| Component | Service | Purpose |
|-----------|---------|---------|
| **Frontend** | Vercel or Netlify | Static hosting, CDN |
| **Database** | Supabase | PostgreSQL, Auth, Storage |
| **Edge Functions** | Supabase Functions | API endpoints |
| **Domain** | Client's registrar | DNS management |
| **Analytics** | Plausible or GA4 | Privacy-friendly tracking |
| **Monitoring** | Vercel/Sentry | Error tracking |

---

## Part 1: Pre-Deployment Checklist

### Code Quality

- [ ] No TypeScript errors (`npm run type-check`)
- [ ] No linting errors (`npm run lint`)
- [ ] All tests pass (`npm run test`)
- [ ] Build succeeds (`npm run build`)
- [ ] No console.log statements in production code
- [ ] Environment variables documented

### Content

- [ ] All placeholder content replaced
- [ ] Images optimized and uploaded
- [ ] Legal pages complete (Impressum, Datenschutz)
- [ ] Contact information correct
- [ ] Social links working

### SEO

- [ ] Meta titles set for all pages
- [ ] Meta descriptions written
- [ ] OG images created (1200x630)
- [ ] robots.txt created
- [ ] sitemap.xml generated
- [ ] Favicon set

### Security

- [ ] Environment variables not in code
- [ ] RLS policies enabled
- [ ] Admin password strong
- [ ] No sensitive data exposed

---

## Part 2: Hosting Setup

### Option A: Vercel (Recommended)

#### Initial Setup

```bash
# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy
vercel

# For production
vercel --prod
```

#### vercel.json Configuration

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        }
      ]
    },
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

#### Environment Variables (Vercel Dashboard)

```
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=xxx
```

### Option B: Netlify

#### netlify.toml Configuration

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    X-XSS-Protection = "1; mode=block"
    Referrer-Policy = "strict-origin-when-cross-origin"

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

#### Deploy Commands

```bash
# Install Netlify CLI
npm i -g netlify-cli

# Login
netlify login

# Deploy preview
netlify deploy

# Deploy production
netlify deploy --prod
```

---

## Part 3: Domain Setup

### DNS Configuration

#### For Vercel

```
Type    Name    Value                   TTL
A       @       76.76.21.21             3600
CNAME   www     cname.vercel-dns.com    3600
```

#### For Netlify

```
Type    Name    Value                   TTL
A       @       75.2.60.5               3600
CNAME   www     [site-name].netlify.app 3600
```

### SSL/HTTPS

Both Vercel and Netlify provide automatic SSL certificates via Let's Encrypt.

**Verification:**
1. Add domain in hosting dashboard
2. Update DNS records
3. Wait for propagation (5-30 minutes)
4. SSL auto-provisions
5. Verify HTTPS works

### Domain Checklist

- [ ] Domain purchased and accessible
- [ ] DNS pointed to hosting provider
- [ ] SSL certificate active
- [ ] www redirect configured
- [ ] Old domain redirects (if migrating)

---

## Part 4: Supabase Production Setup

### Project Configuration

#### 1. Create Production Project

```
1. Go to supabase.com
2. Create new project
3. Select region (eu-central-1 for Germany)
4. Save database password securely
5. Wait for provisioning
```

#### 2. Run Migrations

```bash
# Link to production project
supabase link --project-ref <project-id>

# Push migrations
supabase db push

# Generate types
supabase gen types typescript --project-id <project-id> > src/types/database.ts
```

#### 3. Configure Storage

```sql
-- Create bucket for images
INSERT INTO storage.buckets (id, name, public)
VALUES ('images', 'images', true);

-- Storage policies
CREATE POLICY "Public read access"
ON storage.objects FOR SELECT
USING (bucket_id = 'images');

CREATE POLICY "Admin insert access"
ON storage.objects FOR INSERT
WITH CHECK (bucket_id = 'images' AND auth.role() = 'authenticated');
```

#### 4. Deploy Edge Functions

```bash
# Deploy all functions
supabase functions deploy

# Or deploy specific function
supabase functions deploy chat
supabase functions deploy generate-image-replicate

# Set secrets
supabase secrets set OPENROUTER_API_KEY=xxx
supabase secrets set REPLICATE_API_TOKEN=xxx
```

### Production Settings

#### Enable RLS

```sql
-- Verify RLS is enabled on all tables
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public';

-- Should show 't' (true) for all tables
```

#### Database Backups

Supabase Pro includes:
- Daily automated backups
- Point-in-time recovery (7 days)
- Manual backup downloads

---

## Part 5: CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  VITE_SUPABASE_URL: ${{ secrets.VITE_SUPABASE_URL }}
  VITE_SUPABASE_ANON_KEY: ${{ secrets.VITE_SUPABASE_ANON_KEY }}

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Type check
        run: npm run type-check

      - name: Lint
        run: npm run lint

      - name: Test
        run: npm run test

  build:
    needs: lint-and-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist

  deploy-preview:
    if: github.event_name == 'pull_request'
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Download build
        uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist

      - name: Deploy to Vercel Preview
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          working-directory: ./

  deploy-production:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Download build
        uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist

      - name: Deploy to Vercel Production
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
          working-directory: ./
```

### Required Secrets

Add these in GitHub repository settings:

```
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
VERCEL_TOKEN
VERCEL_ORG_ID
VERCEL_PROJECT_ID
```

### Branch Strategy

```
main          → Production deployment
develop       → Staging/Preview
feature/*     → Feature branches (PR to develop)
hotfix/*      → Emergency fixes (PR to main)
```

---

## Part 6: Analytics Setup

### Option A: Plausible (Recommended - GDPR-Friendly)

#### Setup

```html
<!-- Add to index.html -->
<script defer data-domain="client-domain.de" src="https://plausible.io/js/script.js"></script>
```

#### React Integration

```typescript
// src/lib/analytics.ts
export function trackEvent(name: string, props?: Record<string, string>) {
  if (typeof window !== 'undefined' && (window as any).plausible) {
    (window as any).plausible(name, { props })
  }
}

// Usage
trackEvent('Contact Form Submit', { source: 'homepage' })
trackEvent('Newsletter Signup')
trackEvent('Service Click', { service: 'einzelcoaching' })
```

#### Events to Track

| Event | When | Properties |
|-------|------|------------|
| `Contact Form Submit` | Form submission | source |
| `Newsletter Signup` | Newsletter opt-in | - |
| `Service Click` | Service card click | service name |
| `Event Registration` | Event signup | event name |
| `Chatbot Open` | Chat widget opened | - |
| `Phone Click` | Phone number clicked | - |
| `Email Click` | Email link clicked | - |

### Option B: Google Analytics 4

#### Setup

```html
<!-- Add to index.html -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX', {
    'anonymize_ip': true,
    'cookie_flags': 'SameSite=None;Secure'
  });
</script>
```

**Important:** GA4 requires cookie consent for GDPR compliance.

### Cookie Consent Integration

```typescript
// Only initialize analytics after consent
const consent = JSON.parse(localStorage.getItem('cookie-consent') || '{}')

if (consent.preferences?.analytics) {
  // Initialize Plausible or GA4
}
```

---

## Part 7: Monitoring & Error Tracking

### Sentry Setup

```bash
npm install @sentry/react
```

```typescript
// src/main.tsx
import * as Sentry from '@sentry/react'

Sentry.init({
  dsn: 'https://xxx@xxx.ingest.sentry.io/xxx',
  environment: import.meta.env.MODE,
  integrations: [
    Sentry.browserTracingIntegration(),
    Sentry.replayIntegration(),
  ],
  tracesSampleRate: 0.1,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
})

// Error boundary wrapper
const SentryErrorBoundary = Sentry.ErrorBoundary
```

### Health Check Endpoint

```typescript
// supabase/functions/health/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'

serve(async () => {
  const checks = {
    status: 'ok',
    timestamp: new Date().toISOString(),
    services: {
      database: await checkDatabase(),
      storage: await checkStorage(),
    }
  }

  const allHealthy = Object.values(checks.services).every(s => s === 'ok')

  return new Response(JSON.stringify(checks), {
    status: allHealthy ? 200 : 503,
    headers: { 'Content-Type': 'application/json' }
  })
})

async function checkDatabase() {
  try {
    // Simple query to verify connection
    return 'ok'
  } catch {
    return 'error'
  }
}

async function checkStorage() {
  try {
    // Verify storage bucket accessible
    return 'ok'
  } catch {
    return 'error'
  }
}
```

### Uptime Monitoring

Recommended services:
- **UptimeRobot** (Free tier: 50 monitors)
- **Better Uptime** (Free tier available)
- **Vercel Analytics** (Built-in)

Configure monitors for:
- Main website URL
- API health endpoint
- Edge functions

---

## Part 8: Post-Deployment Tasks

### Immediate (Day 1)

- [ ] Verify all pages load correctly
- [ ] Test contact form submission
- [ ] Test newsletter signup
- [ ] Verify admin login works
- [ ] Check mobile responsiveness
- [ ] Verify SSL certificate active
- [ ] Test all external links

### Within First Week

- [ ] Submit sitemap to Google Search Console
- [ ] Set up Google Search Console
- [ ] Configure analytics
- [ ] Set up error monitoring
- [ ] Create staging environment
- [ ] Document access credentials

### Ongoing

- [ ] Monitor error logs weekly
- [ ] Review analytics monthly
- [ ] Update dependencies quarterly
- [ ] Security audit annually

---

## Part 9: Environment Management

### Environment Files

```bash
# Development
.env.local           # Local development (git-ignored)

# Production (set in hosting dashboard)
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
```

### Environment Variables Reference

| Variable | Description | Where to Set |
|----------|-------------|--------------|
| `VITE_SUPABASE_URL` | Supabase project URL | Vercel/Netlify |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon key | Vercel/Netlify |
| `OPENROUTER_API_KEY` | Chat API key | Supabase secrets |
| `REPLICATE_API_TOKEN` | Image API key | Supabase secrets |

### Accessing Secrets

```bash
# Supabase Edge Functions
supabase secrets list
supabase secrets set KEY=value
supabase secrets unset KEY
```

---

## Part 10: Rollback Procedures

### Vercel Rollback

```bash
# List deployments
vercel ls

# Rollback to specific deployment
vercel rollback [deployment-url]
```

Or via dashboard:
1. Go to Deployments
2. Find previous working deployment
3. Click "..." → "Promote to Production"

### Database Rollback

```bash
# List migrations
supabase migration list

# Rollback last migration (creates down migration)
# Note: Manual rollback may be needed

# Point-in-time recovery (Supabase Pro)
# Use dashboard for restore
```

### Emergency Contacts

Document these for each project:
- Hosting dashboard URL
- Supabase dashboard URL
- Domain registrar login
- Client contact info
- Your emergency contact

---

## Part 11: Client Handover

### Access Checklist

Provide client with:
- [ ] GitHub repository access (collaborator)
- [ ] Vercel/Netlify dashboard access
- [ ] Supabase dashboard access
- [ ] Domain registrar access
- [ ] Analytics dashboard access
- [ ] Documentation links

### Training Materials

- [ ] Admin dashboard walkthrough video
- [ ] Content editing guide
- [ ] Image upload guidelines
- [ ] Contact form management
- [ ] Newsletter management

### Handover Meeting Agenda

1. Walk through admin dashboard
2. Show how to edit content
3. Demonstrate image upload
4. Review contact submissions
5. Explain analytics basics
6. Share documentation
7. Q&A

---

## Quick Reference Commands

```bash
# Development
npm run dev              # Start dev server
npm run build            # Build for production
npm run preview          # Preview production build

# Deployment
vercel                   # Deploy preview
vercel --prod            # Deploy production

# Supabase
supabase db push         # Push migrations
supabase functions deploy # Deploy edge functions
supabase gen types typescript # Generate types

# Git
git checkout -b feature/name  # New feature branch
git push -u origin HEAD       # Push and track branch
```

---

*DEPLOYMENT.md v1.0 - Complete deployment guide for coaching websites*
