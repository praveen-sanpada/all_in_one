# FastAPI Interview Q&A (90) — Copy-Paste Friendly

> Format: `Q# Question` then `Answer` with concise explanation and code where helpful.

---

## Core

Q1. What is FastAPI?
Answer:
- A modern, high-performance ASGI framework for building APIs with Python type hints, automatic validation, and OpenAPI docs. Built on Starlette & Pydantic.

---

Q2. Minimal example?
Answer:
```py
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
def root(): return {"hello": "world"}
```

---

Q3. Why is FastAPI fast?
Answer:
- Uses Starlette (async) and Pydantic validation; uvicorn/httptools/uvloop stack; minimal overhead.

---

Q4. Path, query, body parameters?
Answer:
- Declare via function parameters with types; use `Path`, `Query`, `Body` for metadata/defaults.

```py
from fastapi import Path, Query
@app.get("/items/{item_id}")
def read_item(item_id: int = Path(..., gt=0), q: str | None = Query(None, max_length=50)): ...
```

---

Q5. Request body models (Pydantic)?
Answer:
```py
from pydantic import BaseModel
class Item(BaseModel): name: str; price: float
@app.post("/items")
def create_item(item: Item): return item
```

---

Q6. Response models & filtering?
Answer:
- `response_model=Schema` ensures output validation and field filtering.

---

Q7. Dependency injection (Depends)?
Answer:
- Declare dependencies as parameters with `Depends(callable)` for auth/db sessions/config.

```py
from fastapi import Depends
def get_db(): ...
@app.get("/users")
def list_users(db = Depends(get_db)): ...
```

---

Q8. Background tasks?
Answer:
- Use `BackgroundTasks` to run post-response jobs (emails, cleanup).

---

Q9. Middleware?
Answer:
- Add with `app.middleware("http")`; or Starlette’s Middleware classes.

---

Q10. Exception handlers?
Answer:
```py
from fastapi import Request
from fastapi.responses import JSONResponse
@app.exception_handler(MyError)
async def handle_my_error(req: Request, exc: MyError):
    return JSONResponse({"error": str(exc)}, status_code=400)
```

---

## Async & Concurrency

Q11. Sync vs async endpoints?
Answer:
- Both allowed; prefer async for I/O-bound; avoid blocking calls in async funcs (use threads or async libs).

---

Q12. Database access pattern?
Answer:
- Dependency to provide per-request DB session; close in `finally`. Use async drivers (encode/databases, SQLAlchemy 2.0 async).

---

Q13. Using SQLAlchemy 2.0 async?
Answer:
```py
from sqlalchemy.ext.asyncio import AsyncSession
async def get_db() -> AsyncSession: ...
@app.get("/items")
async def items(db: AsyncSession = Depends(get_db)): ...
```

---

Q14. Limiting concurrency?
Answer:
- Use semaphores, queue workers, or rate limit middleware; prefer external queues for heavy tasks.

---

Q15. WebSockets?
Answer:
```py
from fastapi import WebSocket
@app.websocket("/ws")
async def ws_echo(ws: WebSocket):
    await ws.accept()
    while True:
        data = await ws.receive_text()
        await ws.send_text(data)
```

---

Q16. Streaming responses?
Answer:
- `StreamingResponse` with async generators; set media type and chunk size.

---

Q17. Server selection?
Answer:
- Uvicorn recommended; Gunicorn with `UvicornWorker` for multi-process. Tune workers/threads per CPU.

---

Q18. Lifespan events?
Answer:
- `@app.on_event("startup")`, `@app.on_event("shutdown")` or ASGI lifespan handlers for resource setup/teardown.

---

Q19. CORS?
Answer:
- `from fastapi.middleware.cors import CORSMiddleware` and configure allowed origins.

---

Q20. File uploads & forms?
Answer:
- `UploadFile` and `Form` to handle multipart; stream to storage to avoid memory spikes.

---

## Validation & Schemas

Q21. Pydantic v1 vs v2?
Answer:
- v2 faster with `pydantic-core`, new `model_validate` API; FastAPI supports both (check version compatibility).

---

Q22. Field validators?
Answer:
```py
from pydantic import BaseModel, field_validator
class User(BaseModel):
    email: str
    @field_validator("email")
    @classmethod
    def check_email(cls, v): assert "@" in v; return v
```

---

Q23. Enums & literals?
Answer:
- Use `Enum` and `Literal` for constrained choices in parameters and models.

---

Q24. Custom responses?
Answer:
- `Response`, `JSONResponse`, `PlainTextResponse`, `FileResponse`, custom media types.

---

Q25. OpenAPI docs & tags?
Answer:
- Auto-generated `/docs` (Swagger) and `/redoc`. Use tags, summaries, descriptions in decorators.

---

Q26. Security schemes?
Answer:
- `fastapi.security` provides OAuth2 (password flow), API keys, HTTP Basic; integrates into OpenAPI.

---

Q27. OAuth2 with JWT?
Answer:
- Implement token endpoint issuing JWT; use `OAuth2PasswordBearer` dependency to protect routes.

---

Q28. Versioning?
Answer:
- Mount sub-apps under `/v1`, `/v2` or use path prefixes and tags.

---

Q29. Response status codes?
Answer:
- Set via `status_code=201` in decorators or return `Response(status_code=...)`.

---

Q30. Request validation errors?
Answer:
- FastAPI returns 422 with detail; customize via exception handlers if needed.

---

## Testing & Docs

Q31. Testing with `TestClient`?
Answer:
```py
from fastapi.testclient import TestClient
client = TestClient(app)
def test_root(): assert client.get("/").status_code == 200
```

---

Q32. Dependency overrides for tests?
Answer:
```py
app.dependency_overrides[get_db] = fake_db
```

---

Q33. OpenAPI customization?
Answer:
- `openapi_tags`, `docs_url`, `redoc_url`, custom OpenAPI schema generation.

---

Q34. Re-usable dependencies?
Answer:
- Share security/auth/db dependencies via `Depends` everywhere; cache with `lru_cache` for singletons (e.g., settings).

---

Q35. Settings pattern?
Answer:
- Pydantic `BaseSettings` for env-driven config; cache via `@lru_cache` to avoid re-parsing per request.

---

Q36. Error payload format?
Answer:
- Default conforms to RFC 7807-like structure; customize globally if using API standards.

---

Q37. API version docs separation?
Answer:
- Mount sub-apps with separate titles/versions; generate separate OpenAPI JSON.

---

Q38. Example request/response in docs?
Answer:
- Use `example` / `examples` in `Body` or Pydantic `model_config` with `json_schema_extra`.

---

Q39. Tags and dependencies per router?
Answer:
- `APIRouter(prefix="/users", tags=["users"], dependencies=[Depends(auth)])`.

---

Q40. Upload limits?
Answer:
- Enforce via server (nginx) and application checks; reject with 413 status when too large.

---

## Security & Auth

Q41. Password hashing?
Answer:
- `passlib[bcrypt]` and `CryptContext`; store hashed passwords, never plain.

---

Q42. JWT best practices?
Answer:
- Short expiry, refresh tokens, store in HTTP-only cookies, rotate secrets, audience/issuer validation.

---

Q43. CSRF considerations?
Answer:
- For cookie-based auth, add CSRF tokens; otherwise APIs with bearer tokens typically don’t use CSRF.

---

Q44. Rate limiting?
Answer:
- Use Starlette middleware or external gateways (API Gateway/NGINX/Cloudflare); Redis-based token bucket.

---

Q45. Permissions/roles?
Answer:
- Enforce via dependencies that check claims/roles/ACLs and raise `HTTPException(403)`.

---

Q46. Caching & ETags?
Answer:
- Add `ETag`/`Last-Modified` headers; use Redis caches for data; annotate responses with cache-control.

---

Q47. Input sanitization?
Answer:
- Pydantic validation, regex constraints, and server-side escaping when generating HTML.

---

Q48. Secrets management?
Answer:
- Load from env/SSM, never commit secrets; rotate keys periodically.

---

Q49. Audit logging?
Answer:
- Log user identity, action, resource, and outcome; use structured logs and correlation IDs.

---

Q50. Webhook verification?
Answer:
- Validate signatures (HMAC), timestamps (replay prevention), and respond quickly (202 + background task).

---

## Ops & Performance

Q51. Workers and concurrency?
Answer:
- Run multiple uvicorn workers via Gunicorn; balance CPU-bound tasks with background workers (Celery/RQ).

---

Q52. Startup/shutdown resource management?
Answer:
- Initialize DB pools, clients (Redis, S3) in startup; close on shutdown to avoid leaks.

---

Q53. Compression and GZip?
Answer:
- `GZipMiddleware` for text responses; set minimum size threshold.

---

Q54. Caching layer?
Answer:
- Redis cache; key versioning; cache bust on writes; decorators to memoize heavy queries.

---

Q55. Observability?
Answer:
- Prometheus middleware, OpenTelemetry traces, structured logs; health/readiness endpoints.

---

Q56. Background jobs?
Answer:
- Celery, Dramatiq, or FastAPI `BackgroundTasks` for light jobs; ensure idempotency and retries.

---

Q57. File streaming to S3?
Answer:
- Stream chunks from `UploadFile.file` to S3 SDK; avoid reading full file in memory.

---

Q58. GraphQL support?
Answer:
- Use Strawberry/FastAPI integration or Ariadne/Graphene on Starlette; co-exist with REST.

---

Q59. Async task cancellation?
Answer:
- Catch `CancelledError`, ensure cleanup in `finally`, propagate cancellation to child tasks.

---

Q60. Head-of-line blocking avoidance?
Answer:
- Keep endpoints non-blocking; break heavy work into jobs; use timeouts and circuit breakers for dependencies.

---

## Real-World Patterns

Q61. Multi-tenant APIs?
Answer:
- Tenant discovery via domain/header; include tenant id in all queries and indexes; enforce in dependencies.

---

Q62. Idempotency keys?
Answer:
- Store keys with outcome; reject duplicates with 409 or return prior result.

---

Q63. Pagination strategies?
Answer:
- Cursor-based over limit/offset for large datasets; return `next_cursor` tokens.

---

Q64. Soft deletes & audit trails?
Answer:
- `deleted_at`, change tables, or event sourcing; expose filtering for `include_deleted` (admin only).

---

Q65. DTO vs ORM models?
Answer:
- Keep Pydantic schemas separate from ORM entities; use `.from_orm()` or SQLAlchemy models with `orm_mode` (v1) / model config in v2.

---

Q66. E2E validation?
Answer:
- Validate at the edge with Pydantic, then again at DB constraints (unique, FK, check) for defense in depth.

---

Q67. Async clients?
Answer:
- `httpx.AsyncClient`, aioredis, async S3 clients; reuse clients across requests via startup dependency.

---

Q68. Throttling & backpressure upstream?
Answer:
- Circuit breakers, retries with exponential backoff and jitter; return 429s with `Retry-After` headers.

---

Q69. Feature flags?
Answer:
- Inject via dependency and config; fetch from a flag service; ensure deterministic behavior per request.

---

Q70. Canary releases?
Answer:
- Split traffic by header/cookie; monitor metrics; roll forward/back on errors.

---

## Snippets

Q71. API Router with prefix and tags.
Answer:
```py
from fastapi import APIRouter
router = APIRouter(prefix="/items", tags=["items"])
@router.get("/") async def list_items(): return []
app.include_router(router)
```

---

Q72. Custom pagination response.
Answer:
```py
class Page(BaseModel): items: list; next: str | None = None
```

---

Q73. Settings object (cached).
Answer:
```py
from functools import lru_cache
class Settings(BaseSettings): db_url: str
@lru_cache() def get_settings(): return Settings()
```

---

Q74. Common error helper.
Answer:
```py
from fastapi import HTTPException
def forbidden(msg="forbidden"): raise HTTPException(403, detail=msg)
```

---

Q75. File download response.
Answer:
```py
from fastapi.responses import FileResponse
@app.get("/report") def report(): return FileResponse("/tmp/r.pdf", media_type="application/pdf", filename="r.pdf")
```

---

Q76. ETag middleware (simplified).
Answer:
```py
@app.middleware("http")
async def etag_mw(req, call_next):
    resp = await call_next(req)
    if resp.media_type == "application/json" and "etag" not in resp.headers:
        body = b""
        async for chunk in resp.body_iterator: body += chunk
        etag = hashlib.md5(body).hexdigest()
        resp.headers["ETag"] = etag
        resp.body_iterator = iter([body])
    return resp
```

---

Q77. OAuth2 password flow skeleton.
Answer:
```py
oauth2 = OAuth2PasswordBearer(tokenUrl="token")
@app.post("/token")
def token(form: OAuth2PasswordRequestForm = Depends()): ...
@app.get("/me")
def me(tok=Depends(oauth2)): ...
```

---

Q78. Background tasks usage.
Answer:
```py
from fastapi import BackgroundTasks
@app.post("/email")
def send_email(bt: BackgroundTasks):
    bt.add_task(send_email_fn, ...); return {"ok": True}
```

---

Q79. Streaming large CSV.
Answer:
```py
from fastapi.responses import StreamingResponse
def iter_csv(): yield "a,b\n"; yield "1,2\n"
@app.get("/csv") def csv(): return StreamingResponse(iter_csv(), media_type="text/csv")
```

---

Q80. Dependency for auth role check.
Answer:
```py
def require_admin(user=Depends(get_user)):
    if not user.is_admin: raise HTTPException(403, "admin only")
    return user
```

---

Q81. DB session dependency (sync).
Answer:
```py
def get_db():
    db = SessionLocal()
    try: yield db
    finally: db.close()
```

---

Q82. Global exception logging.
Answer:
```py
@app.middleware("http")
async def errors(req, call_next):
    try: return await call_next(req)
    except Exception as e:
        logger.exception("error"); raise
```

---

Q83. Request ID middleware.
Answer:
```py
@app.middleware("http")
async def rid(req, call_next):
    req.state.rid = req.headers.get("x-request-id") or str(uuid4())
    resp = await call_next(req); resp.headers["x-request-id"] = req.state.rid; return resp
```

---

Q84. Health & readiness endpoints.
Answer:
```py
@app.get("/healthz") def h(): return {"ok": True}
@app.get("/ready") def r(db=Depends(get_db)): db.execute("SELECT 1"); return {"ready": True}
```

---

Q85. Caching decorator (simple).
Answer:
```py
cache = {}
def cached(fn):
    @wraps(fn)
    async def w(*a, **k):
        key = (fn.__name__, a, tuple(sorted(k.items())))
        if key in cache: return cache[key]
        res = await fn(*a, **k); cache[key] = res; return res
    return w
```

---

Q86. Rate limit middleware outline.
Answer:
- Use Redis INCR with TTL per key (IP/user) and return 429 when exceeding thresholds.

---

Q87. OpenAPI examples on endpoint.
Answer:
```py
@app.post("/items", responses={201: {"content": {"application/json": {"example": {"id":1}}}}})
```

---

Q88. Mounting sub-apps (admin/docs).
Answer:
```py
admin = FastAPI(title="Admin")
app.mount("/admin", admin)
```

---

Q89. GraphQL with Strawberry.
Answer:
```py
schema = strawberry.Schema(query=Query)
graphql_app = GraphQLRouter(schema)
app.include_router(graphql_app, prefix="/graphql")
```

---

Q90. Security headers middleware (simple).
Answer:
```py
@app.middleware("http")
async def sec(req, call_next):
    resp = await call_next(req)
    resp.headers.update({"X-Frame-Options":"DENY","X-Content-Type-Options":"nosniff"})
    return resp
```

---
