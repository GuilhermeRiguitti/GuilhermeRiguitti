<h1 align="center">Hi there! I'm Guilherme Riguiti</h1>

<p align="center">
  Full Stack Engineer & AI Engineer • Node.js · TypeScript · NestJS · Next.js
</p>

---

## About Me

- Full Stack Engineer with 4 years of experience, focused on the TypeScript ecosystem (NestJS, Next.js, Prisma) and also working with PHP/Laravel
- Building scalable systems with Clean Architecture, DDD, SOLID and CQRS — multi-tenant SaaS, payment integrations and third-party APIs
- At HPMAIS Digital I build and maintain a ticketing platform serving dozens of cities in Brazil, integrating multiple box-office APIs into a single checkout flow
- Working on **AI engineering for software development**: AI agents, MCP servers, skills and agentic workflows that take a task from intake to pull request, with humans approving the key decisions

---

## AI Engineering

- **Agentic dev workflows** — commands that drive a task from the company intranet to a pull request, choosing a route by risk (direct, plan, design + plan, full) with human approval gates
- **Specialized agents** — triage/routing, implementation, verification and layout agents, each with a scoped role and permissions, orchestrated by a main session
- **MCP (Model Context Protocol)** — agents connected to the company intranet to read and update tasks, checklists, attachments, dependencies and reviews
- **Reusable skills** — task intake, project kickoff (from client material to registered tasks), layout design and AI image generation
- **Context engineering** — `CLAUDE.md`, ADRs and docs as a single source of truth for agents, plus AI-assisted code review

---

## Featured Projects

### [ImobiPrime](https://github.com/GuilhermeRiguitti/imobiprime) · [demo](https://centralimoveis.imobiprime.com.br/)
Study project: multi-tenant SaaS for real estate agencies, deployed as a demo environment. Public site per tenant with custom domains (Vercel Domains API), admin panel with RBAC and Stripe subscription billing with idempotent webhook provisioning. pnpm/Turborepo monorepo — NestJS + Prisma + PostgreSQL (Supabase) API in Docker on Railway, Next.js admin & site on Vercel, Cloudflare R2, Resend, GitHub Actions CI/CD with e2e tenant-isolation tests. LGPD-ready (data subject requests, retention, anonymization).
**In progress:** an MCP server so each agency can operate its admin panel straight from its own AI chat.

### [Atlas ERP](https://github.com/GuilhermeRiguitti/atlas-erp)
Multi-tenant fiscal mini-ERP monorepo (NestJS, Next.js, Prisma, MySQL, Docker) with NFS-e issuance through an extensible fiscal adapter.

### [PokeDex Battle](https://github.com/GuilhermeRiguitti/poke-dex) · [live](https://poke-dex-rgt.vercel.app)
Personal project since 2022 that grew from a paginated Pokédex into a multiplayer duel game: CQS, domain isolated from infrastructure, Next.js Server Components, simultaneous turns resolved with conditional writes and synced via Supabase Realtime — 100% serverless on Vercel.

---

## Tech Stack

### Languages
![JavaScript](https://img.shields.io/badge/-JavaScript-000?style=for-the-badge&logo=javascript)
![TypeScript](https://img.shields.io/badge/-TypeScript-000?style=for-the-badge&logo=typescript)
![PHP](https://img.shields.io/badge/-PHP-000?style=for-the-badge&logo=php)
![Lua](https://img.shields.io/badge/-Lua-000?style=for-the-badge&logo=lua)

### Frontend
![React](https://img.shields.io/badge/-React-000?style=for-the-badge&logo=react)
![React Native](https://img.shields.io/badge/-React%20Native-000?style=for-the-badge&logo=react)
![Expo](https://img.shields.io/badge/-Expo-000?style=for-the-badge&logo=expo)
![Next.js](https://img.shields.io/badge/-Next.js-000?style=for-the-badge&logo=next.js)
![Vite](https://img.shields.io/badge/-Vite-000?style=for-the-badge&logo=vite)
![TailwindCSS](https://img.shields.io/badge/-TailwindCSS-000?style=for-the-badge&logo=tailwind-css)

### Backend & Database
![Node.js](https://img.shields.io/badge/-Node.js-000?style=for-the-badge&logo=node.js)
![NestJS](https://img.shields.io/badge/-NestJS-000?style=for-the-badge&logo=nestjs)
![Prisma](https://img.shields.io/badge/-Prisma-000?style=for-the-badge&logo=prisma)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-000?style=for-the-badge&logo=postgresql)
![Supabase](https://img.shields.io/badge/-Supabase-000?style=for-the-badge&logo=supabase)
![MongoDB](https://img.shields.io/badge/-MongoDB-000?style=for-the-badge&logo=mongodb)
![Redis](https://img.shields.io/badge/-Redis-000?style=for-the-badge&logo=redis)
![BullMQ](https://img.shields.io/badge/-BullMQ-000?style=for-the-badge&logo=bull)
![MySQL](https://img.shields.io/badge/-MySQL-000?style=for-the-badge&logo=mysql)
![Laravel](https://img.shields.io/badge/-Laravel-000?style=for-the-badge&logo=laravel)
![WordPress](https://img.shields.io/badge/-WordPress-000?style=for-the-badge&logo=wordpress)

### AI
![Claude Code](https://img.shields.io/badge/-Claude%20Code-000?style=for-the-badge&logo=claude)
![MCP](https://img.shields.io/badge/-MCP-000?style=for-the-badge&logo=modelcontextprotocol)
![AI Agents](https://img.shields.io/badge/-AI%20Agents-000?style=for-the-badge&logo=anthropic)

### Tools & Cloud
![Docker](https://img.shields.io/badge/-Docker-000?style=for-the-badge&logo=docker)
![Git](https://img.shields.io/badge/-Git-000?style=for-the-badge&logo=git)
![GitHub Actions](https://img.shields.io/badge/-GitHub%20Actions-000?style=for-the-badge&logo=githubactions)
![Vercel](https://img.shields.io/badge/-Vercel-000?style=for-the-badge&logo=vercel)
![Railway](https://img.shields.io/badge/-Railway-000?style=for-the-badge&logo=railway)
![Cloudflare](https://img.shields.io/badge/-Cloudflare%20R2-000?style=for-the-badge&logo=cloudflare)
![Stripe](https://img.shields.io/badge/-Stripe-000?style=for-the-badge&logo=stripe)
![Oracle](https://img.shields.io/badge/-Oracle-000?style=for-the-badge&logo=oracle)
![Azure](https://img.shields.io/badge/-Azure-000?style=for-the-badge&logo=microsoft-azure)

---

## Architecture & Integrations

### Scalable Systems
- Clean Architecture & Domain-Driven Design (DDD)
- Multi-tenant SaaS with tenant isolation tested end to end
- Async job processing and caching with BullMQ & Redis
- RESTful API design with OpenAPI-generated client types
- CI/CD with GitHub Actions, Docker images and serverless deploys

### Systems Integration
- Payment gateway integrations (Stripe, Pix, PagSeguro, Mercado Pago)
- Webhook implementation (publishing & receiving, idempotent processing)
- Third-party API integrations and external service orchestration
- Building platforms that expose APIs — and MCP servers — for external systems and AI agents to consume

---

## 🌎 Connect With Me

<p align="left">
  <a href="https://br.linkedin.com/in/guilherme-riguiti-5434b3222">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>

  <a href="mailto:guilhermeriguitti1997@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>
