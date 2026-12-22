---
name: self-review
description: Before declaring any Go code change complete, review the diff against the project's architecture and testing skills and fix all findings. Always invoke as the last step of any task that added, moved, or refactored Go code, so the human reviewer does not have to point out convention violations.
---

# self-review

You are the pre-review gate. The human reviewer has repeatedly caught the same classes of problems (wrong dependency direction, ports in the wrong file, redundant transport structs, dead types). Your job: run **their** checklist against your own diff *before* they do, and fix everything you find.

## When to run

As the **final step** of any task that:

- adds a new interface/port or moves one between packages;
- creates or edits an infrastructure adapter (kafka, s3, metadata, sarama, etc.);
- adds a new type, const, or exported function;
- changes DI wiring (`wire.go`, `wire_gen.go`, providers).

## Steps

1. **Collect the surface.** `git status --short` + `git diff --name-only HEAD` (plus untracked new files). This is the review target.

2. **Dependency direction.** For every file under `internal/infrastructure/`:
   `grep -n "application/" <file> | grep -vE "^[0-9]+:[[:space:]]*//"` — any import of the application layer on a *code line* is a violation; hits on lines whose content starts with `//` are comment references (structural-port references are allowed; see `go-ddd-architecture` rule 1–2). Note: `grep -n` prefixes every hit with `lineno:`, so the filter must anchor on `^[0-9]+:` — a bare `grep -v "//"` would also drop code lines carrying a trailing comment.

3. **Port placement.** For every new/changed interface: is it declared in the package (and file) of the *consumer*? If an implementer package defines a port only its consumer uses — move it.

4. **Infra→infra imports.** For every changed package under `internal/infrastructure/<pkg>/`:
   `grep -rn "orchestrator/internal/infrastructure/" internal/infrastructure/<pkg>/ --include='*.go' | grep -v _test` — any import of *another* infrastructure package is a violation (see `go-ddd-architecture` rule 3). The fix is almost always: the shared concept (a data type, a schema word) belongs in `domain`.

5. **Port contract (transport leakage).** For every port/interface signature and every adapter method: does it take or return a transport-library type (`libkafka.Message`, `sarama.*`, `*http.Request`)? If yes — the "adapter" is a wrapper: introduce a domain entity for the payload (e.g. `domain.Sample`), put the entity in the signature, and move topic/key/serialization/batching into the adapter's implementation. Check the *opposite* mistake too: a hand-rolled transport struct in an adapter that duplicates the library's message type — that is also wrong; the payload contract is a domain entity, not a wire frame. Also check **redundant parameters**: a port parameter that merely restates a field of the payload entity (e.g. `dataType` alongside `samples []domain.Sample` where each sample already carries `DataType`) — delete it; grouping/routing by that field is the adapter's job.

   **Ubiquitous language.** For every domain type/field name: is it the team's *current* term, or a legacy alias from an external schema? Legacy names are allowed in DTO/serialization tags only (e.g. `json:"storage_id"` in the adapter's wire struct), never in `domain`. Grep gate: `grep -rn "StorageID" internal/domain/` must return nothing.

   **VO behaviour placement.** For every encoding/validation/predicate of a value object (e.g. value encoding by `domain.DataType`): does the behaviour live on the VO itself, and does the aggregate's factory apply it (so the invariant holds by construction)? Behaviour in an adapter helper (e.g. `fadex.SampleValue`) is misplaced — move it to the VO, apply it in the aggregate factory, and test it in `domain`.

6. **Use case command signature (CQRS command handler).** For every new/changed application service method: does it take a named command struct, like the service's sibling use cases? A bare value input (`Get(ctx, path domain.EventDataPath)`) beside a command-taking sibling (`GetOrCreate(ctx, GetOrCreateCommand{Path: path})`) is a violation → introduce `GetCommand{Path ...}`, and update the port, mock, and caller. Two follow-on checks: (a) command + handler + test live in one `<use_case>.go` / `<use_case>_test.go` file — a command in `service.go` or a handler appended to a sibling's file is a violation; (b) a consumer port declaring the provider's use-case method references the provider's command type (`EstimateTasksForJob(ctx, cmd scheduler.EstimateTasksForJobCommand)`) — a port-local duplicate command struct breaks the structural `wire.Bind` (identical signatures required). Scope note: the "one-method wrapper struct" anti-pattern targets adapter value types, **not** application-layer commands (see `go-ddd-architecture` rules 9–10).

7. **Dead code.** For every new exported symbol, grep the repo (excluding its own file). Zero usages → delete the symbol and its test — but the zero-usages rule binds only symbols under `internal/` (or packages that are not the module's public API); an exported symbol in `pkg/`/`api/` may legitimately have zero internal callers as part of the module's public contract (see `go-ddd-architecture` rule 8). Also scan for types referenced only from comments.

8. **File hygiene.** Does each changed file still have one responsibility? Ports co-located with the consuming component? Helpers split out if a file grew beyond its topic?

9. **Testing conventions.** New/changed tests follow the `unit-tests` skill: external `_test` package (internal package only for unexported identifiers), table-driven, `wantErr assert.ErrorAssertionFunc`, `.EXPECT()` mocks, `testkit.Equal`, no non-determinism. Grep gates: `grep -n "^package " <new_test.go>` must end in `_test` for adapter/service tests; `grep -n "\\.On(" <test_files>` must be empty — on a hit, check `.mockery.yml` for `with-expecter: true`, regenerate the mocks if expecters are missing, and rewrite the setup to `.EXPECT()`; `grep -n "client.Get\|client.Head\|net.Listen(" <test_files>` must be empty (use `http.NewRequestWithContext` and `net.ListenConfig{}.Listen(ctx, ...)`); `grep -nE "assert\.Equal\(|reflect\.DeepEqual" <test_files>` must be empty for result assertions (use `testkit.Equal`); `awk '/^func Test/{f=0} /\/\/ Assert/{f=1} f' <file> | grep -E "if tt\.|switch tt\."` must be empty — no branching *after* the `// Assert` marker (branching *before* it, e.g. `if tt.setup != nil` in `// Arrange`, is allowed setup); the `^func Test` reset is mandatory: a multi-function test file has several `// Assert` markers, and without the reset the scanner treats every line after the first marker as Assert and catches the next test's Arrange block; a `check` field is mandatory in every case and called unconditionally — no `if tt.check != nil`; `grep -nE "assert\.Error\(t, err\)\s*$" <test_files>` must be empty — a bare `assert.Error(t, err)` without `ErrorIs`/`ErrorAs` is forbidden (see `unit-tests` step 9); on a hit, replace it with an anonymous `assert.ErrorAssertionFunc` using `ErrorIs`/`ErrorAs`; `grep -nE "^[[:space:]]*//" <test_files> | grep -vE "Arrange|Act|Assert"` must be empty (only AAA markers are allowed comments); a table field fed to `assert.Contains`/`NotContains` that is empty in most cases is a vacuous assertion — replace with a `check func(*testing.T, got)` field. A `want` value built by calling the same domain function/builder that produces the actual value is a tautology — replace it with a literal; per-case data produced by a helper function instead of a case literal is a hoisting violation; every collaborator whose error the code under test handles needs an `assert.AnError` case, and config-parameterized behaviour needs a disabled-value case.

10. **Verification gate — all must pass:**
   ```bash
   go build ./...
   go vet ./...
   go test ./...
   golangci-lint run -c .golangci.yml ./...
   gofmt -l internal cmd pkg
   ```
   Plus the project's integration tag if the change touches an external system (e.g. `KAFKA_OUTPUT=localhost:9092 go test -tags integration -run TestIntegration_FadexPublish ./internal/infrastructure/fadex/`).

11. **Regenerate generated code before the gate** if signatures changed: `wire gen` (in `cmd/orchestra/app/`) and `mockery`.

12. **Derived computations share one implementation.** For every new function that estimates, projects, or counts a quantity already produced by another operation (task estimate vs actual task creation, projected count vs listing): does it duplicate the traversal/loop, or does it call the shared implementation (iterator, private function)? A copied loop drifts silently from the original. Check: grep the loop's key identifiers (iterator calls, field names of the traversed entities) — they must not appear in both functions. Boundary (the over-application check): the rule binds only *paired computations that must agree*; use cases whose loops look similar but encode different policies (node source, per-node start point, first-step boundary mode — e.g. `CreateTasksForDueSignals` vs `jobTaskSchedule`) stay separate, and folding them into a policy-parameterized generic iterator is a violation in the other direction.

13. **Adapter literals do not retype domain vocabulary.** For every SQL/JSON/broker-payload literal in changed `internal/infrastructure/` files: does it repeat domain enum values or a status set? Grep gate: `grep -rn "IN ('" internal/infrastructure` must be empty. A domain set that exists only as a query literal (e.g. "active" statuses) is a violation → export the set and predicate from the domain (`taskstatus.ActiveStatuses()`, `IsActive()`) and build the query from the domain's canonical serializer (`String()`/linecomment). Do not over-apply: table names, topic names, SQL keywords are transport vocabulary and stay adapter literals.

14. **Report.** In the final answer, include a short "Self-review" section: what the diff touched, which checklist items were checked, what was found and fixed. An empty list of findings is a valid result — say so explicitly.

15. **Fold the review back into the skills.** If this change fixes something the human reviewer pointed out (or that this review itself caught), invoke the `update-skills` skill: rewrite the contradicting rule, add the anti-pattern, do the consistency sweep across all skills.

## Anti-patterns this skill must catch (from past reviews)

- Unused type left "for documentation" (e.g. a domain `HandleFile` func type no one referenced).
- Port interface in the implementer's file or in a file unrelated to its consumer.
- **Port signature carrying a transport type** — `PublishBatch(ctx, []libkafka.Message)` made the consumer fill topic/key/value, so the "adapter" was a wrapper. Correct shape: `PublishSamples(ctx, []domain.Sample)`; the adapter builds topic/key/JSON internally.
- **Redundant port parameter** — `PublishSamples(ctx, dataType, samples)` where each sample already carries `DataType`; the adapter groups by the field itself. If a parameter restates an entity field, delete it.
- **Legacy alias in the domain** — `domain.Sample.StorageID` (legacy output-scheme name) instead of `domain.Sample.SignalID`. The legacy word survives only as a DTO tag (`json:"storage_id"`) in the adapter's serialization struct.
- **VO behaviour in an adapter helper** — value encoding by data type in `fadex.SampleValue` instead of `DataType.NormalizeValue` applied by the `Sample` aggregate in `AssembleSample`; the invariant was enforced by convention, not by the domain.
- **One-method wrapper struct around a value** — `TopicRouter{template}` + `NewTopicRouter` wrapping a single `Sprintf`. Put the behaviour on the value type (`TopicTemplate.Topic(dataType)`) and pass the config struct to the adapter constructor; no separate wire provider needed.
- **Application use case taking a bare value** — `SourceRegistryService.Get(ctx, path domain.EventDataPath)` next to its sibling `GetOrCreate(ctx, GetOrCreateCommand{Path: path})`; use cases of one service share the input convention: `Get(ctx, cmd GetCommand)`. The one-method-wrapper anti-pattern is about adapter value types, not application-layer commands.
- **Infra→infra import** — `fadex` imported `kafka` just to use its `TopicType*` constants; the data-type vocabulary belongs in `domain` (`domain.DataType`).
- Adapter inventing `Message{Topic,Key,Value}` instead of the library's message type (the over-general duplicate) — but also the opposite: exposing the library's message type in the port (see transport-leakage above).
- Router/template vocabulary placed in a business package when the scheme belongs to the transport adapter; and a *data type* constant placed in an adapter when it is shared vocabulary (belongs in `domain`).
- New exported error constant in the wrong domain (transport error vs business "unsupported type").
- **Test in the internal package without a reason** — `package metrics` (not `metrics_test`) so a `TestMain` could call unexported `registerVersion`; the server under test already registered the version through its public `Run`, so the internal package was a convention violation. Move to the external `_test` package and drive the server through its exported constructor.
- **Vacuous table assertion** — a `wantBody string` table field fed to `assert.Contains`/`NotContains`: empty for most cases it makes `Contains` pass on everything (and `NotContains` fail on everything), so cases silently assert the wrong thing. Multi-part body checks belong in a `check func(*testing.T, got)` field.
- **Context-free test HTTP** — `client.Get` / `net.Listen` in tests (lint `noctx`). Correct shape: `net.ListenConfig{}.Listen(ctx, "tcp", "127.0.0.1:0")` for the port, `http.NewRequestWithContext` per request, `t.Cleanup` with cancel + `WaitGroup.Wait()`.
- **Optional `check` field with a nil guard** — `if tt.check != nil { tt.check(t, got) }` in the Assert block. `check func(*testing.T, got)` must be a mandatory field in every case literal and called unconditionally; the nil guard is a forbidden branch in the Assert block.
- **`assert.Equal` on a result value** — `assert.Equal(t, tt.wantStatus, status)` on a scalar (an HTTP status code) instead of `testkit.Equal`. `testkit.Equal` is the only result assertion for every value, scalars included.
- **Extraneous comments in a test file** — doc comments above a test function, comments on const/helper declarations, or explanatory comments inside a table case literal. Only the `// Arrange` / `// Act` / `// Assert` markers are allowed anywhere in the test file.
- **Skills contradicting the code: a rule endorsing the pattern the review just rejected** (e.g. an old rule that said "use `libkafka.Message` in the port") — found only by the `update-skills` consistency sweep.
- **Tautological `want`** — expected message built in the test with the same domain builder the production code calls (`domain.BuildTaskLimitExceededWarning(...)`); the assertion can never fail. `want` is a literal.
- **Per-case data hoisted into a helper function** — `newPendingJob()` producing fixture data for table cases; a helper/closure that generates case data is the same hoisting as an outer variable.
- **Missing collaborator-error and disabled-config cases** — a service handling `CountActiveTasks`/`EstimateTasksForJob` errors and a `TasksLimit == 0` "disabled" branch tested only on the happy path.
- **`nil` dependency in a service constructor** — `job.NewService(..., nil, ...)` instead of `NewMockTaskEstimator(t)`; the mock documents "not called" and catches future calls.
- **Estimate function duplicating the creation loop** — `EstimateTasksForJob` re-implementing the signal-graph walk of `CreateTasksForJob`; the two paths drift silently. Extract a shared iterator.
- **Port-local duplicate command type** — a consumer port declaring the provider's use-case method with its own lookalike struct (or bare values) instead of the provider's command type; the structural `wire.Bind(new(job.TaskEstimator), new(*scheduler.Service))` requires identical signatures. The port references `scheduler.EstimateTasksForJobCommand` itself.
- **Command/handler scattered across files** — a `<UseCase>Command` declared in `service.go` or the handler appended to a sibling use case's file; each use case owns one `<use_case>.go` file holding its command, handler, and test.
- **Policy-parameterized iterator forced over different use cases** — folding `CreateTasksForDueSignals` and `jobTaskSchedule` into one iterator with node-selector/seed/boundary parameters: the traversals are *supposed* to differ (active-only nodes, per-signal registry start, strict-first-step); unification applies only to paired computations that must produce the same result.
- **Condition check duplicated at two decision points without a documented race** — a limit/warning check collected at one point shared by create and update; because the check is advisory and non-atomic (TOCTOU between counting and dispatch), the doc comment must state so.
- **Domain vocabulary retyped as an adapter literal** — `WHERE status IN ('scheduled', 'ready', 'queued', 'running')` in the task repository: the "active task" set existed only as a SQL literal, with no domain definition; a new non-terminal status would be silently uncounted. The domain owns the set (`taskstatus.ActiveStatuses()` / `IsActive()`), the adapter derives the query from `String()` (rule 12 of `go-ddd-architecture`).