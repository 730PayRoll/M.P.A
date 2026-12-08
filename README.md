# M.P.A — Multi-Platform Assistant

A full-stack, approval-based AI assistant foundation with web and desktop interfaces, specialist agents, persistent workspace memory, and voice/text interaction.

## Source package

The complete source package is available at [`mpa-platform-source.zip`](./mpa-platform-source.zip). Download and extract it to get the application source tree (`mpa-platform/`). The archive includes the backend, Next.js web frontend, Tauri desktop wrapper, database schema and migrations, deployment configuration, tests, and CI workflow.

## Included capabilities

- FastAPI backend and workspace-aware APIs
- Next.js web application for chat, projects, memory, approvals, website drafts, products, orders, billing, and audit history
- OpenAI Responses API integration with specialist-agent routing and tool calling
- Human approval queue for consequential actions
- Persistent workspace memory
- Website drafting and preview workflow
- PostgreSQL schema, SQLite local/test support, and Redis-backed rate limiting
- Docker Compose and Caddy reverse-proxy configuration
- Tauri desktop application wrapper
- Stripe billing and deployment-provider integration points
- Backend automated tests

## Run locally

1. Download and extract `mpa-platform-source.zip`.
2. Open a terminal in the extracted `mpa-platform` directory.
3. Copy `.env.example` to `.env` and configure the required secrets and provider credentials. Keep `.env` private and never commit it.
4. Start the development stack with `docker compose up --build`.
5. Follow the service URLs and setup notes in `mpa-platform/README.md`.

For backend-only tests, install `backend/requirements-dev.txt` in a virtual environment and run `pytest` from the project root. The current local validation recorded 18 passing backend tests. A full frontend production build and live provider integration testing still need to be completed.

## Safety and production status

This is a substantial working foundation, not an audited production SaaS release. Consequential external actions are designed to require human approval. The current code does not provide a secure arbitrary-code execution sandbox, full-duplex realtime voice with wake-word activation, or a completed security/compliance programme.

Before a public SaaS launch, complete the release checklist in `mpa-platform/README.md` and `mpa-platform/SECURITY.md`: email verification and account recovery, MFA, subscription entitlement enforcement, per-workspace provider credentials, provider integration tests, isolated code execution where required, observability and alerting, backups and restore drills, privacy/terms review, and independent penetration testing.

## License

No open-source license has been assigned. Unless the repository owner adds one, all rights are reserved.