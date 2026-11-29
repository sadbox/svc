# AGENTS.md

For agents and contributors. The [README](README.md) is the written standard this code implements and
has the full detail; this file is what to know before changing or reviewing anything here.

## What this is

Go code shared by sadbox's Go services (the README lists them), imported as a library: there is no
binary and nothing to run. It is two Go modules. The root module, `github.com/sadbox/svc`, holds
`healthcheck` and `logging` and uses the standard library only. `telemetry` has its own `go.mod`
(`github.com/sadbox/svc/telemetry`), so its dependencies reach only the services that import it.

| Package | Module | What it is |
|---|---|---|
| `healthcheck` | root | The `-healthcheck` flag (the container's health client) and the `/healthz` handler |
| `logging` | root | The slog text-format setup, `LOG_LEVEL`, `Fatal` |
| `telemetry` | `telemetry` | Metrics and traces over OTLP, continuous profiles: `Start`, `Handler`, `Transport`/`Client`, `Job`, `LogHandler` |

## Build and test

There is no Makefile or script; the commands are the Go toolchain's. `./...` from the root does not
reach `telemetry` (a separate module), so each module is checked from its own directory. The tests
start their own `httptest` servers (a fake collector, proxy and upstream); none needs a real one.

```sh
gofmt -l .
go vet ./... && go test -race -count=1 ./...                   # root: healthcheck, logging
cd telemetry && go vet ./... && go test -race -count=1 ./...   # telemetry
```

## CI and release

- `.github/workflows/ci.yml` is the only workflow. It runs on pull requests and on pushes to `main`.
  Both jobs call reusable workflows from `sadbox/ci`, pinned by commit SHA:
  - `go`: gofmt, go vet, `go test -race`, golangci-lint and govulncheck, on linux/amd64 and
    linux/arm64, for both modules (`modules: ". telemetry"`), with Go 1.27.4 and `-count=1`.
  - `lint`: actionlint, zizmor and whichever of its other linters apply, plus the lockfile check
    `gh actions-lock --verify`.
- `.github/workflows/actions.lock` is generated. Do not edit it by hand; run `gh actions-lock`.
- `.github/dependabot.yml`: daily, for both modules and for GitHub Actions; version updates wait out a
  3-day cooldown. `go.opentelemetry.io/*` updates in `telemetry` come as one grouped PR.
- Releases are git tags, one series per module: `vX.Y.Z` on `main` for the root module,
  `telemetry/vX.Y.Z` for `telemetry`. No workflow here creates a tag or publishes anything.
- Services pin a release in their own `go.mod`, and Dependabot (gomod) proposes the bumps there. So a
  change to `healthcheck` or `logging` reaches a service through a `vX.Y.Z` tag, and a change under
  `telemetry/` (a dependency bump in `telemetry/go.mod` included) through a `telemetry/vX.Y.Z` tag.

## Conventions

- **Compatibility.** Releases follow semver; before 1.0 a minor bump may break the API
  ([Versioning](README.md#versioning)). The importers are other repositories: CI here builds and tests
  only these two modules, so it does not show what a change does to them.
- **Scope.** Only what the services genuinely share goes here: each package replaces code that is
  copied, or hand-rolled slightly differently, in more than one of them (README).
- **The root module is standard library only** (its `go.mod` has no `require`), and neither module
  imports the other. A dependency added to the root module reaches every service that imports
  `healthcheck` or `logging`.
- **The `go` line is 1.26 in both `go.mod` files**: the lowest every service is on, not the Go that CI
  tests with (the services' build image), so a service can import a release before moving its own.
- **Redaction is enforced in `telemetry`, not left to each service** (`telemetry/redact.go`; README,
  "What never leaves the process"). No IDs, message content or request bodies in span attributes or
  metric labels, and no pprof labels holding IDs or content.
- **Label values are small fixed sets.** Job names are few and fixed; a peer name is chosen by the
  caller of `Transport`, never derived from the URL.
- **Export failures never fail a service** (`telemetry/telemetry.go`), and profiling never stops one
  from starting (`telemetry/profile.go`): both are warnings in the log, and the first export and the
  last are each bounded at 5 s. Without an OTLP endpoint (tests, local runs) `Start` installs nothing.

## Easy to get wrong

- **The health command and endpoint are a contract with the services' units**
  ([Health check standard](README.md#health-check-standard)): `Main` first in `main`, `-healthcheck`
  the only argument, exit 0 or 1 and never 2, loopback only, failing checks named but never their
  errors.
- **Three timeouts nest.** The handler's check budget (`DefaultCheckTimeout`, 2 s) is under the
  probe's (`DefaultTimeout`, 3 s), which is under the units' `HealthTimeout`. That order is why a slow
  check comes back as a 503 that names it, and why the binary, not Podman, reports the reason.
- **`/healthz` is spelled in both modules**: `healthcheck.Path`, and the filter in `telemetry.Handler`
  (`telemetry/http.go`) that keeps the endpoint out of traces and metrics.
- **`logging.Init` comes right after `healthcheck.Main`**: a logger taken from `slog.Default()` before
  it keeps the old format.
- **`telemetry.Handler` wraps the ServeMux.** The route label is `r.Pattern`; a wrapper that hands the
  mux a copy of the request (`r.WithContext`) loses it.
- **`telemetry.Transport` clones an `*http.Transport` base**: the clone has a connection pool of its
  own, one per call, so a client is built once. `TraceConnects` changes its argument in place: call
  it before the first request.
- **`telemetry/redact.go` has two different filters**, both matching attribute keys by literal name.
  Spans pass a denylist (`droppedSpanKeys`, header prefixes), and URLs in the string values kept are
  cut to scheme and host. Metrics pass an allowlist, but only instruments named `http.server.*` and
  `http.client.*`: attributes on any other instrument are exported as recorded.
- **Jobs are made before `Start`**, as package-level vars, and are process-wide by name. The run
  counter is observable and `Start` exports once before it returns, so both outcomes of each of them
  read 0 from a process's first export. The README's alert query depends on that, and on the metric
  and label names in its table.
- **`Start` details.** With no OTLP endpoint it returns before the profiler starts, whatever
  `PYROSCOPE_SERVER_ADDRESS` says. The resource has no host detector (a container's hostname changes
  on every restart and would start new series). `WithVersion` wins over a `service.version` in the
  environment.
- **Only a refused connection is retried** on export (nothing was sent, so nothing can arrive twice),
  for at most 20 s, and only between `Start`'s first export and shutdown.
- **Tests and global state.** The telemetry tests share one set of global providers (`newHarness`):
  `Job`'s instruments bind to the global MeterProvider once per process. `TestMainProcess` and
  `TestInitAndFatal` re-run the test binary and select themselves by name (`-test.run`).

## Code Review Rules

For whoever reviews a change here: Codex on a pull request, `codex-review`
before a push, or a person. The rest of this file is context for a review
too.

- **Findings only.** Do not change code, push commits or open pull requests.
- **Correctness first.** Wrong behaviour, an unhandled failure path, a race,
  a change that does not do what its description says. Style belongs to the
  linters.
- **Read past the diff:** the callers of what changed, the tests that cover
  it and the docs that describe it. A doc the change leaves wrong is a
  finding.
- **Check what the change assumes about an external API, tool or
  dependency** against its documentation or source, and say when you could
  not.
- **A behaviour change needs a test that fails without it.** Say when there
  is none.
- **What this file calls deliberate is not a defect.** If the decision
  itself looks wrong, raise it as a question.

### Dependabot pull requests

Addressed to Codex's review on GitHub, and to nobody else.

- Do not review a pull request that Dependabot opened: author
  `dependabot[bot]`, branch `dependabot/...`. The dependency gate
  (`sadbox/dep-review`, called from `.github/workflows/dep-review.yaml`)
  reads those updates and decides on them. Report no findings, and say in
  one line that the pull request is left to the gate.
- This goes by who opened the pull request, not by what it changes. A
  dependency update that a person or another agent opened is reviewed like
  any other change. If you cannot tell who opened it, review it.

## Where the detail lives

- [Telemetry standard](README.md#telemetry-standard): setup, environment, what a service instruments,
  what never leaves the process, metric names, the alert query.
- [Health check standard](README.md#health-check-standard): the command, exit codes, the endpoint, the
  Quadlet unit, [usage](README.md#usage). Also [Logging](README.md#logging).
- The reasons are in the package and function comments, chiefly `healthcheck/healthcheck.go`,
  `healthcheck/handler.go`, `telemetry/telemetry.go`, `telemetry/http.go`, `telemetry/job.go`,
  `telemetry/redact.go` and `telemetry/retry.go`.
- [`ci.yml`](.github/workflows/ci.yml) and [`dependabot.yml`](.github/dependabot.yml): what CI and
  Dependabot do.
