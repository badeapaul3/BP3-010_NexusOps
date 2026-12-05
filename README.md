# Enterprise Cloud Platform: Production Python Engineering

> **Status: milestone 1 of 10 implemented.** This repository is a working foundation plus the full plan.
> The roadmap below describes the destination, not the current state â€” browse `src/` to see what exists today.
> Current scope: tooling, typing, pydantic models, protocols, decorators, configuration and unit tests.


Welcome to the **Enterprise Cloud Platform** repository. This is a single, unified, production-grade Python (3.12+) codebase designed to demonstrate how an enterprise backend evolvesâ€”from modern static typing and packaging foundations, to asynchronous high-throughput engines, clean architecture APIs, cloud deployment (AWS & GCP), stateful AI agent workflows, and deep SRE observability.

---

## Complete Master Plan & Technical Setup

- ðŸ‘‰ **[ROADMAP.md](./ROADMAP.md)**: The 10-Milestone Master Curriculum & Architecture.
- ðŸŽ“ **[LEARNING_GUIDELINES.md](./docs/LEARNING_GUIDELINES.md)**: Pair-programming operating model (You build, I guide).
- ðŸ“‹ **[setup_info.md](./setup_info.md)**: Technical audit of the current environment, tooling decisions, and foundational implementation.

---

## Architecture & Unified Codebase Layout

Rather than isolated toy micro-repos, this repository is built as **one cohesive, production system** where each module progressively establishes a key architectural layer:

```text
Learning/Python/
â”œâ”€â”€ README.md                      # Unified repository guide & architecture entrypoint
â”œâ”€â”€ ROADMAP.md                     # Master 10-Milestone Architectural Plan
â”œâ”€â”€ pyproject.toml                 # Single source of truth (PEP 517/518/621, Hatchling, Ruff, Mypy)
â”œâ”€â”€ uv.lock                        # Deterministic cross-platform lockfile
â”œâ”€â”€ .gitignore                     # Production Git ignore rules
â”‚
â”œâ”€â”€ docs/modules/                  # Detailed Architectural Milestone Guides:
â”‚   â”œâ”€â”€ 01_tooling_typing_pydantic.md
â”‚   â”œâ”€â”€ 02_asyncio_concurrency_resilience.md
â”‚   â”œâ”€â”€ 03_fastapi_database_clean_architecture.md
â”‚   â”œâ”€â”€ 04_testing_paradigms_testcontainers.md
â”‚   â”œâ”€â”€ 05_langchain_enterprise_rag.md
â”‚   â”œâ”€â”€ 06_langgraph_multiagent_workflows.md
â”‚   â”œâ”€â”€ 07_production_containers_images.md
â”‚   â”œâ”€â”€ 08_orchestration_cloud_infrastructure.md
â”‚   â”œâ”€â”€ 09_cicd_release_engineering.md
â”‚   â””â”€â”€ 10_observability_sre_cloud_operations.md
â”‚
â”œâ”€â”€ src/cloud_platform/            # The Unified Production Package
â”‚   â”œâ”€â”€ __init__.py
â”‚   â”œâ”€â”€ core/                      # M1 & M2: Pydantic Settings, Typing, Protocols, Async Engine, Resilience
â”‚   â”‚   â”œâ”€â”€ config.py              # 12-factor configuration & secret management
â”‚   â”‚   â”œâ”€â”€ protocols.py           # Structural typing interfaces (typing.Protocol)
â”‚   â”‚   â”œâ”€â”€ decorators.py          # Type-safe Generics & ParamSpec decorators
â”‚   â”‚   â””â”€â”€ concurrency.py         # Structured concurrency, TaskGroups & queues
â”‚   â”œâ”€â”€ domain/                    # M1 & M3: Pure domain models, entities, validation
â”‚   â”œâ”€â”€ infrastructure/            # M3: PostgreSQL (SQLAlchemy 2.0 Async), Redis, Alembic
â”‚   â”œâ”€â”€ api/                       # M3: FastAPI routers, dependencies, middlewares, schemas
â”‚   â”œâ”€â”€ ai/                        # M5 & M6: AI systems & workflows
â”‚   â”‚   â”œâ”€â”€ rag/                   # M5 Subproject: LangChain LCEL, pgvector hybrid search, SSE
â”‚   â”‚   â””â”€â”€ agents/                # M6 Subproject: LangGraph multi-agent, checkpointing, HITL
â”‚   â””â”€â”€ observability/             # M10: OpenTelemetry tracing, Prometheus RED metrics, structlog
â”‚
â”œâ”€â”€ tests/                         # M4: Comprehensive Testing Suite
â”‚   â”œâ”€â”€ unit/                      # Fast in-memory unit tests
â”‚   â”œâ”€â”€ property/                  # Hypothesis generative property tests
â”‚   â”œâ”€â”€ integration/               # Testcontainers (Postgres, Redis)
â”‚   â””â”€â”€ performance/               # Locust load test scenarios
â”‚
â”œâ”€â”€ migrations/                    # M3: Alembic async database migrations
â”œâ”€â”€ docker/                        # M7: Hardened multi-stage Dockerfile, Distroless runtime
â”œâ”€â”€ k8s/ & terraform/              # M8: Kubernetes manifests & AWS / GCP Terraform IaC
â””â”€â”€ .github/                       # M9: GitHub Actions CI/CD pipelines
```

---

## The 10 Progressive Modules & Milestones

| # | Milestone & Guide | Production Layer Built in `src/cloud_platform/` |
| :-: | :--- | :--- |
| **01** | [01: Tooling, Packaging, Typing & Pydantic v2](docs/modules/01_tooling_typing_pydantic.md) | `pyproject.toml`, `core/config.py`, `core/protocols.py`, `domain/models.py` |
| **02** | [02: Asyncio, Concurrency & Resilience](docs/modules/02_asyncio_concurrency_resilience.md) | `core/concurrency.py`, `core/resilience/` (TaskGroups, queues, circuit breakers) |
| **03** | [03: FastAPI, Async Database & Clean Architecture](docs/modules/03_fastapi_database_clean_architecture.md) | `api/`, `infrastructure/database/`, `infrastructure/cache/`, `migrations/` |
| **04** | [04: Testing Paradigms & Testcontainers](docs/modules/04_testing_paradigms_testcontainers.md) | `tests/unit/`, `tests/property/`, `tests/integration/` (Testcontainers) |
| **05** | [05: Subproject I â€” Enterprise RAG (LangChain)](docs/modules/05_langchain_enterprise_rag.md) | `ai/rag/` (LCEL pipeline, pgvector hybrid search, FastAPI SSE stream) |
| **06** | [06: Subproject II â€” Multi-Agent Workflows (LangGraph)](docs/modules/06_langgraph_multiagent_workflows.md) | `ai/agents/` (StateGraph, PostgreSQL checkpointing, HITL approval gate) |
| **07** | [07: Production Containers & Image Engineering](docs/modules/07_production_containers_images.md) | `docker/Dockerfile` (multi-stage, BuildKit uv cache, non-root Distroless) |
| **08** | [08: Container Orchestration & Cloud Infrastructure](docs/modules/08_orchestration_cloud_infrastructure.md) | `k8s/` manifests, `terraform/aws/`, `terraform/gcp/` (ECS/Cloud Run + Aurora/Cloud SQL) |
| **09** | [09: Enterprise CI/CD Automation & GitOps](docs/modules/09_cicd_release_engineering.md) | `.github/workflows/` (cached CI, private artifact publishing, Canary rollouts) |
| **10** | [10: Observability, SRE & Cloud Operations](docs/modules/10_observability_sre_cloud_operations.md) | `observability/` (OpenTelemetry traces, Prometheus RED metrics, `structlog`) |

---

## Toolchain Setup

We utilize **Astral `uv`** for universal, hermetic package and virtual environment management:

```bash
# Sync all dependencies and install the project in editable mode
uv sync --all-extras

# Run strict type checking across the entire repo
uv run mypy

# Run Ruff linter and formatter checks
uv run ruff check .
uv run ruff format --check .

# Run the test suite
uv run pytest
```
