# Current State

> **Status as of March 2026:** This page reflects the actual runtime state of SoloDev.
> GitHub Actions are disabled; local `make verify` is the active contributor gate.
> Pipelines, quality gates, health monitors, feature flags, and tech debt are implemented
> as API/MCP surfaces but are not yet daily-driver-ready in the dashboard.

## Component Maturity

| Component | Status | Notes |
|-----------|--------|-------|
| Core platform (Gitness fork) | **Forked / compiling** | SCM, Pipelines (Drone-based), Gitspaces, Registry — all inherited |
| Web dashboard | **Implemented** | React/TypeScript UI with module pages and summary dashboard |
| AI remediation API | **Implemented** | CRUD endpoints, status tracking, trigger sources, patch storage |
| AI Worker (LLM integration) | **Implemented** | Background poller, calls LLM, parses diff + confidence |
| LLM provider support | **Implemented** | Anthropic, OpenAI, Google Gemini, Ollama (local) |
| Error Tracker | **Implemented** | Error groups, occurrences, fingerprinting, severity classification |
| Error-to-AI Bridge | **Implemented** | Auto-creates remediation tasks from errors and pipeline failures |
| Security Scanner | **Implemented** | SAST, SCA, secret scanning, finding tracking |
| Security → remediation bridge | **Implemented** | Scan findings auto-trigger remediation tasks |
| Quality Gates | **Implemented** | Rule CRUD, evaluation engine, coverage/complexity/style policies |
| Solo Gate Engine | **Implemented** | Strict/balanced/prototype enforcement modes |
| Health Monitor | **Implemented** | HTTP endpoint checks, uptime tracking, result history |
| Feature Flags | **Implemented** | Boolean and multivariate flags per space |
| Tech Debt Tracker | **Implemented** | Item CRUD, severity, categorization |
| Auto-Pipeline | **Implemented** | Stack detection, CI/CD YAML generation from file paths |
| MCP Server | **Implemented** | 16 atomic tools, 5 compound tools, 7 resources, 5 prompts, stdio + HTTP |
| Context Engine v1 | **Implemented** | Structured context bundles with provenance tracking; replaces raw string prompts |
| Validation Service | **Implemented** | Pipeline-based validation of applied remediations with background poller |
| Remediation Metrics | **Implemented** | Time-windowed metrics: success rate, avg confidence, MTTF, by-trigger breakdown |
| Vector retrieval (Code Context Engine v2) | **Planned** | Embedding-based search for richer LLM context |
| Draft-PR delivery | **Implemented** | `POST /remediations/{id}/apply` creates fix branch + draft PR |
| Auto-merge (Agent Controller) | **Planned** | Configurable auto-merge for high-confidence patches |
| Signal Correlator | **Planned** | Cross-signal correlation between errors, failures, and metrics |
| Multi-agent MCP orchestration | **Planned** | Coordinate multiple AI agents across platform operations |
| Self-healing pipelines | **Planned** | Detect failure → generate fix → re-run pipeline automatically |

## What Works End-to-End Today

1. Report an error → Error Bridge creates remediation → AI Worker generates patch → Developer reviews
2. Run a security scan → Findings trigger remediation → AI Worker generates patch → Developer reviews
3. Detect stack → Generate pipeline YAML → Execute pipeline
4. AI agent connects via MCP → Uses tools to interact with all modules
5. Configure quality gates → Evaluate code → Solo Gate enforces based on mode
6. Completed remediation → `apply` endpoint → Fix branch + draft PR on target repo
7. Applied remediation → `validate` endpoint → Pipeline runs on fix branch → Poller tracks result
8. Dashboard shows loop health (awaiting apply, awaiting validation, validation failed)
9. Dashboard shows 30-day remediation metrics (success rate, avg confidence, MTTF)
10. Context engine builds provenance-tracked bundles for AI prompts

## What Does Not Work Yet

1. Auto-triggered PR creation on remediation completion (requires explicit apply call)
2. Auto-merge for high-confidence patches
3. Self-healing pipeline loop (fix → re-run → verify fully automated)
4. Vector-based code retrieval for richer AI context (Context Engine v2)
5. Cross-signal correlation
6. Multi-agent orchestration

## Known Limitations

- Binary and some CLI commands still use the `gitness` name from upstream
- Finding status update route is not yet registered in the router
- Health check → remediation path is not yet connected
- No external webhook or notification delivery
- GitHub Actions CI is disabled; local `make verify` is the active gate
- Dashboard surfaces for pipelines, quality, health, feature flags, and tech debt are catalog-level, not daily-driver-ready
- MCP tool/resource/prompt counts are coded, not runtime-gated (the wiki lists fixed numbers)
