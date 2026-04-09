# Backend Project Handoff Example

*Placeholder — a complete worked example of a backend service handoff package.*

This will demonstrate:
- A Node.js / Express + PostgreSQL + Prisma service
- Complete Snapshot Identity fields
- Monorepo topology (service is one package in a multi-package repo)
- Toolchain health (node, npm, psql, prisma)
- Runtime Dependency Map (database must start before service; Redis must be running for session storage)
- Command provenance for `npm run dev`, `npx prisma migrate dev`, `npm test`
- Gap report with a missing test database seed command gap
- Minimum validation checklist
- Pitfalls section (migration state mismatch, env variable injection order)
- Language context (Chinese user, English repo — bilingual escalation prompts)
- Project Standards & Conventions (PR squash-merge policy, no direct commits to main)
