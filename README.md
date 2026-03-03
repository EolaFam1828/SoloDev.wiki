# SoloDev

Build, observe, and repair software from one system.

SoloDev is an open-source DevOps platform built on [Gitness by Harness](https://github.com/harness/gitness) and extended with an AI remediation layer. It connects pipelines, runtime failures, security findings, and agent workflows to automated patch generation instead of leaving the operator to glue separate tools together.

![SoloDev documentation map](assets/solodev-docs-map.svg)

## Start Here

| If you want to... | Read this first | Then continue with |
| --- | --- | --- |
| Understand the product | [Home](Home.md) | [Why SoloDev](Why-SoloDev.md) and [Core Concepts](Core-Concepts/Overview.md) |
| Inspect the system design | [Architecture Overview](Architecture/Overview.md) | [Modules Overview](Modules/Overview.md) and [API Overview](API/Overview.md) |
| Run it locally | [Getting Started](Getting-Started/Overview.md) | [Quick Start](Getting-Started/Quick-Start.md) and [First Pipeline](Getting-Started/First-Pipeline.md) |
| Contribute | [Contributing Overview](Contributing/Overview.md) | [Development Setup](Contributing/Development-Setup.md) and [Architecture Decisions](Contributing/Architecture-Decisions.md) |

## The Product Loop

![SoloDev loop](assets/solodev-loop.svg)

## Documentation

| Section | Focus | Entry page |
| --- | --- | --- |
| Product story | Why this exists and who it is for | [Why SoloDev](Why-SoloDev.md) |
| Mental model | Core concepts and terminology | [Core Concepts](Core-Concepts/Overview.md) |
| System design | Layers, topology, and flow | [Architecture Overview](Architecture/Overview.md) |
| Capabilities | Modules across platform, AI, and agents | [Modules Overview](Modules/Overview.md) |
| Scenarios | End-to-end workflows | [Workflows Overview](Workflows/Overview.md) |
| Interfaces | REST, events, and MCP | [API Overview](API/Overview.md) |
| Operations | Install, deploy, and scale | [Getting Started](Getting-Started/Overview.md) and [Deployment Overview](Deployment/Overview.md) |
| Project context | Roadmap, reference, and contribution flow | [Roadmap Overview](Roadmap/Overview.md), [Reference Overview](Reference/Overview.md), and [Contributing Overview](Contributing/Overview.md) |

## Quick Install

```bash
git clone https://github.com/EolaFam1828/SoloDev.git
cd SoloDev
docker compose up -d
```

Open `http://localhost:3000`, create an account, then continue with [First Pipeline](Getting-Started/First-Pipeline.md) or [First Remediation](Getting-Started/First-Remediation.md).

## Project Status

SoloDev is being built in the open. The core platform is real, the AI remediation loop already produces patches, and the MCP server exposes platform capabilities to agents. Some internal paths still reflect upstream Gitness heritage while the project continues to decouple.

## Open Source Provenance

SoloDev is a derivative of the Apache-2.0 licensed [Gitness repository by Harness](https://github.com/harness/gitness). Upstream attribution is preserved and derivative-work notices are maintained in [NOTICE](Legal/Notice.md).

## License

Apache License 2.0. See [License](Legal/License.md).
