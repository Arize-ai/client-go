<div align="center">
  <a href="https://arize.com/ax">
    <img src="https://storage.googleapis.com/arize-assets/arize-logo-white.jpg" width="600" />
  </a>
  <br/><br/>
  <a target="_blank" href="https://arize-ai.slack.com/join/shared_invite/zt-2w57bhem8-hq24MB6u7yE_ZF_ilOYSBw#/shared-invite/email">
    <img src="https://img.shields.io/badge/slack-@arize-blue.svg?logo=slack">
  </a>
</div>

---

# Arize Go SDKs

This repository is a directory for the official Go client libraries for the
[Arize AI](https://arize.com) platform. The source for each client lives in its
own repository; this README explains what each one does, how they differ, and
which one you should pick.

| Version | Repository | Module path | Status | What it does |
|---|---|---|---|---|
| **v1** | [Arize-ai/client-go-v1](https://github.com/Arize-ai/client-go-v1) | `github.com/Arize-ai/client-go-v1` | Maintenance mode | Streams ML model predictions, actuals, features, tags, embeddings, and SHAP values to the Arize ingest endpoint. |
| **v2** | [Arize-ai/client-go-v2](https://github.com/Arize-ai/client-go-v2) | `github.com/Arize-ai/client-go-v2` | Pre-release (`v0.x.y`) | Typed Go client for the Arize REST API. Mirrors the Python v8 SDK surface. Active development. |

---

## Which version do I need?

- **You want to control datasets, experiments, prompts, projects, evaluators,
  annotation configs, organizations, spaces, users, or any other Arize
  resource from Go.** → Use **v2**.
- **You only need to stream model predictions/actuals to Arize for ML
  observability (the classic `client_golang` use case).** → Stay on **v1**.
  No new feature work is planned, but it remains supported.
- **You are starting a new project.** → Use **v2** even if you only need
  ingest today; the v2 client is where new resource APIs land first.

---

## v1 — Legacy ML observability client

Repository: <https://github.com/Arize-ai/client-go-v1>
Module: `github.com/Arize-ai/client-go-v1`

The v1 SDK (historically `client_golang`) is a single-purpose ingest client:
it serializes `Record` protocol buffers as JSON and POSTs them to
`https://api.arize.com/v1/log`. It supports:

- Prediction labels (numeric, categorical, score-categorical)
- Actual (ground-truth) labels
- Features and tags (string / numeric / bool)
- Embedding features (vector + optional raw tokens + link to data)
- SHAP feature importances

### Install

```bash
go get github.com/Arize-ai/client-go-v1
```

### Quickstart

```go
package main

import (
    "context"
    "fmt"
    "net/http"
    "time"

    arize "github.com/Arize-ai/client-go-v1"
    "github.com/google/uuid"
)

func main() {
    c := arize.NewClient("YOUR_SPACE_KEY", "YOUR_API_KEY")

    modelVersion := "v1"
    features := map[string]interface{}{"exampleFeature": 0.5}
    shapValues := map[string]float64{"exampleFeature": 1.0}
    tags := map[string]interface{}{"exampleTag": "xyz"}
    now := time.Now()

    resp, err := c.Log(
        context.Background(),
        "exampleModelId", &modelVersion, uuid.NewString(),
        features, tags, shapValues,
        0.9, 1.0, // prediction, actual
        &now, nil,
    )
    if err != nil {
        fmt.Printf("Log failed: %v\n", err)
        return
    }
    if resp.StatusCode != http.StatusOK {
        fmt.Printf("Request failed status=%d body=%s\n", resp.StatusCode, resp.Body)
    }
}
```

### Status

v1 is in **maintenance mode**. Critical fixes will be released; new resource
APIs (datasets, experiments, prompts, …) will not be added here. New code
should target v2.

---

## v2 — REST API client

Repository: <https://github.com/Arize-ai/client-go-v2>
Module: `github.com/Arize-ai/client-go-v2`

The v2 SDK is a typed Go client for the Arize REST API, generated from the
same OpenAPI spec that backs the [Python v8 SDK](https://pypi.org/project/arize/).
Its goal is to give Go callers parity with the Python client for every
resource exposed by the REST surface.

Today the v2 client provides a foundation that includes:

- **`arize.Client`** — top-level client with typed resource subclients
- **`arize.Config`** — full configuration surface (region, custom endpoints,
  on-prem `SingleHost`/`SinglePort`, `BaseDomain`, TLS verification, HTTP
  timeout, payload limits, local cache directory) with env-var resolution
  matching Python v8 (`ARIZE_API_KEY`, `ARIZE_API_HOST`, `ARIZE_REGION`,
  `ARIZE_REQUEST_VERIFY`, …)
- **Regions** — `RegionUSCentral`, `RegionEUWest`, `RegionCACentral`,
  `RegionUSEast`, plus `RegionEndpointsFor` lookup
- **Typed errors** — `BadRequestError`, `UnauthorizedError`, `ForbiddenError`,
  `NotFoundError`, `ConflictError`, `RateLimitError`, `ServerError`, all
  embedding `APIError`; sentinels like `ErrMissingAPIKey` for
  `errors.Is` checks
- **Resource subclients** (rolling out):
  - `client.ResourceRestrictions` — create/delete resource restrictions

Additional subclients — datasets, experiments, prompts, projects, evaluators,
tasks, annotation configs, AI integrations, organizations, spaces, users —
are being added incrementally to match Python v8. See the
[v2 CHANGELOG](https://github.com/Arize-ai/client-go-v2/blob/main/CHANGELOG.md)
for what has shipped.

### Install

```bash
go get github.com/Arize-ai/client-go-v2
```

### Quickstart

```go
package main

import (
    "context"
    "errors"
    "fmt"
    "log"

    "github.com/Arize-ai/client-go-v2/arize"
)

func main() {
    client, err := arize.NewClient(arize.Config{
        APIKey: "YOUR_API_KEY", // or set ARIZE_API_KEY
        Region: arize.RegionUSCentral,
    })
    if err != nil {
        log.Fatal(err)
    }

    ctx := context.Background()

    // Example: typed error handling on a resource call.
    var nfe *arize.NotFoundError
    if err := client.ResourceRestrictions.Delete(ctx, "rr_does_not_exist"); err != nil {
        switch {
        case errors.As(err, &nfe):
            fmt.Println("not found:", nfe)
        case errors.Is(err, arize.ErrMissingAPIKey):
            log.Fatal("missing api key")
        default:
            log.Fatal(err)
        }
    }
}
```

### Configuration

All settings can be supplied directly on `arize.Config` or via environment
variables. Selected env vars (full list in the v2 source):

| Env var | Config field | Purpose |
|---|---|---|
| `ARIZE_API_KEY` | `APIKey` | Authentication |
| `ARIZE_REGION` | `Region` | One of `us-central-1a`, `eu-west-1a`, `ca-central-1a`, `us-east-1b` |
| `ARIZE_API_HOST` / `ARIZE_API_SCHEME` | `APIHost` / `APIScheme` | Custom REST endpoint |
| `ARIZE_SINGLE_HOST` / `ARIZE_SINGLE_PORT` | `SingleHost` / `SinglePort` | On-prem single-host deployments |
| `ARIZE_BASE_DOMAIN` | `BaseDomain` | Derive all hosts from one domain |
| `ARIZE_REQUEST_VERIFY` | `InsecureSkipVerify` (inverted) | Toggle TLS verification |
| `ARIZE_MAX_HTTP_PAYLOAD_SIZE_MB` | `MaxHTTPPayloadSizeMB` | Outbound payload cap |
| `ARIZE_DIRECTORY` | `ArizeDirectory` | Local SDK files directory |
| `ARIZE_ENABLE_CACHING` | `DisableCaching` (inverted) | Local caching toggle |

`Region`, `SingleHost`/`SinglePort`, and `BaseDomain` are mutually exclusive
overrides. `Config.Resolve().Validate()` returns
`arize.ErrMultipleEndpointOverrides` if more than one is set.

### Status

v2 is **pre-release**. Versions are `v0.x.y` and the public API surface may
change without notice until `v1.0.0`. Pin a specific version in your `go.mod`
if you depend on it.

### Parity with the Python SDK

v2 is designed to track the [Arize Python v8 SDK](https://pypi.org/project/arize/)
endpoint by endpoint. Naming follows Go idioms (e.g. `InsecureSkipVerify`
matching `tls.Config` instead of inverting Python's `request_verify`), but
defaults, env-var names, validation rules, and authentication headers stay
aligned.

---

## Project links

- Arize platform: <https://arize.com>
- Python SDK (reference implementation for v2): <https://github.com/Arize-ai/client_python>
- Docs: <https://docs.arize.com>
- Phoenix (OSS tracing & evals): <https://github.com/Arize-ai/phoenix>
- OpenInference (OSS instrumentation): <https://github.com/Arize-ai/openinference>

## Community

Questions or feedback? Join us on
[Slack](https://arize-ai.slack.com/join/shared_invite/zt-2w57bhem8-hq24MB6u7yE_ZF_ilOYSBw#/shared-invite/email)
or open an issue on the relevant client repository.
