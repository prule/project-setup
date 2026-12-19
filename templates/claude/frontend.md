# VSSW Frontend Context (React PWA)

Starting point for a frontend project's `CLAUDE.md`. Fill the placeholders and delete this line.

## Conventions

Follow the engineering rules, vendored at `docs/rules/` and loaded here. Remove a
line that does not apply (`docs/rules/README.md` says which do).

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
pnpm dev            # <verify every command before committing this file>
pnpm test:coverage  # unit, with the lcov report sonar-check reads
pnpm test:e2e       # Playwright, Serenity/JS Screenplay
pnpm lint           # oxlint
pnpm format
sonar-check         # last: the SonarQube quality gate (core.md)
```

## Gotchas

- <the design system, the fixture data, the generated files>

## Skills

Use the installed VSSW skills where they apply:
`vssw-scaffold-playwright-screenplay-test`, `vssw-integrate-google-form`,
`vssw-setup-git-hooks`,
`vssw-audit-project-compliance`.
