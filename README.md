# LaunchKit

**Production-ready SaaS boilerplate. Stop rebuilding auth, payments, and deploy scripts.**

Ship your next SaaS in days, not months.

## The Problem

Every SaaS project starts with the same 2-4 weeks of boilerplate:
- Authentication (email, OAuth, magic links)
- Payment integration (subscriptions, one-time, usage-based)
- User dashboard
- Admin panel
- Email system (transactional + marketing)
- Database setup + migrations
- Docker deployment
- CI/CD pipeline

You've built this 5 times. Stop rebuilding it.

## What You Get

A complete, working SaaS application you can customize and deploy in under an hour:

```bash
git clone https://github.com/ertanyeni/launchkit
cd launchkit
cp .env.example .env  # Add your API keys
docker compose up -d  # Running at localhost:3000
```

## Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Backend** | FastAPI (Python 3.12) | Async, type-safe, auto-docs, fastest Python framework |
| **Frontend** | React 19 + Vite + TailwindCSS | Modern, fast DX, Zustand for state |
| **Database** | PostgreSQL + SQLAlchemy (async) | Battle-tested, full-text search built-in |
| **Cache** | Redis | Sessions, rate limiting, job queue |
| **Auth** | Custom (JWT + OAuth2) | Google, GitHub, email/password, magic links |
| **Payments** | Stripe | Subscriptions, one-time, usage metering, webhooks |
| **Email** | Resend | Transactional + marketing, React Email templates |
| **Storage** | Cloudflare R2 | S3-compatible, no egress fees |
| **Deploy** | Docker Compose + GitHub Actions | One-command deploy to any VPS |
| **Monitoring** | Sentry + custom health checks | Error tracking + uptime |

## Features Included

### Authentication & Users
- Email/password with verification
- OAuth (Google, GitHub — easy to add more)
- Magic link login
- Role-based access (user, admin, superadmin)
- User profile management
- Session management (multi-device)

### Payments & Billing
- Stripe Checkout integration
- Subscription plans (monthly/yearly toggle)
- Usage-based billing support
- Customer portal (manage subscription)
- Webhook handling (payment succeeded, failed, cancelled)
- Invoice history

### Dashboard
- Clean, responsive dashboard layout
- Usage statistics & charts
- Settings pages
- Notification center
- Dark/light mode

### Admin Panel
- User management (list, search, ban, impersonate)
- Revenue dashboard
- System health metrics
- Feature flags

### Developer Experience
- Full TypeScript support (frontend)
- Type hints everywhere (backend)
- Auto-generated API docs (Swagger + ReDoc)
- Database migrations (Alembic)
- Seed data scripts
- ESLint + Ruff configured
- Pre-commit hooks
- Hot reload (frontend + backend)

### Deployment
- Docker Compose (production-ready)
- GitHub Actions CI/CD
- One-command deploy to Hetzner/DigitalOcean/any VPS
- Caddy reverse proxy config
- SSL auto-provisioned
- Database backup scripts

## Pricing

| Package | Price | What's Included |
|---------|-------|-----------------|
| **Starter** | $49 | Full source code, personal license, 6 months updates |
| **Pro** | $99 | + Team license (5 devs), priority support, lifetime updates |
| **Enterprise** | $199 | + White-label, unlimited devs, 1hr onboarding call |

One-time payment. No subscriptions. No recurring fees.

## Revenue Projections

- Sold via Gumroad / LemonSqueezy
- **Month 1:** Launch on X/Twitter, Product Hunt → 10-20 sales → $500-2,000
- **Month 3:** SEO + content marketing → 30-50 sales/mo → $3,000-5,000/mo
- **Month 6:** Established brand → 50-100 sales/mo → $5,000-10,000/mo
- **Ongoing:** Update stack, add integrations → recurring purchases from new devs

## Competitive Analysis

| Product | Price | Stack | Weakness |
|---------|-------|-------|----------|
| ShipFast | $199 | Next.js + Mongo | No Python option, Next.js lock-in |
| Supastarter | $299 | Next.js + Supabase | Expensive, Supabase dependency |
| LaunchFast | $149 | Multi-framework | Shallow — more template than boilerplate |
| **LaunchKit** | **$49-99** | **FastAPI + React** | **Only Python+React option at this price** |

**Our gap:** There is NO FastAPI + React boilerplate on the market. Next.js dominates but plenty of devs prefer Python backends.

## Project Structure

```
launchkit/
├── backend/
│   ├── app/
│   │   ├── api/          # Route handlers
│   │   ├── core/         # Config, security, deps
│   │   ├── models/       # SQLAlchemy models
│   │   ├── schemas/      # Pydantic schemas
│   │   ├── services/     # Business logic
│   │   └── workers/      # Background tasks
│   ├── migrations/       # Alembic
│   └── tests/
├── frontend/
│   ├── src/
│   │   ├── components/   # Shared UI
│   │   ├── pages/        # Route pages
│   │   ├── stores/       # Zustand stores
│   │   ├── hooks/        # Custom hooks
│   │   └── lib/          # Utils, API client
│   └── public/
├── deploy/
│   ├── docker-compose.yml
│   ├── Caddyfile
│   ├── backup.sh
│   └── github-actions/
├── docs/
└── .env.example
```

## MVP Scope (Week 1-2)

- [ ] Backend: FastAPI skeleton + auth (email + Google OAuth)
- [ ] Backend: Stripe subscription integration + webhooks
- [ ] Backend: User CRUD + admin routes
- [ ] Frontend: Auth pages (login, register, forgot password)
- [ ] Frontend: Dashboard layout + settings
- [ ] Frontend: Billing page + Stripe Checkout
- [ ] Deploy: Docker Compose + GitHub Actions
- [ ] Docs: Setup guide + customization docs
- [ ] Sales: Gumroad/LemonSqueezy listing + landing page

## Distribution Strategy

1. **X/Twitter** — #buildinpublic, indie hacker community
2. **Product Hunt** — Launch day campaign
3. **Dev.to / Hashnode** — "How I built a SaaS in 2 days with LaunchKit"
4. **Reddit** — r/SaaS, r/webdev, r/Python, r/reactjs
5. **SEO** — "FastAPI SaaS boilerplate", "Python SaaS starter kit"
6. **YouTube** — Build-along tutorials using LaunchKit

## Getting Started

> Coming soon — MVP in development

## License

Commercial license — one-time purchase includes full source code.
