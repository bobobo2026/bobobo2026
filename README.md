# Zexiang Zhang (Bo Bo)

**Principal Full-Stack & AI Agent Architect** · Founder & Lead Architect at [**Spacebit (上海空格位科技有限公司)**](https://space-bit.com/?utm_source=github_profile&utm_medium=readme) ([中文官网](https://spacebit.cn/?utm_source=github_profile&utm_medium=readme)) · 10 years of production backend & cloud architecture (up to **20,000 QPS**, **30+ Kubernetes microservices**) and **20+ end-to-end 0→1 systems** shipped for UK and global clients.

- **Core Focus**: Production AI Agents & MCP Servers · React / Next.js / Vue 3 / Flutter · Go / Node.js / Python / Java · AIoT & Hardware-Cloud (MQTT, OCPP, BLE, OTA)
- **Working Style**: Async-first, test-driven, end-to-end ownership from architecture to CI/CD & observability (**UTC+8** with daily overlap for **UK / EU / US**)

---

## Featured Public Repositories

| Repository | Stack | What It Does |
| :--- | :--- | :--- |
| [**aiot-production-kit**](https://github.com/bobobo2026/aiot-production-kit) | Go · Python · GitHub Pages | Constrained MCU HTTP Range OTA server, multi-gen CRC16 frame debugger, 30s HMAC atomic dispense guard & RBAC Tool-Use validator ([Docs ↗](https://bobobo2026.github.io/aiot-production-kit/)) |
| [**TalkTree**](https://github.com/bobobo2026/TalkTree) | TypeScript · Web UI · CI/CD | Real-time thought trajectory visualizer that turns live text streams into a growing branching tree |
| [**dsh-bridge**](https://github.com/bobobo2026/dsh-bridge) | Node.js · ESM · Testing | Cross-session multi-agent messaging plugin with `session_spawn`, `session_rename`, and model-route binding (upstream PR #3) |
| [**statement-csv**](https://github.com/bobobo2026/statement-csv) | Web · Full-Stack · Paddle | Privacy-first bank statement PDF → CSV/Excel micro-SaaS (in-memory parsing, balance reconciliation, SEO/GEO) |
| [**tennis-evolution**](https://github.com/bobobo2026/tennis-evolution) | Python · FFmpeg · MCP / PyPI | Open-source local SwingVision highlight alternative — lossless iPhone HDR cuts, librosa rally detection, one-click Claude Desktop MCPB server (156 tests) |
| [**main-control-skill**](https://github.com/bobobo2026/main-control-skill) | Agent Harness · Workflow | Domain-isolated single-writer session orchestration skill for Claude Code & DeepSeek Harness |
| [**explainer-video**](https://github.com/bobobo2026/explainer-video) | JavaScript · FFmpeg · Agent Skill | End-to-end automated short-video production pipeline (fact-checked script → word-level timeline → -14 LUFS mix → QA rubric) |

---

## Free Interactive Engineering Calculators (Zero-Login · 100% Client-Side)

- **[Enterprise Private Agent & RAG GPU / VRAM / TCO Estimator](https://space-bit.com/tools/rag-cost-estimator/?utm_source=github_profile&utm_medium=readme)** ([中文版](https://spacebit.cn/tools/rag-cost-estimator/?utm_source=github_profile&utm_medium=readme)) — Size production GPU count, concurrent 4K–32K KV-cache, BGE-M3 + VLM Table OCR memory (`+12 GB`), vector HNSW RAM, and monthly TCO across 7B–70B or hybrid API stacks.
- **[60GHz mmWave Radar vs PIR / Camera Privacy & Mass-Production BOM Selector](https://space-bit.com/tools/mmwave-vs-vision-selector/?utm_source=github_profile&utm_medium=readme)** ([中文版](https://spacebit.cn/tools/mmwave-vs-vision-selector/?utm_source=github_profile&utm_medium=readme)) — Compare 1K / 10K / 100K+ unit BOMs, PC/ABS half-wave radome thickness (`λ/2`), and EVT/DVT/PVT + FCC Part 15.255 / CE RED / SRRC certification gates.
- **[All Free Engineering Tools & 18-Point Hardware/OTA Self-Audit Hub](https://space-bit.com/tools/?utm_source=github_profile&utm_medium=readme)** ([中文工具中心](https://spacebit.cn/tools/?utm_source=github_profile&utm_medium=readme))

---

## iOS Apps on the Global App Store

*Privacy-first native iOS apps shipped across 174 global App Stores:*

| App | Stack | What It Does | Links |
| :--- | :--- | :--- | :--- |
| **道友錄 / Daoyou** | Flutter · Native iOS · 100% Offline | Lunar birthday & solar-term calendar with Four Pillars (BaZi) & 12-Palace Ziwei Dou Shu — zero ads, zero data collected, 繁體/简体中文 | [App Store ↗](https://apps.apple.com/app/id6844408932) · [Site ↗](https://bobobo2026.github.io/daoyou-support-site/) |
| **道可道 / DaoKeDao** | Flutter · Native iOS | Dark ink-and-gold daily I Ching reflection, classical *Daodejing* commentary reader & AI study assistant — free & ad-free | [App Store ↗](https://apps.apple.com/app/id6791975516) |
| **SigBoost** | SwiftUI · On-Device Speech · iCloud | Voice-first daily debrief app separating high-leverage Signal from Noise & blind spots (EN / 中文) | [App Store ↗](https://apps.apple.com/app/id6792775385) · [Site ↗](https://bobobo2026.github.io/ripple-support-site/) |

---

## Selected Commercial & Private Production Systems (2024 – 2026 · Client Names Anonymized)

*Most client production work is hosted in private organization repositories. Representative delivered systems:*

- **UK EV Charger Platform** — Consolidated legacy FastAPI into a single-binary **Go + SQLite** service; delivered OCPP remote charger control, constrained-device OTA firmware delivery fixes, **Flutter iOS/Android** BLE app (Sign in with Apple, TestFlight/Play Store), and **Next.js** UK storefront. [[Architecture Spec ↗]](https://space-bit.com/solutions/ocpp-ev-charger/?utm_source=github_profile&utm_medium=readme)
- **UK Smart Vending SaaS** — **Go + SQLite** backend with **Stripe** sandbox-to-live billing cutover, hardware redemption state machine & reconciliation, **Expo / React Native Web H5** (UK GDPR compliant), and **Vue 3** admin portal with automated GitHub Actions deploys. [[Architecture Spec ↗]](https://space-bit.com/solutions/smart-vending-saas/?utm_source=github_profile&utm_medium=readme)
- **Commercial Real Estate AI Search Agent** — Standalone **Go AI Search service** integrated with a legacy Spring Boot platform (shared Redis JWT & SSE streaming); engineered deterministic `select_cards` tool-call grounding to eliminate LLM text-vs-UI card hallucinations. [[Architecture Spec ↗]](https://space-bit.com/guides/vertical-ai-search-agent-architecture/?utm_source=github_profile&utm_medium=readme)
- **Industrial Lithium BMS & Consumer AIoT Platforms** — Production **Python / Go + MQTT (Mosquitto / Mochi)** hardware-cloud platforms, real-time **Vue 3** dashboards, BLE/OTA mini-apps, broker OOM/deadlock remediation, and a **C11** fail-safe BMS firmware simulation baseline. [[AI-BMS Architecture ↗]](https://space-bit.com/solutions/industrial-ai-bms/?utm_source=github_profile&utm_medium=readme) · [[60GHz Radar ↗]](https://space-bit.com/solutions/radar-smart-lamp/?utm_source=github_profile&utm_medium=readme)
- **Enterprise High-Scale Foundations** — Led CI/CD modernization across **30+ microservices** (**Argo + Kubernetes**, 3× release velocity) and **10× throughput refactoring (80 → 800 QPS)** at Focus Media (SZSE: 002027); redesigned e-commerce order & payment pipelines scaling to **~20,000 QPS**.

---

## Core Tech Stack

- **Frontend & Mobile**: TypeScript, JavaScript, React, Next.js, Vue 3 (Vite / Pinia), Flutter / Dart (iOS & Android), Expo / React Native Web
- **Backend & Cloud**: Go, Node.js, Python (FastAPI / PyQt5 / YOLO), Java (Spring Boot / Spring Cloud), Docker, Kubernetes, Argo, GitHub Actions, Nginx, Grafana, Uptime Kuma
- **AI & Agents**: OpenAI / Claude / DeepSeek / Gemini APIs, Tool Use & Structured Outputs, MCP / MCPB Servers, Multi-Agent Orchestration, RAG, Multi-Upstream LLM Gateways
- **IoT, Data & Billing**: MQTT, OCPP, BLE, OTA, PostgreSQL, MySQL, SQLite, Redis, Kafka, Stripe, Paddle, FFmpeg
