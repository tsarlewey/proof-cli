# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current Repository State

The Proof CLI is a Cobra-based front-end over the generated SDK clients now hosted in [`github.com/tsarlewey/proof-sdk-go`](https://github.com/tsarlewey/proof-sdk-go). All SDK generation, OpenAPI spec management, and per-API client code lives in that repo; this repo only consumes it. Use `make check` (fmt + vet + build + test-race) as the canonical verification command.

### Recent Changes
- Upgraded to `proof-sdk-go v0.9.0`: added `business screens create|get|list` (risk screens) and `--vaulted` on `real-estate documents upload`. `buildScreenBody` builds the create body as a map because the generated `ScreenParams` nests anonymous structs; `TestBuildScreenBody` strict-decodes it into `business.ScreenParams` so a spec rename fails the test. The new credentials DC API endpoints (`/v1/.../dc_api`) have no CLI surface, like the x401 handoff: they need an End-User `agentic` bearer token and a Verifier-signed request object, not the organization's credentials.
- Agent entry points: `proof mcp` (`cmd/mcp.go`) serves every leaf command as an MCP tool over stdio, with schemas derived from cobra flags and positional args parsed from `Use`. Each call execs the `proof` binary itself: handlers call `os.Exit` and share global clients, which a long-running server can't survive in-process. Read-only/destructive annotations come from the leaf name via `mcpReadOnly` / `mcpDestructive`, so new commands need an entry there. The MCP go-sdk is pinned at v1.4.0, the last release that supports Go 1.24.
- Claude Code plugin: `.claude-plugin/` (marketplace + plugin manifests), `skills/proof/SKILL.md` (canonical agent usage guide), `.mcp.json` (bundled MCP server). Validate with `claude plugin validate .`.
- MCP Registry: each `v*` tag also pushes a multi-arch image to `ghcr.io/tsarlewey/proof-cli` (`Dockerfile`, `dockers_v2` in `.goreleaser.yaml`) and publishes `server.json` as `io.github.tsarlewey/proof-cli` via GitHub OIDC. The workflow stamps the version into `server.json`, so its checked-in `0.0.0` is a placeholder. The CI `snapshot` job builds the images and smoke-tests `initialize` inside one, because Docker isn't needed for local development. `PROOF_API_ENDPOINT` overrides the endpoint in `NewProofClient`, never in `LoadConfig`, so `config set-*` can't persist it.
- Generated enum constants are referenced by type conversion (`business.XParamsDocumentUrlVersion("v2")`), not by name. oapi-codegen drops the type prefix when names don't collide, so the names change between regenerations.
- Releases: pushing a `v*` tag runs GoReleaser (`.goreleaser.yaml`), which stamps `cmd.Version` via ldflags. CI (`.github/workflows/ci.yml`) runs gofmt plus `make check`.
- Added `business|real-estate transactions cancel`, `real-estate templates list`, and `business documents add --template-id` (proof-sdk-go v0.5.0).
- Added `business transactions update` (PUT) and `patch` (PATCH) — the SDK has had `UpdateDraftTransactionWithResponse` / `PatchDraftTransactionWithResponse` since v0.1.0 with no CLI surface. Both take the same flag set as `create` plus `--document-order` (`id=position`), since `TransactionParams.Documents` is `[]BundleOrder` — update/patch *reorder* attached documents, they don't upload; uploading is still `documents add`.
- `--signers-file` takes a JSON array of signer objects for the API's `signers` list (max 10, each needs an email; both checked locally before the request). `--email` remains the primary `signer`, which the create endpoint requires — the file is additive, not a replacement.
- The shared builder is now `buildTransactionParams(cmd) business.TransactionParams`, used directly by update/patch. `create` needs `TransactionCreateParams`, a separate generated struct, so `toCreateParams` converts by JSON round-trip — the two have identical JSON tags for all 26 shared fields and differ only in `signer` being required and `documents` carrying uploads. `TestBuildTransactionParams_SurvivesCreateConversion` asserts every key survives, so a future spec change that diverges a shared field's type fails the build rather than silently dropping the value from create requests.
- `anyFlagChanged` in `cmd/root.go` gates the nested `signer` object: a patch that touches only `--expiry` must not send a signer built from zero values and blank out the real one.
- `business transactions create` now covers the whole top-level `TransactionCreateParams` surface via `registerTransactionParamFlags` / `applyTransactionParams` in `cmd/business.go` (same split as `registerSCIMUserFlags` / `buildSCIMUserBody`). This fixed a live bug: eleven flags — `middle-name`, `phone-number`, `message-to-signer`, `message-subject`, `activation-time`, `expiry`, `suppress-email`, `auth-requirement`, `require-secondary-photo-id`, `payer`, `external-id` — were registered but never read by `Run`, so they appeared in `--help` and were silently discarded.
- Two helpers in `cmd/root.go` back that: `boolFlagIfSet` (a bool is only sent when the user passed the flag, since an explicit `false` would override an organization default) and `enumFlag` (validates against the spec's enum and exits 1 listing the valid set, instead of letting the API return an opaque 400). `--draft` is the deliberate exception — it has always been sent explicitly, so omitting it still means "not a draft".
- `--document` is now repeatable (`StringSlice`) since the API takes a `documents` array; `--document x` alone is unchanged. Nested signer fields beyond the scalars, and multi-signer transactions, are still out of reach of a flag interface and need the API directly.
- `cmd/business_test.go` asserts every registered flag reaches the request body, and that unset flags are absent from the marshaled JSON — the regression that let the eleven dead flags go unnoticed.
- Upgraded to `proof-sdk-go v0.4.0` (spec regeneration, purely additive). No CLI code changes were needed: the new fields (`idv_use_case`, `recipient_details_config`, `allowed_notary_states`, OIDC `options.expiry` / `options.skip_landing_page`) are transaction params this CLI does not surface, in line with `create-transaction` exposing only a small convenience flag set. The new `canceled` transaction status and `transaction.canceled` webhook event need no change either — `--status` and `--events` are pass-through strings, not validated enums.
- Upgraded to `proof-sdk-go v0.3.0` and closed the CLI/SDK coverage gap: added `cmd/logs.go` (security events), `cmd/certificates.go` (issue / list / sign / revoke), and `cmd/credentials.go` (Verifiable Credentials authorize URL). Every SDK package now has a CLI surface.
- The v0.1.0 → v0.3.0 jump changed several call signatures: `activate` / `place-order` now take a request body (exposed as `--suppress-email` and `--require-new-signer-verification`), SCIM bodies moved to `application/scim+json` with `CreateUserWithApplicationScimPlusJSONBodyWithResponse` / `ReplaceUserWithApplicationScimPlusJSONBodyWithResponse`, and SCIM pagination params went `*int32` → `*int`.
- Removed three `GetUserWithResponse(..., nil)`-style calls where the trailing `nil` had become a variadic `RequestEditorFn` — it would have panicked at request time rather than being ignored.
- Extracted `registerSCIMUserFlags` / `buildSCIMUserBody` in `cmd/scim.go`; create and update shared ~40 duplicated lines each.
- Extracted `pkg/sdk/` into its own module, `github.com/tsarlewey/proof-sdk-go`. Imports in `cmd/*.go` now use `github.com/tsarlewey/proof-sdk-go/<pkg>`.
- Moved SDK generation tooling (Makefile targets, `openapi/` specs, `scripts/fix-openapi-refs.py`, `scripts/fix-scim-operation-ids.py`) to the SDK repo. The CLI Makefile no longer has `generate` / `download-specs` / `regenerate` targets.
- Added `checkAPIStatus` helper in `cmd/root.go` so SDK calls that return non-2xx responses now exit 1 with the API's error body printed to stderr (previously they exited 0).
- Earlier cleanup: removed dead `ProofClient` CRUD helpers, `BuildQueryParams`, `Must[T]`, logrus. Consolidated `if err != nil { fmt.Println; os.Exit(1) }` onto `utils.HandleError`. Added `isSuccess`, `parseDateFlag` in `cmd/root.go`. Collapsed `NewAuthenticatedDoer` / `NewAuthenticatedDoerWithProvider` into a single `NewAuthenticatedDoer(AuthProvider)` constructor.

---

## Common Development Commands

### Build
```bash
go build -o proof
```

### Run
```bash
go run main.go
# or after building:
./proof
```

### Test
```bash
# Run all tests
go test ./...

# Run with coverage
go test ./... -cover

# Run with race detector
go test ./... -race

# Run specific package tests
go test ./pkg/utils/... -v
go test ./cmd/... -v
```

### Install
```bash
go install
# or
go install github.com/tsarlewey/proof-cli@latest
```

### Dependencies
```bash
go mod download
go mod tidy
```

### Formatting & Linting
```bash
go fmt ./...
go vet ./...
```

### SDK Regeneration

SDK generation lives in `github.com/tsarlewey/proof-sdk-go`. From *that* repo:

```bash
make regenerate   # download-specs + generate + build + test
```

After a regeneration, bump the SDK version there, tag it, and in this repo run `go get github.com/tsarlewey/proof-sdk-go@<new-version>` + `go mod tidy`.

---

## High-Level Architecture

The Proof CLI is a Cobra-based command-line application that interacts with the Proof API.

### Directory Structure
```
proof-cli/
├── cmd/                    # Cobra commands
│   ├── root.go            # Base command, global flags, SDK client factories, checkAPIStatus
│   ├── config.go          # Configuration management (OAuth, API key)
│   ├── business.go        # Business API commands
│   ├── real_estate.go     # Real Estate/Mortgage API commands
│   ├── scim.go            # SCIM identity management commands
│   ├── logs.go            # Security event log commands
│   ├── certificates.go    # Organization certificate commands
│   ├── credentials.go     # Verifiable Credentials authorize-URL builder
│   └── example.go         # Example demonstration commands
├── pkg/
│   └── utils/             # Configuration, OAuth helpers, AuthProvider-implementing ProofClient
├── scripts/               # Smoke test shell scripts
└── test/smoke/            # End-to-end smoke tests (build-tagged smoke / smoke_write)
```

SDK generation, OpenAPI specs, and the generated clients live in `github.com/tsarlewey/proof-sdk-go`.

### SDK Architecture

SDK clients are imported from `github.com/tsarlewey/proof-sdk-go` (subpackages `business`, `realestate`, `scim`, `logs`, `certificates`, `credentials`, `common`). The SDK repo owns generation via `oapi-codegen`.

#### Authentication Adapter
`common.AuthenticatedDoer` (in the SDK repo) wraps any `AuthProvider` (two methods: `AddAuthHeaders(*http.Request) error`, `HTTPClient() *http.Client`) to inject auth headers on every request. `*utils.ProofClient` in this repo implements that interface (`pkg/utils/client.go:138-155`). Usage:

```go
authDoer := common.NewAuthenticatedDoer(proofClient)
client, err := business.NewClientWithResponses(
    proofClient.GetConfig().APIEndpoint,
    business.WithHTTPClient(authDoer),
)
```

`NewAuthenticatedDoer` takes the `AuthProvider` interface (not the concrete `*ProofClient`), which lets tests pass in mocks.

#### SDK Client Factories
Clients are lazily initialized in `cmd/root.go`:
- `getBusinessClient()` - Business API
- `getRealEstateClient()` - Real Estate/Mortgage API
- `getSCIMClient()` - SCIM API
- `getLogsClient()` - Security Events API
- `getCertificatesClient()` - Organization Certificates API

Each factory wires `common.NewAuthenticatedDoer(proofClient)` into the generated SDK's `WithHTTPClient` option. There is no shared factory — they look similar but each returns a different concrete SDK type, and the duplication is deliberate (see P1/P2 cleanup guardrails).

`credentials` has no factory: its single endpoint is a browser redirect, so `cmd/credentials.go` builds and prints the URL with `credentials.NewAuthorizeVerifiableCredentialPresentationRequest` and never issues a request.

#### Shared Command Helpers (`cmd/root.go`)
- `initializeForAPICall` — lazy `ProofClient` setup; used as `PreRun` on every API-calling command.
- `PrintResponse` / `PrintVerbose` — response output with optional pretty-printing + colorization.
- `parseDateFlag(name, value, layout)` — parses an optional date flag or exits with a clear message.
- `isSuccess(code)` — 2xx status-code check, used after delete operations.
- `colorizeJSON` — regex-based JSON colorizer; do not rewrite as a tokenizer.

SDK call errors flow through `utils.HandleError(err, "action phrase")` for transport errors, then `checkAPIStatus(resp.StatusCode(), resp.Body, "action phrase")` for non-2xx responses. Both exit 1 on failure and print the context to stderr.

### Configuration Layer (`pkg/utils/`)
- `config.go`: Configuration management and storage
  - Stores config in `~/.proof-cli/config.json`
  - API key stored separately in `~/.proof-cli/api_key` (permissions 0600)
  - OAuth configuration with client credentials
  - Supports environment variable `PROOF_API_KEY`
- `oauth.go`: OAuth 2.0 helper functions (no HTTP calls)
  - Token management (save/load/expiration checking)
  - Request preparation and response parsing
  - OAuth configuration validation
- `client.go`: HTTP client with authentication
  - Centralized HTTP communication
  - Automatic OAuth vs API key authentication
  - Token refresh management
  - Request/response handling

---

## Key Architectural Decisions

- **Authentication**: Dual authentication support
  - OAuth 2.0 client credentials flow (preferred)
  - API key authentication (fallback)
  - Automatic token refresh with 5-minute expiration buffer
- **SDK Source**: Generated SDK clients live in `github.com/tsarlewey/proof-sdk-go` and are consumed by this repo as a regular Go module dependency
- **Separation of Concerns**: Clean architecture pattern
  - Config commands only handle configuration management
  - OAuth helpers only prepare requests and parse responses
  - Client handles all HTTP communication
- **Configuration Storage**:
  - Main config: `~/.proof-cli/config.json`
  - API key: `~/.proof-cli/api_key` (permissions 0600)
  - OAuth tokens: `~/.proof-cli/oauth_token` (permissions 0600)
- **Security**:
  - OAuth client credentials use HTTP Basic Authentication
  - Secure file permissions for sensitive data
  - Bearer token authentication for API requests
- Uses Cobra for command structure and argument parsing
- All API interactions go through generated SDK clients wrapped with `common.AuthenticatedDoer`; `ProofClient` holds config + auth state only (no generic HTTP CRUD helpers)
- No logging framework — `PrintVerbose` + `fmt` is sufficient for a CLI
- Uses Nix flake for reproducible builds (flake.nix)

---

## Known Issues

### SCIM Patch Operation Value Type
The upstream SCIM spec documents the PATCH operation `value` as "an object, array, or string" but generates it as `*map[string]interface{}`, which can't carry array or scalar values. `cmd/scim.go` therefore keeps using `PatchUserWithBodyWithResponse` with a manually marshaled body (`scimPatchOperation` / `scimPatchRequest`).

Two earlier SCIM warts were **fixed upstream** as of SDK v0.3.0 and no longer need workarounds: `Operations` is now generated as an array, and `active` is now `*bool` (the old `scimBoolString` helper is gone).

### Certificate Create Property Names
The Certificates spec literally names two request properties `common_name *required` and `csr *required`, so the generated structs carry those keys and would send them on the wire. `certCreateBody` in `cmd/certificates.go` builds the body by hand with the real keys (`common_name`, `csr`); `cmd/certificates_test.go` guards against a regression to the generated structs.

---

## OAuth 2.0 Authentication

The CLI supports OAuth 2.0 client credentials flow for secure API authentication:

### Configuration Commands
```bash
# Set OAuth credentials
./proof config set-oauth <client-id> <client-secret> [--scope="read write"]

# Test OAuth authentication
./proof config test-oauth

# Disable OAuth (fallback to API key)
./proof config disable-oauth

# View current configuration
./proof config get
```

### OAuth Flow Implementation
1. **Client Registration**: Use `set-oauth` to configure client credentials
2. **Token Request**: Client automatically requests tokens using HTTP Basic Auth
3. **Token Storage**: Tokens saved to `~/.proof-cli/oauth_token` with 0600 permissions
4. **Automatic Refresh**: Tokens refreshed automatically with 5-minute buffer before expiration
5. **API Requests**: Bearer tokens automatically added to `Authorization` header

### OAuth Configuration Structure
```json
{
  "api_endpoint": "https://api.proof.com",
  "timeout": "30s",
  "oauth": {
    "enabled": true,
    "client_id": "your-client-id",
    "client_secret": "your-client-secret",
    "scope": "read write"
  }
}
```

### Token Structure
```json
{
  "access_token": "eyJ...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "expires_at": "2025-07-31T12:00:00Z",
  "scope": "read write"
}
```

---

## Testing Patterns

All SDK tests follow consistent patterns:

```go
// Mock HTTP transport
type MockRoundTripper struct {
    Response *http.Response
    Err      error
    LastReq  *http.Request
}

func (m *MockRoundTripper) RoundTrip(req *http.Request) (*http.Response, error) {
    m.LastReq = req
    return m.Response, m.Err
}

// Create mock JSON response
func mockJSONResponse(statusCode int, body any) *http.Response {
    jsonBytes, _ := json.Marshal(body)
    return &http.Response{
        StatusCode: statusCode,
        Status:     http.StatusText(statusCode),
        Body:       io.NopCloser(bytes.NewReader(jsonBytes)),
        Header:     http.Header{"Content-Type": []string{"application/json"}},
    }
}

// Generic pointer helper
func ptr[T any](v T) *T { return &v }
```

Use `require.NoError()` for fatal assertions, `assert.*` for non-fatal assertions.
