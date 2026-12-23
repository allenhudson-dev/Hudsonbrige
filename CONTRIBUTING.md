# Contributing to Hudsonbrige

Thank you for your interest in Hudsonbrige. The project is personal-first and will grow into a community-driven project through reviewed contributions.

## Before you start

- Read the project [README](README.md) and [SECURITY](SECURITY.md) guidance.
- Search existing Issues and Pull Requests before opening a new one.
- For substantial changes, open an Issue first to discuss the design and scope.
- Do not assume that a proposed feature is already implemented or approved.

## Contribution workflow

1. Fork the repository.
2. Create a focused branch from `main`.
3. Make a small, clearly scoped change.
4. Add or update tests and documentation where appropriate.
5. Run relevant checks and describe the results accurately.
6. Open a Pull Request with the motivation, design, testing performed, risks, and any compatibility impact.

## Security-sensitive changes

Changes involving authentication, tokens, process execution, filesystem access, network access, desktop control, permissions, leases, or privilege boundaries require extra scrutiny.

- Never add arbitrary shell or code execution as a convenience feature.
- Never weaken approval, audit, isolation, or emergency-stop controls without an explicit design review.
- Do not include real credentials, user data, machine logs, or private configuration in tests or examples.
- Prefer isolated tests with temporary directories and disposable test databases.
- Explain failure modes and recovery behavior.

Please report vulnerabilities privately as described in [SECURITY.md](SECURITY.md), not in a public Issue.

## Pull Request checklist

- [ ] The change has a clear, limited purpose.
- [ ] Documentation is updated.
- [ ] Tests were added or updated where appropriate.
- [ ] Test results and limitations are stated truthfully.
- [ ] No secrets, personal data, or machine-specific paths are included.
- [ ] Security and compatibility implications are described.

## Maintainers

The project owner retains responsibility for project direction and final release decisions. A Pull Request is a proposal; it is not merged automatically.
