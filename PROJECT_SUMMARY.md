# Trivium — Project Summary, Roles & Tech Stack

**Live:** [trivium-dun.vercel.app](https://trivium-dun.vercel.app) · **API:** [trivium-api.onrender.com](https://trivium-api.onrender.com/health)
**Tagline:** *Vibe code without getting dumber.*

---

## 1. Project Summary

Trivium is a full-stack **learning layer for AI-assisted coding**. AI coding tools optimise for shipping
speed, and developers who rely on them often can't explain or rebuild what they shipped. Trivium turns
coding activity (AI agent chats, imported ChatGPT/Claude conversations, design decisions, bug fixes)
into lasting personal knowledge, using methods from learning science.

**How it works:**
1. **Capture:** users code with Trivium's built-in AI agent, or import chats from ChatGPT/Claude in one
   click with the **Trivium Companion** browser extension.
2. **Extract:** an LLM-backed extraction engine breaks conversations into tagged *knowledge units*
   (concept, decision, bug-fix, pattern), each with a topic, a difficulty and a source-fidelity tag.
3. **Learn:** a rule-based **Format Selection Engine** picks the best artifact type (open-recall Q&A,
   flashcards, Mermaid diagrams, concept maps, MCQs, self-explanation prompts) and logs every decision.
4. **Review:** **SM-2 spaced repetition** with interleaving across projects and a deliberate 12-hour
   "diffuse-mode" delay before the first review. An LLM grades typed recall answers against a
   reference answer, and the user can confirm or override the grade.
5. **Profile & Improve:** an evidence-based **Knowledge Profile** (`skill.md` style) is recalculated
   only from review performance, never from self-reporting. Language and Prompting skill reports,
   knowledge-gap detection and curated credible-source recommendations (MIT OCW, CS50, OWASP, official
   docs and others) round it out.
6. **Metrics:** three layers. Engagement events, retention curves (day 1/7/30/90 accuracy) and an
   independence metric (the share of messages written with AI help, computed from per-message authorship).

**Learning-science guarantees enforced in code and covered by tests:** testing effect (Reveal stays
locked until the user writes an attempt), spacing, interleaving, desirable difficulty, no illusion of
competence (only graded recall changes mastery), evidence over self-report, and an audit trail for
format decisions.

**Scale:** about 10.8k lines of Python/TypeScript/JS, 15 database tables, 4 Alembic migrations,
68 backend tests (functional and security), plus Playwright browser end-to-end checks and extension tests.

---

## 2. Roles & Responsibilities

**Role:** Solo Full-Stack Engineer / Product Owner (designed, built, tested and deployed end-to-end)

- **Product & documentation:** wrote the PRD, the full technical design document and the developer
  implementation plan. Turned learning-science principles into product rules that can be enforced in code.
- **Backend architecture:** designed and built a modular FastAPI service (`core / models / schemas /
  services / api`) with 9 route groups: auth, projects, sessions, agent, learn, reviews, profile,
  metrics and skills.
- **Data modelling:** designed a 15-table relational schema with SQLAlchemy 2 and Alembic migrations,
  plus portable column types so one codebase runs on SQLite (dev/tests) and PostgreSQL (production).
- **AI/LLM integration:** built a provider abstraction (mock, OpenAI, Groq, Anthropic, Sarvam) with
  JSON-mode prompting, plus 429 rate-limit handling with exponential backoff and `Retry-After` support
  that falls back to a clean 503 error. Added **BYOK** (bring your own key), with user API keys
  encrypted at rest using Fernet. Built a deterministic offline mock provider so the whole product
  works without an API key.
- **Core algorithms:** SM-2 adaptive scheduling, round-robin interleaving across projects, the
  rule-based format selection engine, AI-assisted recall grading with user override (both grades
  stored for calibration), and programmatic language/prompting metrics.
- **Security:** JWT access tokens with refresh-token rotation, bcrypt password hashing, rate limiting
  (slowapi), CORS lock-down, security headers, per-user data isolation, and a security test suite.
- **Frontend:** built a React 19 + TypeScript SPA with 14 pages (dashboard, agent chat, session
  import, learn, review, profile, metrics, improve, settings and more). Wrote a typed API client with
  single-flight token refresh, a recall-flow ArtifactPlayer, and Markdown and sanitised Mermaid rendering.
- **Browser extension:** built a Manifest V3 extension for Chrome, Edge and Brave that reads
  ChatGPT/Claude conversations through each platform's own API using the user's logged-in session,
  keeps per-message authorship, and sends the chat to Trivium tagged with `wrapped` fidelity. Wrote
  the packaging script and the public install flow.
- **Testing & QA:** 68 pytest tests, Playwright end-to-end flows (signup → import → extract → learn →
  review → profile, with simulated time passing), extractor unit tests and a production smoke check.
- **DevOps & deployment:** Infrastructure-as-code with `render.yaml` (API, managed Postgres, migrations
  on boot, generated secrets) and Vercel hosting for the SPA (rewrites, security headers, asset caching).

---

## 3. Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.12, FastAPI, Uvicorn, SQLAlchemy 2, Alembic, Pydantic v2 / pydantic-settings, httpx |
| **Auth & Security** | PyJWT (access and refresh tokens), bcrypt, slowapi rate limiting, `cryptography` (Fernet), CORS, security headers |
| **Database** | PostgreSQL (production), SQLite (local/test), psycopg2 |
| **AI / LLM** | Provider abstraction for OpenAI, Anthropic Claude, Groq, Sarvam and an offline mock. BYOK, JSON-mode prompting, retry/backoff |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS 4, React Router 7, Mermaid, react-markdown + remark-gfm |
| **Browser Extension** | Chrome Manifest V3 (service worker, popup, `chrome.storage`), vanilla JS |
| **Testing** | pytest, Playwright (browser E2E), Node test runner |
| **DevOps / Hosting** | Render (API + Postgres via `render.yaml` blueprint), Vercel (SPA), GitHub Releases (extension distribution), PowerShell packaging |
| **Concepts** | Spaced repetition (SM-2), interleaving, retrieval practice, REST API design, Infrastructure-as-Code |

---

## 4. Resume-Ready Bullets

- Built **Trivium**, a full-stack learning platform that turns AI coding conversations into
  spaced-repetition learning material. Stack: **FastAPI, PostgreSQL, React 19/TypeScript**, deployed on
  **Render + Vercel**.
- Built a **multi-provider LLM layer** (OpenAI, Anthropic, Groq, Sarvam) with BYOK, Fernet-encrypted
  key storage and rate-limit-aware retry/backoff, plus an offline mock provider so the app runs with
  no API key.
- Implemented the **SM-2 spaced-repetition** scheduler with cross-project interleaving and
  **AI-assisted recall grading** with user override. The knowledge profile is computed only from
  review evidence.
- Shipped a **Manifest V3 browser extension** that imports ChatGPT/Claude conversations in one click,
  keeping per-message authorship for AI-independence metrics.
- Secured the app with JWT refresh-token rotation, bcrypt and rate limiting. Covered it with
  **68 backend tests** and **Playwright E2E** flows, including simulated passage of time for review
  scheduling.
