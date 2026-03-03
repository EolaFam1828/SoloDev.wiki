# SoloDev

Build, observe, and repair software from one system.

SoloDev is an open-source DevOps platform built on [Gitness by Harness](https://github.com/harness/gitness) and extended with an AI remediation layer. It connects pipelines, runtime failures, security findings, and agent workflows to automated patch generation instead of leaving the operator to glue separate tools together.

<p align="center">
  <img src="assets/solodev-hero.svg" alt="SoloDev hero" width="920">
</p>

> Best entry path: [Home](Home.md), then [Why SoloDev](Why-SoloDev.md), then either [Getting Started](Getting-Started/Overview.md) or [Architecture Overview](Architecture/Overview.md).

## Start Here

### Understand the product

- [Home](Home.md)
- [Why SoloDev](Why-SoloDev.md)
- [Core Concepts](Core-Concepts/Overview.md)
- [Architecture Overview](Architecture/Overview.md)

### Run it locally

- [Getting Started](Getting-Started/Overview.md)
- [Quick Start](Getting-Started/Quick-Start.md)
- [First Pipeline](Getting-Started/First-Pipeline.md)
- [First Remediation](Getting-Started/First-Remediation.md)

### Explore the platform

- [Modules Overview](Modules/Overview.md)
- [Workflows Overview](Workflows/Overview.md)
- [API Overview](API/Overview.md)
- [Reference Overview](Reference/Overview.md)

### Contribute

- [Contributing Overview](Contributing/Overview.md)
- [Development Setup](Contributing/Development-Setup.md)
- [Coding Standards](Contributing/Coding-Standards.md)
- [Architecture Decisions](Contributing/Architecture-Decisions.md)

## Quick Install

```bash
git clone https://github.com/EolaFam1828/SoloDev.git
cd SoloDev
docker compose up -d
```

Open `http://localhost:3000`, create an account, then continue with [First Pipeline](Getting-Started/First-Pipeline.md) or [First Remediation](Getting-Started/First-Remediation.md).

## Documentation Hubs

- [Modules Overview](Modules/Overview.md): product surface from core platform to AI and agents.
- [API Overview](API/Overview.md): REST endpoints, events, and MCP integration.
- [Deployment Overview](Deployment/Overview.md): local, self-hosted, and scaling guidance.
- [Roadmap Overview](Roadmap/Overview.md): current state, milestones, and long-term direction.
- [Reference Overview](Reference/Overview.md): glossary, FAQ, and comparisons.

## Project Status

SoloDev is being built in the open. The core platform is real, the AI remediation loop already produces patches, and the MCP server exposes platform capabilities to agents. Some internal paths still reflect upstream Gitness heritage while the project continues to decouple.

## Open Source Provenance

SoloDev is a derivative of the Apache-2.0 licensed [Gitness repository by Harness](https://github.com/harness/gitness). Upstream attribution is preserved and derivative-work notices are maintained in [NOTICE](Legal/Notice.md).

## License

Apache License 2.0. See [License](Legal/License.md).
