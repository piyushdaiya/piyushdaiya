<!-- Put banner.svg at assets/banner.svg in this repo (piyushdaiya/piyushdaiya) -->
<p align="center">
  <img src="https://raw.githubusercontent.com/piyushdaiya/piyushdaiya/main/banner.svg" alt="Piyush Daiya, AI Strategy and Implementation Consultant. Financial crime, RegTech, governed and agentic AI" width="100%">
</p>

<p align="center">
  <a href="https://aiconsultus.net"><img src="https://img.shields.io/badge/Website-aiconsultus.net-0A55B3?style=for-the-badge&logo=googlechrome&logoColor=white" alt="aiconsultus.net"></a>
  <a href="https://www.linkedin.com/in/piyush-daiya/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/clawbot-platform"><img src="https://img.shields.io/badge/Org-clawbot--platform-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="clawbot-platform"></a>
  <a href="https://github.com/openwatchlist-labs"><img src="https://img.shields.io/badge/Org-openwatchlist--labs-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="openwatchlist-labs"></a>
  <a href="https://github.com/aimindseye"><img src="https://img.shields.io/badge/Hobby-aimindseye-475569?style=for-the-badge&logo=github&logoColor=white" alt="aimindseye"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AML-0B1B33?style=flat-square" alt="AML">
  <img src="https://img.shields.io/badge/Sanctions%20%2F%20OFAC-0B1B33?style=flat-square" alt="Sanctions and OFAC">
  <img src="https://img.shields.io/badge/Fraud%20%26%20ACH-0B1B33?style=flat-square" alt="Fraud and ACH">
  <img src="https://img.shields.io/badge/Crypto%20Surveillance-0B1B33?style=flat-square" alt="Crypto surveillance">
  <img src="https://img.shields.io/badge/AI%20Governance-0B1B33?style=flat-square" alt="AI governance">
  <img src="https://img.shields.io/badge/Agentic%20AI-0B1B33?style=flat-square" alt="Agentic AI">
  <img src="https://img.shields.io/badge/Model%20Risk-0B1B33?style=flat-square" alt="Model risk">
</p>

25+ years across financial services, RegTech, enterprise technology, data and risk. I combine executive-level technology strategy with hands-on architecture, proof-of-concept development, implementation and AI/ML governance, and I build the systems I advise on.

Services and background: [aiconsultus.net](https://aiconsultus.net)

More orgs: [vaachak-platform](https://github.com/vaachak-platform) ([vaachak.org](https://vaachak.org)) · [sableos-project](https://github.com/sableos-project) ([sableos.org](https://sableos.org))

---

## 🎯 What I do

I help financial institutions, RegTech vendors and compliance teams decide **where AI creates real value**, define the **architecture and governance** needed to use it responsibly, explain the approach to senior stakeholders, and work with engineering and data teams to turn strategy into working systems.

| Area | What that looks like |
|---|---|
| **AI strategy & governance** | Use-case selection, operating models, model risk, explainability, accountability, GenAI risk assessments for regulated workflows |
| **Financial-crime solutions** | AML, KYC, sanctions/OFAC, fraud (including payments and ACH), trade surveillance, crypto-asset surveillance |
| **Solution architecture** | Reference architectures, build-vs-buy, vendor and platform evaluation, POCs, implementation guidance |
| **Product & technology strategy** | Roadmaps, investment cases, acquisition assessment, executive briefings |
| **Agentic AI engineering** | Policy-controlled agent actions, approvals, audit evidence, replay, scoped agent memory |
| **Model validation** | AML model validation, detector tuning, false-positive analysis, replay-based regression |

## 💼 Career

- **FIS**: Progressed through architecture and engineering leadership roles to **Director**, leading global organizations and helping shape financial-crime, fraud, sanctions and compliance platforms. Product and technology strategy, acquisition assessment, build-vs-buy decisions, enterprise architecture, executive roadmap and investment discussions.
- **IBM**: Led global RegTech and AI/analytics initiatives across financial crime, payments, fraud, surveillance and compliance. Worked with clients, data scientists, architects and senior executives to design and prove AI/ML-enabled solutions. Supported IBM's Palantir partnership. Technologies included Watson Machine Learning, Watson OpenScale, Watson Knowledge Catalog, cloud platforms and open-source analytics.
- **Independent consulting**: Varied, hands-on engagements: AI-enabled financial-crime workflow POCs, FINRA crypto-asset surveillance, payment-fraud implementations, AML model validation and GenAI risk assessments.

---

## 🛠️ Open-source work: governed AI for financial crime

I build open reference implementations to test the ideas I advise on. They run on **synthetic data**, are labelled with their real maturity, and are **not** production systems, regulatory certifications or legal advice.

### The Clawbot platform: governed, replayable agent workflows

[`clawbot-platform`](https://github.com/clawbot-platform) is a set of Go services for running AI-assisted workflows where **deterministic evidence stays authoritative and LLM output is reviewable guidance**.

```mermaid
flowchart LR
    subgraph Workers["Domain workers"]
        WR["watchlist-review-clawbot"]
        ACH["ach-trust-lab"]
        TL["clawbot-trust-lab"]
    end
    GW["clawbot-gateway<br/>deny-by-default agent tool access"]
    CS["clawbot-server<br/>control plane, policy decision point,<br/>reviewer actions, hash-chained audit"]
    CM["clawmem<br/>scoped memory and replay history"]
    ID["clawbot-identity<br/>OFAC matched-profile evidence"]
    LLM["Local inference<br/>Ollama / IBM Granite"]
    Workers --> CS
    Workers --> CM
    WR --> ID
    Workers --> LLM
    GW -.->|governs agent actions| Workers
```

| Repo | Role | Highlights |
|---|---|---|
| [**clawbot-server**](https://github.com/clawbot-platform/clawbot-server) | Control-plane foundation (Go, Postgres, Redis, NATS) | Run orchestration (`deterministic` / `llm` / `dual`), week-run cycles, artifact registry, policy decision point, execution rings `ring_0`–`ring_3`, reviewer actions (approve / reject / override / defer), hash-chained governance audit events, ops console; v2.0.0 images on GHCR |
| [**clawmem**](https://github.com/clawbot-platform/clawmem) | Scoped memory, replay and history service | Namespaced records, carry-forward context with governance provenance, lifecycle status, observable maintenance jobs, file-backed store; Apache-2.0; CI, security scanning and SonarCloud; v2.0.0 images on GHCR |
| [**clawbot-gateway**](https://github.com/clawbot-platform/clawbot-gateway) | Agent action governance gateway (open-core) | Deny-by-default tool mediation, transaction-scoped permissions, approval gates, append-only audit events, replay, evidence bundles; first workflow: customer onboarding / KYC. *Early stage: repository scaffold and roadmap* |
| [**clawbot-identity**](https://github.com/clawbot-platform/clawbot-identity) | Identity intelligence service | OFAC candidate retrieval, matched-profile evidence, linked identifiers and documents, relationship and conflict evidence, NATS-ready events |
| [**watchlist-review-clawbot**](https://github.com/clawbot-platform/watchlist-review-clawbot) | Sanctions-alert review worker | Reduces false-positive review effort without replacing the screening engine; deterministic Policy R1 scoring, grounded evidence, human-reviewable recommendations, regression and promotion gates |
| [**ach-trust-lab**](https://github.com/clawbot-platform/ach-trust-lab) | ACH / NACHA 2026 readiness lab | Replay-first weekly operating model, 7-cycle week runs, deterministic replay as the source of truth, LLM analyst guidance layered on top |
| [**clawbot-trust-lab**](https://github.com/clawbot-platform/clawbot-trust-lab) | Agentic-commerce fraud benchmarking (Go, React, TypeScript) | Adversarial regression harness, replay-preserving benchmark loop, shadow / recommendation-only mode, operator UI, DRQ reports |

**Benchmark result (synthetic, self-run).** In a week-long distributed homelab run (March 28 to April 4, 2026), a baseline detector surfaced 3 recurring weak delegated-commerce cases. After a narrow tuning pass, promotions fell from **39 to 0** and average replay pass rate rose from **0.08 to 1.00**, held across 14 repeated rounds. This validates the governed benchmark loop on synthetic scenarios; it is not production fraud-loss evidence.

### Sanctions, crypto and model validation

| Project | What it is |
|---|---|
| [**OpenWatchlist**](https://github.com/openwatchlist-labs/watchlist-platform) | Field-aware sanctions and watchlist screening with scored, explainable matches and alert review. Go and Rust, multi-tenant isolation with row-level security, JWT auth, policy-digest audit replay, HMAC-keyed audit chain, governed prerelease. Currently OFAC SDN; capability limits are documented openly |
| [**Crypto Profiler**](https://github.com/piyushdaiya/crypto-profiler) | Multi-chain risk, attribution, graph and transaction intelligence (Go) |
| [**fraud-data-gen**](https://github.com/piyushdaiya/fraud-data-gen) | Synthetic financial-transaction data for training and testing payment-fraud models (Python) |
| [**aml-model-validation**](https://github.com/piyushdaiya/aml-model-validation) | AML model-validation workbench demo (TypeScript) |
| [**sentin-ai-compliance**](https://github.com/piyushdaiya/sentin-ai-compliance) | Payment screening against sanctions watchlists with hybrid search (Go) |

---

## 🧭 How I build

- **Deterministic first.** Replay and rules are the source of truth; LLM output is advisory, reviewable and never the sole decision-maker.
- **Evidence you can replay.** Audit chains, policy digests, provenance and regression gates so a decision can be reconstructed later.
- **Deny by default, least privilege, human approval where it matters.**
- **Honest claims.** Every repo says what it does *not* prove: no production deployment, no fraud-loss lift, no regulatory sign-off unless true.
- **Operationally real.** CI, security scanning, SonarCloud quality gates, container images published from CI to GHCR, runbooks, and multi-node homelab deployments.

## ⚙️ Stack

<p>
  <img src="https://skillicons.dev/icons?i=go,rust,py,ts,react,kotlin,postgres,redis,docker,githubactions,prometheus,grafana&perline=12" alt="Go, Rust, Python, TypeScript, React, Kotlin, Postgres, Redis, Docker, GitHub Actions, Prometheus, Grafana">
</p>

**Languages:** Go · Rust · Python · TypeScript / React · Kotlin · SQL
**Platform:** Postgres · Redis · NATS · Docker Compose · GitHub Actions · GHCR · Prometheus · Grafana · SonarCloud · CodeQL
**AI:** Ollama · IBM Granite · guardrail models · MCP-style tool adapters · RAG and scoped agent memory · IBM Watson ML / OpenScale / Knowledge Catalog
**Domain:** AML · KYC · OFAC and sanctions · payment and ACH fraud · NACHA · trade surveillance · crypto-asset surveillance · model risk management

<details>
<summary><b>Beyond financial crime: embedded, mobile and device work</b></summary>

I also build across the stack, from firmware to apps, in my own time. Most of it is on [`aimindseye`](https://github.com/aimindseye) and the orgs below.

- **Rustmix**: open-source Rust firmware for e-paper devices ([rustmix-wave](https://github.com/aimindseye/rustmix-wave) for the Waveshare ESP32-S3 3.97" board, [rustmix-x4-firmware](https://github.com/aimindseye/rustmix-x4-firmware) for the Xteink X4), plus a WearOS navigation remote ([rustmix-watch-remote](https://github.com/aimindseye/rustmix-watch-remote)).
- **[Vaachak Platform](https://github.com/vaachak-platform)** ([vaachak.org](https://vaachak.org)): an open-source, privacy-first reading ecosystem for e-ink devices. Offline-first Android EPUB reader, encrypted zero-knowledge sync backend, Indian-language and TTS support, and a shared-core Rust OS for ESP32 e-paper devices.
- **[SableOS Project](https://github.com/sableos-project)** ([sableos.org](https://sableos.org)): an experimental privacy- and security-focused Android-compatible mobile OS with narrow privilege boundaries and touch-first and keyboard-first profiles.
- **Device and AI-wearable experiments**: [rokid-ai-glasses](https://github.com/aimindseye/rokid-ai-glasses), [ESP32-S3 touch-LCD assistant](https://github.com/aimindseye/ESP32-S3-Touch-LCD-1.85C-Assistant), [kobo-aicompanion](https://github.com/piyushdaiya/kobo-aicompanion) and [booxstream](https://github.com/piyushdaiya/booxstream).

</details>

## 🔭 Interests

AI strategy · agentic systems · AI governance and accountability · regulatory engineering · model risk · explainable AI · financial-services transformation · the convergence of AI with digital assets and other emerging technologies

## 🤝 Work with me

Advisory, architecture reviews, vendor and build-vs-buy evaluations, POCs, AI governance and GenAI risk assessments, and hands-on implementation support for financial institutions, RegTech vendors and compliance teams. Details at [aiconsultus.net](https://aiconsultus.net), or reach me on [LinkedIn](https://www.linkedin.com/in/piyush-daiya/).

<sub>All open-source work here uses synthetic data. It is provided for evaluation and learning, not as production software, regulatory certification or legal advice.</sub>
