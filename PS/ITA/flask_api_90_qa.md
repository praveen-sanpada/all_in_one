# Flask API Interview Q&A (90) — Copy-Paste Friendly

> Format: `Q# Question` then `Answer` with concise explanation and code where helpful.

---

## Core

Q1. What is Flask?
Answer:
- A lightweight WSGI web framework with minimal core and extensible ecosystem. Great for APIs and microservices.

---

Q2. How to create a minimal app?
Answer:
```py
from flask import Flask
app = Flask(__name__)
@app.get("/")
def home(): return "Hello"
if __name__ == "__main__": app.run()
```

---

Q3. Blueprint—what and why?
Answer:
- Modularize routes into components; register on app with a URL prefix.

```py
bp = Blueprint("users", __name__, url_prefix="/users")
@bp.get("/") def list_users(): ...
app.register_blueprint(bp)
```

---

Q4. App factory pattern?
Answer:
- Create `create_app(config)` function to build app per env and for tests.

---

Q5. Request/response objects?
Answer:
- `flask.request` for incoming data; return string/tuple/Response; jsonify with `flask.jsonify`.

---

Q6. Config management?
Answer:
- `app.config.from_pyfile/from_object/from_envvar`; use env vars and default classes.

---

Q7. Jinja templates vs APIs?
Answer:
- Flask supports both; for APIs prefer JSON responses and `Blueprint`s.

---

Q8. URL building?
Answer:
- `url_for("endpoint", **params)` to avoid hardcoded paths.

---

Q9. Error handlers?
Answer:
```py
@app.errorhandler(404)
def not_found(e): return {"error":"not found"}, 404
```

---

Q10. Middleware / before/after request?
Answer:
- `@app.before_request`, `@app.after_request` for cross-cutting concerns (logging, auth).

---

## REST & Serialization

Q11. Marshmallow/Flask-Smorest usage?
Answer:
- Schema-based validation and OpenAPI docs.

```py
class UserSchema(Schema):
    id = fields.Int(dump_only=True)
    email = fields.Email(required=True)
```

---

Q12. Flask-RESTful vs Flask-Smorest vs pure Flask?
Answer:
- RESTful adds Resource classes; Smorest integrates Marshmallow + OpenAPI; pure Flask gives full control.

---

Q13. Authentication strategies?
Answer:
- JWT (Flask-JWT-Extended), sessions/cookies, OAuth flows; store JWT in HTTP-only cookies.

---

Q14. Rate limiting?
Answer:
- `flask-limiter` with Redis backend; decorators for per-route limits.

---

Q15. Pagination pattern?
Answer:
- `?page`/`?per_page` with SQLAlchemy’s `paginate`; or manual limit/offset; include `next/prev` links via `url_for`.

---

Q16. Versioning API?
Answer:
- Prefix routes (`/v1/`) or header-based versioning via blueprints.

---

Q17. CORS?
Answer:
- `flask-cors` to configure allowed origins/headers/methods.

---

Q18. Content negotiation?
Answer:
- Check `Accept` header; return JSON/XML accordingly; usually JSON only for APIs.

---

Q19. Idempotency?
Answer:
- Use idempotency keys on POST, safe PUT for upserts, and ensure handler logic is idempotent.

---

Q20. Validation without Marshmallow?
Answer:
- Pydantic (via Flask-Pydantic) or manual validation with `jsonschema`/custom code.

---

## Database & ORM

Q21. SQLAlchemy integration?
Answer:
- `flask_sqlalchemy` extension or plain SQLAlchemy with session per request pattern.

---

Q22. Session lifecycle?
Answer:
- Bind session to app context; remove/commit in `teardown_appcontext` to avoid leaks.

---

Q23. Alembic migrations?
Answer:
- Manage schema versions; run via Flask-Migrate (`flask db migrate/upgrade`).

---

Q24. N+1 query mitigation?
Answer:
- Use eager loading: `joinedload/subqueryload`, proper indexes, and pagination.

---

Q25. Transactions?
Answer:
- `session.begin()` contextmanager; handle rollback on exceptions.

---

Q26. SQLite vs Postgres in Flask?
Answer:
- SQLite for dev/small apps; Postgres for prod features (concurrency, JSONB, extensions).

---

Q27. Caching?
Answer:
- `flask-caching` with Redis/Memcached; cache per-view/results; set invalidation rules.

---

Q28. Background tasks?
Answer:
- Celery/RQ with Redis; trigger from routes and track results.

---

Q29. File uploads?
Answer:
- `request.files`, stream to storage; validate MIME/size; use presigned URLs for S3.

---

Q30. WebSockets?
Answer:
- Flask-SocketIO (uses eventlet/gevent) or run a sidecar service; consider ASGI frameworks for heavy WS.

---

## Security & Ops

Q31. CSRF for APIs?
Answer:
- Prefer stateless APIs (JWT) without CSRF; for cookie-based auth, enable CSRF tokens.

---

Q32. Secure headers?
Answer:
- Set HSTS, CSP, X-Frame-Options, etc., via `flask-talisman` or custom middleware.

---

Q33. Logging best practices?
Answer:
- Structured JSON logging, request IDs, gunicorn integration, error reporting (Sentry).

---

Q34. Rate limit and throttling at edge?
Answer:
- NGINX/API Gateway/CloudFront/WAF; combine with app-level limiter.

---

Q35. Gunicorn workers?
Answer:
- `--workers` per CPU (2-4× cores), `--worker-class gevent` for I/O heavy; tune timeouts/keep-alive.

---

Q36. Health checks?
Answer:
- `/healthz` and `/ready` endpoints; DB connectivity tests in readiness.

---

Q37. Blue‑green deployments?
Answer:
- Run two stacks behind LB; switch traffic; database migrations backward-compatible.

---

Q38. Secrets management?
Answer:
- Env vars, AWS Secrets Manager/Parameter Store; never commit secrets.

---

Q39. Testing Flask apps?
Answer:
- `app.test_client()`/pytest fixtures; isolate DB with transactions and tmp DBs.

---

Q40. CI/CD steps?
Answer:
- Lint/format, tests, build image, run DB migrations, deploy with rollbacks.

---

## Patterns & Snippets

Q41. Request validation decorator.
Answer:
```py
def require_json(keys):
    def deco(fn):
        @wraps(fn)
        def w(*a, **k):
            data = request.get_json(force=True, silent=False)
            missing = [x for x in keys if x not in data]
            if missing: return {"error": f"missing {missing}"}, 400
            return fn(*a, **k, data=data)
        return w
    return deco
```

---

Q42. Error response helper.
Answer:
```py
def err(status, msg): return ({"error": msg}, status, {"Content-Type":"application/json"})
```

---

Q43. SQLAlchemy model.
Answer:
```py
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String, unique=True, index=True, nullable=False)
```

---

Q44. JWT example (Flask-JWT-Extended).
Answer:
```py
from flask_jwt_extended import create_access_token, jwt_required, get_jwt_identity
@app.post("/login")
def login(): return {"access_token": create_access_token(identity=user.id)}
@app.get("/me")
@jwt_required()
def me(): return {"id": get_jwt_identity()}
```

---

Q45. CORS setup.
Answer:
```py
from flask_cors import CORS
CORS(app, resources={r"/api/*": {"origins": "https://example.com"}})
```

---

Q46. Pagination util.
Answer:
```py
def paginate(q, page, per):
    items = q.limit(per).offset((page-1)*per).all()
    return {"items":[i.to_dict() for i in items]}
```

---

Q47. Blueprints by module.
Answer:
- Organize per domain (users, posts, auth) with their own models/routes/schemas.

---

Q48. CLI commands.
Answer:
```py
@app.cli.command("seed")
def seed(): ...
```

---

Q49. Streaming response.
Answer:
```py
def generate(): yield from ("chunk\n" for _ in range(3))
return app.response_class(generate(), mimetype="text/plain")
```

---

Q50. ETag support.
Answer:
```py
resp = jsonify(data); resp.set_etag(calc_hash(data)); return resp
```

---

## Advanced

Q51. App context vs request context?
Answer:
- App context provides `current_app`; request context provides `request`, `g`, `session`. Push context appropriately in CLIs/tests.

---

Q52. `g` object usage?
Answer:
- Store request‑scoped objects (db session, user) to share across functions.

---

Q53. Dependency injection pattern?
Answer:
- Pass services into app factory; avoid globals; wire implementations per env for testing.

---

Q54. Idempotent consumers?
Answer:
- Ensure POST handlers can be retried safely (dedupe keys, conditional updates).

---

Q55. OpenAPI docs generation?
Answer:
- Flask-Smorest or Flask-RESTX for Swagger UI and schema generation.

---

Q56. Cache busting?
Answer:
- Versioned URLs, `Cache-Control`/ETag headers; CDNs for static assets.

---

Q57. Webhooks security?
Answer:
- Verify signatures (HMAC), replay protection, and return 2xx quickly, offload heavy work to jobs.

---

Q58. Multi-tenant authorization?
Answer:
- Include tenant ID claims in JWT and enforce at query layer; ensure unique indexes include tenant column.

---

Q59. Blueprints + application factory testing?
Answer:
- Build app per test with test config; register blueprints conditionally; use fixtures for clients.

---

Q60. Content compression?
Answer:
- `flask-compress` for gzip/brotli; set proper content types and vary headers.

---

Q61–Q90.
Answer:
- Add more on: GraphQL (Ariadne), WebSocket fallbacks, request size limits, file streaming to S3, tracing with OpenTelemetry, gunicorn preload vs lazy-apps, graceful shutdown, SIGTERM handlers, feature flags, and domain-driven package layout.
