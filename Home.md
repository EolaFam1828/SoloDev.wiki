# SoloDev

<p align="center">
  <img src="assets/solodev-hero.svg" alt="SoloDev hero" width="920">
</p>

<p align="center"><strong>AI-native DevOps for solo builders.</strong></p>

<p align="center">SoloDev extends <a href="https://github.com/harness/gitness">Gitness by Harness</a> with a closed-loop remediation layer that turns failures into patches.</p>

> New here? Read [Why SoloDev](Why-SoloDev), then [Core Concepts](Core-Concepts/Overview), then choose either [Getting Started](Getting-Started/Overview) to run it or [Architecture Overview](Architecture/Overview) to inspect the design.

## Start Here

### Understand the product

Read these first if you want the pitch, the mental model, and the system shape.

- [Why SoloDev](Why-SoloDev)
- [Core Concepts](Core-Concepts/Overview)
- [Architecture Overview](Architecture/Overview)

### Run it locally

Use this path if your goal is to get a working instance and see the first platform loops.

- [Getting Started](Getting-Started/Overview)
- [Quick Start](Getting-Started/Quick-Start)
- [First Pipeline](Getting-Started/First-Pipeline)
- [First Remediation](Getting-Started/First-Remediation)

### See the loop in action

Use these pages if you want examples before implementation detail.

- [The SoloDev Loop](Core-Concepts/The-SoloDev-Loop)
- [Workflows Overview](Workflows/Overview)
- [AI Layer Overview](Modules/AI-Layer/Overview)
- [Pipeline Failure Remediation](Workflows/Pipeline-Failure-Remediation)

### Explore the platform surface

Use these pages if you are evaluating capability breadth, APIs, or agent integration.

- [Modules Overview](Modules/Overview)
- [API Overview](API/Overview)
- [Reference Overview](Reference/Overview)
- [Roadmap Overview](Roadmap/Overview)

### Contribute to the project

Use this path if you want to work on SoloDev itself.

- [Contributing Overview](Contributing/Overview)
- [Development Setup](Contributing/Development-Setup)
- [Coding Standards](Contributing/Coding-Standards)
- [Architecture Decisions](Contributing/Architecture-Decisions)

---

## What Makes SoloDev Different

- It keeps source control, pipelines, runtime signals, findings, and remediation in one platform.
- It connects operational failures directly to AI patch generation instead of leaving the developer to bridge tools manually.
- It supports both human review and MCP-connected agent workflows.
- It stays open source and self-hostable.

---

## Documentation Hubs

- [Core Concepts](Core-Concepts/Overview): the mental model, terminology, and design rules.
- [Architecture](Architecture/Overview): layers, data flow, topology, and implementation mapping.
- [Modules](Modules/Overview): the product surface grouped from core platform to AI and agents.
- [Workflows](Workflows/Overview): end-to-end examples of the remediation loop in action.
- [API](API/Overview): REST endpoints, events, authentication, and MCP access.
- [Getting Started](Getting-Started/Overview): installation, first-run setup, and first loops.
- [Deployment](Deployment/Overview): local, self-hosted, and scaling guidance.
- [Contributing](Contributing/Overview): setup, standards, and contribution flow.
- [Reference](Reference/Overview): glossary, FAQ, and comparisons.

## Quick Start

```bash
git clone https://github.com/EolaFam1828/SoloDev.git
cd SoloDev
docker compose up -d
```

Open [http://localhost:3000](http://localhost:3000), create an account, then continue with [First Pipeline](Getting-Started/First-Pipeline) or [First Remediation](Getting-Started/First-Remediation).

<details>
<summary>Need the full map?</summary>

- [Why SoloDev](Why-SoloDev)
- [Core Concepts](Core-Concepts/Overview)
- [Architecture Overview](Architecture/Overview)
- [Modules Overview](Modules/Overview)
- [Workflows Overview](Workflows/Overview)
- [API Overview](API/Overview)
- [Getting Started](Getting-Started/Overview)
- [Deployment Overview](Deployment/Overview)
- [Roadmap Overview](Roadmap/Overview)
- [Contributing Overview](Contributing/Overview)
- [Reference Overview](Reference/Overview)

</details>

## License

Apache License 2.0. See [License](Legal/License).
