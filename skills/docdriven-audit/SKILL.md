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
`size-exception`, naming, and canvas findings, then propose the regrouping. Use change-scoped audit when a plan's final work
unit needs the list of docs to update, or whenever someone asks "what docs does
this change affect?". Both modes report; neither updates docs unless asked.

A plan's documentation work unit runs **change-scoped audit**, then a
**maintainability pass** on the same scope, then executes splits before other
doc updates. See `_shared/doc-splitting.md` for split heuristics.

## Project Audit Workflow

1. Read the repo-local `project-docdriven` skill if present.
2. Read `Docs/agent/manifest.json`.
3. Load route shards listed by the manifest.
4. Run deterministic checks:
   - `check-frontmatter` — validate all docs have proper identity and metadata
   - `check-graph` — validate relationship coherence (no cycles, bidirectional consistency, valid targets)
   - Route and content checks from `audit-docdriven.mjs`
5. Inspect reported gaps manually.
6. Report findings by severity.
7. Update docs only when asked.

## Validation Scripts

| Script | Purpose | When to run |
|--------|---------|-------------|
| `check-frontmatter` | Every doc has valid identity, types, required fields | After creating/editing docs |
| `check-graph` | Relationships are coherent, no dangling refs, bidirectional consistency | After changing relationships |
| `check-impact` | Given a changed ID, shows what else needs review | After any code or doc change |
| `check-staleness` | Compare sourceVersion against Git to find stale docs | Periodic or before propagation |

Usage, run from the project root. `<skill-dir>` is this skill's folder, because the scripts ship with the skill and not with the project:

```bash
node <skill-dir>/scripts/check-frontmatter.mjs --root .
node <skill-dir>/scripts/check-graph.mjs --root .
node <skill-dir>/scripts/check-impact.mjs --changed frontend.architecture
node <skill-dir>/scripts/check-staleness.mjs --root .
```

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

## Project Audit Checks

Structure:
- All knowledge docs have valid frontmatter (id, type, authority)
- All views have derivedFrom
- IDs are unique, format is valid
- Knowledge index matches actual files

Graph:
- No circular extends chains
- Bidirectional consistency (includes ↔ extends)
- All relationship targets exist
- Cannot derive from a view
- No orphan canonical docs

Routes:
- manifest.json parses, route indexes exist
- Route IDs unique, knowledge IDs resolve
- Code areas match real files
- Validation is declared and not weak

Content:
- Required files match the project type (`projectType` or `requiredDocs` in the manifest)
- Size targets met; size exceptions marked and under 6,000 words
- Oversized knowledge docs flagged with split guidance
- No knowledge folder with six or more leaves
- Knowledge file names specific and unique in the tree
- No placeholder text left
- tmp content flagged
- Architecture contract complete
- Contradictions you notice while reading (two docs, or a doc and its source)
  reported as `contradiction` with both places and the source's answer. Judgment
  only, no script. Resolution follows Resolve Contradictions in `docdriven`

Canvases (`playbook/canvases/`):
- Status header, at most 1,500 words per file
- Folder shape: `00_overview.md` plus numbered work steps
- No numbers copied from a knowledge doc (heuristic)

## Maintainability Pass

Run after change-scoped audit in a plan's documentation work unit. Uses the
audit script (`docs:audit` or `audit-docdriven.mjs --format json`) for size
findings, then applies judgment for splits.

**Scope** (union of):

- Every doc listed in the change-scoped audit report
- Every knowledge doc touched in `BASE..HEAD`
- Any knowledge doc the script flags as `split-required` (over 3,000 words)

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
(1,500–3,000 words) clearly outgrew one leaf. Assign **Review** for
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

- Read `_shared/audit-checklist.md` for the full check list.
- Read `_shared/docdriven-structure.md` before a structure pass.
- Read `_shared/doc-splitting.md` for split heuristics and propagation.
- Read `_shared/knowledge-schema.md` for frontmatter validation rules.
- Read `_shared/agent-operating-contract.md` for route protocol.
