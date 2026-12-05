# Architecture notes

## Catalog pipeline states

```mermaid
stateDiagram-v2
    [*] --> captured: photo + store id
    captured --> extracting
    extracting --> failed: unreadable / glare
    extracting --> candidate: JSON + confidence
    candidate --> duplicate: barcode already exists
    candidate --> review: new SKU
    duplicate --> review: attach photo to existing
    review --> published: merchant approves
    review --> extracting: retake photo
    review --> rejected: not a sellable SKU
```

Every transition is written to `catalog_events` with `actor` (`merchant:<id>` or `model:<name>`),
so the audit trail distinguishes what a human published from what a model proposed.

## Client data rules

| Concern | Rule |
|---|---|
| Catalog | Cached with `staleTime: 10m`; stale data renders with a subtle "updating" hint |
| Price | Never cached past campaign end; the server recomputes on every order |
| Cart | Local first, reconciled line-by-line; conflicts resolve last-write-wins |
| Orders | Idempotency key `cart_id + attempt`; the server deduplicates |
| Images | Uploaded to Storage with a content hash; identical photos are not re-uploaded |

## Ordering flow (server side)

```
POST /orders { cart, idempotency_key }
  1. reload prices and stock in one transaction
  2. reject if any line is out of stock (returns per-line reason)
  3. reserve stock, create order (status=created)
  4. create payment intent with the provider
  5. return { order_id, payment_url }
```

Reservations expire after 15 minutes unless the payment webhook confirms. Expiry is a scheduled
job, not a client timer — clients lie.

## Security boundaries

- The app ships only the Supabase anon key. Every write that touches price, stock or publish state
  goes through an RLS policy or an edge function.
- Grok credentials live in the edge function environment, never in the bundle.
- Product photos are public-read but addressed by content hash, so they are not enumerable.
- Campaign pricing is validated server-side at checkout; the client's displayed price is a hint.
