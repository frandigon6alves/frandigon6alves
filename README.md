# Franciellen Gonçalves

**Full Stack & AI Engineer · Barcelona**

I build web and mobile products end to end, from the database to the pixels. I treat LLMs like any other dependency: they get a contract, guard rails and tests. TypeScript, React / Next.js and Node.js every day; PHP and Python when the product needs them. I work in English, Spanish and Portuguese.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-franciellen--goncalves-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/franciellen-goncalves)
[![Email](https://img.shields.io/badge/Email-franciellen__gc%40hotmail.com-0078D4?logo=microsoftoutlook&logoColor=white)](mailto:franciellen_gc@hotmail.com)
![Location](https://img.shields.io/badge/Barcelona-Spain-555?logo=googlemaps&logoColor=white)

## Featured: [Heremita](https://github.com/frandigon6alves/heremita) · [live demo](https://heremita.vercel.app/en)

A mobile-first trip planner: places on a map, a day-by-day itinerary, routes and public trips. It is a solo project built to production standards.

- **AI that cannot invent places.** Claude suggests places for a request in plain words. The API keeps a suggestion only when the geocoder finds a real place with that name near the trip. Structured output, a refusal fallback, a daily cost cap, and an **eval suite**: a golden set, deterministic scores and an LLM judge, with cost and latency per run.
- **MCP server.** Claude Desktop or Claude Code can search public trips and plan yours through the same typed API.
- **Contract first.** zod schemas shared by the NestJS API and the Next.js app, with a generated OpenAPI document. Authorisation is tested as a matrix over every endpoint.
- **Shipped like a product.** About 1,600 tests (unit, integration on real PostgreSQL, Playwright on mobile and desktop with axe), a performance budget per route, a nonce-based CSP, and deploys gated on CI. A written spec holds the invariants and a bug log with root causes.

`Next.js 16` `React 19` `NestJS` `Prisma` `PostgreSQL` `MapLibre` `Claude API` `MCP` `Playwright` `Vitest`

## Other projects

| Project | What it shows | Stack |
| --- | --- | --- |
| [metal-oracle](https://github.com/frandigon6alves/metal-oracle) | Agent that answers questions about metal bands and concerts from MusicBrainz and setlist.fm, with every tool call shown live. Grounding is checked in code, evals are graded by code and caught the model inventing facts, and the same tools run as an MCP server. Free to run on a local model | Next.js, TypeScript, Ollama, MCP, Playwright, Lighthouse CI |
| [python-academy](https://github.com/frandigon6alves/python-academy) · [demo](https://python-academy-omega.vercel.app/en) | Gamified, bilingual academy: courses, quizzes, exams, certificates, XP and quests | Next.js, TanStack Query, FastAPI, SQLAlchemy, PostgreSQL |
| [encore](https://github.com/frandigon6alves/encore) | Album diary on an event-driven backend: REST + GraphQL API, gRPC recommender, RabbitMQ worker fed by a transactional outbox (retries, DLQ, idempotent consumer), one trace across HTTP, queue and worker | C# / .NET 10, PostgreSQL (EF Core, Dapper), RabbitMQ, Redis, OpenTelemetry, React |
| **Vocal Trainer** _(in progress, private)_ | Voice training app with real-time pitch detection (YIN), offline-first, cloud sync with conflict detection | React Native, Expo, SQLite, Node.js (Hono) |
| [split-the-bill](https://github.com/frandigon6alves/split-the-bill) · [demo](https://frandigon6alves.github.io/split-the-bill/) | Group expense splitter with a minimal-settlements algorithm | React 19, TypeScript, Vite, Vitest |
| [bookmarks-api](https://github.com/frandigon6alves/bookmarks-api) | REST API with RFC 9457 errors translated per `Accept-Language` | PHP 8.4, Slim, PHPUnit, PHPStan max |
| [newsletter-builder](https://github.com/frandigon6alves/newsletter-builder) | Markdown to localized, email-safe HTML newsletters | Node.js, TypeScript |
| [expense-insights](https://github.com/frandigon6alves/expense-insights) | CLI that categorizes bank CSVs and reports monthly spending | Python, pytest, mypy |

## How I work

- **Spec, then code.** Contracts and invariants are written down first, each guarded by a test. Shortcuts are marked in the code with their limit and the trigger to revisit them.
- **AI in production is engineering.** I ground model output in real data, measure it with evals before and after a change, and cap its cost.
- **AI agents in my own workflow.** Claude Code runs the repetitive parts (scaffolding, tests, migrations, reviews) against my own pack of engineering skills. The decisions and the final review stay with me.

## Experience

**Danelfin** · Frontend Web Developer · Feb 2025 – present. AI-powered investment analytics in 8 languages.
- Led the migration to the Next.js App Router and a modular DDD architecture, and wrote the team's engineering guidelines. Improved Core Web Vitals, and added Cloudflare edge caching during the move to AWS Fargate.
- Product owner and engineer of a free education platform: roadmap, courses, exams, certificates and gamification.
- React Native / Expo mobile features (charts, portfolios, Apple Pay and Google Pay), Stripe web subscriptions, PHP / Symfony backoffice, and Python and Node.js workers.

**MedBioInformatics Solutions** · Frontend Developer · May 2023 – Feb 2025. Led the rebrand and redesign of the web app with Next.js, Redux and Testing Library; worked on AWS CloudFront and Cognito, and on CI/CD.

## Stack

**Frontend & mobile:** TypeScript, React, Next.js, React Native, Expo, TanStack Query, Zustand, Tailwind CSS
**Backend & data:** Node.js (NestJS, Hono), PHP (Symfony, Slim), Python (FastAPI), PostgreSQL, MySQL, Prisma, REST, OpenAPI
**AI:** Claude API (structured outputs, refusal fallbacks), MCP servers, grounding model output in real data, LLM evals and judges, Claude Code agents
**Quality & delivery:** Vitest, Jest, Testing Library, Playwright, PHPUnit, pytest, GitHub Actions, Docker, AWS, Cloudflare, Vercel, Sentry
