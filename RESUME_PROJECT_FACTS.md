# BluePeak Scout – Resume Fact Sheet (verified against the code)

Purpose: a source-of-truth you can paste into any AI/resume tool to tailor bullets per role.
Everything below was read in the code and is implemented in this project.

---

## 0. One-paragraph summary
BluePeak Scout (a.k.a. "BluePeak Compass") is a full-stack competitive-intelligence web app. A FastAPI backend exposes
30+ REST endpoints and uses Claude (through LangChain's ChatAnthropic) to analyze competitors, discover market trends,
write reports, and answer research questions in a chat. Data is stored in Supabase (Postgres). A Next.js 14 / TypeScript /
Tailwind dashboard shows metrics, charts, competitors, trends, chat, reports, and integration settings. Reports export to
PDF, LinkedIn-article HTML, and social images; Slack and SendGrid email notifications are supported. The app is
containerized with Docker and has deployment configs for Railway, Render, Vercel, and GCP.

## 1. Size / scale facts (all real)
- Python: ~5,300 lines across the backend, agents, and scripts. TypeScript/TSX: ~3,500 lines in the frontend.
- 7 FastAPI routers, ~33 business REST endpoints (+ root and 2 health endpoints).
- 4 Claude-powered agents used by the API (competitive intelligence, market trend analyst, synthesis/reporting, chat/research assistant).
- 8 Postgres tables, 10 indexes.
- 7 frontend pages, 6 reusable components, 25 Pydantic models/enums.
- 4 export formats: PDF, LinkedIn-article HTML, social image (4 templates), charts (3 types) + plain-text export.
- 2 notification integrations: Slack, SendGrid email.
- 40 commits; the repo was imported from a hackathon project and extended.

## 2. Implemented features

### 2.1 Backend API (FastAPI, Python 3.11)
- App setup: CORS middleware, versioned prefix `/api/v1`, Swagger/ReDoc docs, global exception handler (hides error
  details unless DEBUG), startup/shutdown logging, environment-based config (pydantic settings pattern), Loguru logger.
- Routers and endpoints:
  - competitors: list (filter by status/industry, limit), get by id, create, update, analyze, analyze-automated, findings.
  - trends: list, create, discover (AI), trajectory prediction (AI), industries.
  - chat: send message, list conversations, get conversation, delete conversation.
  - reports: list, get, create, generate (AI), export (plain text).
  - analytics: metrics, dashboard.
  - integrations: get/update settings, Slack test, email test.
  - social-sharing: preview, PDF export, LinkedIn-article export, social-image export, 3 chart endpoints (sentiment, industry, trends).
- Pydantic v2 request/response models for competitors, trends, findings, reports, chat, integrations, analytics.
- Graceful degradation: Supabase client init failure does not crash the app; DB methods return empty/None and log errors.

### 2.2 Database (Supabase / PostgreSQL)
- `schema.sql`: tables competitors, trends, research_findings, reports, conversations, integration_settings,
  social_mentions, products; 10 indexes (industry, status, created_at, foreign keys).
- Migration scripts: monitoring-score fix; integration-settings RLS fix.
- Async Supabase wrapper class with CRUD for competitors, trends, findings, reports, conversations, integration settings.

### 2.3 AI agents (Claude via LangChain `ChatAnthropic`)
- `BaseAgent` abstract class: shared LLM client (configurable model, max tokens, temperature 0.7), prompt helper,
  error-safe `invoke_llm`, standardized response format.
- Agents wired into API endpoints:
  1. CompetitiveIntelligenceAgent: SWOT, positioning, pricing, threat assessment, monitoring recommendations.
  2. MarketTrendAnalystAgent: emerging/growing/declining trends with confidence scores; trend trajectory prediction.
  3. SynthesisReportingAgent: report writing from data sources.
  4. RAGQueryAssistantAgent: chat answers using the last 3 conversation turns, returning JSON (answer, sources,
     suggested actions, related topics, confidence) with code-fence stripping and parse fallback.
- Automated competitor analysis (`/analyze-automated`): generates 5 questions per competitor (AI features, pricing, content
  strategy, differentiators, sentiment), answers each with the chat agent, saves a finding, builds a formatted report,
  and sends email notification if enabled.
- Email-on-analysis: after `/analyze`, sends HTML email to configured recipients if the user enabled the notification type.

### 2.4 Reports and exports
- ReportGenerator service: PDF via ReportLab, charts via Plotly/matplotlib (sentiment, industry distribution, trend),
  social image via Pillow (1200x627; templates: insight, stat, quote, infographic), LinkedIn article as styled HTML.
- Report generation endpoint supports 4 report types (weekly_digest, full_market, competitor_deep_dive, custom_query),
  focus areas (AI features, pricing, content marketing, product launches), and date range.

### 2.5 Integrations
- Slack: webhook-based notifier + test endpoint.
- SendGrid: HTML email notifier + test endpoint; recipients and notification types stored per user in `integration_settings`.

### 2.6 Analytics
- Metrics endpoint computes: total competitors, active trends (emerging/growing), findings in last 7 days, reports
  generated, sentiment breakdown (positive/neutral/negative), top-5 industries. Computed in Python after fetching rows.

### 2.7 Frontend (Next.js 14, React 18, TypeScript, Tailwind CSS)
- Pages: dashboard (Area, Pie, Bar charts via Recharts), competitors (list/add/analyze modal, pie chart), trends, AI chat,
  reports (generate and export buttons), integrations (Slack/email settings), login.
- Components: MetricsCard, CompetitorCard, TrendCard, Sidebar, AnalysisModal, AuthLayout.
- Login page with route protection and redirects (client-side session).

### 2.8 DevOps / tooling
- Dockerfiles (root, backend, frontend), docker-compose (backend and frontend services).
- Deployment configs/guides: Railway (toml, nixpacks, guide), Render (render.yaml), Vercel (vercel.json), GCP (yaml, deploy.sh).
- Git history shows real deployment troubleshooting commits (Dockerfile switch for Railway, Render config, Next.js
  tsconfig baseUrl build fix, email-validator dependency fix).
- Scripts: start.sh (one-command setup + run, 420 lines), stop.sh, quick_test.sh, sample/dummy data generators
  (competitors, trends, findings).
- Docs: README, API documentation, setup guide, quick start, AI testing guide, deployment guides, project summary.

## 3. Tech keywords you can legitimately list (from this project)
Python, FastAPI, Pydantic, Uvicorn, LangChain (langchain-anthropic), Claude API / Anthropic, prompt engineering,
structured LLM output (JSON), Supabase, PostgreSQL, SQL schema design and indexing, REST API design, TypeScript,
React 18, Next.js 14 (App Router), Tailwind CSS, Recharts, Axios, Docker, docker-compose, Slack webhooks, SendGrid,
ReportLab, Plotly, Pillow, Loguru, Git, bash scripting, deployment configuration (Railway, Render, Vercel, GCP).

## 4. Role tailoring guide
- Backend / Python SWE: emphasize 2.1, 2.2, 2.6, the endpoint count, Pydantic validation, error handling, schema + indexes, async code.
- Full-stack SWE: emphasize ownership across 2.1 + 2.2 + 2.7 + 2.8, dashboard pages, Recharts, API integration.
- AI / LLM engineer (junior): emphasize 2.3 (BaseAgent abstraction, structured JSON prompts, parse fallbacks, automated
  multi-question workflow).
- Frontend SWE: emphasize 2.7 (7 pages, component library, charts, state handling) and consuming the API.
- DevOps / platform-leaning: emphasize 2.8 (Docker, compose, multi-platform deploy configs, start script). Claim only platforms you really deployed to.

## 5. Resume bullet bank (all true)
1. Built a full-stack competitive-intelligence platform with a FastAPI backend and a Next.js 14 (TypeScript, Tailwind) dashboard of 7 pages, using Claude-powered agents (LangChain) for competitor analysis, trend discovery, report synthesis, and a conversational research assistant.
2. Designed 30+ REST endpoints across 7 FastAPI routers with Pydantic validation, centralized logging, and a global error handler.
3. Modeled an 8-table Supabase (PostgreSQL) schema with 10 indexes and wrote async data-access methods for competitors, trends, findings, reports, conversations, and integration settings.
4. Engineered a one-click automated analysis workflow that generates 5 research questions per competitor, answers them with Claude, persists a finding, produces a report, and emails the result.
5. Built an analytics endpoint aggregating weekly findings, sentiment breakdown, active trends, and top industries to power dashboard charts.
6. Designed structured-output prompts (JSON answer, sources, suggested actions, confidence) with fence-stripping and fallback parsing for resilient LLM responses.
7. Implemented multi-format report export: PDF (ReportLab), LinkedIn-ready article HTML, and 1200x627 social images with 4 templates, plus sentiment/industry/trend charts.
8. Integrated Slack webhooks and SendGrid email with per-user, event-type notification settings and test endpoints.
9. Built reusable React components and Recharts visualizations (area, pie, bar) for the metrics dashboard and competitor views.
10. Containerized the stack with Docker/docker-compose, wrote a one-command start script, and prepared deployment configs for Railway, Render, Vercel, and GCP, resolving real build/deploy issues.

## 6. Interview talking points
- Architecture: agents are prompt-driven classes on a shared base, called by API endpoints.
- Agents are prompt-driven classes on a shared base, called by API endpoints; chat answers use the last few conversation turns as context.
