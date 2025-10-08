# Python Interview Q&A (120) — Copy-Paste Friendly

> Format: `Q# Question` then `Answer` with concise explanation and code where helpful.

---

## Core Language

Q1. What is Python?
Answer:
- A high-level, interpreted, dynamically-typed language emphasizing readability and batteries-included standard library.

---

Q2. CPython vs PyPy vs others?
Answer:
- CPython: reference implementation, C-based. PyPy: JIT-compiled, faster for long-running code. Others: Jython (JVM), IronPython (.NET), MicroPython (embedded).

---

Q3. Dynamic vs strongly typed in Python?
Answer:
- Dynamic: types checked at runtime; Strong: no implicit unsafe coercions (e.g., `'1' + 1` is error).

---

Q4. What are Python’s built-in data types?
Answer:
- Numeric (`int`, `float`, `complex`), `bool`, `str`, `bytes`, `bytearray`, `list`, `tuple`, `set`, `frozenset`, `dict`, `range`, `NoneType`.

---

Q5. Mutable vs immutable types?
Answer:
- Immutable: `int`, `float`, `bool`, `str`, `tuple`, `frozenset`, `bytes`. Mutable: `list`, `dict`, `set`, `bytearray`.

---

Q6. What is `PEP`?
Answer:
- Python Enhancement Proposal—design documents (e.g., PEP 8 style, PEP 484 typing).

---

Q7. Explain `__name__ == "__main__"`.
Answer:
- Executes block only when file run as script, not when imported.

```py
if __name__ == "__main__":
    main()
```

---

Q8. What are list/tuple/dict/set comprehensions?
Answer:
- Concise syntax to construct collections.

```py
squares = [x*x for x in range(10)]
evens = {x for x in range(10) if x % 2 == 0}
mapping = {c: ord(c) for c in "abc"}
```

---

Q9. Shallow vs deep copy?
Answer:
- `copy.copy` copies container, references same inner objects; `copy.deepcopy` copies recursively.

---

Q10. What is slicing?
Answer:
- `seq[start:stop:step]` creates a subsequence.

```py
a[::2]  # every other element
```

---

## Functions & OOP

Q11. Default, keyword, var-positional and var-keyword params?
Answer:
- `def f(a, b=1, *args, **kwargs): ...`

---

Q12. Pos-only and kw-only parameters (PEP 570/3102)?
Answer:
- `def f(a, /, b, *, c): ...` → `a` positional-only, `c` keyword-only.

---

Q13. First-class functions & higher-order functions?
Answer:
- Functions are objects; pass as args/return values; use `map`, `filter`, `functools.partial`.

---

Q14. Closures?
Answer:
- Inner function capturing variables from enclosing scope.

```py
def adder(n):
    def add(x): return x + n
    return add
```

---

Q15. `nonlocal` vs `global`?
Answer:
- `nonlocal` binds to nearest enclosing (non-global) scope var; `global` binds module-level var.

---

Q16. Decorators—what and why?
Answer:
- Functions that wrap other functions to add behavior.

```py
from functools import wraps
def logged(fn):
    @wraps(fn)
    def w(*a, **k): print(fn.__name__); return fn(*a, **k)
    return w
```

---

Q17. `@property` usage?
Answer:
- Create managed attributes with getters/setters.

```py
class C:
    def __init__(self): self._x = 0
    @property
    def x(self): return self._x
    @x.setter
    def x(self, v): self._x = v
```

---

Q18. Dunder methods (`__repr__`, `__str__`, etc.)?
Answer:
- Special methods to integrate with Python protocols (iteration, arithmetic, context managers).

---

Q19. Data classes (PEP 557)?
Answer:
- `@dataclass` auto-generates init/eq/repr, etc.

```py
from dataclasses import dataclass
@dataclass
class Point: x: int; y: int
```

---

Q20. `__slots__` purpose?
Answer:
- Restrict attribute creation and reduce memory by avoiding per-instance `__dict__`.

---

## Iterables, Generators, Context Managers

Q21. Iterable vs iterator?
Answer:
- Iterable implements `__iter__` returning an iterator; iterator implements `__next__` and `__iter__` (returns self).

---

Q22. Generator function vs generator expression?
Answer:
- Function uses `yield`; expression `(x*x for x in it)` lazy-produces values.

---

Q23. `yield from` usage?
Answer:
- Delegates to sub-iterator.

```py
def flat(nested):
    for it in nested:
        yield from it
```

---

Q24. Context managers & `with`?
Answer:
- Define `__enter__`/`__exit__` or use `contextlib`. Manage resources safely.

```py
from contextlib import contextmanager
@contextmanager
def opened(path):
    f = open(path)
    try: yield f
    finally: f.close()
```

---

Q25. `itertools` favorites?
Answer:
- `chain`, `islice`, `groupby`, `product`, `permutations`, `combinations`, `accumulate`, `tee`.

---

Q26. `functools` helpers?
Answer:
- `lru_cache`, `reduce`, `partial`, `singledispatch`, `cached_property` (3.8+).

---

Q27. `lru_cache` example?
Answer:
```py
from functools import lru_cache
@lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n-1)+fib(n-2)
```

---

Q28. `singledispatch`?
Answer:
- Generic functions based on first arg type.

```py
from functools import singledispatch
@singledispatch
def area(s): raise NotImplementedError
@area.register
def _(s: int): return s*s
```

---

Q29. `with` + custom context manager class?
Answer:
```py
class CM:
    def __enter__(self): print("enter"); return self
    def __exit__(self, exc_type, exc, tb): print("exit"); return False
```

---

Q30. How to make an object iterable?
Answer:
```py
class Counter:
    def __init__(self,n): self.n=n
    def __iter__(self): 
        i=0
        while i<self.n:
            yield i; i+=1
```

---

## Exceptions & Logging

Q31. Exception hierarchy basics?
Answer:
- `BaseException` → `Exception` → specific exceptions. Avoid catching `BaseException` (catches `SystemExit`, `KeyboardInterrupt`).

---

Q32. Create custom exception?
Answer:
```py
class MyError(Exception): pass
```

---

Q33. `try/except/else/finally` semantics?
Answer:
- `else` runs if no exception; `finally` always runs; return in `finally` overrides exceptions (avoid).

---

Q34. Best practices for logging?
Answer:
- Use `logging` module, named loggers, structured context, handlers/formatters; avoid `print` in libraries.

---

Q35. Re-raising exceptions?
Answer:
- Use `raise` to preserve traceback; `raise e` changes context in older versions—prefer `raise`.

---

Q36. Exception chaining?
Answer:
- `raise NewError(...) from e` keeps causal chain.

---

Q37. Catch multiple exceptions?
Answer:
```py
try: ...
except (ValueError, TypeError) as e:
    ...
```

---

Q38. Suppress specific exceptions?
Answer:
```py
from contextlib import suppress
with suppress(FileNotFoundError):
    os.remove("tmp.txt")
```

---

Q39. `warnings` vs exceptions?
Answer:
- Non-fatal alerts for deprecations/behavior; controllable via filters.

---

Q40. `assert` usage caveat?
Answer:
- Stripped when running Python with `-O`; don’t rely on for critical checks in production.

---

## Modules, Packages, Imports

Q41. What is a module vs package?
Answer:
- Module = Python file; package = directory with `__init__.py` (namespace packages can omit it).

---

Q42. Absolute vs relative imports?
Answer:
- Absolute from project root; relative use leading dots within packages.

---

Q43. Circular import issues?
Answer:
- Import-time execution can cause `ImportError`; resolve by moving imports inside functions or refactoring structure.

---

Q44. `__all__` purpose?
Answer:
- Controls what `from pkg import *` exports; also documentation signal.

---

Q45. Namespace packages (PEP 420)?
Answer:
- Packages spread across directories (no `__init__.py` needed).

---

Q46. Entry points / console scripts (packaging)?
Answer:
- Define CLI in `pyproject.toml`/`setup.cfg` `console_scripts` to create executables.

---

Q47. Virtual environments—why?
Answer:
- Isolate dependencies per project. Use `venv`, `virtualenv`, `conda`, Poetry.

---

Q48. `pyproject.toml`?
Answer:
- Modern packaging config (PEP 517/518); declares build system and tool configs (Poetry, Flit, setuptools).

---

Q49. Editable installs?
Answer:
- `pip install -e .` for local development to reflect changes without reinstall.

---

Q50. Import hooks?
Answer:
- Customize import behavior via `sys.meta_path` loaders; advanced use cases (plugins, ZIP imports).

---

## Standard Library Highlights

Q51. `pathlib` vs `os.path`?
Answer:
- `pathlib` provides object-oriented path operations and better readability.

---

Q52. `subprocess` safe usage?
Answer:
- Prefer list args, avoid `shell=True` unless necessary; use `check=True`, capture output with `capture_output=True`.

---

Q53. `json` pitfalls?
Answer:
- No datetime/decimal by default; custom encoder/decoder; beware float precision.

---

Q54. `datetime` timezone-aware?
Answer:
- Use `datetime.timezone.utc` or `zoneinfo` (3.9+) for IANA zones.

---

Q55. `collections` useful types?
Answer:
- `Counter`, `defaultdict`, `deque`, `namedtuple`, `ChainMap`, `UserDict`/`UserList`/`UserString`.

---

Q56. `heapq` usage?
Answer:
- Priority queues / top‑N selections.

```py
import heapq
largest = heapq.nlargest(3, nums)
```

---

Q57. `re` basics?
Answer:
- Raw strings `r"..."`, compile patterns, use groups and named groups; beware catastrophic backtracking.

---

Q58. `uuid` usage?
Answer:
```py
import uuid; uuid.uuid4()
```

---

Q59. `multiprocessing` vs `threading`?
Answer:
- Processes sidestep GIL for CPU-bound; threads good for I/O-bound; use `concurrent.futures` for simple pools.

---

Q60. `asyncio` core?
Answer:
- Event loop, coroutines (`async def`), tasks, awaitables. Cooperative concurrency for I/O-bound operations.

---

## Concurrency & Async

Q61. GIL—what is it?
Answer:
- Global Interpreter Lock allowing one thread to execute Python bytecode at a time in CPython; CPU-bound code benefits from multiprocessing/NumPy/C extensions.

---

Q62. When to use threads vs asyncio vs processes?
Answer:
- Threads: blocking I/O; asyncio: async I/O; processes: CPU-bound or C-extensions not available.

---

Q63. `async`/`await` example?
Answer:
```py
import asyncio

async def fetch(n):
    await asyncio.sleep(0.1)
    return n

async def main():
    results = await asyncio.gather(*(fetch(i) for i in range(3)))
    print(results)

asyncio.run(main())
```

---

Q64. `create_task` vs `gather`?
Answer:
- `create_task` schedules coroutine concurrently; `gather` waits for many (with error aggregation).

---

Q65. Async context manager and iterators?
Answer:
- Use `async with` and `async for`; define `__aenter__/__aexit__`, `__aiter__/__anext__`.

---

Q66. Cooperative cancellation?
Answer:
- Use `asyncio.CancelledError`, timeouts, and check cancellation points (`await`); clean up in `finally`.

---

Q67. Thread safety for data structures?
Answer:
- Use locks (`threading.Lock`), queues (`queue.Queue`), or thread-safe structures; avoid sharing mutable state without synchronization.

---

Q68. Process pools?
Answer:
- `concurrent.futures.ProcessPoolExecutor` for CPU tasks; beware picklability of functions/closures.

---

Q69. `asyncio` and blocking calls?
Answer:
- Offload blocking work with `run_in_executor` or refactor to async APIs.

---

Q70. Aiohttp/HTTPX differences (high-level)?
Answer:
- Both support async HTTP; HTTPX offers sync+async API and HTTP/2; aiohttp is mature server+client framework.

---

## Typing & Tooling

Q71. Type hints (PEP 484) benefits?
Answer:
- Better tooling, refactoring, and documentation; checked by `mypy`, `pyright` (static).

---

Q72. Common typing constructs?
Answer:
- `Optional`, `Union`/`|`, `TypedDict`, `Protocol`, `Literal`, `Final`, `Generic`, `TypeVar`, `NewType`.

---

Q73. `dataclasses` with types?
Answer:
```py
from dataclasses import dataclass
from typing import Optional
@dataclass
class User: id: int; name: str; email: Optional[str] = None
```

---

Q74. `Protocol` vs ABC?
Answer:
- Structural typing (duck typing) vs nominal typing; `Protocol` matches by method signatures.

---

Q75. `typing.Any` vs `typing.Unknown`?
Answer:
- Python has `Any`; “unknown” concept modeled by `object`/`typing.Any` with strict checkers (pyright has `Unknown`). Prefer `Any` sparingly.

---

Q76. `Self` type (PEP 673)?
Answer:
- Annotate methods returning the current class for fluent APIs.

---

Q77. `TypedDict` usage?
Answer:
```py
from typing import TypedDict
class UserTD(TypedDict):
    id: int
    name: str
```

---

Q78. Runtime type checking?
Answer:
- Python hints are not enforced at runtime; use `pydantic`, `beartype`, or manual checks for runtime validation.

---

Q79. Linting/formatting stack?
Answer:
- `ruff` or `flake8` + `black` + `isort` + `mypy`/`pyright` + `pytest` in CI.

---

Q80. Packaging with Poetry?
Answer:
- `poetry init`, `poetry add`, `poetry build`, `poetry publish`; manages virtualenv and dependencies.

---

## Testing

Q81. `pytest` fixtures and parametrization?
Answer:
- Reusable setup/teardown with `@pytest.fixture`, supply parameters via `@pytest.mark.parametrize`.

---

Q82. Mocking with `unittest.mock`?
Answer:
- `patch`, `Mock`, `MagicMock`, `AsyncMock` to replace dependencies in tests.

---

Q83. Property-based testing?
Answer:
- `hypothesis` generates test cases from invariants.

---

Q84. Test isolation best practices?
Answer:
- Temp directories (`tmp_path`), monkeypatch env/paths, deterministic seeds, unique resources per test.

---

Q85. Code coverage?
Answer:
- `coverage.py` and pytest plugin; aim for meaningful coverage, not 100% blindly.

---

Q86. Golden/master tests caveats?
Answer:
- Use sparingly; update on intentional changes; prefer behavior assertions to brittle snapshots.

---

Q87. Integration tests with DB?
Answer:
- Use containers (Testcontainers), transactions rollback, or ephemeral DBs per run.

---

Q88. CI for Python projects?
Answer:
- Use GitHub Actions/CI to run lint, type-check, tests across versions (`3.x`) and platforms.

---

Q89. Benchmarking micro/perf tests?
Answer:
- `timeit` for micro; `pytest-benchmark`; ensure isolation, warmups, and statistical significance.

---

Q90. Fakes vs mocks vs stubs?
Answer:
- Fakes are working lightweight implementations; mocks assert calls; stubs return canned responses.

---

## Data, Web, & Ecosystem

Q91. Popular web frameworks?
Answer:
- Django (batteries), Flask (micro), FastAPI (ASGI + type hints), Starlette (ASGI).

---

Q92. ORM choices?
Answer:
- SQLAlchemy, Django ORM, Tortoise ORM, peewee; prefer migrations with Alembic for SQLAlchemy.

---

Q93. Async web servers?
Answer:
- Uvicorn/Hypercorn (ASGI), Gunicorn with `uvicorn.workers.UvicornWorker` for FastAPI, `gunicorn` + `gevent` or `eventlet` for WSGI.

---

Q94. Data science stack?
Answer:
- NumPy, Pandas, Matplotlib/Plotly, SciPy, scikit-learn, JAX/PyTorch/TensorFlow; use virtualenvs and pin versions.

---

Q95. Serialization formats?
Answer:
- JSON, MessagePack, Avro, Protobuf, Parquet (via pandas/pyarrow). Choose by schema/size/perf needs.

---

Q96. C extensions & performance?
Answer:
- Use Cython, Numba (JIT), or write C-extensions; vectorize with NumPy; avoid Python loops in heavy numeric code.

---

Q97. CLI apps?
Answer:
- `argparse`, `click`, `typer` for ergonomic CLIs with autocompletion and type hints.

---

Q98. Task queues?
Answer:
- Celery/RQ/Huey/Arq for background tasks (Redis/RabbitMQ backends).

---

Q99. Caching?
Answer:
- `functools.lru_cache`, Redis/memcached, HTTP cache headers for web apps.

---

Q100. Config management?
Answer:
- `pydantic-settings`, `dynaconf`, `dotenv`, `os.environ`, hierarchical configs per env.

---

## Advanced & Internals

Q101. How does reference counting & GC work?
Answer:
- CPython uses reference counting + cyclic GC for container cycles; `__del__` can complicate collection.

---

Q102. Descriptor protocol?
Answer:
- `__get__`, `__set__`, `__delete__` enabling properties, methods, and managed attributes.

---

Q103. Metaclasses?
Answer:
- Classes of classes (`type`); customize class creation (ORMs, django models). Use sparingly.

---

Q104. MRO (Method Resolution Order)?
Answer:
- C3 linearization ordering for multiple inheritance; inspect via `C.mro()`.

---

Q105. `__getattr__` vs `__getattribute__`?
Answer:
- `__getattr__` called when attribute missing; `__getattribute__` called for every access—must delegate to `object.__getattribute__` to avoid recursion.

---

Q106. Interning & small integers?
Answer:
- CPython interns short strings and small integers for performance/memory; implementation detail—don’t rely on it.

---

Q107. `*` unpacking tricks?
Answer:
```py
a, *mid, b = range(5)   # a=0, mid=[1,2,3], b=4
```

---

Q108. `__call__` usage?
Answer:
- Make instances callable like functions (useful for strategies, functors).

---

Q109. Context variables (PEP 567)?
Answer:
- `contextvars` for context-local state in async code (better than thread locals under async).

---

Q110. `eval`/`exec` risks and alternatives?
Answer:
- Security risks; prefer `ast.literal_eval`, or define safe interpreters.

---

Q111. Frozen dataclasses & slots?
Answer:
```py
@dataclass(frozen=True, slots=True)
class Key: a: int; b: int
```

---

Q112. Pattern matching (PEP 634+) basics?
Answer:
```py
match point:
    case (0, y): ...
    case {"x": 0, "y": y}: ...
```

---

Q113. `__enter__` returning self vs resource?
Answer:
- Can return any object for `as` binding; common to return resource/manager per need.

---

Q114. `sys.getsizeof` caveat?
Answer:
- Returns shallow size; collections have overhead per element; use `pympler` for deep sizing.

---

Q115. Performance of lists vs tuples?
Answer:
- Tuples slightly smaller/faster to iterate; lists are mutable and better for frequent updates.

---

Q116. Sorting with key vs cmp?
Answer:
- Use `key` functions; decorated-sort (Schwartzian transform) via `key=lambda ...`; total ordering via `functools.total_ordering`.

---

Q117. Hashable vs equality?
Answer:
- Objects used as dict keys must be hashable and immutable; `__hash__` and `__eq__` must be consistent.

---

Q118. Dataclass `order=True` caveats?
Answer:
- Orders by field definition; ensure fields form a valid ordering; consider `functools.total_ordering` or custom methods.

---

Q119. Cooperative multiple inheritance?
Answer:
- Use `super()` consistently and ensure compatible signatures.

---

Q120. Packaging wheels vs sdists?
Answer:
- Wheels are built distributions for fast install; sdists are source archives. Prefer wheels for binary deps and speed.

---
