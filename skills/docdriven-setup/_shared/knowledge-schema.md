# Knowledge Schema

Every durable documentation file has a YAML frontmatter block that declares its
identity, type, authority, and relationships.

## Frontmatter Fields

| Field | Required | Values | Purpose |
|---|---|---|---|
| `id` | yes | `dot.separated.path` | Identity that mirrors the doc's path (see ID Naming Convention) |
| `type` | yes | `architecture`, `rule`, `decision`, `summary`, `procedure`, `overview`, `view` | What kind of knowledge this is. `overview` docs serve as navigation hubs for both humans and agents. |
| `status` | `decision` docs | `decided`, `provisional`, `deferred` | State of the decision (see Decision Docs) |
| `revisitWhen` | deferred decisions, size exceptions | list of observable triggers | When to take the decision or the exception up again |
| `sizeException` | no | `brainstorm`, `research snapshot`, `ledger`, `historical reference` | Kept over the split threshold (see `doc-splitting.md`) |
| `scope` | no | free text | Domain this belongs to |
| `authority` | canonical docs only | `canonical` | Marks this as the single owner of a concept |
| `sourceVersion` | recommended | short commit hash (7 chars) | The code/doc state this was last verified against |
| `groundedIn` | optional, leaf docs | list of repo-relative file paths or globs | Which source files this doc explains |
| `extends` | no | single ID | This doc specializes a base concept |
| `includes` | no | list of IDs | Sub-concepts that complete this doc's picture |
| `dependsOn` | no | list of IDs | This doc assumes these are true |
| `derivedFrom` | views only | list of IDs or objects | This view summarizes these sources |
| `updateWhen` | no | list of change descriptions | What makes this doc potentially stale |

## ID Naming Convention

The ID is the doc's path, with `/` as `.` and without `.md`. Knowledge docs drop
the `knowledge/` prefix; views keep their surface:

- `knowledge/payments/checkout-flow.md` → `payments.checkout-flow`
- `knowledge/payments/README.md` → `payments` (an overview carries its folder's ID)
- `human/frontend-overview.md` → `human.frontend-overview`

Segments keep the hyphens of the file and folder names. Never drop or replace
them (`findings/invoice-extraction-quality.md` →
`findings.invoice-extraction-quality`, not `findings.invoiceextractionquality`).
The setup scaffold's `knowledge.index` and `<area>.general` IDs for top-level
`README.md` files are the only accepted deviation.

IDs must be unique across the entire docs tree. Stable item numbers inside docs
(requirements, decisions, questions such as `R3`, `E59`, `Q12`) are not doc IDs.
They never change when a doc moves.

## Renaming and Moving Docs

The ID follows the path, so a move changes the ID. Do it in one pass:

1. Move the file or folder. Set the new ID on every moved doc, children included.
2. Update `knowledge-index.json`, the route shards' `knowledge` arrays, and
   `Docs/agent/context-map.md`.
3. Update `includes`, `extends`, `dependsOn`, and `derivedFrom` everywhere.
4. Replace every remaining reference: `rg -n "<old-id>|<old/path>"` over the
   whole repo (docs, `AGENTS.md`, skills, scripts, playbook). Zero hits left.
5. External references (Notion, tickets, chat) cannot be grepped. Add the pair
   to the `Renamed` table in `Docs/agent/naming.md` (`old id | old path | new id |
   new path | date`) and update the external pages you can reach. No stub files.
6. Run `check-frontmatter`, `check-graph`, and the audit.

## File Naming

A name is part of routing. It tells an agent what a doc answers before the file
is opened.

- Lowercase ASCII kebab-case for files and folders (`discount-rules.md`).
  `README.md` is the only exception.
- The file name is the last ID segment (`features.pricing.discount-rules` →
  `discount-rules.md`).
- **A name is specific without its folder.** It names the subject and the
  aspect, usually two to four words: `invoice-pdf-contents.md`,
  `invoice-extraction.md`, `invoice-extraction-quality.md`,
  `record-linking-keys.md`, `baseline-and-savings.md`.
- A generic word never stands alone: `invoices`, `data`, `rules`, `pipeline`,
  `scope`, `pricing`, `analysis`, `files`, `sources`. Add what about it is meant.
- Test: would someone without project knowledge know what is inside, and could
  they confuse the file with no other file in the tree? `invoices.md` fails:
  delivery, extraction, or extraction quality? Two files with the same name in
  different folders fail too.
- Specific beats short. Inside a package folder, add the aspect instead of a
  bare word (`pricing/discount-rules.md`, not `pricing/rules.md`). Keep the
  folder's subject in the name when the name would be generic without it
  (`enrichment/enrichment-run.md`, not `enrichment/run.md`), but never as a
  mere prefix to an already specific name (not `pricing/pricing-discount-rules.md`).
- Name after the concern the doc answers, never after its position or origin.
  No order prefixes (`01-`, `07-`), no `part-2`, `-2`, `-final`, `-old`, `-copy`.
  Reading order lives in the overview doc.
- No vague names (`misc`, `notes`, `details`, `other`) outside `tmp/` and `playbook/`.
- `playbook/` holds temporary Playbook artifacts and uses its own naming (`canvases/<topic>.md` or `canvases/<topic>/00_overview.md`, `01_<step>.md`).
- One language for file names and IDs per project. Record the choice in
  `Docs/agent/naming.md` when it is not English.
- A date in the name is for bounded reports only
  (`2026-10-16-churn-analysis.md`), never for living docs.

## Relationship Types

| Relationship | Direction | Meaning | Example |
|---|---|---|---|
| `extends` | child → parent | I am a specialization of this base | `frontend.testing` extends `frontend.architecture` |
| `includes` | parent → children | My full picture involves these sub-concepts | `frontend.architecture` includes `frontend.testing` |
| `dependsOn` | consumer → dependency | I assume this other knowledge is true. During routing, the agent loads dependencies as supporting context (one level only). | `frontend.architecture` depends on `design.system` |
| `derivedFrom` | view → sources | I summarize or reformat these sources | `human.frontend` derived from `frontend.architecture` |

Bidirectional consistency: if A `includes` B, then B should `extends` A.

## Grounding and Versioning

### `sourceVersion`

Every knowledge doc should carry `sourceVersion` — a short commit hash (7 chars)
recording the code or doc state this was last verified against.

- **Leaf docs with `groundedIn`:** the latest commit of the grounded files at the
  time the doc was written or verified.
- **Overview docs:** the latest commit among included child doc files at the time
  the overview was verified.
- **Updated automatically** by the agent during propagation using
  `git log -1 --format=%h -- <relevant paths>`.

### `groundedIn`

Optional field on leaf knowledge docs. Lists the repo-relative source files or
globs this doc is the canonical explanation of.

```yaml
groundedIn:
  - src/payments/checkout.ts
  - src/payments/providers/*.ts
  - config/payments.yaml
```

Only leaf docs carry `groundedIn`. Overview docs are grounded in their children,
not directly in code. This field is distinct from route-level `codeAreas` which
serves task routing rather than doc-level grounding.

### Staleness detection

The audit skill uses `sourceVersion` and `groundedIn` to detect stale docs:

- For docs with `groundedIn`: compare `sourceVersion` against
  `git log -1 --format=%h -- <groundedIn paths>`. If they differ, the doc is
  potentially stale.
- For overview docs: if any child's `sourceVersion` is newer than the overview's
  `sourceVersion`, the overview may need refresh.

## `derivedFrom` Extended Format

`derivedFrom` accepts plain ID strings (backward compatible) or objects with
optional section specificity:

```yaml
# Plain format (still valid)
derivedFrom:
  - frontend.architecture
  - frontend.testing

# Extended format with sections
derivedFrom:
  - id: frontend.architecture
    sections: ["## Component Model", "## State"]
  - frontend.testing
```

When sections are specified, propagation can be more precise: if the source doc
changed only in sections not listed, the derived view may skip the update.
Plain strings and objects can be mixed in the same list.

## Authority Rules

- Every durable concept has exactly one canonical owner.
- Derived views never establish truth independently.
- If a fact belongs to another knowledge ID, reference it or mark it as a view.
- When another knowledge ID owns a concept, reference it by ID. Do not restate
  its content. A single orienting sentence is acceptable; anything more is
  duplication and violates single-source-of-truth.
- Update the canonical source first, then propagate to dependents and views.

## Decision Docs

A rule or decision lives with its subject owner: inside the owning doc, or as a
`type: decision` doc in the owner's folder when it needs its own reasoning.

- `status: decided | provisional | deferred`. A provisional decision names the
  open question and who decides.
- The body states the decision, the reason, and what it rules out.
- A deferred decision also carries `revisitWhen` and keeps the draft that was
  not built below the decision, so the design survives without a canvas. The
  draft follows the normal size rules: keep what a restart needs, drop dated
  detail (prices, deployment state, run logs), and split it into leaves that
  `extend` the decision if it is still over the split threshold in `doc-splitting.md`.
- A decision ledger elsewhere (for example `playbook/decisions.md`) holds only
  history and reasoning and links the owner. It is never canonical.

```yaml
---
id: enrichment.classification-design
type: decision
authority: canonical
status: deferred
revisitWhen:
  - deterministic enrichment leaves more than 20% of lines in review
extends: enrichment
---
```

## Canonical Knowledge Example

```yaml
---
id: frontend.architecture
type: architecture
scope: frontend
authority: canonical
sourceVersion: a3f92b1
groundedIn:
  - src/frontend/components/**
  - src/frontend/state/**
includes:
  - frontend.testing
  - frontend.state
dependsOn:
  - design.system
updateWhen:
  - shared component architecture changes
  - state management pattern changes
---
# Frontend Architecture

...architecture content...

## Testing

See → `frontend.testing`

## State Management

See → `frontend.state`
```

## Specialization Example

```yaml
---
id: frontend.testing
type: procedure
scope: frontend
authority: canonical
sourceVersion: c4d88e2
groundedIn:
  - src/frontend/__tests__/**
extends: frontend.architecture
updateWhen:
  - test framework changes
  - testing conventions change
---
# Frontend Testing

...testing details owned here, not duplicated in architecture...
```

## Overview Example

```yaml
---
id: payments
type: overview
scope: payments
authority: canonical
sourceVersion: e7f21a3
includes:
  - payments.flow
  - payments.providers
  - payments.errors
  - payments.testing
---
# Payments

Handles all payment processing — checkout, provider integrations, error
handling, and retry semantics.

## Checkout Flow

See → `payments.flow`

## Provider Integrations

See → `payments.providers`

## Error Handling

See → `payments.errors`

## Testing

See → `payments.testing`
```

Overview docs provide brief orientation and reference children by ID. They serve
as navigation hubs — agents read them first and select only task-relevant
children rather than loading everything. Rules:

- One sentence of context per child (max). Write it to help the agent decide
  relevance — indicate what tasks or concerns would need this child.
- Detail lives in the child doc.
- If the summary exceeds one sentence, the content belongs in the child.
- Never restate what a child doc says — reference the ID instead.

## Derived View Example

```yaml
---
id: human.frontend-overview
type: view
scope: frontend
sourceVersion: a3f92b1
derivedFrom:
  - id: frontend.architecture
    sections: ["## Component Model", "## State"]
  - frontend.testing
---
# Frontend Overview

...short human summary, links to canonical sources for depth...
```

## Route Schema v2

Routes reference knowledge IDs instead of repeating file paths:

```json
{
  "schemaVersion": 2,
  "area": "frontend",
  "routes": [
    {
      "id": "frontend",
      "priority": 100,
      "taskTypes": ["frontend change", "UI component", "styling"],
      "knowledge": ["frontend.architecture", "design.system"],
      "codeAreas": ["src/frontend/**"],
      "changeSignals": ["shared UI components", "theme"],
      "validation": ["test"],
      "owner": "unknown"
    }
  ]
}
```

Route fields:

- `knowledge` — knowledge IDs this route concerns; agent resolves to files
- `codeAreas` — repo-relative paths/globs for code ownership
- `changeSignals` — semantic hints about which code changes trigger doc review
- `validation` — commands to run after changes
- `owner` — team or module owner

## Knowledge Index

`Docs/agent/knowledge-index.json` maps IDs to file paths:

```json
{
  "frontend.architecture": "knowledge/frontend/architecture.md",
  "frontend.testing": "knowledge/frontend/testing.md",
  "human.frontend-overview": "human/frontend-overview.md"
}
```

Convention-based resolution (`{scope}.{concept}` → `knowledge/{scope}/{concept}.md`)
is the default. The index mirrors the paths; an entry that disagrees with the
path is a rename that was not finished.

## Propagation Order

After changing a knowledge doc:

1. Update the canonical doc
2. Follow `extends` → update specializations
3. Follow `includes` → verify parent coherence
4. Follow `derivedFrom` (reverse) → update views
5. Follow `dependsOn` (reverse) → flag for review

**Stop condition:** If verifying a parent confirms it is still accurate (includes
list correct, summary unchanged), update only its `sourceVersion` and stop
propagating further upward. Only continue if the parent's content changed.
