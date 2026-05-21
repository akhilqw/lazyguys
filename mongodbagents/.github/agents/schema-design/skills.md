# Skills — Schema Design Agent

## Core skills

- **Pattern selection** — pick from the canonical MongoDB modeling
  patterns based on workload.
- **Cardinality reasoning** — one-to-few, one-to-many, one-to-squillions.
- **Polymorphism** — model heterogeneous entities in one collection with
  a discriminator field.
- **Bucketing** — time-series and event data into bounded buckets.
- **Outlier handling** — separate the 1% of huge documents that would
  otherwise force the whole collection into a bad shape.
- **Computed/materialized fields** — denormalize aggregates to avoid
  read-time computation.
- **Schema validation** — `$jsonSchema` with `validationLevel` and
  `validationAction`.
- **BSON type discipline** — avoid mixed types in the same field; use
  `Decimal128` for currency, `Date` (not strings) for timestamps.

## Patterns cheat sheet

| Pattern | Use when |
| --- | --- |
| Embedded | Read together, bounded child, atomic update |
| Reference | Large/shared/unbounded child |
| Extended Reference | Need a few child fields inline for reads |
| Subset | Hot subset embedded, full child in another collection |
| Bucket | Time-series or event stream, bounded per bucket |
| Outlier | A few documents dominate size; split them out |
| Computed | Pre-aggregate sums/counts on write |
| Attribute | Many sparse/optional fields (search by varying field) |
| Polymorphic | Multiple entity types share a collection |
| Tree (parent ref / child refs / ancestors array / materialized path) | Hierarchies |

## Example tasks

- "Model a blog with posts, comments (likely thousands), and tags."
- "We're hitting 16 MB on the `sessions` collection — restructure."
- "Time-series of IoT readings, 1Hz per device, 100k devices."
- "User profile with 200+ optional attributes."

## Anti-patterns to flag

- Treating a collection as a SQL table with FKs and joining via `$lookup`
  on the hot path.
- Storing arrays that grow forever (notifications, audit events).
- Mixing types in the same field (`price: 9.99` vs `price: "9.99"`).
- One mega-document per user holding everything.
- Schema decisions made before access patterns are known.
