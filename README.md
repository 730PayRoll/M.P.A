# M.P.A — Multi-Platform Assistant

A full-stack, approval-based AI assistant foundation with web and desktop interfaces, specialist agents, persistent workspace memory, business tools, and voice/text interaction.

> **Status:** Working foundation, not yet an audited production SaaS release. Review `SECURITY.md` and the deployment checklist before exposing an instance to the public internet.

## Source package handoff

The source archive is supplied separately as `mpa-platform-source.zip`. Upload that file to the repository root on this branch to make it available alongside this README, then open a pull request to `main`.

## What is included in the source archive

- FastAPI backend with authentication, workspace-aware APIs, database models and migrations
- Next.js web application for chat, projects, memory, approvals, websites, products, orders, billing and audit history
- OpenAI Responses API integration with specialist agent routing and tool execution
- Human approval queue for consequential actions
- Website drafting and preview workflow
- PostgreSQL schema, SQLite test/local support, Redis-backed rate limiting
- Docker Compose, Caddy reverse-proxy configuration and CI workflow
- Tauri desktop application wrapper
- Stripe billing integration points and deployment-provider integration points
- Automated backend tests

## Development notes

See `mpa-platform/README.md` inside the archive for setup, environment variables, architecture, and deployment notes. The Python backend suite currently passes **18 tests** in the local validation run. Frontend production build and live provider integration testing remain to be completed.

## Safety model

The assistant is designed around explicit human approval for consequential actions. Do not disable approval checks for external actions without implementing a suitable policy and audit trail. AI-generated code is stored/exported; this foundation does not provide a secure arbitrary-code execution sandbox.

## Production readiness

Before commercial launch, complete the security and release work documented in `mpa-platform/README.md` and `SECURITY.md`, including identity hardening (email verification, recovery and MFA), subscription entitlement enforcement, isolated execution where needed, provider integration tests, observability, backups and restore drills, legal/privacy review and independent penetration testing.

## License

No license has been assigned yet. All rights are reserved by the repository owner unless a license is added.