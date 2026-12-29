# VSSW Frontend Context (React PWA)

Starting point for a frontend project's `AGENTS.md`. Fill the placeholders, delete this line, and add a `CLAUDE.md` next to it holding the one line `@AGENTS.md`.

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
@docs/rules/rules/web.md
@docs/rules/rules/app.md

Say so before deviating. Never edit the vendored copy —
change it upstream and pull.

The stack, PWA setup, local-first storage, accessibility, resilience, testing and
formatting are all defined there. **Do not restate them here.** This file carries
only what is specific to *this* application.

## This application

- **What it does:** <one paragraph>
- **Local data:** <what is stored on the device, and the conflict rule>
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

- <the design system, the fixture data, the generated files>

## Skills

Use the installed VSSW skills where they apply:
`vssw-scaffold-playwright-screenplay-test`, `vssw-integrate-google-form`,
`vssw-setup-git-hooks`,
`vssw-audit-project-compliance`, `vssw-improve-process`.
