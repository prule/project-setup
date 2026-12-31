---
name: vssw-audit-project-compliance
description: >
  Audits the current project against the engineering rules and Playbook
  standards. Use this skill whenever asked to "audit the project",
  "check compliance", "find what's missing", or to check a project follows
  the standards, rules or constitution.
---

# Audit Project Compliance Skill

Run all three phases before prompting the user for anything.

## Phase 1: Detect the project

| The repo has | Read, besides `core.md`, `security.md`, `testing.md` and `docs.md` |
|---|---|
| `package.json` with React/Vite | `web.md`, `operations.md`, `subsystems.md`, `app.md` |
| Kotlin or Java with Gradle | `jvm.md`, `operations.md`, `subsystems.md` |
| `supabase/`, Flyway or any other database | `data.md` |
| `pyproject.toml` or Python scripts | `python.md` |
| `Package.swift` | `swift.md`, `app.md` |
| Electron in `package.json` | `electron.md`, `web.md`, `app.md` |
| a new project, or an offline-first web app | `stack.md` |

The files are in `docs/rules/rules/`; if the table in `docs/rules/README.md` differs, it wins. If `docs/rules/` is missing or out of date, read the files from [prule/engineering-rules](https://github.com/prule/engineering-rules) and report the vendored copy as a ❌. Then read the project's `AGENTS.md`, `CLAUDE.md` and ADRs.

A **deliberate deviation** is compliant when an ADR under `docs/adr/` records it: report it as ⚠️ *recorded*. One recorded only in `AGENTS.md`, `CLAUDE.md` or `openspec/config.yaml` is also ⚠️, with "write the ADR" as its fix. Only unrecorded departures are ❌.

## Phase 2: Scan

**Every bullet in each file you read is a criterion.** Go file by file, and skip a bullet only when its own condition ("in a repo that ships releases", "with a Spring Boot backend") is not met. Bullets about how to carry out a change ("Every change" in `core.md`) are not audited, except those the repo's history or configuration shows.

The list below says how to check the ones that are easy to miss or to pass wrongly. It does not replace the rules; where they differ, the rules win.

### Vendored rules
1. `docs/rules/` is a git subtree, and `AGENTS.md` lists every file that applies (`@docs/rules/rules/core.md`), tells tools that do not expand `@` lines to read each file, and says never to edit the copy. A `docs/constitution/` folder is the old principles: a ❌, replace it.
2. It is **unmodified** vs upstream: `git log --oneline -- docs/rules` shows only subtree commits.
3. It is excluded from the formatters, the linter, duplication checks and Renovate.

### Every repo (`core.md`, `security.md`, `docs.md`)
4. **`./run`** — executable, `set -euo pipefail`, shellcheck-clean, with `setup`, `dev`, `build`, `test` and `verify`. Each calls the build tool's own task. Run `CI=true ./run verify`: it passes, and `git status` shows no change.
5. **Hooks** — with a `package.json`: Husky, with lint-staged in `.husky/pre-commit`. Otherwise `.githooks/`, executable and registered by `./run setup`. Either way pre-commit formats **only staged files**, and pre-push runs `./run verify`. A `package.json` that exists only to run Husky is a ❌.
6. **CI** — calls `./run verify`, not the tools directly; Actions are pinned by digest; the stack's audit command fails on a high or critical vulnerability.
7. **Lint** — correctness rules, each an error or off; a warning is a ❌. Grep `NOSONAR`, `oxlint-disable`, `eslint-disable`, `@Suppress`, `noqa`, `type: ignore`, `@ts-ignore`, `swift-format-ignore`: each needs a reason on the same line. Duplication fails the build in a JVM or web repo.
8. **SonarQube** — `sonar-project.properties` names sources, tests and the coverage report, and the test run really writes that report. Run `sonar-check`. Not for Swift. If the server is down, say so under *not checked*.
9. **Versions** — every dependency is exact, with no `^`, `~` or `+`; the tool version files are committed; `renovate.json` extends `github>prule/renovate-config` or its `:node` or `:java` preset.
10. **Secrets** — no `.env` is committed, `.env.example` lists every variable, and push protection is on: `gh api repos/<owner>/<repo> --jq .security_and_analysis`.
11. **Releases** — a repo that ships releases has release-please in CI and no hand-edited `CHANGELOG.md`. An app with an About item counts as shipping releases, even with no tags yet.
12. **Docs** — the root `AGENTS.md` is under 50 lines, every command in it works, and it does not restate the rules. `CLAUDE.md` next to it has the line `@AGENTS.md`, outside backticks and code fences, and otherwise only what Claude Code alone needs. A `CLAUDE.md` that holds the instructions itself, a missing `CLAUDE.md`, or the same text in both files is a ❌: move the text to `AGENTS.md` and leave the import. With `openspec/`: CI runs `openspec validate --strict`, `config.yaml` points at the rules, and no `<placeholders>` are left.
13. **Subsystems** — a service or web app has `docs/subsystems.md`, linked from `AGENTS.md`. Grep for the same thing built twice, such as a retry loop or an `Idempotency-Key` check inside a handler.

### Web
14. **pnpm** — no `package-lock.json` or `yarn.lock`; `.node-version` **and** `packageManager`, both exact.
15. **TypeScript** — `strict` and `noUncheckedIndexedAccess` in the config the compiler uses; grep `any` and `as unknown as`.
16. **E2E** — **Serenity/JS** Screenplay; no `page.` calls in specs; every journey runs `@axe-core/playwright` with all its rules, not only contrast.
17. **PWA** — the service worker does not cache authenticated API responses, and a test covers the update prompt.
18. **Version file** — web apps and static sites expose `/version.json`, written at build or deploy time by `docs/rules/scripts/write-version.sh`, served with `Cache-Control: no-cache`, excluded from PWA precaching, and gitignored when written into `public/`.

### Supabase
19. **Row Level Security** — every table in `supabase/migrations/` enables it and gets a policy in the migration that creates it, with a test per policy. A table without it is a data-exposure ❌, ranked first.
20. **Schema in the repo** — no drift between `supabase db diff` and the migrations (run it if the local stack is up, else say so under *not checked*). CI runs `supabase gen types typescript`.
21. **Keys** — no `service_role` key in frontend code or version control.

### JVM
22. **Boundaries** — an **ArchUnit test** keeps Spring, Jakarta and Jackson out of `domain`, and keeps subsystem tables and headers inside their own package.
23. **Contract first** — server interfaces are generated from `openapi.yaml`; CI runs Spectral and oasdiff and fails when regenerating gives a diff. A spec generated *from* annotations is a ❌.
24. **Migrations** — `git log --diff-filter=M --oneline -- '**/db/migration/*'` is empty: an edited migration is a ❌.
25. **Tests** — Testcontainers with real Postgres, **not H2**; one `@SpringBootTest` smoke test, slices for the rest.
26. **Authorisation** — every use case has `@PreAuthorize` or an explicit check, and a test that a caller without the permission is refused.

## Phase 3: Report

Write `project_audit_report.md`:

- ✅ / ⚠️ *recorded deviation* / ❌ per criterion, grouped by rules file. Quote the rule's first words, so that each line can be traced to it.
- **Order the ❌s by consequence, not by list position.** An unrecorded security or data-loss gap (secrets committed, no RLS, an edited migration, a retried payment that double-charges) outranks a missing config file.
- For each ❌, give the exact command or skill that fixes it — e.g. *"run the `vssw-setup-git-hooks` skill"*, *"run `pnpm add -D -E prettier`"*.
- For each ⚠️, name where the deviation is recorded so the user can confirm it still holds.
- State what you could **not** check and why. A criterion you skipped is not a pass.
