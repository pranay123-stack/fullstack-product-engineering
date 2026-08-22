# Full-Stack Product Engineering

Business software — commerce backends, client-facing sites and transactional APIs.
This is the part of my work that isn't trading or blockchain.

---

## Featured Projects

### Boutique E-Commerce Platform — NestJS + Next.js
Production-grade single-vendor B2C commerce for an Indian boutique, built around the
parts of commerce that are actually hard: tax, invoicing and returns.

**What I built**
- 1,104-line Prisma schema with four real migrations, 20 NestJS modules with guards,
  interceptors and typed config
- GST-inclusive pricing and **gapless tax invoice numbering** (a legal requirement, and
  the reason the invoicing module exists at all)
- Razorpay adapter doing constant-time HMAC signature verification; Shiprocket shipping adapter
- **269 test declarations across 23 files.** CI stands up real `postgres:16-alpine` and
  `redis:7-alpine` service containers, so the integration tests hit an actual database.

Worth noting: the repository README claims 230 tests. The real number is 269 — it
understates itself, and I'd rather correct that than leave it.

**Tech:** NestJS, Next.js, PostgreSQL, Prisma, Redis, Docker

[View repository →](https://github.com/pranay123-stack/boutique-ecommerce-platform)

### IPSPL Website — Next.js 16
Marketing and lead-generation site for a PTFE-lined piping manufacturer. Live client work.

**What I built**
- 38 prerendered pages, Next.js 16 + TypeScript + Tailwind v4
- A properly hardened `/api/enquiry` route: Zod validation, Upstash rate limiting applied
  to invalid requests too, Turnstile, Resend delivery and failure alerting
- Tests covering focus traps, DOM-element budgets, CSP headers and schema.org shape

**Correction:** the repository README claims 91 end-to-end tests. The actual count is 68.
That is being fixed rather than quietly left in place.

**Tech:** Next.js 16, TypeScript, Tailwind v4, Playwright

[View repository →](https://github.com/pranay123-stack/ipspl-website)

### Hire Mi — Lease activation backend (Go)
Transactional lease-activation flow.

- Transactional outbox pattern, optimistic locking, `SELECT ... FOR UPDATE`
- 26 Go tests including a 799-line integration suite
- Payment providers are deliberate simulators — this was built as a trial exercise and
  says so

**Tech:** Go, Chi, PostgreSQL

[View repository →](https://github.com/pranay123-stack/hiremi-lease-flow)

---

## Also relevant

[Hook Explorer](https://github.com/pranay123-stack/hook-explorer) is the best-tested
Next.js codebase I have public — 383+ test declarations with Playwright e2e and CI. It
lives in [Onchain Protocol Engineering](https://github.com/pranay123-stack/onchain-protocol-engineering)
because its subject is Uniswap v4, but as a front-end reference it belongs here too.

**Tech across this portfolio:** TypeScript, NestJS, Next.js, Go, PostgreSQL, Prisma, Redis, Docker

---

## Early Work *(archived)*

These are kept public for completeness and are labelled honestly rather than featured.

### CreatorHub — content creator platform
A React front-end demo for a creator platform. **Archived: front-end only, mock data, no
backend.** Authentication is a lookup against a static array, so it demonstrates UI
composition and nothing more. Its own description says as much.

[View repository →](https://github.com/pranay123-stack/creator-platform)

### Social Service Projects — civic tech prototype
An Expo/React Native prototype for community-impact reporting. **Archived: one-day
prototype** with hardcoded data and no server behind it.

[View repository →](https://github.com/pranay123-stack/Social-Service-Projects-for-Recognition)
