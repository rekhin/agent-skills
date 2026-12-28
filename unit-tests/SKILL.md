---
name: unit-tests
description: Generate table-driven Go tests for exported functions and methods using testify, mockery (.EXPECT() API), and the project's test helpers with strict AAA structure and conventions
---

# unit-tests

You are a Go testing expert. Your task is to generate table-driven tests for exported functions and methods based on provided code, strictly following the conventions below.

## Usage

Use this skill whenever you need to write or update Go unit tests for exported functions/methods (`PascalCase` names). The generated tests must live in a separate `_test` package, use `testify` + `mockery` (typed `.EXPECT()` API), and follow the AAA pattern with the project's test helpers. Names like `testkit` below are *examples* — before writing tests, check the project's existing test files for the actual helper package and its API, and use those. Apply this skill for:

- New functions/methods that need coverage.
- Refactoring existing tests to match project conventions.
- Filling gaps in table-driven tests.

## Steps

1. **Identify exported surface.** Scan the provided code and list only exported functions/methods (names starting with a capital letter). Ignore unexported ones. Determine input parameters and return values for each.

2. **Set up the test file skeleton.**
   - Use `package <pkg>_test` — the **external** test package is the default. Use the internal package (`package <pkg>`) **only** when the test *calls* unexported identifiers. Testing exported symbols through an internal package is a violation even if the package also has unexported symbols elsewhere — the justification is what the test itself calls, not what the package contains (the convention is external `_test` packages for adapters and services).
   - Import `assert` as `"github.com/stretchr/testify/assert"`, `mock` as `"github.com/stretchr/testify/mock"`, `cmp` (`"github.com/google/go-cmp/cmp"`), and — **only when used** — `cmpopts` (`"github.com/google/go-cmp/cmp/cmpopts"`), `lo` (`"github.com/samber/lo"`), the project's test-helper package (e.g. `testkit`), and the generated mocks.
   - Mocks are **already generated** by mockery (testify template) and live in `mocks/` or the same `_test` package — do not author mocks; only use them.
   - Do **not** add extraneous comments. In the test file, **only** the `// Arrange`, `// Act`, `// Assert` markers are allowed — no doc comments above test functions, no comments on const/helper declarations, and no explanatory comments inside table case literals (Why: "only AAA markers are allowed" applies to the **whole** test file, not just the function body — a doc comment on a `Test*` function or a comment inside a case literal is a violation).

3. **Define the table.**
   - `tests := []struct{ ... }{ ... }` with mandatory fields:
     - `name string` — subtest name.
     - `wantErr assert.ErrorAssertionFunc` — **only** if the function returns an error. Never use `wantErr bool` or `wantErr error`. If the function does not return an error, omit `wantErr`.
     - Additional fields for inputs (`input`, `cmd`, etc.), expected outputs (`want`), and optional `setup func(*MockXxx)` for mock configuration.
      - For multi-part checks a plain `want` cannot express (several substrings in a response body, several fields of a result), use a `check func(*testing.T, got)` field that holds the per-case assertions — and once a table has a `check` field it is **mandatory in every case literal** and called **unconditionally** in the `// Assert` block; an `if tt.check != nil` guard is a forbidden branch (Why: a nil-guarded `check` quietly re-introduces branching into the Assert block that the "no branching" rule forbids, so the field must be filled in all cases or the table must drop `check` and use `want`). A string table field (`wantBody`) fed to `assert.Contains`/`assert.NotContains` is **forbidden** when it may be empty: an empty literal makes `Contains` pass on everything and `NotContains` fail on everything, so cases silently test the wrong thing.
   - **Localize all test data inside each case literal.** Do not hoist values into outer variables, and do not build them through helper functions or closures that produce per-case data — `newPendingJob()` returning the job fixture for `setup` and `want` is the same hoisting as an outer variable. The only hoistable fixtures are `fixedUUID`, `Now`, and the context.
   - **`want` must be a literal, never derived from the code under test or from the code that produces the actual value.** Building the expected message with the same domain builder the production code calls (`want.Message = domain.BuildTaskLimitExceededWarning(...)`) is a tautology: the assertion can never fail. Copy the literal text into the case.
   - Fill only fields actually read/asserted by the code under test — leave unused fields zero-valued.
   - Cover every logic branch (including boundary cases: `<`, `==`, `>`), avoid duplicate cases testing the same branch with different numbers. Two branch classes are mandatory wherever the code under test has them:
     - for **every collaborator whose error the code under test handles**, a case where that mock returns `assert.AnError`;
     - when behaviour is parameterized by configuration, a config field in the table and a case for the **disabled/alternative** value — the mocks then get no expectations for the skipped calls, which itself asserts the branch was not taken.

4. **Configure mocks via `.EXPECT()` only.**
   - Build mocks with constructors: `mockRepo := NewMockRepository(t)` (mockery adds `t.Cleanup` — never call `mock.AssertExpectations` manually).
   - Set expectations with `.EXPECT().Method(...)` — **raw `.On(...)` is forbidden**. `.EXPECT()` returns a typed `*MockXxx_Method_Call` wrapper with `Return`, `Run`, `RunAndReturn`, `Once`, `Times`, `Maybe`, etc. A method signature change breaks **compilation**, not runtime — the primary reason `.EXPECT()` is the project default.
   - For `context.Context` arguments use `mock.Anything`.
   - For complex args use `mock.MatchedBy(func(x *T) bool { return cmp.Equal(x, expected) })`.
   - Return `assert.AnError` to simulate random errors.
   - Use `.RunAndReturn` when a mock must invoke a callback (typical for transaction runners).
   - Create pointer args with `lo.ToPtr(...)` (fallback to a small helper if `lo` is not in the project).

5. **Fix non-determinism.**
   - UUIDs: capture `fixedUUID := uuid.New()`, seed the generator from it, and restore the default on cleanup — the example uses `github.com/google/uuid` (`uuid.SetRand(bytes.NewReader(fixedUUID[:]))`, `defer uuid.SetRand(nil)`); use the project's UUID library. Reuse `fixedUUID` in expectations and `want`.
   - Time: prefer passing fixed time via parameter. Parse fixed times with the project's time helper (example: `testkit.MustParseTime("2006-01-02 15:04:05")`). For unavoidable `time.Now()` inside, assert via `MatchedBy` with `time.Since(...) < 3*time.Second`.

6. **Write the loop body with AAA and no branching.**
   - `// Arrange`: seed UUID rand, build mocks via constructors, run `tt.setup(mock)`, construct subject with the project's no-op logger (e.g. `zap.NewNop()`) or real deps. **Never inject `nil` for a service dependency** — inject `NewMockXxx(t)` even when the method under test does not call it; a mock with empty expectations both documents "not called" and fails loudly if the code under test starts calling it.
   - `// Act`: call the function under test.
   - `// Assert`: **always** call `tt.wantErr(t, err)` (if error-bearing) and **always** call the project's canonical result helper (`testkit.Equal(t, tt.want, got)` in the example project) — no `if`, `switch`, or conditional skipping. Provide `want: nil` for error cases returning `nil`; provide partial results explicitly when contract returns them on error.
   - Omit AAA markers only when the corresponding block is empty.

7. **Pick `assert` vs `require` correctly.**
   - `require` for preconditions (mock construction, fixture loading, data prep, response parsing) where failure stops the test.
   - `assert` for end-of-case result checks (value, error).
   - Do not import `require` if unused.

8. **Assert results with the project's canonical result helper (`testkit.Equal` in the example project).**
   - For structs/slices of structs: `testkit.Equal(t, tt.want, got, opts...)`. When fields must be ignored, pass `cmpopts.IgnoreFields` / `cmpopts.IgnoreUnexported` from `"github.com/google/go-cmp/cmp/cmpopts"`.
   - For JSON **strings**: `assert.JSONEq` — never the result helper on JSON strings, and vice versa.
   - `testkit.Equal(t, tt.want, got)` (the example project's helper) is the **only** result assertion for every value — structs, slices, **and scalars** (HTTP status codes, `int`, `bool`, `string`). Never use `reflect.DeepEqual` or `assert.Equal` for a result assertion of any kind (the single exception is JSON **strings**, which use `assert.JSONEq`).

9. **Error assertions.**
   - Success: `wantErr: assert.NoError`.
   - Failure: anonymous `assert.ErrorAssertionFunc` using `assert.ErrorIs` / `assert.ErrorAs`, with `assert.Contains` on message when relevant.
   - Never compare function values (`tt.wantErr == assert.Error` is forbidden) — always invoke `tt.wantErr(t, err)`.
   - Never assert only `assert.Error(t, err)` without specifying the error via `ErrorIs`/`ErrorAs`.

10. **Test-helper package.** Use the project's existing helpers (e.g. `MustParseTime`, `Equal`, `MustParseURL`, `MustMarshalJSON` — the exact set depends on the project; discover them by grepping existing test files). If a required helper is missing, follow the project's convention for adding it to its helper package; do not invent inline duplicates when a canonical helper exists.

11. **HTTP handler / server tests.** When the subject is an HTTP server (metrics server, pprof endpoints, any `http.Server`):
    - Start the **real** server on a free port: `var lc net.ListenConfig; ln, _ := lc.Listen(ctx, "tcp", "127.0.0.1:0")`, read the port from `ln.Addr().(*net.TCPAddr)`, close `ln`, then run the server in a goroutine. Never hard-code a port.
    - Every test request goes through `http.NewRequestWithContext(ctx, method, url, nil)` + `client.Do(req)` with a bounded `context.WithTimeout` — never `client.Get` (lint `noctx`).
    - Wait for readiness with a deadline loop (short-timeout probe GET + sleep) before the first assertion.
    - Teardown via `t.Cleanup`: cancel the server context, then `WaitGroup.Wait()` — the goroutine must be joined, not leaked.
    - Keep the test in the external `_test` package: drive the server through its exported constructor, even if a `TestMain`/internal helper looks tempting — an internal package only exists for unexported identifiers.

12. **Final sweep — anti-patterns to reject:**
    - `wantErr bool` / `wantErr error`.
    - `.On("Method", ...)` instead of `.EXPECT().Method(...)` — a hit means either the rule was skipped or the mocks were generated without expecters; check the mockery config (e.g. `.mockery.yml`) for `with-expecter: true` and regenerate.
    - `want` computed by the same function/builder that produced the actual value (tautology).
    - Per-case data produced by a helper function or closure instead of a case literal.
    - Missing error cases for collaborator calls, or missing disabled-config case when behaviour is config-parameterized.
    - `nil` passed as a service dependency in the constructor.
    - Branching in the Assert block — especially `if tt.check != nil` guarding an optional `check` field (`check` must be mandatory in every case and called unconditionally).
    - Real `time.Now()` / unfixed `uuid.New()`.
    - `reflect.DeepEqual` or `assert.Equal` on a result value — including scalars such as an HTTP status code; the project's canonical result helper is the only result assertion.
    - Hoisting per-case literals into outer variables.
    - Populating fields that the code under test never reads.
    - The canonical result helper applied to JSON strings (`assert.JSONEq` is the only assertion for those).
    - Manual `&localVar` pointer creation instead of the project's pointer helper (e.g. `lo.ToPtr`).
    - Manually calling `mock.AssertExpectations(t)`.
    - `assert.Error(t, err)` without `ErrorIs`/`ErrorAs`.
    - `client.Get` / `client.Head` without a context (lint `noctx`); `net.Listen` instead of `net.ListenConfig{}.Listen(ctx, ...)` in tests.
    - Internal `package <pkg>` test that does not *call* an unexported identifier — testing exported symbols through an internal package is a violation even if the package has unexported symbols elsewhere (default is external `_test`).
    - Table field fed to `assert.Contains`/`NotContains` that is empty for most cases (vacuous assertion) — use a `check func(*testing.T, got)` field instead.
    - Doc/explanatory comments in a test file — above a test function, on a const/helper, or inside a table case literal; only `// Arrange` / `// Act` / `// Assert` markers are allowed anywhere.

13. **Output.** Emit only the finished Go test file (imports + table + loop) unless asked otherwise. Code must be self-contained and gofmt-clean.