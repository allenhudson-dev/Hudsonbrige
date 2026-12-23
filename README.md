# Hudsonbrige

**个人优先、社区共建的本地优先混合 AI 桌面自动化平台**  
**A personal-first, community-driven, local-first hybrid AI desktop automation platform.**

> **项目阶段 / Status: Early development — Alpha preparation**
>
> Hudsonbrige is under active design and development. The architecture and roadmap describe intended capabilities; they do not mean every feature is implemented, secure, or production-ready.

## 项目愿景 / Vision

Hudsonbrige aims to connect local AI capabilities and cloud AI models to a user-authorized Windows desktop, while keeping the human in control.

Hudsonbrige 致力于连接本地 AI 与云端 AI 模型，在用户明确授权的前提下协助完成 Windows 桌面工作，同时始终保留用户的控制权。

## 计划能力 / Planned capabilities

- **Web Console / 网页控制台** — task submission, progress, results, and desktop status.
- **AI Orchestration / AI 协作调度** — coordinate local models and supported cloud AI services.
- **Windows Agent / Windows 执行代理** — perform narrowly scoped, explicitly authorized local actions.
- **Live Observation / 实时观察** — view desktop activity where supported.
- **Human Takeover / 人工接管** — pause automation and return control to the user.
- **Permission & Audit / 权限与审计** — approval gates, traceable actions, and emergency stop.
- **Extensible Integrations / 可扩展集成** — browser, office, CAD, and other workflows over time.

These are project goals, not a claim that all features are currently available.

## Design principles / 设计原则

1. **Local-first** — keep local execution and sensitive data on the user's device whenever practical.
2. **Human-in-control** — the user can pause, stop, and take over.
3. **Security before convenience** — least privilege, explicit approvals, and auditable execution.
4. **Optional cloud models** — cloud providers are optional integrations; API access and free-tier availability depend on each provider's terms.
5. **No hidden bypasses** — do not bypass provider authentication, usage limits, operating-system security, or application safeguards.
6. **Community-driven** — accept issues and reviewed contributions while protecting users' machines and data.

## Planned architecture / 目标架构

- Web Console
- Relay and task lifecycle
- AI Orchestrator (local and cloud integrations)
- Permission and policy engine
- Windows Agent
- Test harnesses, documentation, and integrations

The architecture will evolve as implementation and security reviews progress.

## Development status / 开发状态

This repository currently contains project-level documentation and contribution guidance. Implementation modules will be added only after their source, dependencies, security posture, and tests have been reviewed.

Do not use this project to control a production machine until the relevant components have been implemented, independently reviewed, and tested in an isolated environment.

## Security

**Never commit** API keys, access tokens, passwords, private configuration, local databases, audit logs, task payloads, screenshots, personal file paths, or machine-specific identifiers.

See [SECURITY.md](SECURITY.md) for responsible vulnerability reporting.

## Contributing

Issues and pull requests are welcome as the project matures. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing.

## License

No license has been selected or granted yet. Until a license file is added, all rights are reserved by the applicable copyright holders. A proposed license will be published only after source ownership and third-party dependency review.
