# Priyanshu Ranjan Kumar

Software Engineer — Full-Stack, Backend & AI Applications

India | 9113302214 | priyanshuranjank+portfolio@gmail.com | GitHub: github.com/Ranjan-111 | Live: bitfeed.in

---

## SUMMARY

Computer Science undergraduate (Scaler School of Technology + parallel B.Sc. from BITS Pilani) building production-grade full-stack and AI-assisted applications in Python, JavaScript/TypeScript, and React. Authored backend platforms with FastAPI and PostgreSQL, durable background-job architectures, LLM provider abstraction with structured output contracts, and automated testing at scale (870+ passing tests across backend, frontend, and browser journeys). Seeking software engineering, backend, full-stack, and AI engineering internships.

---

## TECHNICAL SKILLS

- **Languages:** Python, JavaScript, TypeScript, Java, SQL, HTML5, CSS3
- **Frontend:** React, Next.js, Vite, React Hooks, React Query, Tailwind CSS, Responsive Web Design
- **Backend:** FastAPI, Node.js, Express.js, REST APIs, Pydantic, JWT Authentication, Socket.io, Background Jobs & Queues
- **Databases:** PostgreSQL, MongoDB, Firebase Firestore, SQLite, SQLAlchemy, Alembic, Schema Design, Query Optimization
- **AI & Automation:** LLM Integration (Gemini, Groq, Ollama), Structured LLM Output, Prompt Versioning, Provider Abstraction, n8n Workflow Automation, AI Agent Orchestration, Telegram Bot API, RAG (learning)
- **Testing & Quality:** Pytest, Vitest, Playwright, Jest, Unit/Integration/E2E Testing, Property-Based Testing, Ruff, Mypy
- **Cloud & DevOps:** Docker, Docker Compose, GitHub Actions, Firebase Hosting, Cloudflare (DNS, CDN, SSL, Workers), MinIO/S3, CI/CD
- **Tools:** Git, GitHub, VS Code, Browser Developer Tools, AI-Assisted Development (Claude Code, Gemini CLI)

---

## PROJECTS

### BOQ V2 — AI-Native Construction Takeoff & BOQ Platform
*Python 3.13, FastAPI, React, TypeScript, PostgreSQL, SQLAlchemy, Shapely, Docker | github.com/Ranjan-111/boq-v2*

- Built a platform that ingests architectural DXF/PDF drawings and generates auditable Bills of Quantities using deterministic geometry processing (Shapely, ezdxf), with AI restricted to advisory classification — never inventing measurements.
- Engineered a 21-table PostgreSQL schema with Alembic migrations, asynchronous access (asyncpg), measurement provenance tracking, versioned computation rules, and state machines blocking approval/export on unverified data.
- Reduced BOQ recomputation latency from 6.07s to 0.29s by eliminating an N+1 query pattern; processed 50k-entity DXF files in ~1s and 100-page PDF extractions in ~0.26s.
- Verified quality with 790 passing Python tests, 79 frontend tests, 2 Playwright browser journeys, 25 golden fixtures, and 37 property-based tests — all green across a 9-job CI pipeline (GitHub Actions, Ruff, Mypy).

### Skriller — AI-Assisted Research & Lead Discovery Platform
*Python, FastAPI, PostgreSQL, RabbitMQ, Next.js, TypeScript, Ollama/Groq, Docker | github.com/Ranjan-111/skriller*

- Developing a research platform that converts natural-language prompts into multi-source discovery jobs, executing them through a durable RabbitMQ-backed queue decoupled from request lifecycles.
- Implemented evidence-backed extraction: LLM observations must retain source quotations with provenance, and collected pages are treated as data — never as instructions to the model.
- Designed workspace-level multi-tenancy with per-tenant limits, retention policies, and bounded model execution (chunk, call, and token caps per extraction stage).
- Tracked engineering honestly via ticket status docs — 61 done, 36 implemented awaiting verification — refusing to label unfinished stages as production-ready.

### AI Social Post Generator — LLM Content Generation Service
*Python 3.12, FastAPI, Pydantic v2, Gemini, Groq, SQLite, HTTPX | github.com/Ranjan-111/ai-social-post-generator*

- Architected a modular content pipeline (SourceDocument → ContentBrief → ContentPlan → Storyboard → ChannelBundle) that transforms articles and URLs into structured, channel-specific social media assets.
- Built an LLMProvider port with configurable provider chains (Gemini, Groq), schema-constrained structured outputs, automatic malformed-response repair, and provider fallback.
- Secured user-submitted URL fetching with DNS-resolution-level SSRF protection and redirect-hop checks; added scoped API-key auth, rate limiting, and idempotency keys.
- Enforced offline-testable determinism via a fake LLM adapter, versioned prompt files with prompt hashes, and content-addressed blob storage; enforced architecture boundaries with Import-linter.

### Bitfeed — AI & Technology News Platform (Live: bitfeed.in)
*JavaScript (ES Modules), Firebase (Firestore, Auth, Hosting), Cloudflare, n8n | github.com/Ranjan-111/bai-news-testing*

- Shipped and operate a live news platform with real-time Firestore subscriptions, role-based access (reader, reporter, author, admin), editorial approval workflows, and user engagement (likes, saves, follows).
- Implemented custom email OTP authentication via Firebase identity linking, Google/Twitter OAuth, browser-side image cropping, bulk JSON article ingestion via n8n webhooks, and Google Apps Script email workflows.
- Configured production infrastructure end-to-end: Firebase Hosting, Cloudflare DNS/proxying/caching, SSL/TLS, custom domain, JSON-LD and Open Graph SEO metadata, and a Cloudflare Worker for dynamic social-sharing previews.
- Automated news collection and drafting with an n8n AI-agent workflow (RSS ingestion → analyst agent → writer agent → Firestore), debugging live failures including RSS timeouts, DNS errors, and model-availability issues.

### Expenso — Full-Stack Personal Finance Platform
*React 19, Vite, Node.js, Express 5, MongoDB, JWT, Gemini, Docker | github.com/Ranjan-111/Expenso*

- Developed a full-stack finance manager with transaction CRUD, filtering, budgets, recurring transactions with scheduled processing, Chart.js analytics dashboards, and CSV export.
- Integrated Gemini-powered receipt OCR: users upload receipts, and the backend extracts structured merchant, date, amount, and category fields.
- Structured the codebase with separated routes/controllers/models/middleware, OpenAPI 3.0 documentation, Jest/Supertest/Vitest tests, and Docker Compose deployment.

### Additional Projects
- **Aether — 3D Motion Landing Page:** Real-time WebGL scene (Three.js) with torus-knot rendering, scroll-driven camera, cursor parallax, and reduced-motion accessibility support — no build system, pinned CDN.
- **KinKeep — Family Care Coordination:** React + Firebase app for shared elderly-care tracking (medications, health logs, document vault) with reusable Firestore hooks and protected routes.
- **SIH 2026 — Mining Reporting Platform:** Built an AI-assisted geological reporting platform concept for CMPDI/Coal India spanning seven subsidiary datasets.

---

## EDUCATION

**Scaler School of Technology** — Bengaluru, India | 2025 – Present
Four-Year Residential Undergraduate Programme in Computer Science & AI | CGPA: 8.6

**BITS Pilani** — B.Sc. in Computer Science (Online) | 2025 – Present | CGPA: 8.7

**Krishna Public School, Patna** — Class XII (PCM), 71% | 2023 – 2025
**St. Karen's Secondary School, Patna** — Class X, 91% (98% in Mathematics) | 2022 – 2023
