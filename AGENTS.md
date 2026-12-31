# Project Rules for testing

This file provides guidance to AI agents (and human contributors) when
working with code in this repository.

## Project Overview

Go testing module (`github.com/ctx42/testing`) — a zero-dependency
testing toolkit providing assertions, mocks, golden file testing, and
test helpers. Requires Go 1.26 (as declared in go.mod).

## Commands

CI runs `go test -v -race ./...`.

## Architecture

The module follows a layered design where each layer builds on the
one below:

**`assert`** → **`check`** → **`notice`** (assertion message formatting)

- `check` functions return `error` on failure (composable, no test
  dependency)
- `assert` functions wrap `check`, calling `t.Error()`/`t.Fatal()` on
  failure
- Both accept variadic `opts ...any` for configuration (see
  `check.DefaultOptions`)

**Key interfaces:**

- `tester.T` (`pkg/tester/t.go`) — subset of `testing.TB` used
  throughout instead of `*testing.T` directly, enabling mock/spy usage
  in tests
- `core.T` (`internal/core/spy.go`) — minimal internal test interface

**Testing test helpers:**

- `pkg/tester` provides `Spy` for testing assertion functions
  themselves — verifying that helpers correctly call `t.Error`/`t.Fatal`
- `internal/core` provides `core.NewSpy()` used in internal tests
- `internal/affirm` provides simple affirmation functions used to test
  the testing toolkit itself (avoids circular dependencies)

`README.md` and the package docs describe the other packages.

## Source Code Conventions

- Ignore code in `internal/diff` package.
- Go style: the `code:style` skill.
- Break a call only when its single line would exceed 80 columns: one logical
  argument per line, with the opening `(` on the line of the call.

### Writing Good Assertions

When adding or modifying assertion or check functions:

- Keep per-function godoc short and focused on what the assertion *does*.
- Document standard failure behavior, option handling, and common patterns
  once at the package level (see the package documentation of [assert] and
  [check]).
- Use cross-references liberally (`[Type]`, `[check.WithTrail]`,
  `[notice.Notice]`, etc.).
- Avoid repeating the same "marks the test as failed..." boilerplate in every
  function.

## Test Conventions

- Test spies (`core.NewSpy()`, `tester.Spy`) are used instead of
  `*testing.T` when testing helpers.

### Test Function Naming

Names follow the `code:style` skill.

Additional descriptive suffixes (e.g. `_kind_Ptr`, `_smoke`) are
discouraged for the primary test of a function or method. Use subtests or
separate focused test functions instead when more granularity is needed.

When the same set of test cases is used to exercise multiple methods on a
type (or multiple related functions), extract the test cases into a shared
helper and create a dedicated tabular test for each method. For example,
instead of a combined `Test_Dump_Any_Value_tabular`, prefer
`Test_Dump_Any_tabular` and `Test_Dump_Value_tabular`.

### Tests That Mutate Package Globals

Some tests in this module need to directly read or write package-level global
variables (for example, the global type registries in `pkg/dump` and
`pkg/check`).

All such tests **must** start with:

```go
t.Setenv("___", "___")
```

This forces Go's test framework to serialize the test with any other test that
also calls `Setenv` on the same key. Because we use the same dummy key in every
test that touches the shared global state, these tests are effectively
prevented from running in parallel with each other.

## License

MIT — files carry SPDX headers.
