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
| Solo Gate Engine | **Implemented** | Strict/balanced/prototype enforcement modes; persisted config per space (`GET/PATCH /solo-gate/config`); gate-aware auto-apply + auto-merge suppression |
| Health Monitor | **Implemented** | HTTP endpoint checks, uptime tracking, result history, anomaly detection (latency spikes/drift, error bursts, flapping) |
| Feature Flags | **Implemented** | Boolean and multivariate flags per space |
| Tech Debt Tracker | **Implemented** | Item CRUD, severity, categorization |
| Auto-Pipeline | **Implemented** | Stack detection, CI/CD YAML generation from file paths |
| MCP Server | **Implemented** | 16 atomic tools, 5 compound tools, 7 resources, 5 prompts, stdio + HTTP |
| Context Engine v1 | **Implemented** | Structured context bundles with provenance tracking; replaces raw string prompts |
| Validation Service | **Implemented** | Pipeline-based validation of applied remediations with background poller |
| Remediation Metrics | **Implemented** | Time-windowed metrics: success rate, avg confidence, MTTF, by-trigger breakdown |
| Vector retrieval (Code Context Engine v2) | **Implemented** | TF-IDF feature hashing with cosine similarity; lazy repo indexing; `POST /vector-search/index`, `POST /vector-search/search`, `GET /vector-search/stats` |
| Draft-PR delivery | **Implemented** | `POST /remediations/{id}/apply` creates fix branch + draft PR |
| Auto-merge (Agent Controller) | **Implemented** | Validation poller auto-merges PR via `SOLODEV_AI_REMEDIATION_AUTO_MERGE_AFTER_VALIDATION` |
| Signal Correlator | **Implemented** | Cross-domain correlation: errors + pipeline failures + health checks + security findings → grouped incidents |
| Multi-agent MCP orchestration | **Implemented** | Agent sessions with role-based tool scoping; handoff protocol; workflow templates (self_heal, full_audit, continuous) |
| Webhook Notifications | **Implemented** | Remediation completed/applied events delivered to registered webhooks |
| Self-healing pipelines | **Implemented** | Pipeline failure watcher → error bridge → AI fix → auto-apply → auto-validate → auto-merge |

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
11. Health check failures (3+ consecutive) → Health Bridge creates remediation → AI Worker generates patch
12. Remediation completed/applied → Webhook notifications delivered to registered space webhooks
13. Pipeline failure → Watcher detects → Error bridge creates remediation → AI patch → Auto-apply → Auto-validate → Auto-merge
14. Validated remediation with auto-merge enabled → Squash-merge PR → Delete fix branch → Fully autonomous self-healing
15. Signal Correlator groups recent errors, pipeline failures, health degradation, and security findings into correlated incidents
16. Solo Gate config (strict/balanced/prototype) persisted per space → gate-aware auto-apply thresholds in AI worker → auto-merge suppressed in strict mode
17. Vector search: index repo code → TF-IDF embeddings → cosine similarity retrieval → related code included in AI remediation context as vector_search fragments
18. Multi-agent orchestration: agent sessions with role-based tool scoping (monitor/remediate/validate/triage) → handoff protocol → workflow templates (self_heal, full_audit, continuous)
19. Health check anomaly detection: Z-score spike detection, latency drift analysis, error burst detection, flapping detection → `GET /health-checks/anomalies`

## What Does Not Work Yet

1. ~~Auto-triggered PR creation~~ — Implemented via `SOLODEV_AI_REMEDIATION_AUTO_APPLY_MIN_CONFIDENCE` (confidence-based) and `SOLODEV_AI_REMEDIATION_CREATE_FIX_BRANCH` (unconditional)
2. ~~Auto-merge for high-confidence patches~~ — Implemented via `SOLODEV_AI_REMEDIATION_AUTO_MERGE_AFTER_VALIDATION` (squash-merge after validation passes)
3. ~~Self-healing pipeline loop~~ — Implemented: pipeline watcher (60s poll) → error bridge → AI fix → auto-apply + auto-validate
4. ~~Vector-based code retrieval for richer AI context (Context Engine v2)~~ — Implemented: TF-IDF feature hashing + cosine similarity, lazy repo indexing, integrated into context engine v2
5. ~~Cross-signal correlation~~ — Implemented: `GET /signals/correlate` groups signals by time window + entity into correlated incidents
6. ~~Multi-agent orchestration~~ — Implemented: agent sessions, role-based tool scoping, handoff protocol, workflow templates

## Known Limitations

- Binary and some CLI commands still use the `gitness` name from upstream
- Health check runner executes checks every 30s; failures auto-create remediations after 3 consecutive failures
- Webhook notifications fire for remediation events; other module events (errors, scans, health) not yet wired
- GitHub Actions CI is disabled; local `make verify` is the active gate
- Dashboard surfaces for pipelines, quality, health, feature flags, and tech debt are catalog-level, not daily-driver-ready
- MCP tool/resource/prompt counts are coded, not runtime-gated (the wiki lists fixed numbers)
