# Infrastructure Automation - Private-System Case Study

**Infrastructure automation · Python / SSH · Linux / systemd · Health monitoring**

[Architecture](#safe-architecture) · [Engineering decisions](docs/engineering-decisions.md) · [Security boundaries](docs/security.md) · [Engineering portfolio](https://github.com/shayan1019)

A case study in controlled remote-service orchestration, health checks and recovery. This public repository contains architecture documentation rather than deployable infrastructure.

![Infrastructure Automation](assets/infra-automation-hero.png)

> A public-safe engineering case study of Python automation for secure provisioning, service health, and resilient infrastructure operations.

This repository describes engineering work around Python automation, SSH/Paramiko orchestration, Linux/systemd service management, Cloudflare and ArvanCloud APIs, SQLite state, and a Telegram provisioning interface. It is intentionally an architecture showcase: production topology, server details, routes, customer data, secrets, and operational configurations remain private.

## What I engineered

- Idempotent Python orchestration patterns for remote Linux services.
- SSH/Paramiko execution boundaries and validation before configuration changes.
- Provider API integration for infrastructure records and service automation.
- Health-check, failover, and operator-alerting concepts.
- Subscriber/provisioning workflows with a privacy boundary around customer data.

## Safe architecture

```mermaid
flowchart LR
    Operator[Operator workflow] --> Control[Python control service]
    Control --> SSH[SSH / Paramiko orchestration]
    Control --> Provider[Cloud provider API boundary]
    Control --> State[SQLite application state]
    Control --> Notify[Telegram notification boundary]
    SSH --> Services[Linux and systemd services]
    Services --> Health[Health checks]
    Health --> Control
```

Read [engineering decisions](docs/engineering-decisions.md) and [security boundaries](docs/security.md).

## Public/private boundary

No server addresses, domains, customer records, keys, UUIDs, configurations, routes, deployment scripts, backups, or operational instructions are published here. The examples are conceptual and cannot provision an infrastructure system.

## Visual overview

![Infrastructure automation workflow](assets/infra-automation-workflow.png)

## Demo and screenshots

No screenshots are included because any realistic dashboard or configuration view would risk exposing operational data. See `examples/provisioning-flow.md` for a deliberately abstract workflow.

## Explore and give feedback

This is a public engineering showcase, not an installable product. If you find the architecture useful, consider starring the repository. Questions and non-sensitive feedback are welcome through [GitHub Issues](https://github.com/shayan1019/vpn-infrastructure-automation/issues). Please do not request or post private operational data.

## License

MIT for the documentation and conceptual examples in this repository only. The original operational implementation is private.
