---
name: vssw-run-script
description: >
  Use the project's ./run script and its standard tasks (setup, dev, build,
  test, verify) instead of the tools it wraps. Use this skill when asked to set
  up a project, install dependencies, start the app or dev server, build, run
  the tests, or check that work is done.
---

# Run Script Skill

Every project has a `./run` script at its root with the same tasks, so nobody has to remember whether a repo uses pnpm, Gradle, SwiftPM or mkdocs. The standard is in `docs/rules/rules/core.md`, under "Every repo".

## 1. Check first
```sh
test -x ./run && ./run help
```

## 2. Use the standard tasks
| Asked to… | Run |
|---|---|
| set up, install dependencies | `./run setup` |
| start the app, the dev server, a preview | `./run dev` |
| build for production | `./run build` |
| run the tests after a change | `./run test` |
| check work is done, before a push | `./run verify`, then `sonar-check` (no `sonar-check` in a Swift repo) |

`test` formats and fixes; `verify` only checks, and runs every test. A standard task that exits 1 with "not applicable" is correct in a repo with nothing to run or build.

Project-specific tasks that `./run help` lists, such as `mocks` or `deploy`, work the same way.

## 3. Missing `./run` or a missing task
Say so, use the command from `CLAUDE.md` for now, and offer to add the task, modelled on `docs/rules/run`: each task calls the build tool's own task, and the commands live in that tool's config. Do not add it unasked.

## Smells
`pnpm install` or `./gradlew test` typed by hand where `./run` has the task, a non-standard name such as `./run serve` or `./run check`, a `./run` task that `CLAUDE.md` doesn't mention.
