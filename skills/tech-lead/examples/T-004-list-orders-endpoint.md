---
id: T-004
title: Add GET /orders endpoint with cursor pagination
milestone: M1
status: todo
depends_on: [T-002]
size: M
---

<!--
Example only: a finished task file for a fictional `order-history` feature in a Node/TypeScript
service. It shows the level of detail to aim for. Copy the shape, not the content.
-->

# T-004: Add GET /orders endpoint with cursor pagination

## Context
Customers can't see their past orders today. Support answers about 40 "where is my order" tickets
a day by looking orders up by hand. This task adds the read endpoint that the order history page
(T-007) calls. The orders table (T-001) and the repository that queries it (T-002) are merged.
Optional background: [architecture §7.1](../architecture.md#71-get-orders).

## Objective
A signed-in customer can call `GET /v1/orders` and page through their own orders, newest first.

## Scope
**In scope**
- The route, request validation, cursor encoding and decoding, and the response mapping
- Integration tests against the test database

**Out of scope** (handled elsewhere: do not implement)
- Filtering by status or date range → T-006
- The order history page → T-007
- Rate limiting: the existing global limiter already covers `/v1/*`

## Inputs from dependencies
| From | Module path | Names used |
|------|-------------|------------|
| T-002 | `src/orders/order-repository.ts` | `OrderRepository`, `listOrdersForCustomer` |

## Implementation details
**Files**
| Action | Path | Notes |
|--------|------|-------|
| create | `src/orders/list-orders-route.ts` | Route handler and request schema |
| create | `src/orders/order-cursor.ts` | `encodeCursor` / `decodeCursor` |
| create | `test/orders/list-orders-route.test.ts` | |
| modify | `src/routes.ts` | Register the route next to `/v1/customers` |

**Follow the pattern in:** `src/customers/list-addresses-route.ts` (auth guard, zod schema,
error mapping, test setup).

**Libraries**
| Library and version | Use it for | Add to manifest in this task? |
|---------------------|------------|-------------------------------|
| `zod@^3.23` | Validating the query string | no (already present) |

**Contracts to implement**
```ts
// GET /v1/orders?limit=<1..100, default 20>&cursor=<opaque string>
// Auth: customer session required. Only the caller's own orders are returned.
type ListOrdersResponse = {
  orders: Array<{
    id: string;            // UUID
    placedAt: string;      // ISO 8601, UTC
    status: "placed" | "shipped" | "delivered" | "cancelled";
    totalCents: number;
    currency: string;      // ISO 4217
  }>;
  nextCursor: string | null; // null on the last page
};
// 400 { code: "INVALID_LIMIT" }   limit outside 1..100 or not an integer
// 400 { code: "INVALID_CURSOR" }  cursor can't be decoded
// 401 { code: "UNAUTHENTICATED" } no session
```

**Behavior and rules**
- Order by `placed_at DESC, id DESC`. The cursor is the base64url of `<placedAt>|<id>` of the
  last order on the page. The next page holds orders strictly after that pair in the same order.
- Fetch `limit + 1` rows to decide whether `nextCursor` is null, and return only `limit` of them.
- A cursor that is well formed but points past the last order returns `{ orders: [], nextCursor: null }`.
- Take the customer ID from the session only, never from the query string.

## Provides
- `encodeCursor` and `decodeCursor` exported from `src/orders/order-cursor.ts`, reused by T-006
  for the filtered list.

## Acceptance criteria
- [ ] A customer with 45 orders gets 20, 20 and 5 orders across three pages, with no overlap, and
      `nextCursor` is null on the third page (AC-1)
- [ ] A customer never sees another customer's orders, even with a cursor taken from that
      customer's response (AC-4)
- [ ] Invalid `limit` and `cursor` values return the 400 codes in the contract

## Tests
| Type | Case | Input / setup | Expected |
|------|------|---------------|----------|
| unit | Cursor round trip | `encodeCursor` then `decodeCursor` | Same `placedAt` and `id` |
| unit | Malformed cursor | `decodeCursor("not-base64")` | Throws the invalid-cursor error |
| integration | Pages through all orders | 45 orders, `limit=20` | 20 / 20 / 5, last `nextCursor` null |
| integration | Same timestamp | 3 orders with equal `placed_at` | Ordered by `id DESC`, none skipped |
| integration | Other customer's cursor | Cursor from customer B, session of A | Only A's orders |
| integration | Limit bounds | `limit=0`, `limit=101`, `limit=abc` | 400 `INVALID_LIMIT` |
| integration | No session | No cookie | 401 `UNAUTHENTICATED` |

## Definition of done
- [ ] All acceptance criteria met and listed tests implemented
- [ ] Project test, lint, type-check and format commands pass
- [ ] Code follows the coding standards of `/delivery:developer`
- [ ] No changes outside the scope above
- [ ] `status: done` set in this file within the same PR
