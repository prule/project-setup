# VSSW Backend Context (Kotlin/Spring Boot)

Starting point for a backend service's `AGENTS.md`. Fill the placeholders, delete this line, and add a `CLAUDE.md` next to it holding the one line `@AGENTS.md`.

## Conventions

Follow the engineering rules, vendored at `docs/rules/` and loaded here. Remove a
line that does not apply (`docs/rules/README.md` says which do). If your tool does not expand the `@` lines
below, open and read each of those files before you start.

@docs/rules/rules/core.md
@docs/rules/rules/security.md
@docs/rules/rules/operations.md
@docs/rules/rules/testing.md
@docs/rules/rules/docs.md
@docs/rules/rules/subsystems.md
@docs/rules/rules/data.md
@docs/rules/rules/jvm.md

Say so before deviating. Never edit the vendored copy —
change it upstream and pull.

The stack, architecture, API conventions, persistence, testing and operations
are all defined there. **Do not restate them here.** This file carries only what
is specific to *this* service.

## This service

- **What it does:** <one paragraph>
- **Domain:** <the aggregates and the invariants they protect>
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

- <the slow suite, the service that must be running, the generated files>

## Skills

Use the installed VSSW skills where they apply: `vssw-scaffold-idempotent-api`,
`vssw-scaffold-hateoas-feature-flag`, `vssw-generate-db-migration`,
`vssw-setup-git-hooks`, `vssw-audit-project-compliance`,
`vssw-improve-process`.
