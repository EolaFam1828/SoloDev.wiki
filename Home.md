# SoloDev

Build, observe, and repair software from one system.

SoloDev is an open-source DevOps platform built on [Gitness by Harness](https://github.com/harness/gitness) and extended with an AI remediation layer. Instead of forcing you to stitch together Git hosting, pipelines, error tracking, security findings, and patch generation across separate tools, SoloDev keeps the loop in one place.

![SoloDev documentation map](assets/solodev-docs-map.svg)

> Best first read for most people: [Why SoloDev](Why-SoloDev), then [Core Concepts](Core-Concepts/Overview), then either [Getting Started](Getting-Started/Overview) to run it or [Architecture Overview](Architecture/Overview) to inspect the design.

## Choose Your Path

| If you want to... | Start here | Then go to |
| --- | --- | --- |
| Understand the product | [Why SoloDev](Why-SoloDev) | [Core Concepts](Core-Concepts/Overview)<br>[Architecture Overview](Architecture/Overview) |
| Get it running fast | [Getting Started](Getting-Started/Overview) | [Quick Start](Getting-Started/Quick-Start)<br>[First Pipeline](Getting-Started/First-Pipeline) |
| Understand how AI remediation works | [The SoloDev Loop](Core-Concepts/The-SoloDev-Loop) | [Workflows Overview](Workflows/Overview)<br>[AI Layer Overview](Modules/AI-Layer/Overview) |
| Explore the product surface | [Modules Overview](Modules/Overview) | [API Overview](API/Overview)<br>[Reference Overview](Reference/Overview) |
| Contribute to the project | [Contributing Overview](Contributing/Overview) | [Development Setup](Contributing/Development-Setup)<br>[Architecture Decisions](Contributing/Architecture-Decisions) |

## The SoloDev Loop

![SoloDev loop](assets/solodev-loop.svg)

## Documentation Map

| Section | What it covers | Best entry point |
| --- | --- | --- |
| [Core Concepts](Core-Concepts/Overview) | The mental model, vocabulary, and design rules behind the platform. | [Overview](Core-Concepts/Overview) |
| [Architecture](Architecture/Overview) | System layers, data flow, topology, and implementation mapping. | [Overview](Architecture/Overview) |
| [Modules](Modules/Overview) | Product capabilities grouped from core platform to AI and agents. | [Overview](Modules/Overview) |
| [Workflows](Workflows/Overview) | End-to-end examples that show the loop in action. | [Overview](Workflows/Overview) |
| [API](API/Overview) | REST endpoints, events, authentication, and MCP integration. | [Overview](API/Overview) |
| [Getting Started](Getting-Started/Overview) | Installation, first-run steps, and first platform loops. | [Overview](Getting-Started/Overview) |
| [Deployment](Deployment/Overview) | Local, self-hosted, and scaling guidance. | [Overview](Deployment/Overview) |
| [Roadmap](Roadmap/Overview) | Current state, milestones, and long-term direction. | [Overview](Roadmap/Overview) |
| [Contributing](Contributing/Overview) | Setup, coding standards, and project contribution flow. | [Overview](Contributing/Overview) |
| [Reference](Reference/Overview) | FAQ, glossary, and comparisons for fast lookup. | [Overview](Reference/Overview) |

## Quick Start

```bash
git clone https://github.com/EolaFam1828/SoloDev.git
cd SoloDev
docker compose up -d
```

Open [http://localhost:3000](http://localhost:3000), create an account, then continue with [First Pipeline](Getting-Started/First-Pipeline) or [First Remediation](Getting-Started/First-Remediation).

## License

Apache License 2.0. See [License](Legal/License).
