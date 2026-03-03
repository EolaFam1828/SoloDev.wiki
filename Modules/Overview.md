# Modules Overview

This section maps the product surface area. If you want to understand what exists in SoloDev and how the pieces fit together, start here before reading individual module pages.

## Module Groups

### Core Platform

The inherited Gitness foundation: source code, CI/CD, development environments, artifacts, and built-in platform security.

- [Source Control](Core-Platform/Source-Control)
- [Pipelines](Core-Platform/Pipelines)
- [Gitspaces](Core-Platform/Gitspaces)
- [Registry](Core-Platform/Registry)
- [Security](Core-Platform/Security)

### AI Layer

The intelligence stack that turns platform signals into patches.

- [Overview](AI-Layer/Overview)
- [Context Engine](AI-Layer/Context-Engine)
- [LLM Adapters](AI-Layer/LLM-Adapters)
- [Prompt Templates](AI-Layer/Prompt-Templates)
- [Validation Engine](AI-Layer/Validation-Engine)

### Signal System

The modules that detect problems and collect runtime evidence.

- [Overview](Signal-System/Overview)
- [Error Tracker](Signal-System/Error-Tracker)
- [Error Bridge](Signal-System/Error-Bridge)
- [Health Monitor](Signal-System/Health-Monitor)
- [Telemetry](Signal-System/Telemetry)

### Remediation System

The layer that stores, scores, and applies AI-generated fixes.

- [AI Auto-Remediation](Remediation-System/AI-Auto-Remediation)
- [Patch Generation](Remediation-System/Patch-Generation)
- [Confidence Scoring](Remediation-System/Confidence-Scoring)
- [Approval Workflow](Remediation-System/Approval-Workflow)

### Developer Experience

Opinionated controls for solo operators who still need quality discipline.

- [Solo Gate](Developer-Experience/Solo-Gate)
- [Quality Gates](Developer-Experience/Quality-Gates)
- [Tech Debt](Developer-Experience/Tech-Debt)
- [Insights](Developer-Experience/Insights)

### Agent System

MCP-native tooling for AI agents and automation.

- [Overview](Agent-System/Overview)
- [MCP Server](Agent-System/MCP-Server)
- [Agent Workflows](Agent-System/Agent-Workflows)
- [External Tooling](Agent-System/External-Tooling)

## Best Reading Order

1. [Core Platform](Core-Platform/Source-Control) to understand the inherited Gitness foundation.
2. [Signal System Overview](Signal-System/Overview) to see how SoloDev captures failure signals.
3. [AI Layer Overview](AI-Layer/Overview) to see how context becomes a patch.
4. [AI Auto-Remediation](Remediation-System/AI-Auto-Remediation) to see how the fix is stored and approved.
5. [Agent System Overview](Agent-System/Overview) if you want AI tools to operate the platform directly.

## Continue With

- [Architecture Overview](../Architecture/Overview)
- [Workflows Overview](../Workflows/Overview)
- [API Overview](../API/Overview)
