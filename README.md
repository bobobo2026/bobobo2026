# Zexiang Zhang (Bo Bo)

**Principal Full-Stack & AI Agent Architect** · 10 years of production backend & cloud architecture (up to **20,000 QPS**, **30+ Kubernetes microservices**) and **20+ end-to-end 0→1 systems** shipped for UK and global clients.

- **Core Focus**: Production AI Agents & MCP Servers · React / Next.js / Vue 3 / Flutter · Go / Node.js / Python / Java · AIoT & Hardware-Cloud (MQTT, OCPP, BLE, OTA)
- **Working Style**: Async-first, test-driven, end-to-end ownership from architecture to CI/CD & observability (**UTC+8** with daily overlap for **UK / EU / US**)

---

## Featured Public Repositories

| Repository | Stack | What It Does |
| :--- | :--- | :--- |
| [**TalkTree**](https://github.com/bobobo2026/TalkTree) | TypeScript · Web UI · CI/CD | Real-time thought trajectory visualizer that turns live text streams into a growing branching tree |
| [**dsh-bridge**](https://github.com/bobobo2026/dsh-bridge) | Node.js · ESM · Testing | Cross-session multi-agent messaging plugin with `session_spawn`, `session_rename`, and model-route binding (upstream PR #3) |
| [**statement-csv**](https://github.com/bobobo2026/statement-csv) | Web · Full-Stack · Paddle | Privacy-first bank statement PDF → CSV/Excel micro-SaaS (in-memory parsing, balance reconciliation, SEO/GEO) |
| [**tennis-evolution**](https://github.com/bobobo2026/tennis-evolution) | Python · FFmpeg · MCP / PyPI | Open-source local SwingVision highlight alternative — lossless iPhone HDR cuts, librosa rally detection, one-click Claude Desktop MCPB server (156 tests) |
| [**main-control-skill**](https://github.com/bobobo2026/main-control-skill) | Agent Harness · Workflow | Domain-isolated single-writer session orchestration skill for Claude Code & DeepSeek Harness |
| [**explainer-video**](https://github.com/bobobo2026/explainer-video) | JavaScript · FFmpeg · Agent Skill | End-to-end automated short-video production pipeline (fact-checked script → word-level timeline → -14 LUFS mix → QA rubric) |

---

## Selected Commercial & Private Production Systems (2024 – 2026 · Client Names Anonymized)

*Most client production work is hosted in private organization repositories. Representative delivered systems:*

- **UK EV Charger Platform** — Consolidated legacy FastAPI into a single-binary **Go + SQLite** service; delivered OCPP remote charger control, constrained-device OTA firmware delivery fixes, **Flutter iOS/Android** BLE app (Sign in with Apple, TestFlight/Play Store), and **Next.js** UK storefront.
- **UK Smart Vending SaaS** — **Go + SQLite** backend with **Stripe** sandbox-to-live billing cutover, hardware redemption state machine & reconciliation, **Expo / React Native Web H5** (UK GDPR compliant), and **Vue 3** admin portal with automated GitHub Actions deploys.
- **Commercial Real Estate AI Search Agent** — Standalone **Go AI Search service** integrated with a legacy Spring Boot platform (shared Redis JWT & SSE streaming); engineered deterministic `select_cards` tool-call grounding to eliminate LLM text-vs-UI card hallucinations.
- **Industrial Lithium BMS & Consumer AIoT Platforms** — Production **Python / Go + MQTT (Mosquitto / Mochi)** hardware-cloud platforms, real-time **Vue 3** dashboards, BLE/OTA mini-apps, broker OOM/deadlock remediation, and a **C11** fail-safe BMS firmware simulation baseline.
- **Enterprise High-Scale Foundations** — Led CI/CD modernization across **30+ microservices** (**Argo + Kubernetes**, 3× release velocity) and **10× throughput refactoring (80 → 800 QPS)** at Focus Media (SZSE: 002027); redesigned e-commerce order & payment pipelines scaling to **~20,000 QPS**.

---

## Core Tech Stack

- **Frontend & Mobile**: TypeScript, JavaScript, React, Next.js, Vue 3 (Vite / Pinia), Flutter / Dart (iOS & Android), Expo / React Native Web
- **Backend & Cloud**: Go, Node.js, Python (FastAPI / PyQt5 / YOLO), Java (Spring Boot / Spring Cloud), Docker, Kubernetes, Argo, GitHub Actions, Nginx, Grafana, Uptime Kuma
- **AI & Agents**: OpenAI / Claude / DeepSeek / Gemini APIs, Tool Use & Structured Outputs, MCP / MCPB Servers, Multi-Agent Orchestration, RAG, Multi-Upstream LLM Gateways
- **IoT, Data & Billing**: MQTT, OCPP, BLE, OTA, PostgreSQL, MySQL, SQLite, Redis, Kafka, Stripe, Paddle, FFmpeg
