# AGENTS.md

## jero

An opinionated, msgspec-first ASGI web framework (Python 3.13+). The goal is a
framework that is **both** very fast **and** a joy to build on — achieved by
being aggressively opinionated rather than flexible.

> **Naming:** always write the name lowercase — `jero`, never `Jero` — even at the
> start of a sentence (à la `pytest`/`uv`/`ruff`). Capitalization is reserved for the
> logo wordmark only.

## Design philosophy (three pillars, all non-negotiable)

1. **Speed.** All introspection happens once, at wiring time; the per-request
   path is just dict lookup → msgspec decode → call → encode, nothing else.
   Benchmarks lead the Python ASGI field and well outpace FastAPI. Never add per-request
   work — resolve it at startup.

2. **Opinionated, scaffolded DX.** There is *one blessed way* to do each thing,
   and the framework encodes the expertise so the developer can't get it wrong
   (lifecycle, REST semantics, validation, dependency wiring). Contracts are
   checked at startup and fail loud with a precise `WiringError` — never
   silently at runtime. The aim: there's a framework answer to "how do I do X?"
   so that question never reaches code review.

3. **Strict, expressive typing — not optional.** Everything is fully, statically
   typed and strictly checked (pyrefly for `jero/`; mypy, ty, pyright and zuban for the
   public API). If you don't like typing, this is not your
   framework. Types are not decoration — they *are* the contract (the binding,
   the `WiringError`s) and the source of the OpenAPI spec (`jero/_openapi.py`).
   Every design decision must produce precise static types; prefer rich,
   self-documenting generics (`-> NDJSONStreamingResponse[Movie]`,
   `BaseApp[Factory]`) over loose annotations. A feature that can't be expressed
   in exact static types isn't done. **Never** reach for `Any` or untyped
   `dict`/`bytes` I/O to dodge a type — it punches a hole in both the contract
   and the generated docs. Hold this standard in every future design session.

These pull against each other constantly; keep all three in mind on every change.

## Working on jero

### Style Guide

Always follow the following style guide:

@./style-guide.md

### Other Rules and Practices

- pyrefly (the primary, strict checker for `jero/`) and ruff must stay clean, as must
  `task typecheck-public` (mypy, ty, pyright and zuban over `tests` and `demo_app`); tests
  must pass. `task pyrefly`, `task ruff`, `task test` — or run the quality tools at once
  with `task check`.
- **Supported Python versions:** 3.13, 3.14, and 3.15. The main CI matrix runs
  the full test suite and pyrefly on each. Keep the minimum version at 3.13 and
  type checkers targeting it; the shared CI setup uses uv 0.13.4 to install
  supported interpreters. Quality, docs, public-interface typing, and benchmarks
  keep their existing interpreter defaults.
- **Pytest profiles:** the test tasks accept `PYTEST_PROFILE=agent|dev` to select a
  collection of pytest flags. **Always use `PYTEST_PROFILE=agent` by default** — it
  produces concise output suited for agent consumption (`task test PYTEST_PROFILE=agent`).
  If a test fails, re-run that single test in isolation with `PYTEST_PROFILE=dev` for
  verbose output to help debug, e.g.
  `task test-one PYTEST_PROFILE=dev -- tests/test_streaming.py::test_x`.
- **Per-test timeout:** every test has a default `1s` timeout (via `pytest-timeout`);
  a test that exceeds it fails instead of hanging the run. Override a single slow test
  with `@pytest.mark.timeout(N)` rather than raising the global default.
- **Never suppress a lint/type error to make it pass — always fix the code.**
  Adding *any* ignore/disable — `# pylint: disable=…`, `# noqa`, `# type: ignore`,
  `# pyright: ignore`, a `disable`/`ignore`/`per-file-ignores` entry in config, a
  `deptry` ignore, etc. — is **forbidden without explicit human approval first**.
  Ask, with the specific rule and why a code fix won't do; apply it only once the
  human says yes. This applies to *every* tool, every time — no exceptions, no
  "obviously fine" cases. Sometimes though, it may be neccessary or pragmatic to
  ignore a rule for a single line, so don't always avoid this. Use pragmatically, but sparingly.
- For framework-level / design changes, **discuss the design first** — don't just
  implement. Give options + a recommendation, then build once decided.
- **Releases are release-please, driven by Conventional Commits.** PRs are squash-merged
  with the PR title as the commit, so the title *is* the release input: `feat: ...`,
  `fix: ...`, `docs: ...`, `chore: ...`, `!` for breaking (`pr-title.yml` enforces it; a
  direct push to `main` needs the same form). Pre-1.0, `feat`/`fix` bump the patch and
  breaking changes bump the minor. `on-release-main.yml` keeps a release PR open (version
  in `pyproject.toml` + `uv.lock`, `CHANGELOG.md`); merging it tags, publishes to PyPI,
  and deploys the docs. `task release-preview` shows the pending release PR;
  `task release` merges it. Never bump the version or cut a release by hand.
- **Keep this file current.** After any relatively sizable change — a new feature,
  a changed convention, a dependency or supported-version bump, a repo-layout move —
  update `AGENTS.md` in the same change so it never drifts from how the project
  actually works.
- **Testing stance:** tests run only through the public boundary — `TestClient`
  against the `demo_app/` package (the single source of truth; some tests build
  small local apps for focused cases). **Do not unit-test `jero/` internals directly**;
  they're covered transitively. This is deliberate (style-guide rule 7, and it
  lets the internals be refactored freely — which they are, often). Don't "fix"
  the absence of internal tests. Revisit only once the internals stabilize
  (approaching a stable release), and even then only a thin layer for the
  intricate *pure* helpers (`_parse_template`/`_route_segments`, the
  `__orig_bases__` factory-type extraction, SSE/NDJSON formatting).

## The contract (how apps are built)

- **The operation set is closed and fixed** — this is load-bearing. A `Resource`'s
  operations are *exactly* `create` / `read_one` / `read_many` / `update_full` /
  `update_partial` / `delete`; an `Endpoint`'s are *exactly* `get` / `post` / `put` /
  `patch` / `delete`. The **method name *is* the operation** (a deterministic, total
  mapping defined by `Resource.METHODS` / `Endpoint.METHODS`) — you cannot rename them,
  add others, or define arbitrary route methods. A method whose name isn't in the set is
  just a regular method, not a route. Because the set is fixed and finite, anything
  keyed per-operation (e.g. the `meta_<op>` kwargs) is a closed enumeration — there is no
  "drift" between method names and per-op declarations to worry about.
- **`Resource`** — a class defining any of the six CRUD operations above →
  POST / GET(item) / GET(collection) / PUT / PATCH / DELETE, with item/collection path
  semantics: an item route's `path` Struct has exactly one field the mount template doesn't
  name (the id, appended as the last segment), `create`/`read_many` have none (else a
  `WiringError`).
- **`Endpoint`** — a class defining any of the five bare verbs above, for non-resource
  routes (health, webhooks, actions). One exact path per Endpoint; a different path is a
  different `Endpoint`. Its path may end in an AIP-136 custom method, `{slot}:verb`
  (`/widgets/{widget_id}:duplicate`; split off by `split_action` at wiring, verb limited
  to RFC 3986 unreserved characters). An action is a `Pattern` with a `suffix` in the same
  per-(method, segment-count) bucket as plain routes; `insert_pattern` keeps each bucket in
  match order (actions first, then more literal segments first; registration order breaks only
  a tie between equally literal routes), and the router swaps in `__resolve_action` (the suffix-aware loop) only when the
  first action registers, so an app without one pays nothing. A suffix anywhere else, or on a
  `Resource`/WebSocket path, is a `WiringError`, as is a plain route an action answers entirely
  (`Pattern.covers`). Reversal (`_RouteRef.action`) and the OpenAPI path carry the suffix.
  Reversal never raises at request time (the handler has already run): it builds the URL from
  the values given, percent-encoding a slot value only when it holds a character outside RFC
  3986 pchar (`_encode_path_value`). Routing reads ASGI's already-decoded `path` and never
  decodes again (a literal `%` survives); `TestClient` sends `path` decoded and `raw_path` raw,
  as servers do.
- **The path is declared on the class, not at wiring** — `class Widgets(Resource,
  path="/widgets")`, read once at wiring; `_include_resource(Widgets())` takes no
  `path=`. The class is the single source of truth for its path (what URL reversal /
  `Link` / `Location` and the OpenAPI spec read). Optional OpenAPI metadata rides the
  same class kwargs: `meta` (all operations) and `meta_<op>` per operation, typed
  `EndpointMeta` / `ResourceMeta` / `OperationMeta` (the wrong meta type on a shape is a
  loud failure; `operation_id` lives only on `OperationMeta`; `summary`/`description`/
  `responses` refine the generated spec). `path` is **required** on
  the concrete shapes — omitting it is a type-checker error, not just a startup `WiringError`.
  An optional `ref="..."` gives the class a string handle for URL reversal across import
  cycles (see Links/Location below).
- **Links & Location** — responses carry `location: Location | None` (RFC 9110, one
  `Location` header) and `links: Sequence[Link]` (RFC 8288, joined into one `Link`
  header), reverse-routed to a mounted operation. Build a target with
  `from_operation(Class.op, path=...)` (the blessed, typed form — the wrong `path`
  Struct is caught **at construction** by introspecting the operation's own `path`
  annotation), `from_path(path)` / `from_url(url)` (a literal root-relative path composed
  with the URL base, or a verbatim full URL), or `from_ref("ref.op", path=...)` (string
  escape hatch for import cycles; weaker guarantees — checked at resolution). URLs are
  relative unless one of two env vars is set (read once at app construction; env rather
  than a wiring call because the URL base is deployment config, not app logic):
  `JERO_BASE_URL` (a static public origin, no header trust) or
  `JERO_TRUST_FORWARDED` (truthy → rebuild the origin per request from `X-Forwarded-*`
  proto/host/port + the stripped `X-Forwarded-Prefix`; off by default since honouring
  forwarded headers untrusted is a host-injection footgun). The two are mutually exclusive
  (both set → `WiringError`); operation / ref / `from_path` links pick up the base while
  `from_url` links pass through verbatim. jero reads `os.environ` only here. The
  `Location`/`Link` types live in `jero/_links.py`; reversal resolves against a wiring-time
  registry (`_Reverser`) in `_core`. The `*Target` types are un-underscored
  package-internal boundary-crossers (like `encode_sse`), not public API.
- Handler args bind **by name**, each a msgspec Struct (except `user`, which is whatever
  the authenticator returns): `json`, `content` (raw
  bytes), `content_stream`, `form` (multipart; also `application/x-www-form-urlencoded`
  when the form Struct has no `FilePart` field, decided once at wiring as
  `FormSpec.urlencoded`, else a url-encoded body is a 415) — the four body sources are
  mutually exclusive —
  `params` (query), `path` (URL template slots), `headers` (typed), `cookies` (typed,
  bound **verbatim and case-sensitive** — no header-style mangle, since RFC 6265 names
  are case-sensitive and routinely not valid identifiers; parsing is lenient — a
  malformed fragment or an unknown name is skipped, never a 400 — but *your* declared
  fields are strict, same as headers), `raw_headers`
  (opaque `RawHeaders` bag), `user` (auth result). **`content_stream: ContentStream`**
  is the final escape hatch for any body jero has no typed vocabulary for: nothing is
  buffered at binding; the handler (async only, a `WiringError` otherwise) reads the
  body **once**, via `async for chunk in content_stream` (server-delivered chunks, empty
  ones skipped) or `content_stream.iter_chunks(chunk_size=n)` (re-framed). A mid-body
  disconnect raises `ClientDisconnectedError`; jero answers nothing and logs nothing (the
  single exception funnel drops it, and registering a handler for it is a
  `WiringError`). The route hands the response side `receive_after_body` instead of the
  raw `receive`, so a streaming response that reads the body as it streams never has
  its chunks swallowed by the disconnect watcher. OpenAPI documents it exactly like
  `content`. `TestClient`'s `content=` also takes an `Iterable[bytes]` (one ASGI message
  per item) to exercise multi-chunk bodies. Return a Struct, `list[Struct]`,
  `bytes`, or a response wrapper to control headers/status: `JSONResponse[T, H]` /
  `BytesResponse[H]` / a streaming response (`NDJSONStreamingResponse[T, H]`, …).
  A wrapper's `T` may also be a **union of tagged Structs** (mixed streams — chunks
  plus a footer, say): runtime encodes each member with its tag, and the OpenAPI
  schema is msgspec's `anyOf` + `discriminator`. Tags are strictly required only when
  the spec is built (untagged unions stream fine at runtime) but are recommended
  regardless — the tag is the client's discriminator. Untagged multi-Struct unions
  (once `_include_openapi` is wired) and any other `T` shape fail loud at startup —
  never a silent `{}` schema.
- **Response headers & status**: the wrappers carry a typed `headers` Struct (the
  header *type* is a parameter `H`; field names inverse-mangle `x_trace_id` →
  `x-trace-id`, scalars stringify, Structs JSON-encode, None fields omit), `cookies:
  Sequence[SetCookie]` (`jero/_cookies.py`; secure-by-default `Set-Cookie` — `Path=/;
  Secure; HttpOnly; SameSite=Lax` — validated at construction, `SetCookie.expire(name)`
  for deletion, two entries sharing a name is a 500), a
  `raw_headers` escape hatch (exotic names/casing now that cookies has its own typed
  vocabulary), and a `status_code` override (else the verb's default). Emission order:
  typed `headers`, then `cookies`, then `raw_headers` last (so its own repeats still
  survive). The buffered wrappers are
  `@dataclass` (like the streaming ones), generic over body `T` and headers `H` so
  both schemas survive to the OpenAPI spec — a bare `JSONResponse` (no `[T]`) is a
  type-checker error on purpose.
- **Errors**: `BaseHTTPError` is the abstract root — the HTTP contract (class-level
  `status`, validated 400–599 at class creation) without a wire body; `except
  BaseHTTPError` means "any jero error". Two families sit on it. The **Problem family**
  (`HTTPError` and friends) renders typed RFC 9457 Problem Details and is the blessed
  default. The built-ins use a short kebab-case machine code for `type` rather than the
  RFC 9457 URI — a convention, not a rule: any non-blank string is accepted (a URI
  works too). The **Struct family** (`StructHTTPError[B]`) is a generic engine over a
  user body Struct: class options declare how *every* field of `B` is fed — `consts=`
  (pinned; wire value + schema enum const), `templates=` (rendered at raise time from
  the params; `{{brace}}` escaping ships literal braces), `status_field=` (an existing
  int field fed the class status), `params_field=` (a Struct field the params nest
  into) — and
  leftovers are same-named raise-time params. Total coverage validated loud at class
  creation; the wire model (consts narrowed to `Literal`s) is composed once there.
  Raise sites: kwargs (runtime-checked) or the blessed `@dataclass` tier whose declared
  fields ARE the params (generated, statically-typed `__init__`; validated on first
  raise). Nothing user-passed is ever mutated. An
  **`ErrorBodyAdapter[B]`** (`_include_error_adapter`, at most one) replaces the Problem
  family's rendering app-wide (house error formats) — framework built-ins and
  handler-translated errors included; `StructHTTPError`s render themselves; an adapter
  crash is contained (logged, Problem body sent). Define a
  static error as an `HTTPError` subclass with class-level `type` / `title` / `status`
  and optional `docs`; use `DataclassHTTPError[Params]` plus `detail_template` when an
  occurrence has runtime values. Parameterized errors always emit both human-only
  `detail` and machine-readable typed `params`; static errors emit neither. Uncaught
  exceptions become the generic `internal-server-error` problem. Always raise an
  exception instance (`raise WidgetNotFoundError()`), never the exception class.
- **Custom exception handlers**: hand-wire a structurally typed object with
  `handle_exception(exception: E) -> ErrorResponse1 | ErrorResponse2 | None` via
  `_include_exception_handler`; no base class or decorator. Returning `None` continues
  default handling (`HTTPError` serializes itself, anything else becomes the generic
  500); returning a declared `HTTPError` sends its Problem Details, while returning
  `ExceptionResponse` sends its required per-occurrence `status_code`, typed JSON
  Struct, and optional typed/raw headers and links. Signatures are compiled from every
  concrete `HTTPError` / `ExceptionResponse[T, H]` return-union member
  at wiring, nearest-MRO registration wins, and registering the same exception type
  twice is a `WiringError`. Its status must be 400–599; a handler failure becomes the
  generic 500 without recursively invoking handlers.
- **A JSON body is always a Struct — never a raw `dict`.** The
  `@api.get(...) → return {"a": 1}` idiom is gone: a `dict`/blob return is a
  `WiringError` at startup. JSON in and out is a typed Struct, every time — that's
  what gives it validation *and* a schema for the OpenAPI spec. No exceptions.
  - **A `json` body may be a union of tagged Structs** (`json: FixedDiscount |
    PercentDiscount`; a `type` alias resolves) for a body with several shapes. msgspec
    dispatches on the tag, so it costs the request path nothing over one Struct; the handler
    narrows with `match`/`isinstance`. Every member needs an explicit **string** tag (the
    WebSocket rule; both share `require_string_tags` in `_wiring_types`), else a
    `WiringError` naming the member; a `tag_field` mismatch or duplicate tag value (msgspec's
    `TypeError` building the decoder at wiring) is re-raised as a `WiringError`; `X | None`
    stays rejected. A missing/unknown tag is the usual 422. OpenAPI emits msgspec's `anyOf` +
    `discriminator` (identical to a tagged-union response); no composed request examples for
    a union, matching the response side. `rename` never touches `tag_field`. Only `json` takes
    unions — `form`/`params`/`headers`/`cookies`/`path` stay one Struct.
- **Auth**: an object whose `authenticate` binds `headers`, `cookies`, or both
  (`Auth[THeaders, TUser]` / `CookieAuth[TCookies, TUser]` / `HybridAuth[THeaders,
  TCookies, TUser]` — three static protocols, one runtime `_CompiledAuth` that
  introspects the concrete signature) and returns a user of **any type the app chooses**
  (a Struct, a dataclass, an ORM model, a bare `int` id, a union) — `user` never crosses
  the wire, so jero neither decodes nor schemas it, just hands it over. The user type is
  checked against handlers at startup, member by member (`type` aliases resolved): every
  type `authenticate` can return must be one the handler accepts, so a handler may declare
  a wider union. Plain classes match by `issubclass` (a handler may declare a base class),
  Protocols by explicit inheritance only (never structurally, even when
  `runtime_checkable`), and anything else (generics, `NewType`) exactly. The
  `_include_*` overloads take `Auth[THeaders, object]` rather than binding `TUser` (it relates
  to nothing there, and an unbounded `TUser` against `TUser | Awaitable[TUser | None]` makes
  mypy infer `Never` for an `async def` authenticate). Cookie auth is what makes browser WebSocket auth
  possible at all (no `Authorization` header there, but cookies always ride along).
  **The authenticator's declared return
  type is the route's auth policy**: `-> User` gates, while `-> User | None`
  makes credentials an *input* — returning `None` reports **absent** credentials and the
  handler runs with `user=None`, while **present but invalid** ones still raise (401).
  Absence is the authenticator's call, never a heuristic; note `authenticate` only sees what
  its declared Struct(s) can bind, so a credential field needs a `| None` default for absence
  to reach it. Handlers must match (`user: User | None` against the second), checked
  both directions at startup — **and a handler that omits `user` is a `WiringError` on an
  anonymous-accepting route** (nothing would record that the route is open; behind a gating
  authenticator omitting it stays fine). An app needing both policies defines two
  authenticators over one shared lookup (`TokenAuth` / `OptionalTokenAuth` in `demo_app`),
  so a route's policy is visible in what its mount passes. `AuthMode` (`"required" |
  "optional" | None`) carries this on the `OperationSpec`; the spec emits
  `[{scheme: []}, {}]` for an anonymous-accepting operation and keeps its derived 401.
  Security-scheme derivation (nothing declared on `openapi_security`): headers-only →
  HTTP bearer; cookies-only with exactly one cookie field → `apiKey` in `cookie`, named
  for that field; a hybrid authenticator or a multi-field cookies-only one can't be
  reduced to one scheme — `_include_openapi` raises for it, naming the class, but only
  if OpenAPI is ever wired. A *declared* http scheme (bearer/basic names the
  `Authorization` header) on an authenticator whose `headers` Struct binds no
  `authorization` field is a `WiringError` at the mount (`_security_scheme`). An
  authenticator declares the errors it raises once, with the `exceptions=` class keyword
  on the plain `Authenticator` base (`class SessionAuth(Authenticator,
  exceptions=[InvalidSessionError])`, statically typed via its `__init_subclass__`; on a
  subclass, as for `OperationMeta` tags, a list extends the parent's errors, a non-empty
  tuple replaces them, and none inherits them; "the parent's" is every `Authenticator`
  base's errors combined, not just the first in the MRO). The entries are validated once, at class
  definition (`validated_error_classes` in `_auth`, the same rule `_openapi_wiring` applies
  to a meta's `exceptions=`) and stored as `__auth_exceptions__` (the `__model_meta__`
  precedent), never under the keyword's name, so `@dataclass(slots=True)`'s class rebuild
  keeps them. Any `exceptions` *attribute* is therefore a mistake and a `WiringError`:
  from a class body or a mixin at definition, and on any authenticator (instance fields
  included, base or no base) at every mount, WebSocket ones too, via
  `authenticator_exceptions` in `_auth`. They
  ride `OperationSpec.auth_exceptions` into `_response_cascade`, so every guarded
  operation documents them, in the spec and in `TestClient`'s undeclared-error check.
  `demo_app`'s three authenticators declare `InvalidTokenError` this way.
  `BearerAuth` / `BasicAuth` are `Authenticator` subclasses (so they take `exceptions=`)
  carrying only `openapi_security`, deliberately
  *not* subclasses of `Auth`: with no inherited `authenticate` stub, a sync or `async def`
  override lints clean (pylint W0236 flagged async ones), and conformance is still checked
  structurally at the `auth=` mount and at wiring. `_include_resource` / `_include_endpoint` /
  `_include_websocket` spell `auth=` as three `@overload`s (one per protocol) rather
  than one three-way Union — mypy's structural-match inference can't solve a Union of
  several generic Protocols each binding its own type parameters (falls back to
  `Never` and rejects every concrete auth class); `@overload` is the one place this
  codebase reaches for it, and every other checker handles both forms equally well.
- **Wiring / DI**: there is **no DI container** — and that's deliberate, not a
  gap. You hand-wire classes in the overridden `wire` (`BaseApp` is an `ABC` and
  `wire` is abstract; subclass `BaseApp[Factory]`, linear async, no yield); a
  dependency is just a constructor argument. The one thing
  the language doesn't give you free — lifecycle — is what the framework adds:
  open resources with `self._aenter` / `self._enter` (the app owns two exit
  stacks, closed in reverse at shutdown, even on partial failure), and a
  `BaseFactory` (stacks injected) groups construction. Standalone (scripts, cron,
  notebooks): `async with Factory.open() as factory:` — a classmethod async CM that
  owns the stack pair and unwinds on exit; `FactoryHarness` is the sync-test bridge
  reimplemented on top of it (one lifecycle code path). Past that there's nothing
  to "resolve." Per-request resources are an `async with` inside the handler.
  Do **not** add an injection/resolver system.
  - **Naming**: one rule for the whole surface — a name's spelling tells you who may
    call it. **public** = called from *outside* the class, or the hook the framework
    calls on you (`wire`, `__init__`, `__call__`, `Factory.open()`, a factory's own
    `create_*`). **`_name`** = the extension surface *you* call from inside your own
    subclass (`_include_resource`, `_include_endpoint`, `_include_openapi`,
    `_include_error_adapter`, `_include_exception_handler`, `_include_cors`,
    `_include_middleware`, `_create_background_tasks`,
    `_enter`, `_aenter`, `_factory`). **`__name`** = jero's own, name-mangled internals
    (`__include`, `__register`, `__make_factory`, the exit-stack fields) — a subclass can
    neither call nor override them. The constructor keyword stays `factory=` (an outside
    caller injecting — how tests mock) while the property is `_factory`: same word, two
    spellings, both correct under the rule. Do **not** re-publicize the extension surface.
- **Middleware**: never an ASGI app wrapper (the onion shape is rejected — measured ~1.3×
  per layer on the hot path). A middleware is a structurally typed object whose hooks are
  introspected and compiled at wiring (the exception-handler pattern), registered
  app-wide with `_include_middleware` or include-scoped via the `middleware=` keyword
  (scope is deployment policy, so it lives at the mount, not on the class). Hooks:
  `response_headers` as a Struct attribute (constant pairs baked into covered routes at
  `__finalize` — free) or as a sync method `(request: Request[H]) -> HeadersStruct | None`
  (merged onto every covered response as it leaves, error/problem bodies included);
  `intercept(request) -> Response | None` + class-level `intercept_methods` (answer
  instead of routing — global intercepts run *pre-routing*, scoped ones post-resolve,
  both *pre-auth*; scoping sees the wire method, so HEAD is its own entry; sync or
  async); `observe(request, status, duration)` (post-response, exceptions swallowed).
  `Request[H]`'s `headers` binds via a compiled scanner for just the fields `H` names
  (`H` defaults to `NoHeaders`). The capability boundary is deliberate: middleware can
  answer, add headers, and watch — never rewrite a body/status (that's server/proxy
  territory) and never pass state to handlers (bind the header, or carry it on `user`).
  Uncovered routes are untouched (covered ones get a `_CoveredRoute` wrapper swapped
  into the routing tables at `__finalize`); middleware may not emit
  `content-type`/`content-length`, and duplicate *constant* header names across
  middlewares fail wiring loud.
- **CORS** is a built-in on the same machinery: `_include_cors(CORS(...))` sets the
  app-wide default; per-include `cors=` overrides, `CORS.OFF` opts out, omitted
  inherits; no default + no `cors=` = no CORS. `"*"` compiles to constant pairs (free);
  an origin allow-list compiles to an origin echo (verdict memoized per raw origin,
  cache capped at 128) + constant `Vary: Origin`. Preflights ride the cold OPTIONS branch, answered per (path,
  requested method); error responses carry the failing route's pairs, unrouted 404s
  the app default; `allow_credentials=True` with `"*"` is a `WiringError`.
- **Background tasks**: `BackgroundTasks` is an in-process, fire-and-forget queue
  (not durable). Build it in `wire` and open it with `_aenter` (it's an async CM —
  worker starts at startup, drains at shutdown); `register(handler)` infers the item
  type from the handler's one Struct param; endpoints `await tasks.add(item)`. One
  handler per type (`allow_one_to_many=True` to fan out); `drain_timeout: float | None`
  controls shutdown (float = drain best-effort then drop, None = drop now). Enter it
  *after* the resources its handlers use, so it drains before they're torn down.
- **WebSockets**: subclass `WebSocketEndpoint` with a required class `path` and one
  async `handle(websocket: WebSocket[Inbound, Outbound], ...) -> None`; mount it with
  `_include_websocket`. Handshake `path`/`params`/`headers`/`cookies`/`raw_headers`/`user`
  bind and auth run before implicit acceptance — `cookies` is the motivating case for
  cookie auth: a browser's WebSocket API cannot set an `Authorization` header, but always
  sends cookies. Rejections preserve the typed HTTP body via
  ASGI's optional denial-response extension when advertised; otherwise they fall back
  to a pre-accept close. Each direction is exactly one framing kind:
  a tagged Struct union as strict JSON, raw `str` text, or raw `bytes` binary; wrong
  frames close `1003`, malformed/invalid JSON `1007`/`1008`, oversized frames `1009`
  (1 MiB default, configurable per mount), and uncaught handler errors `1011`.
  Public closes accept the sendable standard codes or `4000–4999`, with reasons capped
  at 123 UTF-8 bytes and validated before transport state changes (`1010` is client-only
  and rejected); sends after closing are rejected locally.
  OpenAPI does not model sockets. `Channel[T]` is the typed, per-process broadcast
  primitive: one encode per publish, bounded writer queue per attachment, synchronous
  `join`/`leave`/`publish`, and `"close"` (`1013`) or `"drop-oldest"` overflow.
  `queue_size` is a positive, non-boolean integer (default 64).
  Cross-worker pub/sub and ping/pong keepalive belong to the user's backplane and ASGI
  server respectively. `TestClient.websocket(...)` is the synchronous typed harness.
- REST error semantics throughout (404/400/422/401/405, auto HEAD + OPTIONS);
  camelCase on the wire via msgspec `rename`.
- **Naming convention**: foundations you extend once are `Base*` (`BaseApp`,
  `BaseFactory`); the request vocabulary you implement many specific subclasses of
  stays plain (`Resource`, `Endpoint`). **Acronyms are upper-cased in class/type names**,
  not title-cased — `JSONResponse`, `URLTarget`, `SSEResponse`, `NDJSONStreamingResponse`
  (never `JsonResponse` / `UrlTarget`). Method and field names stay lowercase
  (`from_url`, `raw_headers`).

## Layout

- **The public surface is `jero` and `jero.testing`; every other module is `_`-prefixed**
  (PEP 8's internal-module convention), so a file name says whether users may import it.
  Public names are re-exported from `jero/__init__.py`; never document an import from a
  `_` module. The `jero.background` logger keeps its user-facing name (set explicitly in
  `_background.py`, not from `__name__`).
- `jero/_core.py` — the framework (routing, binding, response senders, lifecycle).
  `jero/_middleware.py` — the sender-free middleware half (public `Request` /
  `HTTPMethod` / `NoHeaders` / `CORS`, `CompiledMiddleware` / `CompiledCORS`, the
  header scanners); the dispatch half (hook runners, the per-route header-tail seam in
  the senders, `_CoveredRoute`, observe capture) lives in `_core`, mirroring the
  `_exception_handlers` split.
  `jero/_wiring_types.py` — the resolved wiring contracts (`Sources`, `FormSpec`,
  `OperationSpec`, the `*Meta` types, `is_struct_type`/`strip_list`/`union_members`/
  `require_string_tags`, and `signature_parameters`/`type_hints`, the only way wiring reads a
  callable's signature: names never evaluate annotations, and an annotation that can't resolve
  at runtime (a `TYPE_CHECKING`-only import) is a `WiringError` naming the method, not a bare
  `NameError`), all msgspec Structs; a leaf depending
  only on msgspec + `jero._openapi`. `jero/_openapi.py` — the dependency-free OpenAPI 3.1
  builder (`SecurityScheme`, `ResponseSpec`, `ModelMeta`, `build_openapi`).
  `jero/_structs.py` — `Struct`, jero's drop-in `msgspec.Struct` base whose `meta=` class
  keyword (handled by a `msgspec.StructMeta` subclass) attaches a `ModelMeta` as
  `__model_meta__`; the builder reads it to set a model's schema description. `jero/_openapi_wiring.py` —
  the translation layer (`operation_input`) turning an `OperationSpec` into the builder's
  inputs. The graph is a strict DAG: `_core` and `_openapi_wiring` both import the contracts
  from `_wiring_types`; `_core` imports `_openapi_wiring`; nothing imports `_core` back (the
  shared contracts sit *below* both, which is what keeps it acyclic — no lazy imports).
  `jero/testing.py` — sync in-process `TestClient` + `FactoryHarness`.
  `jero/_forms.py` / `jero/_streaming.py` — multipart parts and streaming response
  types. `jero/_background.py` — the in-process `BackgroundTasks` queue.
  `jero/_websockets.py` — compiled typed WebSocket framing plus the in-process
  `Channel[T]` fan-out primitive.
  `jero/_links.py` — `Location` / `Link` and their reverse-routing targets (a leaf module
  `_core` and `_streaming` both import). `jero/_headers.py` — the `RawHeaders` opaque bag.
  `jero/_auth.py` — the authenticator bases (`Authenticator`, `BearerAuth`, `BasicAuth`);
  a leaf (`_errors`, `_openapi`, `_wiring_types`), split out of `_core` for the module cap (the protocols
  stay in `_core`).
  `jero/_content_stream.py` — `ContentStream` and `ClientDisconnectedError` (a leaf
  module `_core` imports).
  `jero/_routing.py` — path templates (`parse_template`, `split_action`, `template_str`) and
  the bucket `Pattern` with its ordering (`insert_pattern`); the inlined resolvers stay in
  `_core`. A leaf depending only on `_wiring_types`, split out for the same module cap.
  `jero/_assets.py` — the sender-free half of `_include_assets` and the OpenAPI favicon
  (wiring-time file reads, content types, gzip variants, strong `ETag`s, the
  `Accept-Encoding` / `If-None-Match` checks); the asset handler stays in `_core`. A leaf
  depending only on `_wiring_types`, split out to keep `_core` under pylint's 5000-line
  module cap.
  `jero/_cookies.py` — `SetCookie` (the response-side vocabulary, secure-by-default
  validation, `expire()`), `encode_set_cookie`, and the request-side `parse_cookie_header`
  — a leaf module mirroring `_headers.py`'s split, imported by `_core`, `_streaming`, and
  `_exception_handlers` (all three response-wrapper families carry `cookies=`).
  `jero/_errors.py` — typed Problem Details Structs, `HTTPError` foundations, and the
  framework's fixed error types.
  `jero/_codecs.py` — the
  shared reusable `msgspec_encoder` / `msgspec_decoder` (imported by `_core`,
  `_streaming`, `testing`; SSE wire-formatting lives in `_streaming.py` as the
  un-underscored boundary-crosser `encode_sse`).
- Runtime deps are intentionally sparse: `msgspec` for typed validation/JSON,
  `python-multipart` for buffered `multipart/form-data` parsing, and
  `typing-extensions` for Python 3.13's `TypeForm` backport (preserving exact generic
  types when the test WebSocket API accepts union type expressions).
- `demo_app/` — a complete, project-structured example app (`config`, `models`,
  `auth`, `services/`, `operations/`, `factory`, `app`); its `TokenAuth` gates widgets +
  `/me` and its `OptionalTokenAuth` serves anonymous callers at `/spotlight`; `/price-quotes`
  takes a tagged-union `json` body (`Discount`); `WidgetDuplicateEndpoint` is the
  `{widget_id}:duplicate` custom method. It is the **single source of
  truth**: the worked example in the docs, the app the test suite runs against, and a
  typed consumer of the public API that every type checker validates. Keep it working
  and bounded (it demonstrates the shape; resist turning it into a feature dumping ground).
  Its upstream HTTP client is pyreqwest: build the async `Client` with `ClientBuilder`,
  open it with `_aenter`, send via `request.build().send()`, and decode the awaited
  `response.bytes()` buffer with msgspec. The sync equivalents are `SyncClientBuilder`
  and `SyncClient`, opened with `_enter`.
- `tests/` — pytest suite driven through `TestClient` against `demo_app/` (plus small
  local apps for focused cases).
- `plans/` — design plans for not-yet-built work, fully designed with decisions locked,
  staged for review before implementation. All current plans (`cookies.md`,
  `websockets.md`, `middleware.md`, `public-surface.md`, `openapi-security-validation.md`)
  are built.
- `bugs/` — one markdown note per **not-yet-fixed** bug, tracked in `bugs/README.md`
  (the manifest). **Only write a note for a bug you're leaving unfixed for later** —
  if you fix a bug in the same change, *don't* add a note; the regression test is the
  record. A fix isn't done until it has a regression test. **Never delete a bug note
  that already exists** — when its bug is fixed, flip its row to `Done` in the manifest
  and update the Open/Done counts rather than removing it.
- `benchmarks/codspeed/` is the CodSpeed suite (pytest + `pytest-codspeed`, in the
  `benchmark` group, which `dev` includes): in-process ASGI request benchmarks (one per
  hot-path shape, plus the info and JWT movie workloads in `workloads.py`) and
  startup/wiring benchmarks, driven on a benchmark-owned event loop by `harness.py`.
  The **Benchmarks** workflow (`codspeed.yml`) runs it in CPU simulation on every push
  to `main` and every PR (and on manual dispatch); results go to CodSpeed. CodSpeed's
  macro runners need an organization-owned repository, which this personal repo isn't
  yet. Run locally with
  `uv run pytest benchmarks/codspeed --codspeed --timeout=0` (or plain, without
  `--codspeed`, as a quick smoke test). Published HTTP throughput numbers come only from
  the competitor/EC2 harness in a **separate repo**; there is no HTTP load suite here.

## Status & sharp edges

- **Built**: routing + path-param templates, Resource/Endpoint, all binding sources
  (incl. the streamed `content_stream` body, typed `headers`, typed `cookies` —
  verbatim/case-sensitive, lenient parsing, strict binding — and the opaque
  `raw_headers`), auth (required *and* optional,
  header/cookie/hybrid sources via `Auth`/`CookieAuth`/`HybridAuth`), cookie responses
  (`SetCookie` on every wrapper, secure by default, `expire()`), REST semantics,
  response kinds — generic `JSONResponse[T, H]` / `BytesResponse[H]` / streaming
  `[T, H]` with typed response headers, `raw_headers`, and `status_code` overrides, plus
  `NoContent[H]` / `Created[T, H]` / `Accepted[T, H]` (204/201/202 regardless of the
  verb's own default; deliberately *siblings* of `JSONResponse`, never subclasses, so
  returning one against a `-> JSONResponse[T]` annotation is a type error rather than a
  silent wrong status) — `BaseApp`/`BaseFactory`
  lifecycle, in-process `BackgroundTasks`, reverse-routed
  `Location` / `Link` responses, typed Problem Details errors, structurally registered
  custom exception handlers, `TestClient`, the test suite; compiled middleware
  (`_include_middleware` / `middleware=`, the four hook tiers) with built-in CORS
  (`_include_cors` / `cors=` / `CORS.OFF`) as its first consumer; typed WebSockets
  (`WebSocketEndpoint`, `WebSocket[Inbound, Outbound]`, `_include_websocket`), the
  synchronous typed `TestClient.websocket` harness, and bounded per-process
  `Channel[T]` fan-out with close/drop-oldest overflow policies. **OpenAPI 3.1**:
  `_include_openapi` serves `/openapi.json` + a Scalar `/docs` UI, derived from the
  wired types (sources, returns incl. generics, `msgspec.Meta`); `favicon=` (Path read
  once at wiring → precomputed `/favicon.ico` route + `<link>` in the default page;
  str → URL linked verbatim; bad file/suffix is a `WiringError`; the route is never
  documented). **Docstrings are never
  published** — public prose is explicit: `OperationMeta` (summary/description), `ModelMeta`
  via `jero.Struct`'s `meta=` class keyword (model description, attached through a
  `msgspec.StructMeta` subclass), field `Meta`. `SecurityScheme` / `BearerAuth` /
  `BasicAuth` for security; derived per-source error responses reference the shared
  `Problem` schema (or, with an `ErrorBodyAdapter` registered, the adapter's per-status
  body). **Declared exceptions**: `exceptions=[ErrorClass, ...]` on
  `OperationMeta`/`EndpointMeta`/`ResourceMeta` derives error responses entirely from
  the error class — status, description (`title` / `description`), and body schema
  (per-class Problem model with `type`/`status` consts + params; the Struct family's
  wire model). Class-level entries extend the operation's; same-status entries merge as
  an `anyOf` (not `oneOf`: the bodies may overlap), and a declared error *joins* a
  derived built-in at its status (both can still be sent) rather than replacing it; an
  explicit `ResponseSpec` replaces whatever a status held; non-error entries are a
  wiring failure (always, OpenAPI wired or not). **`TestClient` enforces the list**: an
  operation that declares any `exceptions` and answers a test request with an error its
  spec leaves out fails that request with an `AssertionError`. The declaration is the
  switch (no flag; undeclared operations and `_include_openapi` change nothing); exact
  classes only (a subclass documents its own `type`); what passes is computed at wiring
  by `documented_errors` in `_openapi_wiring` from `_response_cascade`, the one function
  `operation_input` also builds the spec's error responses from (derived built-ins,
  joined per status by declared ones, then replaced by explicit `ResponseSpec`s), so the
  check and the spec can't disagree. Any error passes at a `ResponseSpec`-owned status.
  An authenticator's declared `exceptions` are documented on every operation it guards
  (no blanket allowance for 401s: an authenticator lists its own), but they don't switch
  the check on for an operation that declares nothing itself. The route hands its `DocumentedErrors` to the exception funnel,
  which checks the error actually *sent* (so a handler's translation into an error class
  counts; an `ExceptionResponse` answer is never checked, since `exceptions=` can't list
  one) only when the scope carries `TestClient`'s `DocumentedErrors.SCOPE_KEY` list —
  one scope lookup on the error path in production, nothing on success. Covers errors
  from binding, the handler, response-header assembly (the three `_Route` funnel sites),
  and a stream failing before its first item (`_result_sender` hands `documented` to the
  streaming senders only: they alone funnel their own setup errors, and only a route
  builds them). WebSockets and middleware intercepts are out of scope.
- **Union returns (dynamic success status)**: a return annotation may be a union of
  response types (`Widget | NoContent`), so one handler answers with different,
  statically-typed success statuses, each documented as its own response entry. Any
  non-streaming kind may be a member, plain `Struct`/`list[Struct]`/`bytes` included — a
  member's status is the one it would have alone, so no wrapper is needed just to join a
  union. Members **may** share a status, since OpenAPI keys one response there and they
  merge into it: bodies of one media type as an `anyOf` (making `Widget | Other` and
  `JSONResponse[Widget | Other]` produce the identical document), differing media types
  side by side in `content` (the OpenAPI shape for `Accept` negotiation, which is what
  such a handler is doing), header maps unioned (response headers carry no `required`, so
  merging asserts nothing new). Members describing the *same* body dedupe rather than merge,
  so `BytesResponse[A] | BytesResponse[B]` is one binary body with both header sets. A
  shared status is rejected only where the merge can't be *said*: header Structs disagreeing
  on a wire name, or bodies that differ at one media type and can't compose into an `anyOf`
  (a `list[Struct]` array beside an object). Those are document questions, so like the streaming
  item-type checks they fire under `_include_openapi`. Dispatch is an `isinstance` chain
  built at wiring, most-derived-first; a result matching no member goes through the
  exception handlers as a logged 500.
- **Performance (validated, run `20261130T122942`, all nine frameworks)**: wrk, 128
  connections, 1 dedicated core, peregrine+uvloop, Python 3.15, EC2 spot, one framework
  at a time. Fastest Python framework on all four scenarios: 1.02–1.27× Django Bolt
  (closest on `POST /movies`, JWT + body validation with no I/O, 84k req/s) and
  1.28–4.5× blacksheep, litestar, and FastAPI. Per core, beats Gin on all four and is
  the fastest of all nine on two (only Elysia is faster, on `GET /info` and the proxy).
  Python apps share lothc (HTTP, native transport), fastpg (DB), and ryjwt (JWT). Docs grid:
  `scripts/gen_bench_grid.py <run> [<context run>]`. (The benchmark harness lives in a
  separate repo.)
- **Unbuilt**: absolute (vs relative) reverse-routed URLs are a deliberate follow-up.
  Minor polish: the factory's `es`/`aes` stack injection matches by name with no startup
  check — a `WiringError` on an unrecognized param would close that.
- **The OpenAPI spec is *derived from the types*** (Struct sources, typed returns
  including generics like `NDJSONStreamingResponse[Movie]`), with no runtime guessing.
  This is the reason every endpoint must be statically typed end to end — any feature
  that escapes static typing won't appear in the spec, so don't add one. The builder
  (`jero/_openapi.py`) takes resolved operations and never imports `_core`; the translation
  lives in `jero/_openapi_wiring.py` (`operation_input`). Keep that boundary. Forms can't
  be schema'd whole — schema-ing a form model yields the jero-side envelope
  (`FormPart.data`/`content_type`/`headers`/`raw_headers`, `bytes` as base64, `RawHeaders`
  internals) instead of the multipart wire shape. So `_form_fields` captures each field's
  *resolved payload type* (with its `Meta`), the builder routes the non-binary ones through
  the shared `schema_components` pass (so constraints/description/examples and struct
  `$ref`s come out right) and emits `{type: string, format: binary}` for files/raw bytes.
  Note this is why `_payload_kind` strips `Annotated` to classify while keeping the
  annotated type for both `convert` (constraint enforcement) and the schema.
- **Untested**: no non-trivial real app has been built on it yet — that's where
  the opinions (pagination, streaming, cross-cutting concerns) get stress-tested.
