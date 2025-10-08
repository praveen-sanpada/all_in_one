# MongoDB Interview Q&A (100) — Copy-Paste Friendly

> Format: `Q# Question` then `Answer` with concise explanation and code where helpful.

---

## Basics & Data Model

Q1. What is MongoDB?
Answer:
- A document-oriented NoSQL database storing JSON-like BSON documents with flexible schema and horizontal scalability.

---

Q2. BSON vs JSON?
Answer:
- BSON is a binary format with additional types (Date, ObjectId, Decimal128, BinData), faster traversal and size metadata.

---

Q3. What is a collection vs database?
Answer:
- Database is a namespace; collection groups related documents (like a table without fixed schema).

---

Q4. What is `_id`?
Answer:
- Primary key for a document; defaults to ObjectId (timestamp + randomness); unique per collection.

---

Q5. When to embed vs reference?
Answer:
- Embed for one-to-few, same-lifecycle data, and frequent together reads. Reference for one-to-many/many-to-many or large/volatile subdocs.

---

Q6. Schema design anti-patterns?
Answer:
- Unbounded arrays, giant documents, deep nesting, frequent schema changes without versioning.

---

Q7. Document size limit?
Answer:
- 16 MB per document.

---

Q8. Capped collections?
Answer:
- Fixed-size collections with FIFO eviction; great for logs; support tailable cursors.

---

Q9. Time series collections?
Answer:
- Optimized for time-stamped measurements with compression and bucketing.

---

Q10. Transactions support?
Answer:
- Multi-document ACID transactions supported on replica sets/sharded clusters (4.0+); keep them short.

---

## CRUD & Querying

Q11. Create and read documents?
Answer:
```js
db.users.insertOne({ name: 'A', age: 30 });
db.users.findOne({ name: 'A' });
```

---

Q12. Update vs replace?
Answer:
- `updateOne` with `$set`, `$inc` modifies fields; `replaceOne` replaces entire doc.

---

Q13. Upsert example?
Answer:
```js
db.t.updateOne({ k: 1 }, { $set: { v: 'x' } }, { upsert: true });
```

---

Q14. Query operators examples?
Answer:
- `$gt`, `$lt`, `$in`, `$nin`, `$exists`, `$regex`, `$and`, `$or`, `$not`.

---

Q15. Projection?
Answer:
```js
db.users.find({ active: true }, { name: 1, email: 1, _id: 0 });
```

---

Q16. Sorting and limit/skip?
Answer:
```js
db.t.find().sort({ createdAt: -1 }).limit(10).skip(20);
```

---

Q17. Counting documents?
Answer:
- `countDocuments` (accurate filter count), `estimatedDocumentCount` (fast collection size).

---

Q18. Bulk writes?
Answer:
```js
db.t.bulkWrite([
  { insertOne: { document: { a: 1 } } },
  { updateOne: { filter: { a: 1 }, update: { $inc: { x: 1 } } } },
  { deleteOne: { filter: { a: 2 } } }
]);
```

---

Q19. `findOneAndUpdate` return options?
Answer:
- `{ returnDocument: 'after' }` to return updated doc (driver option).

---

Q20. Query on nested fields?
Answer:
```js
db.t.find({ "addr.city": "Indore" });
```

---

## Indexing

Q21. Types of indexes?
Answer:
- Single field, compound, multikey (arrays), text, hashed, wildcard, TTL, 2d/2dsphere (geo).

---

Q22. Compound index order?
Answer:
- Matters for sort and equality/range patterns; put equality fields first, then sort/range.

---

Q23. Multikey index rules?
Answer:
- Automatically created on array fields; each array element is indexed; only one array field per compound index in many versions.

---

Q24. Partial indexes?
Answer:
- Index subset of documents with a filter:
```js
db.t.createIndex({ status: 1 }, { partialFilterExpression: { status: { $exists: true } } });
```

---

Q25. TTL index?
Answer:
```js
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 });
```

---

Q26. Text index usage?
Answer:
```js
db.t.createIndex({ content: "text" });
db.t.find({ $text: { $search: "react hooks" } });
```

---

Q27. Hashed index?
Answer:
- Hash of field value; supports sharding hashed shard keys and uniform distribution; no range queries.

---

Q28. Wildcard index?
Answer:
- Index unknown/dynamic fields: `{ "$**": 1 }`; can specify subtree `{ "a.$**": 1 }`.

---

Q29. Collation-aware indexes?
Answer:
- Collation determines string comparison rules; index must match query collation to be used.

---

Q30. Explain plan basics?
Answer:
```js
db.t.find({ a: 1 }).explain("executionStats")
```
Look for `winningPlan`, `nReturned`, `totalDocsExamined`, `totalKeysExamined`.

---

## Aggregation Framework

Q31. What is the aggregation pipeline?
Answer:
- A series of stages transforming documents (e.g., `$match`, `$group`, `$project`, `$sort`, `$lookup`, `$unwind`).

---

Q32. `$lookup` vs `$graphLookup`?
Answer:
- `$lookup` is join-like; `$graphLookup` performs recursive traversals (graphs/hierarchies).

---

Q33. `$facet` usage?
Answer:
- Run multiple pipelines in parallel to compute multiple results in one pass (e.g., results + counts).

---

Q34. `$unwind` purpose?
Answer:
- Deconstructs array field to output one document per element.

---

Q35. `$project` vs `$addFields`?
Answer:
- `$project` reshapes and include/exclude; `$addFields` adds or updates fields without removing others.

---

Q36. Window operators?
Answer:
- `$setWindowFields` provides functions like `derivative`, `sum`, `avg` over partitions with sort.

---

Q37. Bucketization?
Answer:
- `$bucket`, `$bucketAuto` group by numeric ranges automatically or explicitly.

---

Q38. `$merge` vs `$out`?
Answer:
- `$out` writes to a collection (replaces). `$merge` upserts/merges into target with conditions.

---

Q39. Sample pipeline for top N per group?
Answer:
```js
db.sales.aggregate([
  { $sort: { dept: 1, amount: -1 } },
  { $group: { _id: "$dept", top: { $push: "$$ROOT" } } },
  { $project: { top: { $slice: ["$top", 3] } } }
]);
```

---

Q40. Pagination in aggregation?
Answer:
- Prefer range-based (`_id` > lastId). For skip/limit: `{ $sort: { _id: 1 } }, { $skip: n }, { $limit: m }` (less efficient at high skips).

---

## Transactions & Concurrency

Q41. How does Mongo handle concurrency?
Answer:
- Document-level locking; operations on different documents can proceed in parallel.

---

Q42. Transactions example (driver pseudo)?
Answer:
```js
const session = client.startSession();
await session.withTransaction(async () => {
  await db.a.updateOne({ _id: 1 }, { $inc: { x: 1 } }, { session });
  await db.b.updateOne({ _id: 1 }, { $inc: { y: 1 } }, { session });
});
```

---

Q43. Write concerns?
Answer:
- `w` (replica acknowledgment), `wtimeout`, `j` (journal). Use appropriate levels per operation criticality.

---

Q44. Read concerns?
Answer:
- `local`, `available`, `majority`, `linearizable`, `snapshot` (transactions).

---

Q45. Causal consistency?
Answer:
- Ensures reads reflect prior writes from same client/session with session + read/write concerns.

---

Q46. Retryable writes?
Answer:
- Idempotent writes retried on transient errors when enabled (`_id`-based).

---

Q47. Common transaction pitfalls?
Answer:
- Long-running transactions increase memory/locks/oplog; keep docs small and operations minimal.

---

Q48. Unique index on subfield?
Answer:
```js
db.t.createIndex({ "email": 1 }, { unique: true });
```

---

Q49. Partial unique (conditional uniqueness)?
Answer:
```js
db.t.createIndex({ email: 1 }, { unique: true, partialFilterExpression: { email: { $exists: true } } });
```

---

Q50. Upsert race conditions?
Answer:
- Use unique indexes and handle duplicate key errors; rely on atomic upsert semantics.

---

## Sharding & Replication

Q51. Replica set components?
Answer:
- Primary, secondary nodes, arbiter (no data). Automatic failover using elections.

---

Q52. Read preferences?
Answer:
- `primary`, `primaryPreferred`, `secondary`, `secondaryPreferred`, `nearest` with tag sets and maxStaleness.

---

Q53. Oplog?
Answer:
- Capped collection recording operations; secondaries tail oplog to replicate.

---

Q54. Sharding strategies?
Answer:
- Range, hashed, zone sharding; pick shard key with high cardinality and good distribution.

---

Q55. Shard key gotchas?
Answer:
- Immutable, required for targeted queries/updates; changing it is costly; avoid monotonically increasing keys for hot shards.

---

Q56. Balancer?
Answer:
- Migrates chunks across shards to balance; can be throttled/scheduled.

---

Q57. Chunk splits and migrations?
Answer:
- Chunks split when too large; migrations move chunks between shards; monitor balancer activity.

---

Q58. Stale reads on secondaries?
Answer:
- Eventual consistency; use majority reads or read from primary for strict consistency.

---

Q59. Move chunk manually?
Answer:
- `moveChunk` admin command (rarely needed; balancer usually handles).

---

Q60. Zone sharding use case?
Answer:
- Pin data to specific shards/regions for data residency or performance.

---

## Security & Ops

Q61. Authentication mechanisms?
Answer:
- SCRAM-SHA-1/256, LDAP/Kerberos integration in Enterprise.

---

Q62. Authorization model?
Answer:
- Role-based access control (RBAC) with built-in and custom roles; per-db and cluster-wide roles.

---

Q63. Encryption options?
Answer:
- TLS in transit; Encrypted storage engine (Enterprise), client-side field level encryption (CSFLE).

---

Q64. Auditing?
Answer:
- Enterprise feature to audit operations and auth events.

---

Q65. Backups?
Answer:
- `mongodump/mongorestore` (logical), filesystem snapshots, Ops Manager/Cloud Manager tools.

---

Q66. Monitoring metrics to watch?
Answer:
- OPCounters, locks, replication lag, cache residency, page faults, opcounters, connections, WT cache usage.

---

Q67. WiredTiger cache?
Answer:
- Primary cache for data pages; size ~50% of RAM by default; monitor evictions.

---

Q68. TTL index cleanup behavior?
Answer:
- Background thread deletes expired docs; not exact-to-the-second; beware on heavy loads.

---

Q69. Journaling?
Answer:
- Provides durability by writing to journal before data files; default on WiredTiger.

---

Q70. fsyncLock / fsyncUnlock?
Answer:
- Freeze writes for filesystem-consistent backups; use cautiously.

---

## Practical Patterns

Q71. Pagination best practice?
Answer:
- Use range-based queries with `_id` or a cursor field rather than large `skip` values.

---

Q72. Schema versioning?
Answer:
- Add `schemaVersion` field; migrate progressively; write code to handle both versions during rollout.

---

Q73. Unique per-scope constraints?
Answer:
- Compound unique index `(tenantId, email)` for multi-tenant apps.

---

Q74. Text search with relevance?
Answer:
```js
db.t.find({ $text: { $search: "mongodb" } }, { score: { $meta: "textScore" } }).sort({ score: { $meta: "textScore" } });
```

---

Q75. Case-insensitive search?
Answer:
- Use collation `{ locale: 'en', strength: 2 }` or regex with `i` (beware of index usage).

---

Q76. Soft deletes?
Answer:
- Add `deletedAt` and filter in queries; optionally TTL if true deletes after grace period.

---

Q77. Auditing changes?
Answer:
- Use change streams, or write to an `events` collection via `$merge` in aggregation.

---

Q78. Change streams usage?
Answer:
```js
db.coll.watch([{ $match: { operationType: { $in: ['insert','update','delete'] } } }]);
```

---

Q79. Ensuring idempotency?
Answer:
- Use unique keys (e.g., `requestId`) with upserts; handle duplicate key errors gracefully.

---

Q80. Handling large arrays efficiently?
Answer:
- Use `$push` with `$each` and `$slice`/`$sort`; consider separate collection for huge lists.

---

## Troubleshooting

Q81. `E11000 duplicate key error`?
Answer:
- Unique index violation; inspect index and offending key with error message; fix upsert filter.

---

Q82. Why query not using index?
Answer:
- Mismatched collation, wrong field order, `$or` without suitable compound or per-branch indexes, `$regex` prefix missing.

---

Q83. Slow aggregations?
Answer:
- Add `$match` early, project minimal fields, index for match/sort, avoid large `$unwind` without bounds.

---

Q84. High memory usage?
Answer:
- Working set exceeds RAM; add RAM, improve queries, ensure proper indexes.

---

Q85. Replication lag causes?
Answer:
- Slow secondaries, large ops, network bandwidth; monitor and add hardware or tune writes.

---

Q86. `Retryable writes not supported`?
Answer:
- Ensure deployment is replica set; enable retryable writes in driver.

---

Q87. `SnapshotTooOld` error?
Answer:
- Long-running operations with majority/snapshot reads; increase `minSnapshotHistoryWindowInSeconds` or shorten ops.

---

Q88. `ExceededMemoryLimit` in aggregation?
Answer:
- Allow disk use: `aggregate(..., { allowDiskUse: true })` and optimize pipeline.

---

Q89. Stale config in sharded cluster?
Answer:
- `mongos` needs to refresh metadata; restart or wait; ensure config servers healthy.

---

Q90. `NotMaster`/`PrimarySteppedDown` errors?
Answer:
- Failover occurred; drivers retry; ensure retryable writes/read preference and idempotency.

---

## Advanced

Q91. `$lookup` performance tips?
Answer:
- Index local/foreign join fields, limit pipeline, use `let` and pipeline form to filter early.

---

Q92. Pre-aggregation patterns?
Answer:
- Maintain summary collections with `$merge` or application-side cron to speed dashboards.

---

Q93. Multi-tenancy approaches?
Answer:
- Per-tenant DB/collection vs shared with `tenantId` field + compound indexes; consider shard key on `tenantId`.

---

Q94. Field Level Encryption (FLE 2)?
Answer:
- Client-side encryption for specific fields with key vault; queryable encryption supports equality/range queries.

---

Q95. Time-series best practices?
Answer:
- Correct `timeField/metaField`, appropriate granularity, avoid frequent updates, leverage bucketing.

---

Q96. Data modeling for tags?
Answer:
- Array of strings with multikey index; for heavy cardinality, use reference collection and precomputed maps.

---

Q97. `$set` vs `$replaceWith`?
Answer:
- `$set` adds/updates fields; `$replaceWith` replaces the entire document with computed result.

---

Q98. Collation strength levels?
Answer:
- 1 (base letters) to 5 (identical); pick appropriate level for case/diacritics sensitivity.

---

Q99. Hybrid search (Atlas Search)?
Answer:
- Uses Lucene-based indexes for full-text, facet, autocomplete; query via `$search` stage; combine with normal filters.

---

Q100. When to choose MongoDB vs MySQL?
Answer:
- MongoDB: flexible schema, nested docs, fast iteration, scalable reads/writes, time-series/logs.
- MySQL: strong relational integrity, complex joins, mature tooling, OLTP with strict constraints.

---
