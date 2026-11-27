<h1 align="center">Hi, I'm Igor 👋</h1>

<p align="center"><b>Senior Full-Stack Engineer · TypeScript · React / Next.js · Node.js · React Native</b><br/>
Founder of <a href="https://scriptiway.com/en">Scriptiway</a> · Biała Podlaska, Poland · remote (EU)</p>

<p align="center">
  <a href="https://scriptiway.com/en/work">Case studies</a> •
  <a href="https://www.linkedin.com/in/igorboruch/">LinkedIn</a> •
  <a href="mailto:scriptiway@gmail.com">Email</a> •
  <a href="https://scriptiway.com/igor-boruch-cv.pdf">CV (PDF)</a>
</p>

I build web and mobile products with TypeScript and own them end to end: problem, design, implementation across web, mobile and backend, release and monitoring. 5+ years in production SaaS. I work AI-native: agents implement and review every change, and I keep the architecture and merge decisions myself.

### Open source on npm

- **[review-memory-mcp](https://github.com/iboruch/review-memory-mcp)** · [npm](https://www.npmjs.com/package/review-memory-mcp): MCP server that gives AI coding agents a searchable library of 46 bug patterns for code review. On a held-out eval it finds the right pattern **80% of the time vs 51% for a flat notes file**.
  `claude mcp add review-memory -- npx -y review-memory-mcp`
- **[portable-rate-limit](https://github.com/iboruch/portable-rate-limit)** · [npm](https://www.npmjs.com/package/portable-rate-limit): dependency-free Node.js token-bucket rate limiter with an atomic Redis store, tested in CI against node-redis and ioredis.

> Most of my recent work lives in private company repositories, so GitHub's language stats don't show it. The numbers below come from my own commits there.

---

### What I work with

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?logo=turborepo&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white)

---

### Recent work · private repository · Aug–Nov 2026

A consumer app shipped on web, iOS and Android from one TypeScript monorepo, built through my company Scriptiway.

- **989 commits · 650+ merged pull requests · 72 active days** in about 3.5 months
- **~596k lines added** (lockfiles excluded), plus ~14.5k lines of docs
- Next.js web app and an Expo app taken from the first commit to regular App Store and Google Play releases
- Streaming AI chat, push notifications, passkey sign-in, deferred deep links
- Postgres + Prisma backend in a Turborepo + pnpm monorepo, CI on GitHub Actions, deploys on Vercel
- Every change built and reviewed through my own agent pipeline, with Playwright journeys as release proof

| Language | Lines I added | Share |
|---|---:|---:|
| TypeScript (`.ts`, `.tsx`) | 535,438 | 94.7% |
| SQL | 11,053 | 2.0% |
| CSS | 7,763 | 1.4% |
| JavaScript (`.js`, `.mjs`, `.mts`) | 6,216 | 1.1% |
| Prisma schema | 3,816 | 0.7% |
| YAML (CI) | 937 | 0.2% |
| Shell | 212 | <0.1% |

### Before that · CleverPush · 2021 – Aug 2026

Full-stack engineer on a push-notification SaaS delivering millions of notifications a day: React / Next.js UI, Node.js / TypeScript and Go services, REST APIs, high-throughput delivery on MongoDB, Redis and ScyllaDB, integrations with Facebook, Stripe and PayPal, and production incident work with Docker, Rancher and Kibana.

More detail in the [case studies on scriptiway.com](https://scriptiway.com/en/work).

---

### Scriptiway products

- **[Bloomelle](https://bloomelle.scriptiway.com/)**: digital atelier for handmade satin-ribbon flowers, with catalogue, bouquet configurator and quote requests
- **[Muzyka na Życzenie](https://muzyka.scriptiway.com/)**: personalised song commissions, with brief, Stripe checkout and private order page
- **Scriptiway for Writers**: novel and comics studio, in development

### Public projects

| Project | What it is | Stack |
|---|---|---|
| [review-memory-mcp](https://github.com/iboruch/review-memory-mcp) | MCP server: bug-pattern memory for code-review agents, with a held-out retrieval eval in CI | TypeScript, MCP SDK, BM25 |
| [live-match-tracker](https://github.com/iboruch/live-match-tracker) | Real-time match tracker with admin flow and embeddable live-score widget | Next.js, Express, Socket.IO, MongoDB, Docker |
| [portable-rate-limit](https://github.com/iboruch/portable-rate-limit) | Token-bucket rate limiter with in-memory and atomic Redis stores, tested on Node 18/20/22 | Node.js, Redis |
| [dashboardy](https://github.com/iboruch/dashboardy) | Offline-capable productivity dashboard with OAuth integrations and PWA support | Angular, FastAPI, Docker |
| [image-api](https://github.com/iboruch/image-api) | REST API for image upload, Sharp processing and metadata | NestJS, PostgreSQL, TypeORM |

---

**Languages:** Polish (native) · English (C1–C2) · German (B2)
**Open to:** senior full-stack and product engineering work with small, remote-first teams, as an employee or on a B2B contract.
