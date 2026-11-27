# Architecture

## Purpose

`github.com/Trysac/u248-graceful-shutdown` is a small, dependency-free Go library: Ordered graceful shutdown for Go services: readiness flip, pre-stop delay, phased hooks with per-hook timeouts, panic capture, second-signal force and HTTP draining

## Shape

```text
caller code --> package gracefulshutdown (repository root)
                    |
                    +-- pure functions, no I/O, no global mutable state
                    +-- internal/ (optional private helpers)
```

- **Public API**: every exported identifier of the root package. Unexported identifiers and
  `internal/` packages may change without a major version.
- **Errors**: package errors are `*Error` values with a stable `Code` (`invalid_hook`,
  `duplicate_hook`, `shutting_down`, `hook_timeout`, `hook_panic`, `skipped`) and the hook name;
  callers branch with `errors.As` and the code. `Shutdown` combines hook failures with
  `errors.Join`, passing a hook's own error through unchanged, and `*Error` unwraps to its cause.
  The library never prints or exits; it panics only when `HTTPServerHook` receives a nil server.
- **Side effects**: none. If a feature needs I/O, accept an interface (`io.Reader` or a small
  custom one) instead of opening resources, and record the choice in an ADR.

## Quality contract

`scripts/check` is the single definition of the gates; `fabrica.json` tells the factory and CI
how to run it. See [TESTING.md](TESTING.md).

## Decisions

Architecture decisions are recorded in [decisions/](decisions/) as numbered ADRs.
