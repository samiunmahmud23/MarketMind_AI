# MarketMind AI — Autonomous Marketing Operations Platform

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=flat&logo=vercel)](https://market-mind-ai-sigma.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?style=flat&logo=prisma)](https://www.prisma.io/)

**MarketMind AI** is a full-stack AI marketing SaaS platform consolidating 8+ autonomous marketing workflows into a single operational dashboard — designed and shipped from concept to live production deployment as a capstone at North South University.

## 🎯 Problem & Solution
Early-stage teams juggle fragmented tools for site audits, cold outreach, SEO/GEO tracking, and copywriting. MarketMind AI unifies specialized LLM agent workflows behind one authenticated dashboard with persistent campaign data and analytics.

## ✨ Core Workflows
- **AI Website Audit:** Crawls target URLs to extract positioning gaps and actionable marketing recommendations.
- **SEO / AEO / GEO Diagnostics:** Automated search, answer-engine, and generative-engine optimization reporting.
- **Cold Email Campaign Engine:** Generates personalized outbound sequences grounded in audited site data.
- **AI Copywriting & Blog Engine:** Long-form strategy generation and cross-platform social media content repurposing.
- **AI Ad Creative Generator:** Generates product advertisement copy and visual campaign concepts.
- **Production SaaS Layer:** Credentials auth (`NextAuth` + `bcrypt`), `Stripe` webhook handling, rate-limited APIs, and `Zod` validation.

## 🏗️ System Architecture

```mermaid
flowchart LR
    UI["Next.js 16 AppShell (React 19 + Tailwind 4 + shadcn/ui)"] --> API["Next.js Route Handlers (Zod + Rate Limiter)"]
    API --> Auth["NextAuth + bcrypt + Stripe Webhooks"]
    API --> Agents["Specialized AI Agents (WebsiteAnalyst, EmailCopywriter, SeoStrategist)"]
    Agents --> LLM["Groq / OpenAI-Compatible LLM Endpoints"]
    API --> ORM["Prisma 6 ORM"]
    ORM --> DB["SQLite (Dev) / Supabase PostgreSQL (Prod)"]
```

## ⚙️ Local Setup
```bash
git clone https://github.com/samiunmahmud23/MarketMind_AI.git
cd MarketMind_AI
npm install
npx prisma generate
npx prisma db push
npm run dev
```

Configure `.env` with `DATABASE_URL`, `NEXTAUTH_SECRET`, and your LLM provider API key before starting the server.

## 👨‍💻 Author
**Md. Samiun Mahmud** — [Portfolio](https://samiunmahmud-vert.vercel.app) · [LinkedIn](https://www.linkedin.com/in/samiun-mahmud)
