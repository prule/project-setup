# VSSW Backend Context (Kotlin/Spring Boot)

Starting point for a backend service's `CLAUDE.md`. Fill the placeholders and delete this line.

## Conventions

Follow the engineering rules, vendored at `docs/rules/` and loaded here. Remove a
line that does not apply (`docs/rules/README.md` says which do).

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
./gradlew build                   # <verify before committing this file>
./gradlew spotlessApply           # format
./gradlew detekt                  # lint
./gradlew test jacocoTestReport   # tests, with the coverage report sonar-check reads
sonar-check                       # last: the SonarQube quality gate (core.md)
```

## Gotchas

- <the slow suite, the service that must be running, the generated files>

## Skills

Use the installed VSSW skills where they apply: `vssw-scaffold-idempotent-api`,
`vssw-scaffold-hateoas-feature-flag`, `vssw-generate-db-migration`,
`vssw-setup-git-hooks`, `vssw-audit-project-compliance`.
