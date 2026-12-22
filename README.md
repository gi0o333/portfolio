# Giorgi Baghaturia — Selected Projects

Seven projects I designed and built in 2025–2026: e-commerce, payments, AI tooling, developer tools and a training platform.
Each one has its own page with every feature, how it works, and an honest status next to it.

All source code is private and is not published here. I am happy to walk through any project in a live screen-share: architecture, key decisions, tests, and what went wrong.

| Project | What it is | Stage | Details |
|---|---|---|---|
| **3D Lab** | Online shop, 3D print service and photo-to-3D AI pipeline | In production | [Read](projects/3d-lab.md) |
| **EuroIndustry** | Pool manufacturer's site with a CMS and AI pool visualization | In production | [Read](projects/euroindustry.md) |
| **Euromaster** | Industrial equipment catalogue, company site and CMS | In production | [Read](projects/euromaster.md) |
| **Shadow Gamma** | Multi-tenant payment orchestration for Georgian banks | Working, in my own use | [Read](projects/shadow-gamma.md) |
| **Benevolent Symbiosis** | Code-intelligence dashboard, security scanner and AI-agent workbench | Working, in my own use | [Read](projects/benevolent-symbiosis.md) |
| **Shadow's Tears** | Shared memory of the mistakes AI coding agents make | Working, in my own use | [Read](projects/shadows-tears.md) |
| **Shadow Garden** | Adaptive cybersecurity training platform with an AI mentor | Working, in my own use | [Read](projects/shadow-garden.md) |

**In production** means the site is live and serving the business. **Working, in my own use** means the system runs and I use it, but it is not yet sold to customers. Inside each page, every feature carries its own status, including what is unfinished or not switched on yet.

---

## 3D Lab
**Live:** [shop.3d-lab.ge](https://shop.3d-lab.ge)

- Bilingual shop with about 350 products, a two-way link to the company's inventory system, CMS, SEO automation and built-in monitoring.
- A photo becomes a printable 3D model: moderation, object detection, style previews, 3D generation, mesh repair, slicing and an instant print quote. Built, with public launch pending.
- 58 releases in 11 weeks, about 10,000 unit and 790 integration tests.

**Stack:** Next.js 15, React 19, TypeScript, PostgreSQL, Python/FastAPI, Hunyuan3D, SAM 2, Gemini, Claude · **[Full description](projects/3d-lab.md)**

## EuroIndustry
**Live:** [euroindustry.ge](https://euroindustry.ge)

- Three-language site with a pool, spa and reservoir catalogue, inline editing, lead management, a customer chatbot and an AI assistant for admins.
- AI pool visualization: from a photo of the customer's yard, code computes the pool's position and perspective, an image model renders it, and a second model picks the most believable result. Finished and working for admins; visitors see "Coming soon" until the public launch.

**Stack:** Next.js, TypeScript, PostgreSQL, Prisma, Gemini image models, Claude · **[Full description](projects/euroindustry.md)**

## Euromaster
**Live:** [euromaster.ge](https://www.euromaster.ge)

- Replaced an old WordPress shop: about 560 products, company and academy pages, and a CMS where every text, image and list can be edited on the page itself.
- Bank card payments and an AI chatbot are built and wait on production credentials.
- About 3,800 automated tests, with snapshot checks of the public pages on every change.

**Stack:** Next.js 16, React 19, TypeScript, PostgreSQL, Prisma · **[Full description](projects/euromaster.md)**

## Shadow Gamma
- One API, one signed-webhook format and one dashboard in front of Bank of Georgia, TBC and UniPay. Each merchant keeps its own bank account, and the platform never holds money or card data.
- Row-level tenant isolation, envelope encryption, idempotent requests, reconciliation of lost callbacks and a tamper-evident audit log.
- Verified with a real Bank of Georgia payment and full refund (August 2026). The other providers are tested against recorded responses only.

**Stack:** Next.js 16, TypeScript, PostgreSQL row-level security, Prisma · **[Full description](projects/shadow-gamma.md)**

## Benevolent Symbiosis
- Scans any codebase with 24 scanners and explains its health, security, architecture, history and technical debt, each claim backed by evidence from the code. A scanner that fails is reported as "not measured", never as "clean".
- 38 MCP tools give the same data to Claude Code and other coding agents, and the dashboard can host real Claude Code sessions.
- A 90-agent pipeline that turns an idea into software. Partial: its furthest run built 15 of 18 planned increments.

**Stack:** Python, FastAPI, tree-sitter, LangGraph, MCP · **[Full description](projects/benevolent-symbiosis.md)**

## Shadow's Tears
- When an AI coding agent finds a non-obvious cause, the finding becomes a typed, masked record that other agents can look up offline the moment the same failure appears.
- Records carry no commands and almost no free text, so the shared memory can neither leak private data easily nor give instructions to the agent reading it.
- Includes a pre-registered benchmark whose negative result is published in full.

**Stack:** Next.js 16, TypeScript, PostgreSQL, zero-dependency Node.js CLI · **[Full description](projects/shadows-tears.md)**

## Shadow Garden
- Realistic attack and defence labs in isolated environments, opened in the browser and graded automatically.
- A learning engine (Bayesian Knowledge Tracing, Knowledge Space Theory, spaced repetition) estimates what each learner knows and chooses what to practise next, and an AI mentor explains without giving away the answer.

**Stack:** FastAPI, Next.js, PostgreSQL with pgvector, Redis, Docker · **[Full description](projects/shadow-garden.md)**

---

© 2026 Giorgi Baghaturia. All rights reserved. The descriptions in this repository may not be copied or reused without permission. No source code is included.
