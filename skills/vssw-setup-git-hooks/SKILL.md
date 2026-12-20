---
name: vssw-setup-git-hooks
description: >
  Sets up Git hooks: formatting on commit and `./run verify` on push, through
  Husky + lint-staged in a repo that already has a package.json, or native
  hooks (core.hooksPath) in any other repo, plus the CI check that enforces
  them. Use this skill whenever asked to add pre-commit or pre-push hooks,
  formatting on commit, or linting hooks.
---

# Setup Git Hooks Skill

Full standards: "Every repo" in `docs/rules/rules/core.md`, and the **format** and **markdown** roles in the stack file's `## Tools`.

Three parts, all required: a pre-commit hook that formats the staged files, a pre-push hook that runs `./run verify`, and CI that runs `./run verify`. If the repo has no `./run`, or it lacks `setup` or `verify`, add them first, modelled on `docs/rules/run`.

## 1. Pick the runner

| The repo has | Runner |
|---|---|
| a `package.json` (Node, TypeScript, or a monorepo with a frontend) | **Husky + lint-staged** (§2) |
| no `package.json` (JVM, Python, Swift, docs) | **native `.githooks/`** (§3) |

Never add a `package.json` just to run Husky: it makes Node and `pnpm install` a requirement for a hook Git can run on its own.

## 2. Husky + lint-staged

```sh
pnpm add -D -E husky lint-staged
pnpm exec husky init        # creates .husky/pre-commit and the "prepare": "husky" script
echo "pnpm exec lint-staged" > .husky/pre-commit
echo "exec ./run verify" > .husky/pre-push
```

```json
"lint-staged": { "*": "prettier --write --ignore-unknown" }
```

lint-staged formats only the staged files, re-stages them, and restores anything the developer left unstaged. `./run setup` runs `pnpm install`, which runs `prepare`, so every clone gets the hooks.

In a monorepo with a JVM backend, use `lint-staged.config.mjs` and give Gradle a **function**, or lint-staged appends the file names and Gradle reads them as task names:

```js
export default {
  '*': 'prettier --write --ignore-unknown',
  '*.{kt,kts,java}': (files) =>
    `backend/gradlew -p backend spotlessApply -PspotlessIdeHook=${files.join(',')}`,
};
```

## 3. Native hooks (no `package.json`)

`.githooks/pre-commit`, shown for the JVM:

```bash
#!/usr/bin/env bash
# Format the staged files, and re-stage only those.
# shortcut: a partly staged file is staged whole after formatting; stage whole files if that matters.
set -euo pipefail
staged=$(git diff --cached --name-only --diff-filter=ACMR -- '*.kt' '*.kts' '*.java' '*.md')
[ -z "$staged" ] && exit 0
# spotlessIdeHook takes absolute paths, separated by commas, and formats only those files.
./gradlew spotlessApply --quiet -PspotlessIdeHook="$(echo "$staged" | sed "s|^|$PWD/|" | paste -sd, -)"
echo "$staged" | tr '\n' '\0' | xargs -0 git add --
```

**Never `git add .` in a hook**: it sweeps unrelated working-tree changes into the commit. For another stack, keep the shape and change the file patterns and the command:

| Stack | Code | Markdown |
|---|---|---|
| Python | `uv run ruff format` | `uv run mdformat` |
| Swift | `swift format --in-place` | `uvx mdformat`, pinned, with `mdformat-gfm` |

`.githooks/pre-push`:

```bash
#!/usr/bin/env bash
set -euo pipefail
exec ./run verify
```

Make both executable (`chmod +x .githooks/*`) and add them to the `shellcheck` call in `./run verify`.

Register them in `./run setup` with `git config core.hooksPath .githooks`. It is local Git config that a clone does not carry. It also makes Git skip `.git/hooks`: if a hook there matters, such as a secret scan, call it from `.githooks/pre-commit`.

## 4. Add the CI check (required)

**The hook is convenience; CI is enforcement**, because `git commit --no-verify` skips any hook. CI runs `./run setup`, then `./run verify`, never the tools directly. `./run verify` must fail on unformatted code and Markdown, and never rewrite when `CI` is set.

## 5. Formatters

The stack file names them. Pin their versions: an unpinned formatter reformats the world when it upgrades. Spotless drives the JVM ones from one plugin:

```kotlin
spotless {
  kotlin { ktfmt(libs.versions.ktfmt.get()).kotlinlangStyle() }
  kotlinGradle { ktfmt(libs.versions.ktfmt.get()).kotlinlangStyle() }
  java { googleJavaFormat(libs.versions.googleJavaFormat.get()) }
  flexmark {
    target("**/*.md")
    targetExclude("docs/rules/**")
    flexmark(libs.versions.flexmark.get())
  }
}
```

In a monorepo, Prettier formats all the Markdown: leave the `flexmark` block out.

## 6. Supporting files
- Commit an `.editorconfig` so editors agree before a formatter runs.
- Keep lint to correctness rules so it never fights the formatter.
- Do the initial mass reformat as its own commit, and add its SHA to `.git-blame-ignore-revs` so `git blame` stays useful.
- Exclude generated code and vendored files (`docs/rules/`) from formatting.

## Check it
Stage one badly formatted file and leave another unstaged. Commit: the first is formatted, the second is untouched. Then run `.githooks/pre-push` or `sh .husky/pre-push`.

## Smells
A `package.json` that exists only for Husky, `git add .` in a hook, a hook that formats the whole project, a lint-staged entry passing file names to Gradle as tasks, hooks registered anywhere but `./run setup` or Husky's `prepare`, CI calling a formatter or linter directly.
