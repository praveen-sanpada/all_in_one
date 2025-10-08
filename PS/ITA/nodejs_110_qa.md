# Node.js Interview Q&A (110) — Copy-Paste Friendly

> Format: `Q# Question` then `Answer` with concise explanation and code where helpful.

---

## Core & Runtime

Q1. What is Node.js?
Answer:
- A JavaScript runtime built on V8 that provides non-blocking I/O and an event-driven architecture for building scalable network applications.

---

Q2. Single-threaded—then how is Node scalable?
Answer:
- The event loop handles many concurrent I/O operations without blocking; heavy work is offloaded to libuv’s thread pool or external systems.

---

Q3. What is the event loop?
Answer:
- A loop that processes phases (timers, pending callbacks, idle/prepare, poll, check, close callbacks) and microtasks (Promises) between macrotasks.

---

Q4. Explain microtasks vs macrotasks in Node.
Answer:
- Microtasks: Promise callbacks, `queueMicrotask`—run **after** each phase, before the next macrotask.
- Macrotasks: timers, I/O callbacks, `setImmediate`, etc.

```js
setTimeout(()=>console.log('timeout'));      // macrotask
setImmediate(()=>console.log('immediate'));  // macrotask (check)
Promise.resolve().then(()=>console.log('then')); // microtask
```
Order: `'then'` before the next macrotask.

---

Q5. Node vs Browser JS environment differences?
Answer:
- No DOM; has `fs`, `net`, `http`, process APIs; different globals; CommonJS historically instead of ESM by default.

---

Q6. What is libuv?
Answer:
- A multi-platform library that powers Node’s event loop, thread pool, and async I/O (fs, dns, etc.).

---

Q7. Blocking vs non-blocking code in Node?
Answer:
- Blocking (CPU-heavy or sync fs) stalls the event loop; non-blocking uses async APIs/callbacks/promises to keep loop free.

---

Q8. How to detect long blocking tasks?
Answer:
- Use the Node inspector/Profiler, `perf_hooks` (`monitorEventLoopDelay`), or APM tools. Split work, use workers.

---

Q9. What is `process.nextTick`?
Answer:
- Schedules a microtask to run **before** other microtasks in Node (higher priority than Promises). Use sparingly to avoid starvation.

---

Q10. When to use `setImmediate` vs `setTimeout(fn,0)`?
Answer:
- `setImmediate` runs in the **check** phase after poll; `setTimeout 0` runs in **timers** next tick. With pending I/O, `setImmediate` often fires sooner.

---

## Modules & Packaging

Q11. CommonJS vs ESM in Node?
Answer:
- CJS: `require`, `module.exports`, sync loading; ESM: `import/export`, static analysis, top-level `await`, better tree-shaking in bundlers.

---

Q12. How to enable ESM?
Answer:
- Set `"type": "module"` in `package.json` or use `.mjs` extension.

---

Q13. Importing CJS from ESM and vice-versa?
Answer:
- ESM → CJS: `import pkg from './cjs.cjs'` (default interop).  
- CJS → ESM: `await import('./esm.mjs')`. Some named export interop isn’t automatic—prefer default.

---

Q14. What are conditional exports?
Answer:
- `package.json#exports` with conditions (`import`, `require`, `node`, `browser`) to provide different entry points per environment.

---

Q15. Why use `exports`/`imports` maps?
Answer:
- Control public module surface, support subpath exports, avoid deep imports, and enable dual packages (CJS+ESM).

---

Q16. What is a dual package hazard?
Answer:
- Same file executed twice with different module systems leading to duplicated state/singletons; ensure proper conditional exports and shared code.

---

Q17. How to resolve module not found errors?
Answer:
- Check path and extension (in ESM), `type` field, `exports` map, correct relative path (`./`/`../`), and case sensitivity on Linux.

---

Q18. What is `require.resolve` / `import.meta.resolve`?
Answer:
- Resolve module paths without loading; helpful for plugin discovery and diagnostics.

---

Q19. Tree-shaking in Node?
Answer:
- Node doesn’t tree-shake at runtime; bundlers do. Keep side effects minimal if publishing libraries.

---

Q20. What is `npm`, `npx`, and `pnpm`/`yarn`?
Answer:
- npm is the package manager; npx executes binaries from npm packages; pnpm/yarn are alternative managers with different caching/link strategies.

---

## File System & Streams

Q21. Callback vs Promise-based fs APIs?
Answer:
- `fs` (callback) vs `fs/promises` (Promise). Prefer Promises with `async/await`.

```js
import { readFile } from 'fs/promises';
const text = await readFile('a.txt', 'utf8');
```

---

Q22. What are streams and why use them?
Answer:
- Handle data incrementally (Readable, Writable, Duplex, Transform). Reduce memory and enable backpressure control.

---

Q23. Backpressure—what is it?
Answer:
- Writable cannot keep up; use `stream.write()` return value and `drain` event or `pipeline` helper.

```js
import { pipeline } from 'stream/promises';
await pipeline(src, transform, dest);
```

---

Q24. Difference: `fs.readFile` vs streams?
Answer:
- `readFile` loads whole file in memory; streams process chunks—preferred for large files.

---

Q25. Implement a Transform stream example.
Answer:
```js
import { Transform } from 'stream';
const upper = new Transform({
  transform(chunk, enc, cb){ cb(null, chunk.toString().toUpperCase()); }
});
```

---

Q26. `pipeline` vs manual piping?
Answer:
- `pipeline` propagates errors and returns a Promise; safer than `readable.pipe(writable)` alone.

---

Q27. How to zip/unzip via streams?
Answer:
- Use `zlib` streams (`createGzip`, `createGunzip`) with `pipeline`.

---

Q28. What is `stream.finished`?
Answer:
- Callback when stream ends or errors; `stream/promises` provides a Promise version.

---

Q29. Object mode streams?
Answer:
- Streams that pass arbitrary JS values instead of Buffers/strings—good for record processing.

---

Q30. How to handle CSV at scale?
Answer:
- Use streaming parsers (e.g., `csv-parse`) with `pipeline`, apply backpressure, avoid `readFile` on huge datasets.

---

## Networking & HTTP

Q31. Create a simple HTTP server.
Answer:
```js
import http from 'http';
http.createServer((req,res)=>{ res.end('ok'); }).listen(3000);
```

---

Q32. Difference between HTTP/1.1 and HTTP/2 in Node?
Answer:
- HTTP/2 supports multiplexing, header compression, server push (deprecated in browsers), requires TLS usually; Node provides `http2` module.

---

Q33. Keep-alive and connection pooling?
Answer:
- Use agents (`http.Agent`, `https.Agent`) with keepAlive to reuse sockets and improve latency.

```js
import https from 'https';
const agent = new https.Agent({ keepAlive: true });
fetch(url, { agent });
```

---

Q34. How to implement retries with backoff?
Answer:
- Wrap fetch/axios with exponential backoff; avoid retrying non-idempotent requests unless safe.

---

Q35. WebSocket in Node?
Answer:
- Libraries like `ws` or `uWebSockets.js`, or `socket.io` (adds rooms, fallbacks).

---

Q36. Rate limiting strategies on server?
Answer:
- Token bucket, fixed window, sliding window; store counters in Redis for multi-instance deployments.

---

Q37. Reverse proxy usage?
Answer:
- Offload TLS, compression, static files with Nginx/Envoy; Node focuses on app logic.

---

Q38. CORS in Node servers?
Answer:
- Set appropriate `Access-Control-Allow-*` headers or use middleware like `cors` in Express/Fastify.

---

Q39. Streaming responses to clients?
Answer:
- Use `res.write()` / `ReadableStream` with proper headers; useful for SSE, logs, big downloads.

---

Q40. Server-Sent Events (SSE) example.
Answer:
```js
res.writeHead(200, {'Content-Type':'text/event-stream','Cache-Control':'no-cache','Connection':'keep-alive'});
res.write(`data: ${JSON.stringify({ t: Date.now() })}

`);
```

---

## Concurrency & Workers

Q41. When to use Worker Threads?
Answer:
- CPU-bound tasks (encryption, image processing). Use `worker_threads` to avoid blocking event loop.

---

Q42. Worker Threads example.
Answer:
```js
// worker.js
import { parentPort } from 'worker_threads';
parentPort.on('message', n => parentPort.postMessage(n*n));

// main.js
import { Worker } from 'worker_threads';
const w = new Worker(new URL('./worker.js', import.meta.url));
w.on('message', console.log);
w.postMessage(7);
```

---

Q43. Cluster vs Workers?
Answer:
- Cluster: multi-process to utilize multiple CPU cores for I/O-bound apps. Workers: threads for CPU-bound tasks within a process.

---

Q44. Child process vs exec/spawn/fork?
Answer:
- `exec` buffers output (shell), `spawn` streams output, `fork` spawns a Node child with IPC.

---

Q45. Message passing between processes?
Answer:
- IPC channel with `process.send`/`process.on('message')` in forks; or sockets/Redis/pub-sub.

---

Q46. What is `UV_THREADPOOL_SIZE`?
Answer:
- Controls libuv’s thread pool size (default 4). Increase for parallel fs/crypto/dns tasks (not CPU JS).

---

Q47. Atomics/SharedArrayBuffer usage?
Answer:
- For shared memory between workers; use cautiously to avoid data races.

---

Q48. Avoiding event loop blocking in loops?
Answer:
- Chunk long loops, yield with `setImmediate`/`await Promise.resolve()`, or offload to a worker.

---

Q49. How to benchmark Node code?
Answer:
- `benchmark` libraries, `node --prof`, `clinic.js`, `performance.now()`; avoid micro-optimizing prematurely.

---

Q50. Handling high-throughput logging?
Answer:
- Use fast loggers (pino), async writing, and log aggregation to avoid blocking.

---

## Frameworks & APIs

Q51. Express vs Fastify?
Answer:
- Fastify is generally faster and uses schemas for validation; Express is widely used and minimalistic.

---

Q52. Koa—what is different?
Answer:
- Middleware is async/await (downstream/upstream) with contexts; smaller core than Express.

---

Q53. Hapi/NestJS highlights?
Answer:
- Hapi: config/validation first. Nest: opinionated, TypeScript-first, DI, modules/controllers/providers.

---

Q54. REST vs GraphQL in Node?
Answer:
- REST is resource-based; GraphQL is schema and query-based enabling clients to specify shape; pick per use case.

---

Q55. Middleware order in Express?
Answer:
- Order matters; define from general (CORS, auth) to specific (routes, error handler).

---

Q56. Central error handling in Express?
Answer:
- Final middleware with 4 args `(err, req, res, next)`; send structured error with status.

---

Q57. Validation strategies?
Answer:
- Zod/Yup/Joi or JSON Schema; validate at boundaries; sanitize inputs.

---

Q58. File uploads handling?
Answer:
- `multer` or busboy; stream to storage (S3) to avoid buffering large files in memory/disk.

---

Q59. Rate limiting middleware?
Answer:
- `express-rate-limit`, Fastify rate-limit, or custom Redis-based limiter for clustered apps.

---

Q60. Authentication basics?
Answer:
- Sessions (cookie + server store) vs JWTs (stateless). Use HTTPS, SameSite cookies, rotate secrets, and short expirations.

---

## Databases & Caching

Q61. Connection pooling—why?
Answer:
- Reuse DB connections for performance; manage pool size to avoid overloading DB.

---

Q62. ORMs vs query builders?
Answer:
- ORM (Prisma/TypeORM/Sequelize) offers models and relations; query builders (Knex) are lighter and explicit.

---

Q63. Handling transactions?
Answer:
- Use DB client’s transaction APIs; ensure rollback on errors; consider idempotency for retries.

---

Q64. Redis use cases?
Answer:
- Caching, rate limits, pub/sub, distributed locks, queues. Use TTLs and cache invalidation strategies.

---

Q65. Idempotency keys—why?
Answer:
- Prevent duplicate effects on retries (payments, orders). Store processed keys with result.

---

Q66. Backing off on DB overload?
Answer:
- Use retry policies, circuit breakers, and queue writes; implement health checks and load shedding.

---

Q67. Migrations in Node?
Answer:
- Tools like Prisma Migrate, Knex migrations, Sequelize CLI; run in CI/CD with rollbacks.

---

Q68. Preventing N+1 queries?
Answer:
- Batch and cache (DataLoader), join queries, or proper relations fetching.

---

Q69. TTL cache with stale-while-revalidate?
Answer:
```js
const cache = new Map();
async function getUser(id){
  const c = cache.get(id);
  if (c && Date.now() < c.exp) return c.val;
  const p = fetchUser(id).finally(()=>cache.delete(id));
  cache.set(id, { val: await p, exp: Date.now()+10_000 });
  return cache.get(id).val;
}
```

---

Q70. Queueing writes for durability?
Answer:
- Use message queues (BullMQ/RabbitMQ) with retries & DLQs; process asynchronously.

---

## Security

Q71. OWASP considerations for Node APIs?
Answer:
- Input validation, authN/Z, rate limits, secure headers (helmet), secrets management, logging, and monitoring.

---

Q72. Avoiding prototype pollution?
Answer:
- Block dangerous keys (`__proto__`, `constructor`, `prototype`) in merges; use safe libraries; validate JSON payloads.

---

Q73. Preventing NoSQL injection?
Answer:
- Never pass raw user strings to query selectors; whitelist fields; use parameterization or builders.

---

Q74. CSRF protection for cookie auth?
Answer:
- SameSite cookies, CSRF tokens, and double-submit patterns; verify origin/referrer where applicable.

---

Q75. Handling secrets in Node?
Answer:
- Use env vars, secret managers (Vault/SM), never commit secrets; rotate keys; limit scope/TTL.

---

Q76. HTTPS in Node?
Answer:
- Use `https` with TLS certs or terminate TLS at the proxy; set HSTS and secure cookies.

---

Q77. Input size limits?
Answer:
- Configure body parsers with size caps; stream uploads; avoid DOS via giant payloads.

---

Q78. Helmet—what does it do?
Answer:
- Sets secure HTTP headers: CSP, HSTS, X-Frame-Options, etc.

---

Q79. Password hashing recommendations?
Answer:
- Use argon2 or bcrypt with appropriate cost; never store plain passwords; add per-user salt (handled by libs).

---

Q80. JWT best practices?
Answer:
- Short expiry, rotation, audience/issuer checks, signature verification, store in HTTP-only cookies if possible.

---

## Observability & Ops

Q81. Structured logging—why?
Answer:
- Machine-readable JSON logs enable indexing, searching, and correlation in ELK/Loki/CloudWatch.

---

Q82. Request correlation IDs?
Answer:
- Generate an ID per request and include in logs/headers to trace flows across services.

---

Q83. Health checks and readiness?
Answer:
- `/health` for liveness, `/ready` for dependencies. Used by orchestrators to route traffic.

---

Q84. Graceful shutdown pattern?
Answer:
```js
process.on('SIGTERM', () => server.close(() => process.exit(0)));
```

---

Q85. PM2 vs systemd vs Docker?
Answer:
- PM2: process manager with clustering, logs. systemd: OS-level service. Docker: containers for portability; often with orchestrators (K8s).

---

Q86. Handling unhandled rejections?
Answer:
- Log and decide to exit. Use `process.on('unhandledRejection', ...)` and fix call sites.

---

Q87. Feature flags rollout?
Answer:
- Gradual rollouts, percentage-based flags, kill switches; central config service.

---

Q88. Rate limiting and circuit breaking?
Answer:
- Protects dependencies and your service during spikes/failures; implement with libraries or proxies like Envoy.

---

Q89. Profiling Node in production?
Answer:
- Use `clinic flame/doctor`, `0x`, or V8 inspector with care; capture snapshots off-peak.

---

Q90. Observability pillars?
Answer:
- Logs, metrics, traces; use OpenTelemetry and exporters.

---

## Testing & Quality

Q91. Unit vs integration vs e2e in Node?
Answer:
- Unit tests for functions, integration for modules/services with DBs, e2e for full stack incl. network.

---

Q92. Mocks vs stubs vs fakes?
Answer:
- Mocks assert behavior, stubs return canned data, fakes implement lightweight versions.

---

Q93. Supertest usage?
Answer:
- For HTTP servers testing routes without binding to a port.

---

Q94. Contract testing?
Answer:
- Ensure provider/consumer compatibility via Pact; critical for microservices.

---

Q95. Linting/formatting standards?
Answer:
- ESLint + Prettier; enforce in CI with `--max-warnings=0` and pre-commit hooks (Husky).

---

Q96. Type safety in Node projects?
Answer:
- TypeScript or JSDoc annotations; run type-check in CI to prevent regressions.

---

Q97. Fixture management for tests?
Answer:
- Use factories/builders and test containers (Docker) for realistic environments.

---

Q98. Testing timeouts and retries?
Answer:
- Fake timers (Vitest/Jest) and dependency injection for timers/fetch to assert behavior.

---

Q99. Snapshot tests for APIs?
Answer:
- Prefer contract/schema assertions; snapshot only for very stable payloads.

---

Q100. CI/CD basics for Node?
Answer:
- Run lint, tests, type-check, build; produce artifacts; deploy via pipelines with env-based configs.

---

## Practical Snippets

Q101. Retry with exponential backoff.
Answer:
```js
const sleep = ms => new Promise(r=>setTimeout(r, ms));
async function fetchRetry(doReq, retries=3, base=200){
  try { return await doReq(); }
  catch (e){ if (!retries) throw e; await sleep(base*2**(3-retries)); return fetchRetry(doReq, retries-1, base); }
}
```

---

Q102. Rate limiter (token bucket, simple).
Answer:
```js
function createLimiter(rate, burst){
  let tokens = burst, last = Date.now();
  return () => {
    const now = Date.now(), delta = now - last; last = now;
    tokens = Math.min(burst, tokens + (delta * rate) / 1000);
    if (tokens < 1) return false;
    tokens -= 1; return true;
  };
}
```

---

Q103. Pino logger with correlation id (middleware idea).
Answer:
```js
import pino from 'pino';
import { randomUUID } from 'crypto';
const logger = pino();
const withReqId = (req, res, next) => {
  req.id = req.headers['x-request-id'] || randomUUID();
  req.log = logger.child({ reqId: req.id });
  next();
};
```

---

Q104. Graceful HTTP shutdown.
Answer:
```js
const shutdown = (server) => {
  const signals = ['SIGINT','SIGTERM'];
  signals.forEach(sig => process.on(sig, () => server.close(() => process.exit(0))));
};
```

---

Q105. Validate env with Zod.
Answer:
```js
import { z } from 'zod';
const Env = z.object({ PORT: z.string().regex(/^\d+$/), DB_URL: z.string().url() });
Env.parse(process.env);
```

---

Q106. Worker offload helper.
Answer:
```js
import { Worker } from 'worker_threads';
export const runWorker = (file, data) => new Promise((res, rej) => {
  const w = new Worker(file, { workerData: data });
  w.on('message', res); w.on('error', rej); w.on('exit', code => code!==0 && rej(new Error('Exit '+code)));
});
```

---

Q107. Stream file to S3 (conceptual).
Answer:
- Use AWS SDK v3 `PutObjectCommand` with streams; avoid buffering large files; set content-type and ACL as needed.

---

Q108. Redis rate limiter (outline).
Answer:
```js
// Use INCR with TTL in Lua script or sliding window with ZSET; atomic on server.
```

---

Q109. Circuit breaker (very small).
Answer:
```js
function breaker(task, { fail=5, cool=10_000 }){
  let errors=0, openUntil=0;
  return async (...args)=>{
    const now = Date.now();
    if (now < openUntil) throw new Error('Circuit open');
    try { const r = await task(...args); errors=0; return r; }
    catch(e){ if (++errors >= fail) openUntil = Date.now() + cool; throw e; }
  };
}
```

---

Q110. Express error handler.
Answer:
```js
app.use((err, req, res, next) => {
  req.log?.error({ err }, 'Unhandled error');
  res.status(err.status || 500).json({ ok:false, error: err.message });
});
```

---
