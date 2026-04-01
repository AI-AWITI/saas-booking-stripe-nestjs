# saas-booking-stripe-nestjs

> A production-ready SaaS booking platform with Stripe subscriptions, built with NestJS, Next.js, PostgreSQL, and Docker. Deployed on Railway (backend) and Vercel (frontend).

**[English](#english) | [Français](#français)**

---

## English

### What is this?

A full-stack SaaS application that allows independent service providers to manage their bookings, clients, and revenue online. Service providers subscribe to a plan (Trial / Pro / Elite) to unlock features, and their clients can book sessions and pay deposits online via Stripe Checkout.

Built solo from scratch — no template, no boilerplate — and deployed to production.

---

### Features

#### For Service Providers (SaaS subscribers)
- **Booking management** — create, confirm, cancel appointments
- **Client CRM** — manage client list, notes, ratings, blacklist
- **Deposit payments** — request Stripe deposits per booking
- **Pricing table** — define custom service prices
- **Availability calendar** — slot-based scheduling with configurable intervals
- **Affiliate program** — generate referral links, earn commissions
- **Plan upgrade flow** — Trial → Pro → Elite with Stripe Checkout
- **Billing Portal** — manage subscription, invoices, and cancellation via Stripe

#### Platform / Admin
- **Plan-gated routes** — backend guards + frontend `<PlanGate>` component
- **Webhook handling** — full Stripe event lifecycle (checkout, invoices, subscription updates/cancellations)
- **Admin dashboard** — overview of users, plans, payments
- **Idempotent Stripe events** — no double-processing on webhook retries

---

### Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | NestJS (TypeScript), Prisma ORM |
| **Frontend** | Next.js 14 (App Router), React, SWR |
| **Database** | PostgreSQL via Supabase |
| **Payments** | Stripe (Checkout, Webhooks, Billing Portal, Subscriptions) |
| **Auth** | JWT (access token 15min + refresh token 7d) |
| **Deployment** | Railway (backend), Vercel (frontend) |
| **Container** | Docker (node:20-slim) |
| **ORM** | Prisma with migrations |
| **Rate limiting** | `@nestjs/throttler` |
| **Scheduling** | `@nestjs/schedule` (cron jobs) |

---

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT BROWSER                           │
│              Next.js App Router (Vercel)                        │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│   │ /bookings│  │ /clients │  │ /upgrade │  │ /dashboard   │  │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘  │
│        │              │              │                │          │
│        └──────────────┴──────────────┴────────────────┘         │
│                              │ SWR / fetch (JWT)                 │
└──────────────────────────────┼──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                    NESTJS API (Railway)                          │
│                                                                  │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │  AuthModule  │  │ BookingModule│  │    PaymentModule       │ │
│  │  JWT Guards  │  │ CronJobs     │  │ Stripe Checkout        │ │
│  │  Refresh     │  │ No-show auto │  │ Webhooks (idempotent)  │ │
│  └─────────────┘  └──────────────┘  │ Billing Portal         │ │
│                                      └────────────────────────┘ │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │ ClientModule │  │ PricingModule│  │    PlanGuard           │ │
│  │ CRM features │  │ Custom rates │  │ trial/pro/elite ranks  │ │
│  └─────────────┘  └──────────────┘  └────────────────────────┘ │
│                                                                  │
│                    Prisma ORM (type-safe)                        │
└──────────────────────────────┬──────────────────────────────────┘
                               │
               ┌───────────────┼───────────────┐
               │               │               │
               ▼               ▼               ▼
    ┌──────────────┐  ┌──────────────┐  ┌──────────┐
    │  PostgreSQL   │  │    Stripe    │  │  Resend  │
    │  (Supabase)   │  │    API       │  │  Emails  │
    └──────────────┘  └──────────────┘  └──────────┘
```

---

### Plan System

```
┌─────────┐     ┌─────────────────┐     ┌──────────────────────┐
│  TRIAL  │────▶│       PRO       │────▶│        ELITE         │
│ (free)  │     │   ~9.99€/month  │     │     ~19.99€/month    │
│         │     │                 │     │                      │
│ Bookings│     │ + Client CRM    │     │ + All Pro features   │
│ only    │     │ + Pricing table │     │ + Advanced analytics │
│         │     │ + Affiliate     │     │ + Priority support   │
└─────────┘     └─────────────────┘     └──────────────────────┘

Stripe events handled:
  checkout.session.completed  →  activate plan / record deposit
  invoice.paid                →  confirm renewal
  invoice.payment_failed      →  downgrade to free
  customer.subscription.updated → sync plan status
  customer.subscription.deleted → revert to free
  checkout.session.expired    →  expire pending payment
```

---

### Project Structure

```
saas-booking-stripe-nestjs/
├── backend/                          # NestJS API
│   ├── prisma/
│   │   ├── schema.prisma             # Full data model
│   │   └── migrations/               # Versioned migrations
│   ├── src/
│   │   ├── app.module.ts
│   │   ├── auth/                     # JWT auth + refresh
│   │   ├── bookings/                 # Booking CRUD + cron
│   │   ├── clients/                  # Client CRM (plan-gated)
│   │   ├── payments/                 # Stripe service + controller
│   │   ├── pricing/                  # Custom price management
│   │   ├── settings/                 # Provider profile & availability
│   │   ├── referrals/                # Affiliate program
│   │   ├── admin/                    # Admin panel routes
│   │   ├── public/                   # Public booking page (no auth)
│   │   ├── common/
│   │   │   ├── guards/
│   │   │   │   └── plan.guard.ts     # Plan-based access control
│   │   │   └── decorators/
│   │   │       └── plan.decorator.ts # @RequiresPlan('elite')
│   │   └── prisma/                   # PrismaService
│   ├── Dockerfile
│   └── start.sh                      # DB migrations + app start
│
├── frontend/                         # Next.js App Router
│   ├── src/
│   │   ├── app/
│   │   │   ├── dashboard/
│   │   │   │   ├── bookings/         # Booking management
│   │   │   │   ├── clients/          # Client CRM
│   │   │   │   ├── upgrade/          # Stripe checkout flow
│   │   │   │   └── settings/         # Profile & availability
│   │   │   └── layout.tsx
│   │   ├── components/
│   │   │   ├── PlanGate.tsx          # Lock UI behind plan level
│   │   │   └── layout/
│   │   │       └── nav-items.ts
│   │   ├── hooks/
│   │   │   └── usePlan.ts            # SWR-based plan detection
│   │   └── lib/
│   │       └── api.ts                # Typed API client
│   └── package.json
│
└── README.md
```

---

### Key Implementation Highlights

#### 1. Plan Guard (Backend)
```typescript
// backend/src/common/guards/plan.guard.ts
@Injectable()
export class PlanGuard implements CanActivate {
  constructor(private reflector: Reflector, private prisma: PrismaService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const required = this.reflector.get<RequiredPlan>(PLAN_KEY, context.getHandler())
      ?? this.reflector.get<RequiredPlan>(PLAN_KEY, context.getClass());
    if (!required) return true;

    const user = context.switchToHttp().getRequest().user;
    const dbUser = await this.prisma.user.findUnique({ where: { id: user.sub } });
    if (!dbUser) throw new UnauthorizedException();

    const rank = { trial: 0, pro: 1, elite: 2 };
    if ((rank[dbUser.plan] ?? 0) < rank[required]) {
      throw new ForbiddenException(`Ce contenu nécessite le plan ${required}.`);
    }
    return true;
  }
}

// Usage on controller
@UseGuards(JwtAuthGuard, PlanGuard)
@RequiresPlan('elite')
@Controller('clients')
export class ClientsController { ... }
```

#### 2. PlanGate Component (Frontend)
```tsx
// frontend/src/components/PlanGate.tsx
export function PlanGate({ required, message, children }: PlanGateProps) {
  const { meetsRequirement, isLoading } = usePlan();
  if (isLoading) return <Spinner />;
  if (!meetsRequirement(required)) {
    return (
      <div className="plan-gate">
        <LockIcon />
        <p>{message ?? `This feature requires the ${required} plan.`}</p>
        <Link href="/dashboard/upgrade">Upgrade</Link>
      </div>
    );
  }
  return <>{children}</>;
}
```

#### 3. Stripe Webhook (Idempotent)
```typescript
// Idempotency check — skip already-processed events
const alreadyProcessed = await this.prisma.stripeEvent.findUnique({
  where: { id: event.id },
});
if (alreadyProcessed) return;

await this.prisma.stripeEvent.create({
  data: { id: event.id, type: event.type },
});
```

---

### Running Locally

#### Prerequisites
- Node.js 20+
- Docker (optional)
- PostgreSQL database (or Supabase project)
- Stripe account (for payments)

#### 1. Clone & install
```bash
git clone https://github.com/AI-AWITI/saas-booking-stripe-nestjs.git
cd saas-booking-stripe-nestjs
```

#### 2. Backend setup
```bash
cd backend
cp .env.example .env
# Fill in your DATABASE_URL, JWT_SECRET, STRIPE_SECRET_KEY etc.

npm install
npx prisma migrate deploy
npm run start:dev
# API running on http://localhost:3000
```

#### 3. Frontend setup
```bash
cd frontend
cp .env.local.example .env.local
# Set NEXT_PUBLIC_API_URL=http://localhost:3000

npm install
npm run dev
# App running on http://localhost:3001
```

#### 4. Stripe webhooks (local)
```bash
stripe listen --forward-to localhost:3000/payments/webhook
```

#### Required environment variables

**Backend `.env`**
```env
DATABASE_URL=postgresql://...
DIRECT_URL=postgresql://...
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=15m
JWT_REFRESH_SECRET=your_refresh_secret
JWT_REFRESH_EXPIRES_IN=7d
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRO_PRICE_ID=price_...
STRIPE_ELITE_PRICE_ID=price_...
FRONTEND_URL=http://localhost:3001
```

**Frontend `.env.local`**
```env
NEXT_PUBLIC_API_URL=http://localhost:3000
```

---

### Deployment

| Service | Platform | Notes |
|---|---|---|
| Backend API | Railway | Docker-based, auto-deploy on push |
| Frontend | Vercel | Next.js native, auto-deploy on push |
| Database | Supabase | PostgreSQL with connection pooler |
| Payments | Stripe | Webhooks configured in Stripe dashboard |

```bash
# Backend: push to GitHub → Railway auto-builds Dockerfile
# Frontend: push to GitHub → Vercel auto-deploys

# Stripe webhook endpoint to configure:
# https://your-api.railway.app/payments/webhook
```

---

### Screenshots

| Dashboard | Booking Management | Upgrade Page |
|---|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Bookings](docs/screenshots/bookings.png) | ![Upgrade](docs/screenshots/upgrade.png) |

> Screenshots coming soon — the app is in active production.

---

### Roadmap

- [ ] Mobile app (React Native / Expo)
- [ ] Google Calendar sync
- [ ] SMS notifications (Twilio)
- [ ] Multi-language support (i18n)
- [ ] AI-powered booking suggestions

---

### License

MIT — feel free to fork and adapt for your own SaaS project.

---

## Français

### Qu'est-ce que c'est ?

Une application SaaS fullstack permettant à des prestataires de services indépendants de gérer leurs réservations, clients et revenus en ligne. Les prestataires souscrivent à un plan (Trial / Pro / Elite) pour débloquer des fonctionnalités, et leurs clients peuvent réserver des créneaux et payer des acomptes via Stripe Checkout.

Construit seul de A à Z — pas de template, pas de boilerplate — et déployé en production.

---

### Fonctionnalités

#### Pour les prestataires (abonnés SaaS)
- **Gestion des réservations** — créer, confirmer, annuler des rendez-vous
- **CRM clients** — gérer la liste de clients, notes, notations, liste noire
- **Acomptes Stripe** — demander un acompte par réservation via Stripe Checkout
- **Grille tarifaire** — définir ses propres prix de services
- **Calendrier de disponibilité** — créneaux configurables par intervalles
- **Programme d'affiliation** — générer des liens de parrainage, toucher des commissions
- **Upgrade de plan** — Trial → Pro → Elite avec Stripe Checkout
- **Portail de facturation** — gérer abonnement, factures et résiliation via Stripe

#### Plateforme / Admin
- **Routes avec garde de plan** — guards backend + composant frontend `<PlanGate>`
- **Gestion des webhooks Stripe** — cycle de vie complet (checkout, factures, mises à jour et résiliations d'abonnements)
- **Dashboard admin** — vue d'ensemble des utilisateurs, plans, paiements
- **Événements Stripe idempotents** — pas de double traitement en cas de retry

---

### Lancer le projet en local

#### Prérequis
- Node.js 20+
- Docker (optionnel)
- Base PostgreSQL (ou projet Supabase)
- Compte Stripe

#### 1. Cloner et installer
```bash
git clone https://github.com/AI-AWITI/saas-booking-stripe-nestjs.git
cd saas-booking-stripe-nestjs
```

#### 2. Backend
```bash
cd backend
cp .env.example .env
# Remplis DATABASE_URL, JWT_SECRET, STRIPE_SECRET_KEY, etc.

npm install
npx prisma migrate deploy
npm run start:dev
# API sur http://localhost:3000
```

#### 3. Frontend
```bash
cd frontend
cp .env.local.example .env.local
# NEXT_PUBLIC_API_URL=http://localhost:3000

npm install
npm run dev
# App sur http://localhost:3001
```

#### 4. Webhooks Stripe en local
```bash
stripe listen --forward-to localhost:3000/payments/webhook
```

---

### Stack Technique

| Couche | Technologie |
|---|---|
| **Backend** | NestJS (TypeScript), Prisma ORM |
| **Frontend** | Next.js 14 (App Router), React, SWR |
| **Base de données** | PostgreSQL via Supabase |
| **Paiements** | Stripe (Checkout, Webhooks, Billing Portal, Subscriptions) |
| **Auth** | JWT (access token 15min + refresh token 7j) |
| **Déploiement** | Railway (backend), Vercel (frontend) |
| **Conteneur** | Docker (node:20-slim) |
| **Rate limiting** | `@nestjs/throttler` |
| **Scheduling** | `@nestjs/schedule` (cron jobs) |

---

### Auteur

Built by [@AI-AWITI](https://github.com/AI-AWITI) — fullstack developer, self-taught, production-focused.

> "I don't build tutorials. I build systems that run in prod."
