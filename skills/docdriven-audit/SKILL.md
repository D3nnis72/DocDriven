---
name: docdriven-audit
description: Use to audit a DocDriven project for structural integrity, knowledge graph coherence, stale docs, missing routes, oversized files, and propagation gaps. Also use in change-scoped mode to determine which docs a specific change made false by traversing the dependency graph.
---

# DocDriven Audit

Use this skill to check documentation drift and knowledge graph integrity.

## Modes

| Mode | Input | Question answered |
|------|-------|-------------------|
| **Project audit** | The repository | Is the knowledge graph structurally sound and are docs current? |
| **Change-scoped audit** | A diff range | Which docs stopped being true because of this change? |
| **Maintainability pass** | Docs in scope | Which docs are oversized and need a split before or during updates? |
| **Structure pass** | Every knowledge folder and canvas | Does the hierarchy still fit the project's current direction? |

Project audit is the default. Run a structure pass after a direction change
(see Hierarchy Growth in `_shared/docdriven-structure.md`): its scope is the
whole tree, not the diff. Report `crowded-knowledge-folder`, `split-required`,
`size-exception`, naming, and canvas findings, then propose the regrouping.
Use change-scoped audit when a plan's final work
unit needs the list of docs to update, or whenever someone asks "what docs does
this change affect?". Both modes report; neither updates docs unless asked.

A plan's documentation work unit runs change-scoped audit, then a
maintainability pass on the same scope, then executes splits before other
doc updates, because updating an oversized doc first only makes the split harder. See `_shared/doc-splitting.md` for split heuristics.

## Project Audit

Read the repo-local `project-docdriven` skill if present, then
`Docs/agent/manifest.json` and the route shards it lists. Run the scripts, inspect
the reported gaps, and report findings by severity. Update docs only when asked.

The scripts ship with this skill, not with the project, so run them from the
project root with `<skill-dir>` set to this skill's folder:

```bash
node <skill-dir>/scripts/audit-docdriven.mjs --root . [--format json]  # routes, content, size, naming, canvases
node <skill-dir>/scripts/check-frontmatter.mjs --root .   # after creating or editing docs
node <skill-dir>/scripts/check-graph.mjs --root .         # after changing relationships
node <skill-dir>/scripts/check-impact.mjs --changed frontend.architecture   # dependents of a changed ID
node <skill-dir>/scripts/check-staleness.mjs --root .     # sourceVersion against Git, before propagation
```

What each script checks, with its finding codes, is in `_shared/audit-checklist.md`.
One check has no script because it needs the meaning of both statements:
contradictions you notice while reading (two docs, or a doc and its source,
disagree on the same subject). Report each as `contradiction` with both places
and what the source says. Resolution follows `docdriven`.

## Change-Scoped Audit

Given a diff range, find every doc that this change made false using the
knowledge graph for traversal.

1. Read the repo-local `project-docdriven` skill if present.
2. Establish what changed:
   - `git diff --stat BASE..HEAD` and `git log --oneline BASE..HEAD`
   - Identify changed behavior, interfaces, config, architecture, ownership.
3. Map changes to knowledge IDs:
   - Which knowledge IDs does the changed code belong to? (via route `codeAreas`)
   - Which routes have matching `changeSignals`?
4. Run `check-impact` on each affected knowledge ID.
5. Traverse explicit dependencies:
   - `extends` → specializations that may be invalidated
   - `includes` (reverse) → parents that reference this concept
   - `derivedFrom` (reverse) → views that need updating
   - `dependsOn` (reverse) → consumers that assume this truth
6. Search for undeclared relationships (concept grep as fallback).
7. Assign actions per finding: **Update**, **Verify**, **Add gap**, **Promote**, **None**.

Report format:

```markdown
## Change-scoped doc audit (BASE..HEAD)

**Changed subjects:** [behavior, contracts, config, schema, ownership...]
**Affected knowledge IDs:** [id list]

| Doc (ID) | Action | Relationship | What became false |
|----------|--------|--------------|-------------------|
| ... | Update / Verify / Add gap / Promote / None | extends / derivedFrom / dependsOn / undeclared | ... |

**Route shard changes needed:** [list or none]
**Propagation coverage:** [explicit graph: N docs, concept search: M docs]
**Gaps:** [new uncertainties]
```

## Maintainability Pass

Run after change-scoped audit in a plan's documentation work unit. Uses the
audit script (`docs:audit` or `audit-docdriven.mjs --format json`) for size
findings, then applies judgment for splits.

**Scope** (union of):

- Every doc listed in the change-scoped audit report
- Every knowledge doc touched in `BASE..HEAD`
- Any knowledge doc the script flags as `split-required`

Do not split docs outside scope during a feature plan unless the user asked for
project-wide doc maintenance.

**Per oversized doc in scope:**

1. Read `_shared/doc-splitting.md`.
2. Write a split plan to `Docs/tmp/splits/YYYY-MM-DD-<id>-split-plan.md`.
3. Execute the split (overview + leaves, propagation checklist).
4. Delete the split plan.
5. Then run normal **Update** / **Verify** actions from the change-scoped audit.

Assign **Split** when `suggestedAction` is `split-required`, when multiple
routing concerns are present at any size, or when a `split-review-required` doc
clearly outgrew one leaf (thresholds in `_shared/doc-splitting.md`). Assign **Review** for
`split-review-required` when the doc may still be one cohesive concern. The
script supplies word count and H2 headings as hints; the agent chooses flat
siblings vs subfolder or documents a kept exception with narrowed routing.

Oversized docs report format (append to change-scoped audit or standalone):

```markdown
## Maintainability (oversized docs in scope)

| Doc | Words | suggestedAction | Split |
|-----|-------|-----------------|-------|
| ... | 7330 | split-required | plan in tmp/splits, then execute |

**H2 sections (hints):** listed per row in script JSON output
```

## References

- Read `_shared/audit-checklist.md` for what the scripts check.
- Read `_shared/docdriven-structure.md` before a structure pass.
- Read `_shared/doc-splitting.md` for split heuristics and propagation.
- Read `_shared/knowledge-schema.md` for frontmatter validation rules.
- Read `_shared/agent-operating-contract.md` for route protocol.
