---
id: T-001
title: <Imperative, specific title, e.g. Add GET /orders endpoint with cursor pagination>
milestone: M1
status: todo
depends_on: []
size: S
---

<!--
Template rules (delete this comment in the output):
- Sections marked "(optional)" are left out entirely when they would be empty. Don't write "None".
- Every other section appears in every task file.
-->

# T-001: <title>

## Context
<2–4 sentences: why this task exists and where it fits in the feature. Enough for a developer
who has never seen the architecture. Optional background: [architecture §x](../architecture.md#…).>

## Objective
<One sentence describing the observable outcome when this task is done.>

## Scope
**In scope**
- <concrete item>

**Out of scope** (handled elsewhere: do not implement)
- <item> → T-00x

## Inputs from dependencies (optional)
<Code that exists once the dependencies are merged. Point to it; don't paste signatures. Read the
merged code for the exact signatures.>
| From | Module path | Names used |
|------|-------------|------------|
| T-00x | `src/…` | `<exported names>` |

## Implementation details
**Files**
| Action | Path | Notes |
|--------|------|-------|
| create | `src/…` | |
| modify | `src/…` | <what changes> |

**Follow the pattern in:** `<existing file that does something similar>`

**Libraries** (optional; use these, don't reimplement what they provide)
| Library and version | Use it for | Add to manifest in this task? |
|---------------------|------------|-------------------------------|
| `<name>@<range>` | <need> | yes / no (already present) |

**Contracts to implement** (optional; copied verbatim from the architecture, do not change)
```<language>
<signatures / schemas / table DDL / error codes>
```

**Behavior and rules**
- <validation rule with concrete values>
- <edge case → expected handling>
- <error condition → error code / message>

## Provides (optional)
<What downstream tasks rely on: exported names and file paths. These are commitments. Signatures
are in "Contracts to implement" above; don't repeat them.>

## Acceptance criteria
- [ ] <verifiable statement> (AC-n)
- [ ] <verifiable statement>

## Tests
| Type | Case | Input / setup | Expected |
|------|------|---------------|----------|
| unit | | | |
| integration | | | |

## Definition of done
- [ ] All acceptance criteria met and listed tests implemented
- [ ] Project test, lint, type-check and format commands pass
- [ ] Code follows the coding standards of `/delivery:implement`
- [ ] No changes outside the scope above
- [ ] `status: done` set in this file within the same PR
