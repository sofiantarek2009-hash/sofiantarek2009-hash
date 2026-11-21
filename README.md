# Sofian Mousa

**Founder & Systems Engineer at [Apodictic](https://www.apodictic.dev)** · Full-Stack & Quantitative Systems Builder
[apodictic.dev](https://www.apodictic.dev) · [sofianmousa.me](https://sofianmousa.me) · `sofianmousa@apodictic.dev`

[![Apodictic Public Z3 Proofs CI](https://github.com/sofiantarek2009-hash/apodictic-verified-proofs/actions/workflows/verify-proofs.yml/badge.svg)](https://github.com/sofiantarek2009-hash/apodictic-verified-proofs/actions)
&nbsp;
[`npm: apodictic-sdk@3.9.0`](https://www.npmjs.com/package/apodictic-sdk)
&nbsp;
[`npm: apodictic-mcp-verifier@3.9.0`](https://www.npmjs.com/package/apodictic-mcp-verifier)

I build deterministic verification infrastructure, quantitative financial engines, and full-stack software. Currently building **[Apodictic](https://www.apodictic.dev)** — a wire-level pre-commit verification firewall that stops AI agents from corrupting live **PostgreSQL 17** and **Odoo 18–20** production ledgers by requiring mathematical SMT proofs before execution.

---

## Flagship Systems Architecture — Apodictic (v3.9.0)

Instead of trusting probabilistic LLM prompt guardrails, Apodictic interposes at the database and ERP protocol boundary (TCP PostgreSQL 3.0 wire proxy & HTTP/MCP gateway), executes tentative state changes inside an unconditionally rolled-back **Shadow Postgres 17 (PGlite WASM)** transaction, and proves solvency, double-entry conservation, fiscal lock, and policy invariants across **two independent SMT solvers** (**Microsoft Z3 5.4.1** + **pure-Rust OxiZ 0.3.4**) before releasing locks.

### Production Systems Stack

| Layer | Implementation & Verified Stack |
| :--- | :--- |
| **9-Crate Rust Systems Kernel** (`apodictic_infra`) | `pgwire 0.42.3` wire proxy · `sqlparser 0.64.0` AST compiler · pure-Rust `OxiZ 0.3.4` SMT solver · `cedar-policy 4.15` · `regorus 0.15` (OPA Rego VM) · `cel-interpreter 0.10` (Google CEL) · SIMD `aho-corasick` + `AES-256-FF1` PII sanitizer · `RFC 6962` binary Merkle trie · `SEC 17a-4` WORM vault · `pgoutput` binary WAL CDC parser · compiled for `aarch64` macOS & static `x86_64-unknown-linux-musl` |
| **Dual SMT & Shadow Engine** | Microsoft **Z3 5.4.1** (native C FFI + zero-Python `z3-solver@5.4.1` WebAssembly) · `Z3 Optimize()` CEGIS counterfactual patch synthesis · `@electric-sql/pglite` WASM Postgres 17 shadow execution · Python `sqlglot` / Z3 enclave (`apodictic_engine`) |
| **ERP, Tax & Edge Gateways** | **Odoo 18–20** (`/json/2/` Bearer API, `bearer_scope="mcp"`, OpenAPI `/doc-bearer/` X2many checks, `hard_lock_date`, `inalterable_hash`, `account.move.reversal`) · Egypt ETA `T2-on-T1` + `T4` WHT · KSA ZATCA `BR-CO-14` · Next.js 16 / TypeScript Serverless |
| **Air-Gapped Topology** | Optional Firecracker / Docker isolated enclaves with local **Qwen3-Coder** orchestration and SPIFFE/SPIRE workload attestation |

### Verified Benchmarks & Production Evidence

> **Telemetry Separation:** Synthetic adversarial benchmarks and live customer production telemetry are intentionally reported separately.

| Track | Verified Receipt |
| :--- | :--- |
| **Public CI & Test Suites** | **169 / 169** Rust tests across **9 crates** · **66 / 66** Python Z3/tax tests · **33 / 33** Vitest WASM & API tests · **20 / 20** `manifest.sha256` digests ([Verify CI Run](https://github.com/sofiantarek2009-hash/apodictic-verified-proofs/actions)) |
| **Live Customer Telemetry** | **8** paying customers · **14** unsafe production writes blocked before commit across **12** branches (**0** customer data corruptions) |
| **Synthetic Benchmark Suite** | **10,000+** adversarial SQL/ERP edge cases evaluated publicly |
| **Published Packages** | [`apodictic-sdk@3.9.0`](https://www.npmjs.com/package/apodictic-sdk) · [`apodictic-mcp-verifier@3.9.0`](https://www.npmjs.com/package/apodictic-mcp-verifier) |
| **Live Production Endpoints** | [Interactive Sandbox](https://www.apodictic.dev/sandbox) · [Reproducible Proofs](https://www.apodictic.dev/proofs) · [`/api/health`](https://www.apodictic.dev/api/health) · [`/api/apodictic/proof-transcript`](https://www.apodictic.dev/api/apodictic/proof-transcript) |
| **Technical Briefs (v3.9.0)** | [Technical Working Paper (PDF)](https://www.apodictic.dev/apodictic-working-paper-2026.pdf) · [System Model Card (PDF)](https://www.apodictic.dev/apodictic-model-card-v3.pdf) · [Security Brief (PDF)](https://www.apodictic.dev/apodictic-security-architecture-brief.pdf) |

---

## Reproducible Public Proofs & Standalone Gists

All 10 technical architecture specs, runnable Z3 verification scripts, and cross-ERP walkthroughs are published openly in **[`apodictic-verified-proofs`](https://github.com/sofiantarek2009-hash/apodictic-verified-proofs)**:

1. [Full-Stack Architecture & 12-Subsystem Kernel](https://gist.github.com/sofiantarek2009-hash/e1e50ef1c6cf2da885b6bbf5d7f1cc27)
2. [Critical Path & 5-System ERP Clearing Walkthrough](https://gist.github.com/sofiantarek2009-hash/1835af1152570f714bf08a27e16045e5)
3. [Zero Data Leaks, Cash Reserve Protection & Instant Rewind](https://gist.github.com/sofiantarek2009-hash/a435fa60eb6f8fc84dd71ee5cf7fd318)
4. [Automated Three-Way Match & Bank Wire Reconciliation](https://gist.github.com/sofiantarek2009-hash/a701512b42e82b528c764392710f7bca)
5. [Bi-Temporal SQL:2011 Accounting & RFC 6962 Merkle Audit](https://gist.github.com/sofiantarek2009-hash/2e23399e09d3517519d890423918e1c7)
6. [Multicurrency ERP Split-Brain & FX Drift Compensation](https://gist.github.com/sofiantarek2009-hash/bebb0a61d894d6cf8527ef7c8b5c8120)
7. [Egypt ETA Compound Tax & KSA ZATCA BR-CO-14 Halala Parity](https://gist.github.com/sofiantarek2009-hash/7e08539ce025abbb1f76779f6e2415d8)
8. [OCR Prompt Injections & Multi-Turn Split-Payment Defense](https://gist.github.com/sofiantarek2009-hash/820360e91d5a353ff949c1ac4acae18f)
9. [Live Odoo 18–20 JSON-RPC 2.0 & Egypt ETA v1.0 Pipeline](https://gist.github.com/sofiantarek2009-hash/8df417b9511306993ef1252b3485e68f)
10. [Odoo 20 `/json/2/` & MCP Agentic ERP Firewall](https://gist.github.com/sofiantarek2009-hash/ee838059d7c4b0c3b9896ca40094a39d)

---

## Engineering Portfolio & Ventures (Public Showcases · Source Code Private)

> To protect client IP and proprietary strategies, implementation repositories stay **private**. Each public showcase repository below documents architecture and verified outcomes (with **public GitHub Gists** available and live production URLs linked where deployed).

| Domain / Venture | Showcase Repository | Key Outcomes & Stack | Source Repo Status |
| :--- | :--- | :--- | :--- |
| **AI & Compliance** | [`ai-legal-compliance-nlp`](https://github.com/sofiantarek2009-hash/ai-legal-compliance-nlp) | Automated clause classification & risk flagging cutting manual review by **~50% at human-level accuracy**; custom biotech (genetic risk pattern) & financial forecasting AI models | Source Private · Public Gists |
| **FinTech / Equities** | [`alpha-genesis-overview`](https://github.com/sofiantarek2009-hash/alpha-genesis-overview) | Algorithmic trading framework for **Egyptian equities (EGX)** — **~1.4 historical backtest Sharpe** with controlled drawdowns | Code Private (`alpha-genesis-trading-framework`, `MENA-Scraper`, `Aegis-Volatility-Arbitrage`) |
| **FinTech / Forecasting** | [`polymarket-prediction-models`](https://github.com/sofiantarek2009-hash/polymarket-prediction-models) | Statistical prediction market models achieving **~78% accuracy** on historical backtests vs. naive baselines | Source Private · Public Gists |
| **Full-Stack Software** | [`fullstack-production-software`](https://github.com/sofiantarek2009-hash/fullstack-production-software) | **10+ production websites & web apps** shipped solo end-to-end — live sites: [PricePulse](https://price-pulse-blush.vercel.app) · [nismartsystem](https://nismartsystem.vercel.app) · [Repo](https://repo-nu-liart.vercel.app) | Client Code Private · Live Demos HTTP 200 |
| **Hardware / Robotics** | [`autonomous-fixed-wing-uav`](https://github.com/sofiantarek2009-hash/autonomous-fixed-wing-uav) | Autonomous fixed-wing plane using **NVIDIA Jetson Nano** & custom flight controller; pre-planned waypoint missions, sensor course correction, **~15–20 min flights** | Firmware Private · Public Gists |
| **B2B Consultancy** | [`mousa-consultancy`](https://github.com/sofiantarek2009-hash/mousa-consultancy) | Solo technical consultancy (**Feb 2023 – Sep 2025**, ages 13–16): **26 paying clients**, **124,000 EGP (~$2,500 USD)** revenue building web apps, trading algos & AI agents | Client Repos Private · Public Gists |
| **Growth & Branding** | [`peak-media`](https://github.com/sofiantarek2009-hash/peak-media) | CEO (**Aug – Dec 2022**): won UAE tourism account managing a **25,000 AED (~$7k USD)** budget, owning client web builds & full-funnel social acquisition | Campaign Assets Private · Public Gists |
