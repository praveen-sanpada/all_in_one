# MySQL Interview Q&A (100) — Copy-Paste Friendly

> Format: `Q# Question` then `Answer` with concise explanation and code where helpful.

---

## Basics & Architecture

Q1. What is MySQL?
Answer:
- An open-source relational database management system (RDBMS) using SQL, ACID transactions (with InnoDB), and client–server architecture.

---

Q2. MySQL major storage engines?
Answer:
- **InnoDB** (default, ACID, row-level locks, FK), **MyISAM** (legacy, no transactions), **Memory**, **Archive**, **NDB (Cluster)**.

---

Q3. ACID properties?
Answer:
- Atomicity, Consistency, Isolation, Durability. Ensures reliable transactions.

---

Q4. Default isolation level in InnoDB?
Answer:
- **REPEATABLE READ** with next-key locks (prevents phantom reads via gap locking).

---

Q5. What are schemas vs databases in MySQL?
Answer:
- Synonyms; `CREATE DATABASE` creates a schema namespace.

---

Q6. Difference between `CHAR` and `VARCHAR`?
Answer:
- `CHAR(n)` fixed-length (padded), `VARCHAR(n)` variable-length; `CHAR` is faster for uniform sizes.

---

Q7. Primary Key vs Unique Key?
Answer:
- PK: unique + NOT NULL + clustered index in InnoDB. Unique: unique values, allows one NULL (per column).

---

Q8. Clustered vs secondary index in InnoDB?
Answer:
- Clustered: the PK; table data is stored in PK order. Secondary indexes store PK as the pointer (covering lookups require PK back-lookup).

---

Q9. Composite index order importance?
Answer:
- Leftmost prefix rule applies; `(a,b,c)` can serve queries on `a`, `(a,b)`, `(a,b,c)` but not `b` alone.

---

Q10. What is a covering index?
Answer:
- An index containing all queried columns so MySQL can avoid table access (`Using index` in EXPLAIN).

---

## SQL & Querying

Q11. Difference: `WHERE` vs `HAVING`?
Answer:
- `WHERE` filters rows before aggregation; `HAVING` filters after aggregation (on grouped results).

---

Q12. `INNER` vs `LEFT` vs `RIGHT` JOIN?
Answer:
- INNER: matching rows in both; LEFT: all left + matches; RIGHT: all right + matches.

---

Q13. `UNION` vs `UNION ALL`?
Answer:
- `UNION` dedupes (sorts); `UNION ALL` concatenates without dedupe (faster).

---

Q14. How to do upsert?
Answer:
```sql
INSERT INTO t(id, val) VALUES (1,'a')
ON DUPLICATE KEY UPDATE val=VALUES(val);
```
Or `INSERT ... ON DUPLICATE KEY UPDATE` with `AS new` in MySQL 8.0.20+.

---

Q15. Window functions example (MySQL 8+)?
Answer:
```sql
SELECT e.*, ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) rn
FROM employees e;
```

---

Q16. CTE example?
Answer:
```sql
WITH top_sales AS (
  SELECT emp_id, SUM(amount) s FROM sales GROUP BY emp_id
)
SELECT * FROM top_sales ORDER BY s DESC LIMIT 10;
```

---

Q17. Recursive CTE example?
Answer:
```sql
WITH RECURSIVE cte(n) AS (
  SELECT 1
  UNION ALL SELECT n+1 FROM cte WHERE n < 10
) SELECT * FROM cte;
```

---

Q18. Find duplicates by key?
Answer:
```sql
SELECT k, COUNT(*) c FROM t GROUP BY k HAVING c > 1;
```

---

Q19. Pagination pitfalls and fix?
Answer:
- `LIMIT 100000, 50` is slow; prefer keyset pagination:
```sql
SELECT * FROM t WHERE id > ? ORDER BY id LIMIT 50;
```

---

Q20. `EXPLAIN` key fields to watch?
Answer:
- `type` (ALL, ref, range, const), `key`, `rows`, `filtered`, `Extra` (`Using index`, `Using filesort`, `Using temporary`).

---

## Indexing & Performance

Q21. When does MySQL use index?
Answer:
- When predicate is sargable (`=` `IN` `BETWEEN` `>`), functions on columns may prevent index usage.

---

Q22. Force index usage?
Answer:
```sql
SELECT /*+ SET_VAR(optimizer_switch='...') */ col FROM t FORCE INDEX (idx) WHERE ...;
```

---

Q23. Prefix indexes (on text)?
Answer:
```sql
CREATE INDEX idx_email ON users(email(10));
```
Trade-off: smaller index, potential collisions; combine with PK if needed.

---

Q24. Covering index design tip?
Answer:
- Put filtering columns first, then ordering columns, then selected columns to cover.

---

Q25. Detect missing indexes?
Answer:
- Use `EXPLAIN`, slow query log, Performance Schema, pt-query-digest.

---

Q26. What is cardinality?
Answer:
- Estimate of distinct values in index; influences optimizer choices.

---

Q27. `ANALYZE TABLE` purpose?
Answer:
- Updates index statistics for optimizer.

---

Q28. How to avoid filesort?
Answer:
- Index that matches `WHERE` + `ORDER BY` (same direction), or reduce sort set.

---

Q29. Multi-column equality with IN list?
Answer:
```sql
WHERE (a,b) IN ((1,2),(3,4));
```

---

Q30. Full-text search in MySQL?
Answer:
- `FULLTEXT` indexes on InnoDB (MySQL 5.6+), `MATCH ... AGAINST` in NATURAL/BOOLEAN modes.

---

## Transactions & Locks

Q31. What are gap locks?
Answer:
- Locks on index gaps to prevent phantom rows under REPEATABLE READ; can cause deadlocks if misordered.

---

Q32. Deadlock detection?
Answer:
- InnoDB detects and rolls back one transaction; inspect with `SHOW ENGINE INNODB STATUS\G`.

---

Q33. `SELECT ... FOR UPDATE` vs `LOCK IN SHARE MODE`?
Answer:
- FOR UPDATE acquires exclusive locks; SHARE MODE acquires shared locks for consistent reads.

---

Q34. Autocommit behavior?
Answer:
- ON by default; each statement is its own transaction unless `START TRANSACTION`…`COMMIT`. DDL is auto-commit.

---

Q35. Phantom read example?
Answer:
- Under REPEATABLE READ, InnoDB prevents via gap locks; under READ COMMITTED, phantoms can appear between statements.

---

Q36. Consistent read?
Answer:
- MVCC snapshot at first read in a transaction (`READ COMMITTED` / `REPEATABLE READ`).

---

Q37. Savepoints?
Answer:
```sql
SAVEPOINT sp1; -- ... ROLLBACK TO sp1;
```

---

Q38. How to reduce lock contention?
Answer:
- Short transactions, proper indexes, update in consistent order, smaller batches.

---

Q39. `innodb_lock_wait_timeout`?
Answer:
- Seconds to wait for a lock before error; tune alongside app retries.

---

Q40. Read `UNCOMMITTED` dangers?
Answer:
- Dirty reads possible; avoid except for non-critical diagnostics.

---

## Data Types & Constraints

Q41. Choosing INT vs BIGINT?
Answer:
- Based on expected range; BIGINT for large IDs; avoid `UNSIGNED` overflow traps when adding/subtracting.

---

Q42. `DECIMAL` vs `FLOAT/DOUBLE`?
Answer:
- `DECIMAL` for precise fixed-point (money), `FLOAT/DOUBLE` for approximate scientific values.

---

Q43. JSON type in MySQL?
Answer:
- Native JSON with functions (`JSON_EXTRACT`, `->>`, `JSON_CONTAINS`), consider generated columns + indexes.

---

Q44. Generated columns?
Answer:
```sql
ALTER TABLE t ADD COLUMN y INT GENERATED ALWAYS AS (x*2) STORED;
CREATE INDEX idx_y ON t(y);
```

---

Q45. Foreign keys with ON DELETE/UPDATE?
Answer:
- Enforce referential integrity; actions: RESTRICT, CASCADE, SET NULL, NO ACTION.

---

Q46. Enum pitfalls?
Answer:
- Reordering breaks semantics; prefer lookup tables + FK.

---

Q47. Time zones handling?
Answer:
- Store UTC (`TIMESTAMP` auto-converts), convert at application edge.

---

Q48. Collation vs character set?
Answer:
- Charset defines encoding; collation defines sort/compare rules. Use UTF8MB4 + suitable collation.

---

Q49. Unique index with NULL handling?
Answer:
- MySQL treats multiple NULLs as distinct (allowed).

---

Q50. Partial unique constraint?
Answer:
- Use generated column (e.g., conditional) + unique index, or composite unique with discriminator.

---

## Admin & Ops

Q51. Backup strategies?
Answer:
- Logical (`mysqldump`, `mydumper`), Physical (Percona XtraBackup), snapshots; test restores.

---

Q52. Replication types?
Answer:
- Asynchronous, Semi-synchronous; Row-based (RBR), Statement-based (SBR), Mixed. GTID simplifies failover.

---

Q53. Failover considerations?
Answer:
- Promote replica with minimal data loss, reconfigure clients, handle read-only mode and DNS updates.

---

Q54. Point-in-time recovery (PITR)?
Answer:
- Full backup + binlogs; replay until target timestamp/position.

---

Q55. Partitioning benefits?
Answer:
- Manage large tables, prune scans, speed maintenance. Use RANGE/LIST/HASH/KEY partitions.

---

Q56. Query cache status?
Answer:
- Removed in MySQL 8. Use app caches or ProxySQL.

---

Q57. Performance Schema usage?
Answer:
- Analyze waits, locks, statement digests for tuning.

---

Q58. Slow query log?
Answer:
- Log queries exceeding threshold; combine with pt-query-digest.

---

Q59. Connection pooling?
Answer:
- Use pools in app layer; avoid excessive connects/disconnects; tune `max_connections` carefully.

---

Q60. ProxySQL / HAProxy role?
Answer:
- Routing, read/write split, failover, query caching, firewall rules.

---

## Practical SQL Snippets

Q61. Top-N per group (window function).
Answer:
```sql
SELECT * FROM (
  SELECT e.*, ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) rn
  FROM emp e
) x WHERE rn <= 3;
```

---

Q62. Find missing sequence IDs.
Answer:
```sql
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n+1 FROM seq WHERE n < 1000)
SELECT n FROM seq LEFT JOIN t ON t.id=seq.n WHERE t.id IS NULL;
```

---

Q63. Conditional aggregation.
Answer:
```sql
SELECT SUM(status='paid') paid, SUM(status='pending') pending FROM invoices;
```

---

Q64. Rolling sum.
Answer:
```sql
SELECT d, SUM(val) OVER (ORDER BY d ROWS 6 PRECEDING) AS last7
FROM metrics;
```

---

Q65. Update with join.
Answer:
```sql
UPDATE orders o
JOIN customers c ON o.cust_id=c.id
SET o.segment=c.segment
WHERE o.segment IS NULL;
```

---

Q66. Delete duplicates keeping min id.
Answer:
```sql
DELETE t1 FROM t t1
JOIN t t2 ON t1.email=t2.email AND t1.id > t2.id;
```

---

Q67. Insert from select.
Answer:
```sql
INSERT INTO t2(a,b) SELECT a,b FROM t1 WHERE ...;
```

---

Q68. Find FK violations (diagnostic).
Answer:
```sql
SELECT o.child_id FROM orders o LEFT JOIN users u ON u.id=o.child_id WHERE u.id IS NULL;
```

---

Q69. Dynamic pivots (JSON aggregation).
Answer:
```sql
SELECT JSON_OBJECTAGG(category, total) FROM (
  SELECT category, SUM(amount) total FROM sales GROUP BY category
) s;
```

---

Q70. Upsert from staging table.
Answer:
```sql
INSERT INTO tgt (id, col)
SELECT id, col FROM staging
ON DUPLICATE KEY UPDATE col=VALUES(col);
```

---

## Troubleshooting

Q71. Fix “Using temporary; Using filesort”?
Answer:
- Add proper composite index fitting WHERE + ORDER BY; or sort smaller sets.

---

Q72. Why query uses full table scan?
Answer:
- No index / function on column / low selectivity / wrong datatype or collation.

---

Q73. Lock wait timeout error cause?
Answer:
- Conflicting locks held too long; deadlocks/long transactions; inspect `INNODB STATUS` and tune.

---

Q74. Too many connections?
Answer:
- Leaky connections or small pool; increase pool, fix app, tune `max_connections` carefully.

---

Q75. Slow `COUNT(*)`?
Answer:
- Large tables; use approximate counts, summary tables, or cover with index-only scan if possible.

---

Q76. Unicode emojis appear as `??`?
Answer:
- Use `utf8mb4` charset and collation; adjust connectors and tables.

---

Q77. Time drift / timezone bugs?
Answer:
- Store UTC, ensure connector time zones, avoid `NOW()` in app logic for determinism.

---

Q78. `ORDER BY RAND()` slow?
Answer:
- Use random primary key range approach or precomputed random column with index.

---

Q79. FK constraint fails on insert?
Answer:
- Parent row missing or wrong collations/charsets; ensure same type and collation.

---

Q80. Duplicate key errors on upsert?
Answer:
- Composite key mismatch or NULLs; check unique index definition and provided data.

---

## Advanced

Q81. Invisible indexes?
Answer:
- Test index impact by making it invisible without dropping:
```sql
ALTER INDEX idx INVISIBLE;
```

---

Q82. Histograms in MySQL?
Answer:
- Column statistics to improve cardinality estimates: `ANALYZE TABLE ... UPDATE HISTOGRAM` (8.0.18+).

---

Q83. Role-based access control?
Answer:
```sql
CREATE ROLE r_reader; GRANT SELECT ON db.* TO r_reader; GRANT r_reader TO 'u'@'%';
```

---

Q84. Resource groups?
Answer:
- Assign threads to CPU resources for workload isolation (MySQL Enterprise).

---

Q85. JSON indexing strategy?
Answer:
- Generated columns extracting JSON paths, then index those columns.

---

Q86. GTID replication basics?
Answer:
- Global transaction IDs uniquely identify transactions; simplify failover/change master.

---

Q87. Read/write splitting pitfalls?
Answer:
- Replica lag leads to stale reads; ensure read-your-writes where needed.

---

Q88. Online DDL operations?
Answer:
- `ALGORITHM=INPLACE, LOCK=NONE` where supported; otherwise use pt-online-schema-change.

---

Q89. ProxySQL query rules?
Answer:
- Route based on username/schema/regex, set timeouts, cache results; beware of stateful transactions.

---

Q90. MySQL Cluster (NDB) use case?
Answer:
- Real-time, highly available, in-memory distributed DB for telco/financial workloads; different storage model from InnoDB.

---

Q91. Performance Schema vs sys schema?
Answer:
- Performance Schema collects low-level metrics; sys schema provides friendly views on top for analysis.

---

Q92. Invisible Primary Keys (8.0.30+)?
Answer:
- Hidden primary key `GEN_CLUST_INDEX` may exist; InnoDB requires a clustered key; define explicit PKs to control layout.

---

Q93. `ONLY_FULL_GROUP_BY` mode?
Answer:
- Enforces standard SQL GROUP BY; non-aggregated columns must appear in GROUP BY or be functionally dependent.

---

Q94. `sql_safe_updates`?
Answer:
- Prevents UPDATE/DELETE without key in WHERE or LIMIT; useful in dev to avoid mistakes.

---

Q95. `EXPLAIN ANALYZE`?
Answer:
- Executes the query and shows actual timing/rows; better than static `EXPLAIN`.

---

Q96. Persistent optimizer stats?
Answer:
- InnoDB persistent stats store across restarts; control via `innodb_stats_persistent`.

---

Q97. Temp tables: memory vs disk?
Answer:
- Large temp results spill to disk; tune `tmp_table_size`/`max_heap_table_size` and avoid wide row sorts.

---

Q98. Binary vs relay logs?
Answer:
- Binary logs on primary; relay logs on replica; used for replication and PITR.

---

Q99. `LOCK TABLES` vs transactional locks?
Answer:
- `LOCK TABLES` locks entire tables (non-transactional); prefer row locks with InnoDB.

---

Q100. When to shard MySQL?
Answer:
- When single-node vertical scaling exhausted; implement key-based sharding, global IDs, cross-shard queries at app layer.

---
