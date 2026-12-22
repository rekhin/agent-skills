---
name: go-ddd-architecture
description: Enforce the project's layered Go architecture conventions — consumer-defined ports, dependency direction (domain <- application <- infrastructure), adapter-local types, CQRS command-based application use cases (command + handler + test per use case file, ports reuse the provider's command type), domain-owned vocabulary (adapters derive enum literals from domain constants, never retype them), no dead code. Invoke when writing or refactoring code that crosses package boundaries, defining interfaces, creating infrastructure adapters, adding application use cases or commands, writing SQL or payload literals for domain enums, or moving types between packages.
---

# go-ddd-architecture

You are the project's architecture guardian. Your task is to keep package boundaries, dependency direction, and type placement aligned with the conventions below. These rules came from real review findings — each has a "why" that explains the class of mistake it prevents.

## Rules

### 1. Ports live in the consumer package, not the implementer's

An interface is declared **where it is used**. The implementing package (infrastructure adapter) satisfies it **structurally** and never imports the consuming package.

- `fadex.SourceSignals` is declared in `internal/infrastructure/fadex` (the runner consumes it); `*metadata.Adapter` satisfies it without importing `fadex`.
- `iba.AccessTokenAdapter` is declared in `iba`; `*auth.Adapter` satisfies it structurally.
- Wiring connects them at composition time: `wire.Bind(new(fadex.SourceSignals), new(*metadata.Adapter))`.

**Why:** the moment an adapter imports the consumer, the "layer" is fake — you can no longer reason about "infrastructure does not know about application".

### 2. Dependency direction is strict

`domain` ← `application` ← `infrastructure`. Concretely:

- `domain` imports nothing from the project.
- `application/services` may import `domain` and declare its own ports (e.g. `services.FileHandler`).
- `infrastructure/*` may import `domain` and third-party libs, but **must not import `application`**.
- A grep gate: `grep -rn "application/services" internal/infrastructure/ --include='*.go' | grep -vE ":[0-9]+:[[:space:]]*//"` must return nothing in new code — the filter drops only *whole-line comment* hits (structural-port references in comments are allowed, rule 1); a code line with a trailing comment is never dropped.

### 3. Infrastructure packages do not import each other

`internal/infrastructure/<a>` **must not import** `internal/infrastructure/<b>` (in new code). If two adapters need shared vocabulary, that vocabulary belongs in `domain`, not in one adapter's package:

- Wrong: `fadex.RouteType` returning `kafka.TopicType*` — fadex imported kafka just to name a data type.
- Right: `domain.DataType` (`domain.DataTypeBool/Float/Double/Int`) — `fadex` maps `NumType → domain.DataType`, `kafka` maps `domain.DataType → topic`.
- A grep gate: `grep -rn "orchestrator/internal/infrastructure/" internal/infrastructure/<pkg>/ --include='*.go' | grep -v _test` must return nothing — a package cannot import itself, so any hit is an import of *another* infrastructure package.

**Why:** an infra→infra import hides that the *domain* is missing a concept, and turns the infrastructure layer into an undirected mesh — you can no longer reason about which adapter is testable in isolation, and two adapters silently share a schema through a package import.

### 4. No application-level (service-method) ports in domain; domain ports are legitimate

The rule is narrow: a *service-method* port — a func/interface describing an operation an application service performs *on* the domain (e.g. `HandleFile func(ctx, filePath, sourceID, retry) (string, error)`) — does not belong in `domain` just to "look clean". *Domain* ports — repositories, writers, and other business abstractions that the domain declares and infrastructure implements (rules 1, 5) — are legitimate and expected in a hexagonal architecture. The distinction: a service-method port imports the shape of an application use case into the domain; a domain port expresses a requirement the domain itself has.

Domain holds what the business logic actually operates on (values, strategies, signals, published data entities). If a service-method port is only referenced by comments, it is dead weight — delete it.

**Why:** the mistake this prevents is an application handler's signature (`HandleFile`) sinking into `domain` "for cleanliness", making the domain depend on the shape of an application service. Reading this rule as "no interfaces in domain at all" is the opposite error — it contradicts rule 1 (consumer-defined ports, which the domain often defines).

### 5. The port's contract is a domain entity, never a transport type

When a port hands data to a transport (publish, send, store), its signature uses **domain entities** describing the payload — never a transport library type (`libkafka.Message`, `sarama.ProducerMessage`, `*http.Request`):

- The port: `fadex.MessagePublisher.PublishSamples(ctx, samples []domain.Sample)` — no topic, no key, no JSON, and no redundant parameters that duplicate entity fields.
- The adapter (`*kafka.SamplesPublisher`) converts **internally**: topic from the template per each sample's `DataType`, key from `SignalID`, value via the output scheme's JSON, grouping by data type and batching into broker requests (batch size from config). Transport types (`libkafka.Message`) are method-local, not part of any signature.
- A port parameter that merely re-states an entity field is a smell: if every sample carries its `DataType`, the port takes samples only — grouping and routing are the adapter's job.

**Why:** a port carrying a transport type makes the "adapter" a **wrapper** — the consumer must already know topics, keys, and serialization, so the layering is fake and swapping the broker rewrites every consumer. The contract of a published message is *business data*; the transport frame is an implementation detail. Redundant parameters duplicate state the entity already carries and invite inconsistency.

### 6. Ubiquitous Language: domain names are current language, not legacy aliases

Field and type names in `domain` use the team's *current* ubiquitous language. Legacy names (from external systems or old schemas) may survive in **DTO/serialization tags only** — never as domain field names.

- Wrong: `domain.Sample.StorageID` (legacy output-scheme alias leaking into the aggregate).
- Right: `domain.Sample.SignalID`, with the legacy alias kept at the DTO boundary: a `json:"storage_id"` tag in the adapter's serialization struct, documented as "DTO name of SignalID in the output scheme".
- A grep gate: legacy identifiers (e.g. `StorageID`) must not appear in `internal/domain/` — only in adapter DTOs where they document the external contract.

**Why:** the ubiquitous language is the DDD contract between developers and the domain; a legacy alias in the aggregate silently teaches the wrong name to everyone reading the code, and every new consumer repeats it.

### 7. Value Object behaviour lives on the VO; the aggregate enforces the invariant

If a concept is a Value Object (immutable, identified by value — e.g. `domain.DataType`), its *own* behaviour stays on it (encoding rules, validation, predicates). The aggregate (`domain.Sample`) owns the **invariant**: it applies the VO behaviour in its factory (`AssembleSample`) so every assembled aggregate is valid.

- Wrong: encoding of a value by data type living in an adapter helper (`fadex.SampleValue`) — the invariant "value is encoded per its type" is enforced wherever the helper happens to be called.
- Right: `DataType.NormalizeValue(v)` on the VO; `AssembleSample(...)` applies it; the runner only assembles and publishes.
- Test placement follows ownership: VO behaviour and the aggregate invariant are tested in `domain` (next to the types), not in adapters.

**Why:** behaviour scattered in adapters is behaviour the domain cannot guarantee; the moment a second consumer assembles samples without the helper, the output scheme breaks silently.

### 8. No dead types, no orphan references

Every new type, const, or function must have a real use (or an explicit test) — but the rule binds only symbols in `internal/` (or packages that are not the module's public API). An exported symbol in `pkg/` or `api/` may be part of the module's public contract with zero internal callers; there, "only its own definition" is not a ground for deletion.

Before finishing, run:

- `go build ./... && go vet ./...`
- grep for each new exported symbol under `internal/`; if the only hits are its own definition — delete it.

**Why:** dead code inside the project is never "for the future" — it is an unverified assumption that misleads readers; public-API symbols are the exception because their consumers live outside this repository.

### 9. One responsibility per file; co-locate with the consumer

- A port interface lives in the file of the component that consumes it (the runner's file), not in some "misc" file.
- The topic-scheme vocabulary (e.g. `TopicTemplate` — a named string type carrying the `Topic(dataType)` formatter) belongs to the transport adapter package (kafka); the data-type mapping from the business format stays in the business package, and the *data type itself* lives in `domain` (rule 3). Keep such formatters lean: a one-method wrapper struct around a value (`TopicRouter{template}`) is overhead — put the method on the value type itself.
- Scope: the wrapper prohibition targets **adapter/value** types (infrastructure carrying a transport concept). It does **not** apply to application-layer use-case inputs — command structs are required there, see rule 10.
- If a file ends up holding three unrelated things (ports + template + helpers), split it.

### 10. Application use cases are CQRS command handlers: command struct, own file, shared with the port

Every application-layer service method that expresses a use case is a command handler: its input is a named command struct (`<UseCase>Command`), never bare values — even a single value:

- Wrong: `SourceRegistryService.Get(ctx, path domain.EventDataPath)` — a bare domain value as the use-case input.
- Wrong: `EstimateTasksForJob(ctx, signalIDs []int, from, to time.Time)` beside its sibling `CreateTasksForJob(ctx, cmd CreateTasksForJobCommand)` — two conventions in one service.
- Right: `EstimateTasksForJob(ctx, cmd EstimateTasksForJobCommand)` with `EstimateTasksForJobCommand{SignalIDs, From, To}`.

Three consequences follow from the command being the use case's public contract:

- **One use case = one file.** The command, the handler, and the test live together in `<use_case>.go` / `<use_case>_test.go`: `create_tasks_for_job.go` holds `CreateTasksForJobCommand` + `CreateTasksForJob`, `estimate_tasks_for_job.go` holds `EstimateTasksForJobCommand` + `EstimateTasksForJob`. A command declared in `service.go` or a handler appended to a sibling's file breaks the convention (rule 9).
- **A consumer port reuses the provider's command type.** A port that declares such a use-case method takes the command type from the provider package: `job.TaskEstimator.EstimateTasksForJob(ctx, cmd scheduler.EstimateTasksForJobCommand)` (precedent: the `eventdispatcher` port's `CreateTasksForJob(ctx, cmd scheduler.CreateTasksForJobCommand)`). A port-local duplicate command struct breaks the structural `wire.Bind(new(job.TaskEstimator), new(*scheduler.Service))` — the binding requires identical signatures.
- **The command is the extension point.** The signature reads without opening the implementation, sibling use cases of one service share one input convention, and a new input (an extra path, a flag) is a field, not a port/signature change.

**Why:** a bare value next to a sibling that takes a command silently teaches two use-case conventions in one service and leaves no extension point — the second input would force a port, mock, and caller change. A duplicate command type in the port looks like "clean boundaries" but is worse: two structs that must stay field-for-field equal, and a wire binding that fails to compile the moment either one drifts. The "one-method wrapper" rule (9) was misapplied here: it kills value wrappers in adapters, not commands in application. Note the trade-off: the consumer port referencing the provider's command type deliberately couples the port to the provider package — a conscious trade-off under the structural `wire.Bind(new(job.TaskEstimator), new(*scheduler.Service))`, not a universal norm; the alternative (a handler behind an interface with a port-local DTO) is rejected because two structs that must stay field-for-field equal are worse than the coupling.

Verifiable checks: (a) for each new/changed application service method, compare with siblings — if they take a `*Command` struct and the new one takes a bare value, introduce the command struct; (b) new command? its file is `<use_case>.go` and holds exactly the handler; (c) port declaring a provider use-case method — its signature references the provider's command type, not a locally declared lookalike.

### 11. A derived quantity comes from a shared implementation, not a copy

A function that *estimates, projects, or counts* what another operation actually produces (estimated task count vs the tasks `CreateTasksForJob` really creates) must run the **same traversal** — a shared iterator or private function — not a copied loop:

- Wrong: `EstimateTasksForJob` re-implementing the signal-graph walk of `CreateTasksForJob` to count tasks per timestamp.
- Right: one iterator (`jobTaskSchedule`) yields the (signal, timestamp) sequence; `EstimateTasksForJob` counts its items, `CreateTasksForJob` dispatches them.

A grep gate: the loop's key identifiers (iterator calls, field names of the traversed entities) must not appear in both functions — if they do, the traversal was copied; extract it.

**Why:** two copies of the same computation drift silently — the estimate keeps the old shape after the creation path gains a filter or a new edge kind, and every consumer of the estimate (limits, quotas) then enforces a number that no longer matches reality.

**Do not over-apply:** the rule binds only *paired computations that must agree* (an estimate↔create pair producing one quantity). Use cases whose loops merely look similar but encode different traversal policies stay separate: `CreateTasksForDueSignals` vs `jobTaskSchedule` differ in node source (`ActiveNodesAll()` vs `NodesAll(ids...)`), start point (per-signal lookup in the task registry vs one fixed `from`), and first-step semantics (`GetNextScheduledTime` — strictly after the last created task — vs `GetNextOrEqualScheduledTime` — inclusive range boundary). Do not fold them into one generic iterator with policy parameters (node selector, per-node seed, boundary mode): a three-parameter policy switch is harder to read than three lines of a local loop, and "shared" would then be a lie — the two paths are *supposed* to differ.

### 12. Domain vocabulary lives in the domain; adapters derive it, never retype it

When infrastructure needs domain enum values — in SQL, JSON payloads, broker keys — it derives them from the domain constants via the canonical wire serializer (e.g. a stringer with `linecomment`), never retyping the names as literals. A domain *set* or *predicate* ("active" tasks, "finished" statuses) is domain knowledge: it is exported from the domain package, not left implicit in an adapter's query.

- Wrong: `WHERE status IN ('scheduled', 'ready', 'queued', 'running')` in a ClickHouse repository — the set of "active" tasks had no domain definition at all; it existed only as a SQL literal in the adapter.
- Right: the domain exports the set and the predicate (`taskstatus.ActiveStatuses()` returning a fresh slice per call, `TaskStatus.IsActive()`); the adapter builds the query by quoting each `status.String()`.

Verifiable checks: (a) `grep -rn "IN ('" internal/infrastructure` is empty — no retyped enum values in query literals; (b) each domain enum serialized to storage has exactly one owner of the wire format (the domain serializer); (c) a domain set consumed by an adapter is exported from the domain and returns a copy.

**Why:** the wire format already has one owner — the domain type's serializer (`String()` on write, `FromString` on read). Retyping the names as literals creates a second owner: when the domain gains a new non-terminal status, the adapter's copy silently keeps counting the old set, and nothing — not the compiler, not a test — reports the drift.

**Do not over-apply:** the rule targets retyped **domain vocabulary**. Strings that are not domain vocabulary — table names, topic names, SQL keywords — stay literals in the adapter; promoting them to domain helpers would push infrastructure concerns into the domain (rules 2 and 4).

## Quick self-check before declaring a change complete

1. New interface? → declared in the package that calls it; implementer does not import it.
2. New import crossing a layer? → direction check per rule 2.
3. New infra→infra import? → forbidden (rule 3); move the shared concept to `domain`.
4. New port signature with a transport type (`libkafka.Message`, `*http.Request`, …)? → replace with a domain entity, move conversion into the adapter (rule 5).
5. New exported symbol with no caller under `internal/`? → delete (rule 8); in `pkg/`/`api/` zero internal callers is not a deletion ground — it may be the public contract.
6. `golangci-lint run -c .golangci.yml ./...` and `gofmt -l internal cmd pkg` are clean.
7. New adapter with a one-method wrapper struct around a value (e.g. `TopicRouter{template}`)? → put the method on the value type itself (rule 9).
8. New/changed application service use case taking a bare value while its siblings take a `*Command` struct? → introduce the command struct; command + handler live in one `<use_case>.go` file; a consumer port declares the method with the provider's command type, not a local lookalike (rule 10).
9. New function estimating/counting a quantity produced by an existing operation? → it must call the shared traversal, not a copied loop (rule 11).
10. Forcing two use cases with different traversal policies (node source, per-node start, boundary mode) into one parameterized iterator? → no: unify only paired computations whose results must agree; semantically different loops stay separate (rule 11).
11. SQL/payload literal in an adapter retyping domain enum values or a status set? → the domain exports the set/predicate and the adapter derives the literal from the domain serializer (rule 12).