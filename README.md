<!-- GitHub Profile README for Refractive Swan -->

<div align="center">
  <img src="https://dummyimage.com/1200x320/02040d/00ffcc&text=Refractive+Swan+Labs" alt="Refractive Swan banner" />

  <h1>🦢 Refractive Swan Labs</h1>
  <p><strong>Clinical Terminology Intelligence • Rust-first • Layered • Testable • Open</strong></p>

  <a href="README.md">
    <img src="https://img.shields.io/badge/Rust-1.75%2B-orange?style=for-the-badge&logo=rust" alt="Rust badge" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge" alt="License badge" />
  </a>
  <a href="docs/system-design/base/directory-architecture.md">
    <img src="https://img.shields.io/badge/System%20Design-mdBook-8B5CF6?style=for-the-badge" alt="Docs badge" />
  </a>
  <a href="docs/kanban/feature/mvp">
    <img src="https://img.shields.io/badge/Roadmap-Kanban-00ffcc?style=for-the-badge" alt="Kanban badge" />
  </a>
  <a href="https://github.com/search?q=org%3A<org>+language%3Arust&type=repositories">
    <img src="https://img.shields.io/badge/LoC-120K+-6633ff?style=for-the-badge" alt="Lines of code" />
  </a>
</div>

---

## ✨ Focus Areas

| 🔬 Theme | Scholarly Notes |
|----------|-----------------|
| **Terminology Intelligence** | Fuses lexical heuristics, deterministic embeddings, and policy-aware rule rerankers to map FHIR ServiceRequests to NCIt. |
| **FHIR Ingestion** | Implements a staged ETL pipeline with optional external validators + profile hooks (`docs/system-design/clinical/fhir`). |
| **Ontology Reasoning** | Uses an embedded OBO graph cache with bounded LRU eviction, synonym harmonization, and relation-limited traversals. |
| **Observability** | Records per-run vector capacity snapshots, compliance tallies, and evaluation-derived metrics for reproducibility. |
| **Evaluation & QA** | Ships canonical datasets + CLI workflows; every change is gated by unit, integration, regression, snapshot, and e2e suites. |

> “Refractive Swan” nods to light bending through clinical data—precision refraction with calm, observable grace.

---

## 🧠 Research Principles

1. **Deterministic Mapping Pipelines** – reproducible ingest→map flows with typed staging structures.  
2. **Transparent Vector Usage** – every vector search reports capacity proxies + fallback counts.  
3. **Ontology Traceability** – NCIt/MONDO references align code/docs/tests.  
4. **Environment-Free Domains** – domain crates never read env; configuration stays in apps/platform.  
5. **Bidirectional Documentation** – commits reference system-design docs, and docs cite the concrete modules.

---

## 🏗 Architecture at a Glance

```
┌────────────────────────────────────────────────────┐
│  APP LAYER (Interfaces)                            │
│  • Web Workbench (Actix + Maud + HTMX)             │
│  • REST API (Axum)                                 │
│  • CLI Toolkit                                     │
└───────────────▲────────────────────────────────────┘
                │
┌───────────────┴────────────────────────────────────┐
│  DOMAIN LAYER (Business Logic)                     │
│  • FHIR ingestion/staging                          │
│  • Mapping engine (lexical/vector/rule)            │
│  • Ontology reasoning (OBO graph)                  │
│  • Pipeline orchestration & evaluation             │
└───────────────▲────────────────────────────────────┘
                │
┌───────────────┴────────────────────────────────────┐
│  PLATFORM LAYER (Cross-cutting)                     │
│  • Configuration & env loaders                      │
│  • Observability/metrics                            │
│  • Compliance policy engine                         │
│  • Shared test suite & fixtures                     │
└────────────────────────────────────────────────────┘
```

📚 **Design docs:**  
- [`docs/system-design/base/directory-architecture.md`](docs/system-design/base/directory-architecture.md)  
- [`docs/system-design/clinical/fhir`](docs/system-design/clinical/fhir)  
- [`docs/system-design/clinical/ncit`](docs/system-design/clinical/ncit)  
- [`docs/kanban/feature/mvp`](docs/kanban/feature/mvp)

---

## 🚀 Quick Start

```bash
git clone https://github.com/<org>/refractive-swan.git
cd refractive-swan/code

rustup default stable
cargo install cargo-make mdbook

cp data/environment/.env.app.web.api.example data/environment/.env.app.web.api.dev
cp data/environment/.env.app.web.frontend.example data/environment/.env.app.web.frontend.dev

cargo build
cargo test --all
cargo make mvp-up
```

| Service | URL |
|---------|-----|
| Web Workbench | http://127.0.0.1:8090 |
| REST API | http://127.0.0.1:8080 |
| Docs (mdBook) | http://127.0.0.1:3000 |

---

## 🧪 Testing & Tooling

| Layer | Command |
|-------|---------|
| All crates | `cargo test --all` |
| CLI contracts | `cargo test -p dfps_test_suite --test integration_tests` |
| E2E flows | `cargo test -p dfps_test_suite --test e2e_tests` |
| UI snapshots | `cargo insta test --review` |
| Architecture lint | `cargo make layers-check` |
| Docs build | `cargo make docs && cargo make docs-serve` |
| Vector smoke tests | `cargo test -p dfps_vector_store --features backend-pgvector` |

---

## 📡 Interfaces

| Surface | Path | Highlights |
|---------|------|------------|
| 🖥 Web Workbench | `lib/app/frontend/web` | Actix + Maud + HTMX with analytics dashboards & NoMatch explorer |
| 🌐 REST API | `lib/app/servers/api` | Axum service exposing mapping, metrics, evaluation endpoints |
| 🧰 CLI Toolkit | `lib/app/frontend/cli` | `map_bundles`, `map_codes`, `eval_mapping`, `load_datamart` |
| 📊 Datamart Loader | `lib/app/servers/datamart` | SQLite/star-schema analytics with compliance gating |
| 🔡 Vector Store Ports | `lib/app/servers/vector_store` | Qdrant, pgvector, and mock adapters via `dfps_vector_port` |

---

## 🤝 Contributing

1. Pick or add a card in [`docs/kanban`](docs/kanban/feature/mvp).  
2. Read the relevant system-design doc.  
3. Implement, test (`cargo test --all`), update docs + kanban.  
4. Submit PR with `type(CARD-ID): summary` commit messages (see [`CONTRIBUTING.md`](CONTRIBUTING.md)).  

---

## 📬 Stay in Touch

- Issues & PRs → GitHub tracker  
- Architecture & runbooks → `docs/system-design`, `docs/runbook`  
- Release notes → [`CHANGELOG.md`](CHANGELOG.md)

```
          .-.
         (o o)
     ___ooO Ooo___
```
