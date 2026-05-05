# Multi-Entrypoint Functions PRD

## Problem

Functions Framework currently maps one deployed service to one function target. If
a codebase defines `N` functions, users usually deploy `N` services/functions or
repeatedly change `--target` locally. This creates extra deployment,
configuration, monitoring, IAM, and Eventarc trigger management overhead.

## Goals

Enable one Functions Framework server to host multiple functions from the same
source code, while preserving the existing single-function contract exactly.

Primary goals:

- Run multiple functions locally with one server.
- Deploy one Cloud Run service that can receive requests for multiple functions.
- Let Eventarc triggers route to specific functions using Cloud Run destination
  paths.
- Keep existing `--target=foo` behavior unchanged.
- Avoid accidental function exposure in discovery mode.
- Require decorator-style declarations for multi-entrypoint functions.
- Keep the initial implementation compatible with current GCP-supported Python
  behavior.

## Backward Compatibility

This proposal is inherently backward compatible because multi-entrypoint mode is
selected by new target values, not by changing the behavior of existing target
values.

Existing usage continues to behave exactly as it does today:

```bash
functions-framework --target=hello
```

This continues to load only `hello` and expose it at `/`.

No existing command, environment variable, decorator, function signature, request
object, or route behavior changes unless the user explicitly chooses
multi-entrypoint mode.

Multi-entrypoint mode is enabled only by using:

```bash
functions-framework --target='*'
```

or a comma-separated target list:

```bash
functions-framework --target=foo,bar
```

This means existing deployments, Cloud Functions behavior, local development
workflows, tests, and framework integrations remain compatible by default.

## Motivation

This gives users a practical middle ground between "one web app" and "one
service per function". Multiple functions can share dependencies, environment
variables, IAM configuration, warm instances, observability setup, and deployment
lifecycle.

For Cloud Run, this pairs naturally with request concurrency. For Eventarc, each
trigger can target the same service with a different destination path:

```bash
gcloud eventarc triggers create resize-trigger \
  --destination-run-service=my-functions \
  --destination-run-region=us-central1 \
  --destination-run-path=/resize_image \
  ...
```

## Proposed API

Core design principle: multi-entrypoint functions are declared entrypoints, and
decorators are the declaration mechanism.

Use `--target='*'` to enable all decorated functions:

```bash
functions-framework --target='*'
```

or:

```bash
FUNCTION_TARGET='*'
```

Use a comma-separated target list to enable only selected functions:

```bash
functions-framework --target=health,resize_image
```

Target selection behavior:

```text
--target=foo
  Existing single-function behavior. Resolves foo by name and serves it at /.

--target=foo,bar
  Explicit multi-function allowlist. Serves decorated functions foo and bar at
  /foo and /bar.

--target='*'
  Discovery mode. Serves every function that registered itself with a
  Functions Framework decorator.
```

Multi-entrypoint mode requires decorator-style functions. This keeps each
function's signature type and route metadata local to the function definition and
avoids applying process-level signature configuration across multiple handlers.

```python
import functions_framework


@functions_framework.http
def health(request):
    return "ok"


@functions_framework.cloud_event
def resize_image(event):
    ...


@functions_framework.cloud_event
def index_document(event):
    ...
```

With `--target='*'`:

```bash
functions-framework --target='*'
```

only decorated functions are exposed. Undecorated helper functions are ignored:

```python
def helper():
    ...
```

Default routes:

```text
/health
/resize_image
/index_document
```

HTTP functions see the full incoming path. For example, a request to:

```text
/health/status
```

dispatches to `health`, and `request.path` remains:

```text
/health/status
```

## Custom Routes

Function routes should be customizable in v1:

```python
@functions_framework.http(path="/status")
def health(request):
    return "ok"


@functions_framework.cloud_event(path="/images/resize")
def resize_image(event):
    ...
```

Rules:

- Paths must be absolute and start with `/`.
- Two functions cannot register the same route.
- Default route is `/<function_name>` when no path is provided.
- HTTP functions may match nested paths under their route.
- Event functions match their configured route.

## Root Behavior

In production:

```text
GET / -> 404
```

In debug mode:

```text
GET / -> metadata listing registered routes and signature types
```

Example debug response:

```json
{
  "functions": [
    {"name": "health", "path": "/status", "signatureType": "http"},
    {"name": "resize_image", "path": "/images/resize", "signatureType": "cloudevent"}
  ]
}
```

## Initial Runtime

For Python, start with WSGI/Flask.

Rationale:

- Preserves the current Flask request contract.
- Reuses existing wrappers for `http`, `cloudevent`, `typed`, and legacy `event`.
- Keeps compatibility risk low.
- Avoids coupling this feature to ASGI migration.

ASGI can be added later as explicit opt-in:

```bash
functions-framework --target='*' --asgi
```

## Failure Behavior

Startup should fail clearly when:

- `--target='*'` is used and no decorated functions are found.
- A comma-separated target references a function that is missing or not
  decorated.
- Duplicate routes are registered.
- A function uses a decorator/runtime combination unsupported by the selected
  runtime.

## Recommendation

Ship v1 using the target-selection model described above:

```text
FUNCTION_TARGET='*'
FUNCTION_TARGET='foo,bar'
multi-entrypoint functions use decorator-style declarations
target='*' discovers all decorated functions
target='foo,bar' serves explicitly named decorated functions
custom decorator paths
WSGI/Flask runtime
full request path preserved
GET / returns 404 in production
GET / returns metadata in debug
clear startup errors for unsupported cases
```

This delivers the operational and local development value without changing the
behavior of any existing Functions Framework deployment.

## Appendix: Implementation Notes

The user-facing model does not require lazy handler loading. A straightforward
implementation can remain eager and still support all target modes:

```text
target=foo
  Load source module.
  Resolve foo by name.
  Mount foo at /.

target=foo,bar
  Load source module.
  Resolve decorated functions foo and bar by name.
  Mount foo at /foo and bar at /bar.

target='*'
  Load source module.
  Execute module so decorators populate the function registry.
  Resolve all eligible registered functions.
  Mount each registered function at its configured route.
```

For `*`, the framework should not inspect and expose every Python function in
the module. It should only expose functions that registered themselves through
Functions Framework decorators. This keeps discovery mode explicit and avoids
publishing helper functions, imported utilities, or test-only functions.

For comma-separated targets, the user has named each function explicitly, but the
selected functions should still be registered through decorators. This avoids
ambiguous process-level signature behavior in multi-entrypoint mode and keeps
per-function configuration local to each handler.

Implementation caveats:

- The function registry is global today. Multi-entrypoint loading should avoid
  stale registry entries across reloads/tests and should filter eligible
  registered functions to those associated with the loaded source module.
- Per-function signature resolution should not mutate process-wide
  `FUNCTION_SIGNATURE_TYPE` differently for each mounted function.
- Duplicate route detection is needed once custom decorator paths are supported.
  Python function names are naturally limited by the language, but custom paths
  can collide.
- ASGI support can share the same target selection and validation rules, with a
  runtime-specific route binder.
