# VSSW Monorepo Context (Full-Stack)

Starting point for a full-stack monorepo's `AGENTS.md`. Fill the placeholders, delete this line, and add a `CLAUDE.md` next to it holding the one line `@AGENTS.md`.

## Conventions

Follow the engineering rules, vendored at `docs/rules/` and loaded here. Remove a
line that does not apply (`docs/rules/README.md` says which do). If your tool does not expand the `@` lines
below, open and read each of those files before you start.

@docs/rules/rules/core.md
@docs/rules/rules/security.md
@docs/rules/rules/operations.md
@docs/rules/rules/testing.md
@docs/rules/rules/docs.md
@docs/rules/rules/stack.md
@docs/rules/rules/subsystems.md
@docs/rules/rules/data.md
@docs/rules/rules/jvm.md
@docs/rules/rules/web.md
@docs/rules/rules/app.md

Say so before deviating. Never edit the vendored copy —
change it upstream and pull.

Stack, architecture, API conventions, testing, formatting and repo layout are all
defined there. **Do not restate them here.** This file carries only what is
specific to *this* repository.

Process conventions the rules do not cover — git workflow, squash and
merge, definition of done — are in the Playbook.

## This repository

- **What it does:** <one paragraph>
- **Layout:** <apps/*, packages/*, backend/ — what lives where>
- **Deliberate deviations:** <none yet — record each, with an ADR under docs/adr/>

## Commands

```bash
./run setup       # <verify every command before committing this file>
./run dev
./run build
./run test        # format and fix, lint, unit tests
./run verify      # the done-check
sonar-check       # last: the SonarQube quality gate (core.md)
```

Shared parts (idempotency, error mapping, the API client) are listed in `docs/subsystems.md`.
Read it before building one.

## Gotchas

- <cross-cutting concerns: shared types, generated clients, the order things build in>

## Skills

Use the installed VSSW skills where they apply: `vssw-bootstrap-project` for a new
repository, then the frontend and backend skills listed in `frontend.md` and
`backend.md`, and `vssw-audit-project-compliance` across the whole repository.
