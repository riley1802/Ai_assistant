# Local AI System — Product Requirements Document

A comprehensive PRD for building a privacy-first, locally-hosted AI assistant with voice control, agentic autonomy, knowledge retrieval, and mobile connectivity.

## Quick Navigation

| # | Section | Description |
|---|---------|-------------|
| 01 | [Vision & Scope](docs/01_vision_and_scope/00_index.md) | Mission, goals, users, scope, risks, glossary |
| 02 | [System Architecture](docs/02_system_architecture/00_index.md) | Components, data flow, tech stack, plugins |
| 03 | [AI Models & Inference](docs/03_ai_models_and_inference/00_index.md) | Model strategy, inference engine, prompts, fine-tuning |
| 04 | [Data Management](docs/04_data_management/00_index.md) | Vector DB, knowledge base, chat history, backup |
| 05 | [API Design](docs/05_api_design/00_index.md) | REST, WebSocket, gRPC, CLI, SDKs |
| 06 | [User Interface](docs/06_user_interface/00_index.md) | Web, desktop, mobile, terminal, voice, UX flows |
| 07 | [Features](docs/07_features/00_index.md) | Chat, docs, code, search, agents, voice, RAG, mobile |
| 08 | [Privacy & Security](docs/08_privacy_and_security/00_index.md) | Threat model, encryption, auth, compliance |
| 09 | [Integration](docs/09_integration/00_index.md) | File system, dev tools, smart home, MCP |
| 10 | [Deployment & Operations](docs/10_deployment_and_operations/00_index.md) | Install, config, Docker, monitoring |
| 11 | [Testing](docs/11_testing/00_index.md) | Unit, integration, e2e, AI eval, performance |
| 12 | [Performance](docs/12_performance/00_index.md) | SLAs, optimization, GPU acceleration |
| 13 | [Project Management](docs/13_project_management/00_index.md) | Roadmap, releases, decision log |
| 14 | [Appendices](docs/14_appendices/00_index.md) | References, competitive analysis, changelog |
| 15 | [Logging & Observability](docs/15_logging_and_observability/00_index.md) | Logging, metrics, tracing, alerting |
| 16 | [Developer Experience](docs/16_developer_experience/00_index.md) | Contributing, code style, CI/CD, community |

> **Full table of contents**: [docs/00_master_index.md](docs/00_master_index.md)

## Organization Principles

- All docs live under `docs/` with numbered prefixes for deterministic ordering
- Every directory has a `00_index.md` serving as a local table of contents
- Maximum nesting depth: 3 levels (`docs/section/file.md`)
- See [CLAUDE.md](CLAUDE.md) for full conventions
