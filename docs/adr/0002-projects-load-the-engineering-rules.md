# 0002. Projects load the engineering rules

## Status

Accepted. Changes point 1 of [ADR 0001](./0001-playbook-defers-to-the-engineering-constitution.md): the constitution is no longer the source of truth for how code is built.

## Context

The constitution (`prule/principles`) is about 70 files. Experiments in `prule/constitution-evals` found that about 1,000 words of concrete rules did everything the full set of pages did, for 15–16% less. `prule/engineering-rules` holds those rules, and projects now vendor it at `docs/rules/` in place of `docs/constitution/`.

Rejected:

- **Keep installing the constitution in new projects.** New and existing projects would follow different rules.
- **Remove the constitution pages from this site now.** They hold the reasoning behind the rules, and about 20 links and the navigation depend on them.

## Decision

The skills and the `templates/claude/` files install and cite `prule/engineering-rules`. The site keeps its vendored copy of the constitution as background reading. Where the two differ, the rules win.

## Consequences

**Easier.** Every project, new or old, loads the same short rules.

**Harder.** The site shows pages that projects no longer load, and they will drift from the rules. The word counts behind the evals no longer match: the rules have grown since, and the longer set is not tested.
