# Hi, I'm Victor Sestrem 👋

**Head of Technology & AI · Former CTO · Hands-on AI Engineer (LLM agents, RAG, evals)** · São Paulo, Brazil (UTC−3)

I build LLM products and the systems around them: **the CRM and a guarded WhatsApp AI sales agent that I took to production in October 2026 and, in my own projects, a RAG golden set with ablations, scripted-customer evals, tool calling and real-time voice**, on OpenAI, Anthropic, Google and local models. I ship the full stack in **TypeScript and Python** (React/Next.js, Node.js/NestJS, FastAPI, PostgreSQL), and as CTO I led a 12-person development, IT and infrastructure team, so I care about architecture, security and delivery as much as the code.

Most of my work is proprietary, so the code stays private. The repositories below are **case studies** covering the problem, what I built, the architecture and my role.

## Featured case studies

### AI & agents

| Project | What it is | Stack |
|---|---|---|
| [WhatsApp AI Sales Agent](https://github.com/victorsestrem/whatsapp-ai-sales-agent) | Proprietary events CRM and its guarded LLM sales agent on WhatsApp (router, drafter and reviewer, approved facts, spend cap, agent evals) *(went live in October 2026)* | NestJS · Next.js · OpenAI · Anthropic |
| [AI Engineering Operating System](https://github.com/victorsestrem/ai-engineering-operating-system) | How I run many AI coding agents in parallel: coordinator sessions, task briefs, skills per task type, an independent reviewer agent and fail-closed hooks | Claude Code · Cursor · Bash · Next.js |
| [Agent Ops Kit](https://github.com/victorsestrem/agent-ops-kit) | The reusable kit behind it: role-specific subagents, 78 skills, 19 fail-closed hooks with 31 test files, a load gatekeeper for parallel agents and a measured token budget (rules cut from 22.6k to 8.5k tokens) | Claude Code · Bash · Python · PostgreSQL |
| [Voice English Tutor](https://github.com/victorsestrem/voice-english-tutor) | Spoken English practice in the browser with real-time interruption, a model fallback chain ending in a local LLM, lessons, pronunciation scoring and spaced review *(personal project)* | Python · Pipecat · Whisper · Kokoro · Ollama |
| [AI Customer Service Agent Platform](https://github.com/victorsestrem/ai-customer-service-agent-platform) | Customer service agent for small businesses that answers only with cited facts, books appointments and hands off to a human; graph agent, hybrid RAG, own MCP server and evals *(in development)* | Python · LangGraph · MCP · LiteLLM · PostgreSQL |
| [Private AI Assistant with RAG](https://github.com/victorsestrem/private-ai-assistant-rag) | On-premise assistant with local embeddings, semantic search and model routing *(in use by the client's team)* | NestJS · Next.js · Transformers.js · Ollama · Gemini |
| [AI-native Insurance Brokerage Platform](https://github.com/victorsestrem/insurance-brokerage-management-system) | Six AI features that read client emails, insurer PDFs and WhatsApp and return verified, cited data: AI inbox, document reader and proposal comparer, claims triage, WhatsApp copilot, client brief and an AI-resolution dashboard, on a model-agnostic AI layer. Built on a self-hosted platform for policies, renewals, claims, commissions and an HR portal *(in development, demo)* | Next.js · Drizzle · PostgreSQL · LLM |
| [Car Rental System with AI Customer Service](https://github.com/victorsestrem/car-rental-management-ai) | Rental management with official WhatsApp API inbox and an AI agent that answers customers *(in development, live demo)* | Next.js · Drizzle · PostgreSQL · WhatsApp API |
| [AI Guest Concierge on a Tablet](https://github.com/victorsestrem/ai-guest-concierge-tablet) | iPad assistant for venue guests: grounded answers, room control, concierge calls *(in development)* | Next.js · React · Home Assistant · LLM |
| [Meeting Transcription](https://github.com/victorsestrem/meeting-transcription) | Self-hosted Google Meet recording that becomes Word minutes with speaker names, at zero monthly cost *(in use by the client's team)* | Python · FastAPI · Whisper · pyannote |
| [Smart TV Book Streaming](https://github.com/victorsestrem/smart-tv-book-streaming) | A "Netflix for books" for Smart TV browsers, driven only by the remote control, with AI narration *(demo)* | React · TypeScript · Vite · Cloudflare Pages |

### How I build: quality, security & delivery

| Project | What it is | Stack |
|---|---|---|
| [AI-Assisted QA & Security Pipeline](https://github.com/victorsestrem/ai-assisted-qa-security-pipeline) | One command runs security, dependency, browser and performance checks and writes one report per project; every finding keeps a stable ID and is retested next round | Claude Code · Semgrep · OWASP ZAP · OSV-Scanner · Playwright · k6 |
| [AI-Assisted Build Method](https://github.com/victorsestrem/ai-assisted-build-method) | Building with AI agents without losing control: testable criteria first, a separate auditor, a deployment log, rollback and tested backups | Claude Code · Cursor · Docker · GitHub Actions |
| [AI Improvement Inbox](https://github.com/victorsestrem/ai-improvement-inbox) | An AI engine proposes improvements into one inbox per repository; nothing ships until a human approves | Claude Code skills · Markdown |
| [Remote Viewer](https://github.com/victorsestrem/remote-viewer) | Audited self-hosted remote access built on open-source RustDesk: fail-closed connections, retested findings *(in production for my own use)* | Rust · Flutter · Laravel · Docker |

### Products & systems

| Project | What it is | Stack |
|---|---|---|
| [Events CRM with AI Sales Agent](https://github.com/victorsestrem/events-crm-ai-platform) | Proprietary CRM for an events company: omnichannel WhatsApp inbox, sales pipeline, lead scoring and the sales agent *(in production)* | NestJS · Next.js · PostgreSQL · Redis |
| [Contract Generation System](https://github.com/victorsestrem/contract-generation-system) | Generates legal contracts from the lawyer's Word templates, Word + PDF | NestJS · Next.js · docxtemplater · Gotenberg |
| [Law Firm Management System](https://github.com/victorsestrem/law-firm-management-system) | Self-hosted practice management for small Brazilian law firms: clients, cases, court notices, deadlines, fees and Word documents on the firm's own server *(ready for first installation)* | Next.js 16 · Drizzle · PostgreSQL · Better Auth |
| [Real Estate Auction Search](https://github.com/victorsestrem/real-estate-auction-search) | São Paulo real estate auctions from banks, auctioneers and court gazettes in one database: 25 polite collectors, total-cost rules, lawsuit stages, map and alerts *(demo)* | Next.js · PostgreSQL/PostGIS · BullMQ · TypeScript |
| [Dental Clinic Management System](https://github.com/victorsestrem/dental-clinic-management-system) | Scheduling, patients, professionals and finance for dental clinics *(in development)* | Next.js · Drizzle · PostgreSQL · Better Auth |
| [Private Chauffeur Booking Platform](https://github.com/victorsestrem/private-chauffeur-booking-platform) | Requests, quotes, rides, driver portal and online booking for a chauffeur company in Paris *(in staging)* | Next.js · Prisma · PostgreSQL · Docker |
| [HVAC ERP](https://github.com/victorsestrem/hvac-erp-saas) | Sales, maintenance plans, finance, HR, inventory, client portal *(in production)* | Next.js · Prisma · BullMQ |
| [Mental Health Assessment SaaS](https://github.com/victorsestrem/mental-health-assessment-saas) | Multi-tenant SaaS for mental health assessments | React · Express · Drizzle |
| [PDF Catalog Generator](https://github.com/victorsestrem/pdf-catalog-generator) | Django system that syncs a B2B distributor's products from its ERP and renders branded PDF catalogs; outage diagnosis, security review and ERP migration package *(pilot)* | Python · Django · xhtml2pdf · SQLite |
| [IT Asset Management & Help Desk](https://github.com/victorsestrem/it-asset-helpdesk-system) | Equipment lifecycle, inspections with QR codes, tickets with SLA | NestJS · React · PostgreSQL |
| [NPS & Guest Feedback Platform](https://github.com/victorsestrem/nps-feedback-platform) | Tablet-first NPS at events with QR codes, results and exports; migrated from WordPress | NestJS · Next.js · PostgreSQL |
| [Contract-first ERP Foundation](https://github.com/victorsestrem/event-erp-foundation) | OpenAPI-generated clients, layered API, AI-agent definition of done | Express · React · Drizzle · Playwright |

### Data, infrastructure & tools

| Project | What it is | Stack |
|---|---|---|
| [CRM Backup and Sales Dashboards](https://github.com/victorsestrem/crm-backup-and-sales-dashboards) | Complete re-importable backup of a hosted CRM (API plus a Playwright browser session) into PostgreSQL, SDR/closer dashboards and an auditable lead score | Node.js · PostgreSQL · Playwright · OpenAI |
| [Growth Analytics Dashboard](https://github.com/victorsestrem/growth-analytics-dashboard) | Campaign and messaging metrics from the Kommo API, Excel export | NestJS · Next.js · ExcelJS |
| [WordPress Incident Recovery](https://github.com/victorsestrem/wordpress-incident-recovery) | Response to a website compromise: root cause, clean rebuild, about 470 images reconstructed in a local Docker clone, surgical deploy, hardening and a memory incident | WordPress · Nginx · Docker · AWS · Python |
| [Branded URL Shortener](https://github.com/victorsestrem/branded-url-shortener) | Private team link shortener on YOURLS: UTM catalog, paid traffic guard, audit log, 30-day trash | YOURLS · PHP · MariaDB · Docker |
| [News Portal Storefront](https://github.com/victorsestrem/news-portal-storefront) | Storefront widget live on a news publisher's WordPress, plus the UI design of its subscription platform | HTML · CSS · JavaScript · Elementor |

<details>
<summary><b>Personal projects (4)</b>: built for my own use</summary>

| Project | What it is | Stack |
|---|---|---|
| [Local Voice Assistant](https://github.com/victorsestrem/local-voice-assistant) | Brazilian Portuguese home voice assistant: wake word, speech and voice run on the owner's machine, with a cloud LLM only as a fallback for open conversation; memory across conversations *(personal project)* | Home Assistant · faster-whisper · Piper · openWakeWord |
| [AI Deal Monitoring Agents](https://github.com/victorsestrem/ai-deal-monitoring-agents) | Scheduled AI agents that browse real travel sites, decide each deal's state by explicit rules, publish a versioned dashboard and alert on Telegram only on change *(personal project)* | Claude Code · Chrome automation · Node.js · Python |
| [Virtual Wardrobe](https://github.com/victorsestrem/virtual-wardrobe-outfit-planner) | Privacy-first digital closet: background removal that never redraws the garment, dynamic categories, outfit builder and a deterministic recommendation engine with zero AI cost *(personal project, in development)* | Next.js 16 · Prisma · PostgreSQL · Docker |
| [Notch Companion for macOS](https://github.com/victorsestrem/macos-notch-companion) | Privacy-first notch app forked from open-source Atoll: notifications, system load and shortcuts, no network | Swift · SwiftUI · AppKit · Accessibility API |

</details>

## Stack

`TypeScript` `Node.js` `NestJS` `React` `Next.js` `Angular` `Vue` `React Native (Expo)` `Python` `FastAPI` `Django` `PostgreSQL` `PostGIS` `Prisma` `Drizzle` `Redis` `BullMQ` `Playwright` `Docker` `Nginx` `AWS` `DigitalOcean` `Cloudflare` `OpenAI / Anthropic APIs` `Gemini` `Ollama` `Whisper` `RAG` `pgvector` `LangGraph` `MCP` `LiteLLM` `AI agents` `LLM evals` `Voice AI (Pipecat)` `Claude Code` `Cursor`

## Contact

[LinkedIn](https://www.linkedin.com/in/victor-sestrem/) · victor-sestrem@hotmail.com
