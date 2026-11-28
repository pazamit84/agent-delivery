---
feature: <feature-slug>
closed: <YYYY-MM-DD>
docs_at: <full SHA of the last commit that has the full delivery docs>
last_task_id: <highest task ID ever used, e.g. T-023>
---

<!--
Rules (delete this comment in the output):
- Written once, when the feature is closed. No `status` field: this isn't an approval gate.
- Derived from architecture.md, plan.md, the merged PRs and the current code. Add nothing else.
- The code is authoritative. Point to it; don't copy signatures or schemas.
- Every link to a removed file is pinned to `docs_at`. No links to paths on a branch.
- At most about 500 words.
-->

# <Feature name>: Delivery record

> Written when the feature was closed. The code is authoritative. The approved design, plan and
> task files are in git at `<short sha>`: [architecture.md](<permalink or path@sha>),
> [plan.md](<permalink or path@sha>).

## What shipped
<2–4 sentences in plain words: what users and other code can now do.>

## Key decisions
| Decision | Why | Alternatives rejected |
|----------|-----|-----------------------|
| <e.g. Cursor pagination for GET /orders> | <the reason> | <offset pagination: unstable under inserts> |

## Where it lives in the code
| Part | Path | Differs from the design? |
|------|------|--------------------------|
| <Orders API> | `src/api/orders.ts` | <no / how it ended up different> |

## Delivered by
| PR | Title | Merged |
|----|-------|--------|
| #<n> | <title> | <YYYY-MM-DD> |

## Known follow-ups
- <follow-ups noted in the PRs that weren't done; leave this section out if there are none>
