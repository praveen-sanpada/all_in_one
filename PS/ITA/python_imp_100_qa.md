# Python IMPORTANT (IMP) Interview Q&A (100) — Copy-Paste Friendly

> High‑yield Python questions with concise answers and code when helpful.

---

## Language Fundamentals

Q1. Explain Python's data model and why it matters.
Answer:
- Everything is an object with identity, type, value. The data model (dunder methods) lets user types interoperate (iteration, context, arithmetic) by implementing protocols.

---

Q2. Mutable vs immutable—practical implications?
Answer:
- Mutating in place can affect shared references; immutables are hashable (usable as dict keys/ set members). Avoid default mutable args.

```py
def f(x=[]):  # BAD
    x.append(1); return x
def g(x=None):  # GOOD
    if x is None: x = []
    x.append(1); return x
```

---

Q3. How does name binding & scope work (LEGB)?
Answer:
- Lookup order: Local → Enclosing → Global → Builtins. Use `global`/`nonlocal` to rebind outer names.

---

Q4. `is` vs `==` and interning?
Answer:
- `is` checks identity; `==` checks equality. Some small ints/short strings are interned but don't rely on it.

---

Q5. Iterables, iterators, generators?
Answer:
- Iterable: `__iter__` returns iterator. Iterator: `__next__`. Generators yield values and keep state.

```py
def gen(): yield from (1,2,3)
```

---

Q6. Comprehensions vs generator expressions?
Answer:
- Comprehensions create collections eagerly; generator expressions are lazy.

---

Q7. Context managers & `with`?
Answer:
- Manage resources via `__enter__/__exit__` or `contextlib`.

```py
from contextlib import contextmanager
@contextmanager
def opened(p): f=open(p); 
try: yield f
finally: f.close()
```

---

Q8. Dataclasses vs namedtuple vs attrs?
Answer:
- `dataclass` for batteries-included records; `namedtuple` immutable lightweight; `attrs` rich validations/converters.

---

Q9. Multiple dispatch (`singledispatch`) usage?
Answer:
```py
from functools import singledispatch
@singledispatch
def area(x): ...
@area.register
def _(x: int): return x*x
```

---

Q10. Explain the GIL and how to work around it.
Answer:
- Limits one thread executing bytecode at a time in CPython. For CPU-bound: multiprocessing/NumPy/Cython. For I/O: threads/async.

---

## Functions, OOP, and Protocols

Q11. Why `*args`, `**kwargs` and keyword-only params?
Answer:
- Expressive APIs, forwards-compatibility, and clarity.

```py
def connect(host, /, *, timeout=5, retries=3): ...
```

---

Q12. Descriptor protocol & properties?
Answer:
- `__get__`, `__set__`, `__delete__`. `property` is a descriptor; used for managed attributes.

---

Q13. `__repr__` vs `__str__` best practices.
Answer:
- `__repr__` unambiguous/dev-facing; `__str__` user-friendly. Prefer `dataclass` auto `repr`.

---

Q14. Equality & hashing contract?
Answer:
- If `__eq__` defined and objects are immutable, implement `__hash__` consistently (or set `frozen=True`).

---

Q15. MRO & `super()` cooperative multiple inheritance.
Answer:
- C3 linearization orders bases; use `super()` everywhere to maintain chain.

---

Q16. `__slots__` trade-offs.
Answer:
- Memory/time benefits; disallows new attributes unless in slots; interacts with inheritance carefully.

---

Q17. Pattern matching (PEP 634) use cases.
Answer:
```py
match token:
    case {"type":"NUM", "val": v}: ...
    case ["(", *mid, ")"]: ...
```

---

Q18. Enums with custom behavior.
Answer:
```py
from enum import Enum
class State(Enum): NEW=1; RUN=2; DONE=3
```

---

Q19. Abstract base classes vs Protocols.
Answer:
- ABCs (nominal), Protocols (structural). Prefer Protocols for plugins.

---

Q20. Context variables in async apps.
Answer:
- `contextvars` for request-scoped data across awaits; better than thread locals.

---

## Performance & Memory

Q21. Common performance wins.
Answer:
- Use builtins (`sum`, `min`), dict/set lookups, list comp over appends in loops, generator pipelines, avoid repeated attribute lookups.

---

Q22. `timeit` vs naive timing.
Answer:
- `timeit` isolates from background noise and disables GC; use for microbenchmarks.

---

Q23. Avoid quadratic behavior.
Answer:
- Prefer sets/maps, join strings once, avoid nested loops when a data structure can help.

```py
# BAD
out=""
for s in items: out += s
# GOOD
out="".join(items)
```

---

Q24. Memory profiling.
Answer:
- `tracemalloc`, `pympler`; watch object churn, large dicts, and copy patterns.

---

Q25. Multiprocessing pitfalls.
Answer:
- Pickling overhead, copy-on-write on Unix, Windows spawn; guard with `if __name__ == "__main__":`.

---

Q26. Caching: `lru_cache` and invalidation.
Answer:
- Cache pure functions; expose manual `.cache_clear()` or use TTL wrappers.

---

Q27. Vectorization.
Answer:
- Use NumPy/Pandas for bulk ops, leverage BLAS; minimizes Python-level loops.

---

Q28. Concurrency patterns.
Answer:
- Producer-consumer queues, async tasks, batching I/O, backpressure, retries with jitter.

---

Q29. File I/O streaming vs buffering.
Answer:
- Iterate over file handles, use `readinto`/memoryview for binary perf.

---

Q30. When to reach for Cython/Numba.
Answer:
- Hot numeric loops or tight CPU-bound kernels.

---

## Async & Networking

Q31. `asyncio` anatomy.
Answer:
- Event loop, coroutines, tasks, futures; cancellation and timeouts.

---

Q32. Cooperative cancellation & cleanup.
Answer:
```py
async def worker():
    try: await asyncio.sleep(10)
    except asyncio.CancelledError: raise
    finally: await cleanup()
```

---

Q33. Mixing sync libs in async code.
Answer:
- Use `run_in_executor` or choose async-native libraries (HTTPX, aiopg, aiosqlite).

---

Q34. Bounded concurrency.
Answer:
```py
sem = asyncio.Semaphore(10)
async with sem: await do_io()
```

---

Q35. Backpressure & queues.
Answer:
```py
q = asyncio.Queue(maxsize=100)
await q.put(item)  # awaits when full
```

---

Q36. Structured logging with context.
Answer:
- Use `structlog` or `logging` with adapters; include correlation IDs.

---

Q37. Retries with exponential backoff & jitter.
Answer:
```py
import random, asyncio
async def retry(fn, retries=5, base=0.2):
    delay = base
    for _ in range(retries):
        try: return await fn()
        except Exception:
            await asyncio.sleep(delay + random.random()*delay)
            delay *= 2
```

---

Q38. TLS and cert verification.
Answer:
- Use `ssl.create_default_context()`, validate hostnames; never disable verification in prod.

---

Q39. Websocket pitfalls.
Answer:
- Implement pings, timeouts, and backpressure; drop slow clients.

---

Q40. Rate limiting strategies.
Answer:
- Token bucket/Leaky bucket with Redis; 429 with `Retry-After` headers.

---

## Testing & Quality

Q41. `pytest` best practices.
Answer:
- Arrange‑Act‑Assert, fixtures, parameterization, markers, xfail, tmp_path, hypothesis for properties.

---

Q42. Mocking & patching.
Answer:
- Patch where used, not where defined; prefer DI for testability; `AsyncMock` for async fns.

---

Q43. Type checking in CI.
Answer:
- `mypy`/`pyright` gates; `ruff` + `black` for lint/format; enforce with pre-commit hooks.

---

Q44. Security static analysis.
Answer:
- `bandit`, `safety`/`pip-audit` for deps; pin hashes with `pip-tools`/`poetry`.

---

Q45. Reproducible envs.
Answer:
- Lock files, wheels, Python version pinning; containers for parity.

---

Q46. Feature flags & config.
Answer:
- Twelve‑factor config, environment-specific settings, flag libraries.

---

Q47. Observability.
Answer:
- Prometheus exporters, OpenTelemetry traces, structured logs; red/black box checks.

---

Q48. CLI ergonomics.
Answer:
- `argparse` vs `click/typer`; autocompletion, helpful `--help`, exit codes.

---

Q49. Packaging modern project.
Answer:
- `pyproject.toml`, build backend, versioning (SemVer), CI publish pipeline.

---

Q50. Common pitfalls checklist.
Answer:
- Mutable defaults, late binding loops, floating point surprises, shadowing builtins, resource leaks.

---

## Snippets

Q51. Late-binding closure fix.
Answer:
```py
funcs = [lambda x=i: x for i in range(5)]
```

---

Q52. Top‑K with heap.
Answer:
```py
import heapq
heapq.nlargest(3, items, key=lambda x: x.score)
```

---

Q53. Grouping by key.
Answer:
```py
from itertools import groupby
items.sort(key=lambda x: x.k)
groups = {k:list(g) for k,g in groupby(items, key=lambda x: x.k)}
```

---

Q54. Timed LRU cache.
Answer:
```py
from functools import lru_cache
@lru_cache(maxsize=1024)
def lookup(k): ...
```

---

Q55. Safe JSON.
Answer:
```py
import json
def dumps(obj): return json.dumps(obj, ensure_ascii=False, separators=(",",":"))
```

---

Q56. Retry decorator.
Answer:
```py
def retry(times=3):
    def deco(fn):
        @wraps(fn)
        def w(*a, **k):
            for i in range(times):
                try: return fn(*a, **k)
                except Exception as e:
                    if i==times-1: raise
        return w
    return deco
```

---

Q57. Timer context manager.
Answer:
```py
from time import perf_counter
class Timer:
    def __enter__(self): self.t=perf_counter(); return self
    def __exit__(self, *e): self.dt=perf_counter()-self.t
```

---

Q58. Dataclass ordering & hashing.
Answer:
```py
from dataclasses import dataclass
@dataclass(frozen=True, order=True)
class Key: a:int; b:int
```

---

Q59. Async rate limiter token bucket (simplified).
Answer:
```py
class Rate:
    def __init__(self, rate, burst):
        self.rate=rate; self.burst=burst; self.tokens=burst; self.t=time.monotonic()
        self.lock=asyncio.Lock()
    async def take(self):
        async with self.lock:
            now=time.monotonic(); self.tokens=min(self.burst, self.tokens+(now-self.t)*self.rate); self.t=now
            if self.tokens<1: return False
            self.tokens-=1; return True
```

---

Q60. Text progress bar.
Answer:
```py
def bar(p): w=30; f=int(p*w); return "["+"#"*f+"-"*(w-f)+"]"
```

---

## More High‑Yield (Q61–Q100)
Answer:
- Cover: pathlib, subprocess safety, regex performance, csv/arrow/parquet I/O, pandas pitfalls (`SettingWithCopy`), SQLAlchemy ORM patterns, FastAPI/Django signals trade-offs, asyncio pitfalls (gather vs wait), signals & graceful shutdown, contextlib utilities, decimal vs float, secrets vs random, cryptography best practices, and secure file handling.
