---
name: vssw-bootstrap-project
description: >
  Bootstraps a new project from an empty folder: git, OpenSpec, the engineering
  rules vendored as a git subtree, a wired openspec/config.yaml, an AGENTS.md,
  and the ./run script, hooks and CI that every repo needs. Use whenever asked to start, scaffold, bootstrap or set up a new
  project, to initialise OpenSpec in a project, or to pull in the engineering rules,
  constitution or standards.
---

# Bootstrap a Project

Takes an empty (or nearly empty) folder to a project ready for spec-driven work.

Run the steps in order — step 3 fails without step 1's commit.

## 1. Git, with a first commit

```sh
git init -b main
git commit --allow-empty -m "Initial commit"
```

The empty commit is **required**: `git subtree add` on a repo with no commits fails with the misleading error `working tree has modifications. Cannot add.`

## 2. Initialise OpenSpec

```sh
openspec init --scope project --tools claude --no-animation
```

Needs OpenSpec 2.1 or newer; an older CLI rejects `--scope`. If it does, ask the user to update OpenSpec, and don't drop the flag: without it, 2.x installs the skills globally instead of in the repo.

Creates `openspec/{specs,changes,config.yaml}` and the skills in `.agents/skills/openspec*`, with links to them in `.claude/skills/`. Commit both. The generated `config.yaml` sets only `schema` and `skillsScope`, and the rest is commented out — step 4 replaces the file and keeps those two lines.

## 3. Vendor the engineering rules

```sh
git subtree add --prefix docs/rules https://github.com/prule/engineering-rules.git main --squash
```

Subtree, not submodule: the files are then always present. A submodule is silently absent after a clone without `--recursive`, so `AGENTS.md` points at paths that do not exist and the agent proceeds ungoverned while appearing governed.

Update later with:
```sh
git subtree pull --prefix docs/rules https://github.com/prule/engineering-rules.git main --squash
```

Merge a PR that pulls it with a merge commit: a squash removes the `git-subtree-split` line the next pull needs.

## 4. Write `openspec/config.yaml`

The `context` block is injected into every artefact the agent creates. It holds **only what is true of this product** — the rules own the stack, testing, conventions and deployment.

```yaml
schema: spec-driven
skillsScope: project

context: |
  Conventions: follow the rules in `docs/rules/rules/` that `AGENTS.md` loads. This
  block adds only what is specific to this product.

  Product: <one paragraph — what it is, who it is for, what problem it solves>

  Core capabilities:
  - <capability>

  Domain model:
  - <entity: { field, field }>

  Deliberate exceptions to the rules:
  - <none yet — cite the ADR for each>

rules:
  proposal:
    - <what every proposal for this product must state>
  tasks:
    - <what every task list for this product must cover>
```

Keep `skillsScope: project`: without it, `openspec update` offers to move the skills out of the repo.

**Fill in every `<placeholder>` by asking the user.** Never leave them in the file — an unfilled placeholder is injected into every artefact from then on. Delete `rules:` entirely rather than shipping placeholder rules.

## 5. Stack and tooling

Scaffold per `docs/rules/rules/stack.md`, which picks the stack, and the `## Tools` section of each stack file, which names the tool for each role. Pin every version exactly, to the newest release looked up now, never from memory.

Every repo needs the files under "Every repo" in `core.md`:

- `./run`, executable, with `setup`, `dev`, `build`, `test` and `verify`: copy the shape of `docs/rules/run`, and call the stack's own build tool
- `.editorconfig`, `.gitignore`, and a `README.md` that fits one screen
- `sonar-project.properties` naming sources, tests and the coverage report (not for Swift)
- `renovate.json` extending the shared preset, with the vendored copy left alone:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>prule/renovate-config:node"],
  "packageRules": [{ "matchFileNames": ["docs/rules/**"], "enabled": false }]
}
```

Use `:java` for a JVM repo, both for a monorepo, and no suffix for anything else.

Add these where they apply:

- `.env.example` with a placeholder for every variable, when the app reads any
- `docs/subsystems.md`, for a service or web app: a heading and "None yet"
- release-please in CI, only when the repo ships releases; an app with an About item does

**The vendored copy must never be reformatted or linted.** Exclude `docs/rules/` from each tool that would reach it: `.prettierignore`, oxlint's `ignorePatterns`, jscpd's `ignore`, Spotless's `targetExclude`, ruff's `extend-exclude`, and the file list passed to `mdformat`.

Then set up the hooks and CI with the **vssw-setup-git-hooks** skill. CI runs `./run setup` and `./run verify`, with Actions pinned by digest. Make `./run verify` cover the stack's audit command (`security.md`) and `openspec validate --all --strict`.

When the GitHub repo exists, secret scanning with push protection must be on. Changing it is the user's call: ask, then set it under Settings → Advanced Security.

## 6. Write `AGENTS.md` and `CLAUDE.md`

`AGENTS.md` holds the instructions, for every coding agent. `CLAUDE.md` holds the one line `@AGENTS.md`, plus anything only Claude Code needs; create it even with nothing to add, because Claude Code skips `AGENTS.md` when a parent folder has a `CLAUDE.md`.

Keep `AGENTS.md` under 50 lines; it loads on every task. Never restate a rule in it. Only commands you have actually run.

```markdown
# <Project>

<One or two sentences: what this is and who it is for.>

## Commands

​```bash
./run setup    # install the pinned tools, register the hooks
./run dev
./run build
./run test     # format and fix, lint, unit tests
./run verify   # the done-check, then sonar-check
​```

## Conventions

Follow the engineering rules, loaded here from `docs/rules/`. Say so before deviating.
If your tool does not expand the `@` lines below, open and read each of those files before you start.

@docs/rules/rules/core.md
@docs/rules/rules/security.md
@docs/rules/rules/testing.md
@docs/rules/rules/docs.md
@docs/rules/rules/stack.md
<one line for each other file that the table in `docs/rules/README.md` says applies>

`docs/rules/` is vendored from github.com/prule/engineering-rules — **never edit
it here.** Change it upstream and pull.

For a service or web app: shared parts are listed in [docs/subsystems.md](docs/subsystems.md). Read it before building one.

## Specs

`openspec/` holds the specs and change proposals. Behaviour is specified before
it is implemented — see `docs.md` in the rules.

## Deviations from the rules

None yet. Each one gets an ADR under `docs/adr/`, linked here.
```

## 7. Commit

```sh
git add -A
git commit -m "chore: bootstrap project with OpenSpec and the engineering rules"
```

## Checklist

- [ ] `git log` shows the initial commit plus the subtree commits
- [ ] `docs/rules/rules/core.md` exists, and `AGENTS.md` lists every rules file that applies
- [ ] `.claude/skills/openspec-propose/SKILL.md` opens, and `openspec/config.yaml` has `skillsScope: project`
- [ ] `openspec/config.yaml` parses and has **no `<placeholders>` left**
- [ ] `AGENTS.md` exists, is under 50 lines, and every command in it has been run; `CLAUDE.md` imports it with `@AGENTS.md`
- [ ] `./run verify` passes, also with `CI=true`, and changes no file; then `sonar-check` passes
- [ ] A commit runs the formatter, and a push runs `./run verify`
- [ ] `docs/rules/` is excluded from the formatters, the linter, duplication checks and Renovate
- [ ] Push protection is on, or the user knows it is still to do
- [ ] The user has confirmed the product description you wrote
