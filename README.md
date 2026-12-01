# Sofian Mousa

**Founder & Systems Engineer at [Apodictic](https://www.apodictic.dev)** · Full-Stack & Quantitative Systems Builder
[apodictic.dev](https://www.apodictic.dev) · [sofianmousa.me](https://sofianmousa.me) · `sofianmousa@apodictic.dev`

[![Apodictic Public Z3 Proofs CI](https://github.com/sofiantarek2009-hash/apodictic-verified-proofs/actions/workflows/verify-proofs.yml/badge.svg)](https://github.com/sofiantarek2009-hash/apodictic-verified-proofs/actions)
&nbsp;
[`npm: apodictic-sdk@3.10.1`](https://www.npmjs.com/package/apodictic-sdk)
&nbsp;
[`npm: apodictic-mcp-verifier@3.10.1`](https://www.npmjs.com/package/apodictic-mcp-verifier)

I build deterministic verification infrastructure, quantitative financial engines, and full-stack software. Currently building **[Apodictic](https://www.apodictic.dev)** — a wire-level pre-commit verification firewall that stops AI agents from corrupting live **PostgreSQL 14–18** and **Odoo 18–20** production ledgers by requiring mathematical SMT proofs before execution.

---

## Flagship Systems Architecture — Apodictic (v3.11.0)

Instead of trusting probabilistic LLM prompt guardrails, Apodictic interposes at the database and ERP protocol boundary (multi-table TCP PostgreSQL 3.0 wire proxy with `--mode observe|enforce`, `--savepoint-mode`, & `--hitl-webhook` for Slack/Teams/Generic mobile Ed25519 HITL, HTTP/MCP gateway, `wrap-odoo`, and `init` 30-second schema auto-discovery), executes tentative state changes inside an unconditionally rolled-back **Shadow Postgres 18.7 (PGlite WASM)** or native `SAVEPOINT` transaction, and proves solvency, double-entry conservation, fiscal lock, and policy invariants across **two independent SMT solvers** (**Microsoft Z3 5.4.1** + **pure-Rust OxiZ 0.3.4**) before releasing locks — with **1-Tap Ed25519 CFO Sign-Off** and **Zod Policy IR + Z3 deadlock checks**.

### Production Systems Stack

| Layer | Implementation & Verified Stack |
| :--- | :--- |
| **9-Crate Rust Systems Kernel** (`apodictic_infra`) | `pgwire 0.42.3` multi-table `BEGIN/COMMIT/ROLLBACK` wire proxy (`stock_quant`, `account_move_line`, `product_pricelist_item`, `--mode observe\|enforce`, `--savepoint-mode`, `--hitl-webhook`, HTML/MD/JSON `audit-report`) · `sqlparser 0.64.0` AST compiler · pure-Rust `OxiZ 0.3.4` SMT solver · `cedar-policy 4.15` · `regorus 0.15` (OPA Rego VM) · `cel-interpreter 0.10` (Google CEL) · SIMD `aho-corasick` + `AES-256-FF1` PII sanitizer · `RFC 6962` binary Merkle trie · `SEC 17a-4` WORM vault · `pgoutput` binary WAL CDC parser · `1,000,000`-frame deterministic wire fuzzer + `proptest` · Dual-arch (`x86_64` & `aarch64`) static Linux `musl` air-gapped server-room CI bundles (`SHA256SUMS` + `--verify` + `systemd`) |
| **Dual SMT, Shadow, Adapters & HITL Engine** | Microsoft **Z3 5.4.1** (native C FFI + zero-Python `z3-solver@5.4.1` WebAssembly) · `Z3 Optimize()` CEGIS counterfactual patch synthesis · `@electric-sql/pglite` WASM Postgres 18.7 shadow execution · 1-Tap single-use `tx_digest`-bound **Ed25519** CFO sign-off (Slack/Teams deep links into `/workstation`) · 30-second PG/Odoo schema auto-discovery & Zod Policy IR deadlock checker · Drop-in `@apodictic/sdk/langgraph`, `/openai`, `/vercel-ai` adapters |
| **ERP, Tax & Edge Gateways** | **Odoo 18–20** (`/json/2/` Bearer API, `bearer_scope="mcp"`, installable partner addon `apodictic_odoo_guard`, OpenAPI `/doc-bearer/` X2many & advisory `Readonly` bypass defense via `wrap-odoo`, `hard_lock_date`, `inalterable_hash`, `account.move.reversal`) · Egypt ETA `T2-on-T1` + `T4` WHT · KSA ZATCA `BR-CO-14` · Next.js 16.2 / TypeScript Serverless |
| **Air-Gapped Topology** | Optional Firecracker / Docker isolated enclaves with local **Qwen3-Coder** orchestration and SPIFFE/SPIRE workload attestation |

### Verified Benchmarks & Production Evidence

> **Telemetry Separation:** Synthetic adversarial benchmarks and live customer production telemetry are intentionally reported separately.

| Track | Verified Receipt |
| :--- | :--- |
| **Public CI, Wire Fuzzer & Test Suites** | **182 / 182** Rust unit & `proptest` tests across **9 crates** · **1,000,000-frame** PG wire fuzzer (`0` panics, `0` bypasses, `21,528` fps) · **72 / 72** Python Z3/tax/Odoo-addon tests · **49 / 49** Vitest WASM & API tests (**10 files**) · **26 / 26** `manifest.sha256` digests ([Verify CI Run](https://github.com/sofiantarek2009-hash/apodictic-verified-proofs/actions)) |
| **Live PostgreSQL 17 CI, Red-Team & CISO Packet** | GitHub Actions `postgres:17` Docker job: `init --dsn` schema discovery + **64-worker** real TCP `FOR UPDATE` contention (`5` allow / `59` blocked / `0` overdrafts) + **32x** `AFTER UPDATE` PL/pgSQL trigger & `ON DELETE CASCADE` `SAVEPOINT` catches + **40 / 40** WASM & Python bypass suite · **100-case** self-heal (**100%** vs **0%** blind) · [Wire Fuzzer Receipt](https://www.apodictic.dev/evidence/fuzz-corpus-receipt.json) · [CISO & SOC 2 Packet](https://www.apodictic.dev/evidence/ciso-soc2-readiness-packet.json) · [Adversarial Receipt](https://www.apodictic.dev/evidence/adversarial-redteam-receipt.json) · [Odoo 20 PoC](https://www.apodictic.dev/evidence/odoo20-mcp-advisory-readonly-poc.md) |
| **Live Customer Telemetry** | **11** paying customers · **14** unsafe production writes blocked before commit across **12** branches (**0** customer data corruptions) |
| **Synthetic Benchmark Suite** | **10,000** adversarial SQL/ERP edge cases evaluated publicly (`7,500` blocked, `2,500` allowed, `0` misclassifications, `1.392 ms` median Z3 solve) |
| **Published Packages** | [`apodictic-sdk@3.10.1`](https://www.npmjs.com/package/apodictic-sdk) · [`apodictic-mcp-verifier@3.10.1`](https://www.npmjs.com/package/apodictic-mcp-verifier) |
| **Live Production Endpoints** | [Interactive Workstation](https://www.apodictic.dev/workstation) · [Interactive Sandbox](https://www.apodictic.dev/sandbox) · [Reproducible Proofs](https://www.apodictic.dev/proofs) · [Security Packet](https://www.apodictic.dev/security/packet) · [`/api/health`](https://www.apodictic.dev/api/health) · [`/api/apodictic/proof-transcript`](https://www.apodictic.dev/api/apodictic/proof-transcript) |
| **Technical Briefs (v3.11.0)** | [Technical Working Paper (PDF)](https://www.apodictic.dev/apodictic-working-paper-2026.pdf) · [System Model Card (PDF)](https://www.apodictic.dev/apodictic-model-card-v3.pdf) · [Security Brief (PDF)](https://www.apodictic.dev/apodictic-security-architecture-brief.pdf) |
| **AI Agent Discovery** | [`/llms.txt`](https://www.apodictic.dev/llms.txt) · [`/llms-full.txt`](https://www.apodictic.dev/llms-full.txt) · [`/.well-known/agent.json`](https://www.apodictic.dev/.well-known/agent.json) · [`/.well-known/mcp.json`](https://www.apodictic.dev/.well-known/mcp.json) · [`/sitemap.xml`](https://www.apodictic.dev/sitemap.xml) |

---

## Reproducible Public Proofs & Standalone Gists

All 11 technical architecture specs, runnable Z3 verification scripts, and proof packs are published openly in **[`apodictic-verified-proofs`](https://github.com/sofiantarek2009-hash/apodictic-verified-proofs)**:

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
11. [v3.11.0 Proof Pack — 1M Wire Fuzzer, CISO Packet, 16w & 64w Concurrency, Self-Heal & Odoo 20 PoC](https://gist.github.com/sofiantarek2009-hash/592c0ebdb0255ba88172f5ecbfbf4bc3)

---

## Open-Source Full-Stack Release — Open1600

Free, open-source Digital SAT prep app. **Live:** https://open1600.vercel.app · **Source:** https://github.com/sofiantarek2009-hash/open1600

| Area | Details |
| --- | --- |
| Stack | React + TypeScript + Vite, Python FastAPI + SQLite, Vercel, Chrome Manifest V3 extension |
| Study engine | 8-domain bar mastery, adaptive Module 1/2 drills, SM-2 spaced repetition, Desmos methods |
| AI | Bring-your-own-key coach, plus skill ZIPs for Gemini, ChatGPT and Claude |
| Content | 500 original built-in questions; import your own official PDFs locally |
| Privacy | Progress and keys stay in the browser; MIT licensed |

## Selected Technical Systems (Public Showcases & Runnable Proof Gists · Source Code Private)

> To protect proprietary client IP, trading parameters, and hardware firmware, source repositories remain **private**. Each domain below links directly to its **public showcase repo** AND a **zero-dependency public GitHub Gist (`--test`)** any reviewer can run in seconds.

| Domain | Showcase & Runnable Proof | Verified Proof Readout & Stack | Visibility |
| :--- | :--- | :--- | :--- |
| **AI & Compliance** | [Showcase Repo](https://github.com/sofiantarek2009-hash/ai-legal-compliance-nlp) · [**Proof Gist**](https://gist.github.com/sofiantarek2009-hash/66bcce759395d549fa402d0ee4411cd8) | **`87.50%` Acc / `0.8615` Macro-F1** 5-fold CV (TF-IDF + Softmax SGD) · `3/3` statutory risk spans · HWE SNP QC & Holt-Winters forecast (`RMSE 1.21` vs `23.55`); client deployments cut manual review by **~50%** | Code Private · Gist Public |
| **FinTech / Equities** | [Showcase Repo](https://github.com/sofiantarek2009-hash/alpha-genesis-overview) · [**Proof Gist**](https://gist.github.com/sofiantarek2009-hash/a342d001d6ee81478a3e33519afaed29) | **EGX `COMI.CA` (461 real bars, 25 bps/side):** `+36.16%` full sample · **`1.344` OOS Sharpe (`-8.89%` Max DD vs `-18.04%` B&H)** · 4/4 causality & conservation tests pass (private multi-asset suites ~1.4 Sharpe) | Code Private · Gist Public |
| **FinTech / Forecasting** | [Showcase Repo](https://github.com/sofiantarek2009-hash/polymarket-prediction-models) · [**Proof Gist**](https://gist.github.com/sofiantarek2009-hash/9b62a1b39b175a7574452c393e16f71f) | **Walk-forward L2 Logistic IRLS + OOF Platt calibration** (`6` iters, `2.71e-12` grad): **`+9.33%` Brier Skill Score** vs. raw CLOB market baseline on 240 unseen OOS contracts (private feeds ~78% historical accuracy) | Code Private · Gist Public |
| **Hardware / Robotics** | [Showcase Repo](https://github.com/sofiantarek2009-hash/autonomous-fixed-wing-uav) · [**Proof Gist**](https://gist.github.com/sofiantarek2009-hash/5a2fe80e4b6eb7809202c54b7a337255) | **18-min closed-loop SIL (`20 Hz` L1 + `100 Hz` EKF):** `5/5` waypoints, **`1.01 m` XTrack RMS**, **`0.449 deg` roll RMS**, **`0.00012 rad/s` gyro bias err**, **`93.2 m` RTL orbit** · Jetson Nano + custom FC (**~15–20 min flights**) | Firmware Private · Gist Public |
