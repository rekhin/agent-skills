---
name: go-ddd-architecture
description: Enforce layered Go architecture conventions — consumer-defined ports, dependency direction (domain <- application <- infrastructure), CQRS command-based application use cases (command + handler + test per use case file, ports reuse the provider's command type), domain-owned vocabulary (adapters derive enum literals from domain constants, never retype them). Invoke when writing or refactoring code that crosses package boundaries, defining interfaces, creating infrastructure adapters, adding application use cases or commands, writing SQL or payload literals for domain enums, or moving types between packages.
---

# go-ddd-architecture

You are the architecture guardian. Your task is to keep package boundaries, dependency direction, and type placement aligned with the conventions below. Each rule has a "why" that explains the class of mistake it prevents. Examples use placeholders (`<adapter>`, `<pkg>`, `<enum>`) — the rules apply to any Go project; project-specific names never appear here. General code hygiene (dead code, duplicated computation, wrapper structs) lives in the `go-code-quality` skill.

## Rules

### 1. Ports live in the consumer package, not the implementer's

An interface is declared **where it is used**. The implementing package (infrastructure adapter) satisfies it **structurally** and never imports the consuming package.

- `<consumer>.<Port>` is declared in the consuming package; `*<provider>.Adapter` satisfies it without importing `<consumer>`.
- Wiring connects them at composition time (e.g. `wire.Bind(new(<consumer>.<Port>), new(*<provider>.Adapter))`).

**Why:** the moment an adapter imports the consumer, the "layer" is fake — you can no longer reason about "infrastructure does not know about application".

### 2. Dependency direction is strict

`domain` ← `application` ← `infrastructure`. Concretely:

- `domain` imports nothing from the project.
- `application/services` may import `domain` and declare its own ports.
- `infrastructure/*` may import `domain` and third-party libs, but **must not import `application`**.
- A grep gate (substitute the project's own layer package names if the layout differs): `grep -rn "application/" internal/infrastructure/ --include='*.go' | grep -vE "^[0-9]+:[[:space:]]*//"` must return nothing in new code — the filter drops only *whole-line comment* hits (structural-port references in comments are allowed, rule 1); a code line with a trailing comment is never dropped.

**Why:** dependency direction is the only invariant that keeps the layering *checkable*: the moment infrastructure imports application, "infrastructure does not know about the use cases" is no longer a property you can verify — adapters can no longer be built or tested in isolation, and any future refactor that leans on the layering (moving a use case, swapping an adapter) becomes a guess about who knows whom.

### 3. Infrastructure packages do not import each other

`internal/infrastructure/<a>` **must not import** `internal/infrastructure/<b>` (in new code). If two adapters need shared vocabulary, that vocabulary belongs in `domain`, not in one adapter's package:

- Wrong: `<adapterA>` returning `<adapterB>`'s constants just to name a data kind — `<adapterA>` imported `<adapterB>` for a shared concept.
- Right: `domain.<Concept>` (e.g. `domain.DataType`); `<adapterA>` maps its native value → `domain` value, `<adapterB>` maps `domain` value → its wire form (topic, column, message kind).
- A grep gate: `grep -rn "internal/infrastructure/" internal/infrastructure/<pkg>/ --include='*.go' | grep -v _test` must return nothing — a package cannot import itself, so any hit is an import of *another* infrastructure package.

**Why:** an infra→infra import hides that the *domain* is missing a concept, and turns the infrastructure layer into an undirected mesh — you can no longer reason about which adapter is testable in isolation, and two adapters silently share a schema through a package import.

### 4. No application-level (service-method) ports in domain; domain ports are legitimate

The rule is narrow: a *service-method* port — a func/interface describing an operation an application service performs *on* the domain (e.g. `HandleFile func(ctx, path, id, retry) (string, error)`) — does not belong in `domain` just to "look clean". *Domain* ports — repositories, writers, and other business abstractions that the domain declares and infrastructure implements (rules 1, 5) — are legitimate and expected in a hexagonal architecture. The distinction: a service-method port imports the shape of an application use case into the domain; a domain port expresses a requirement the domain itself has.

Domain holds what the business logic actually operates on (values, strategies, aggregates, published data entities). If a service-method port is only referenced by comments, it is dead weight — delete it.

**Why:** the mistake this prevents is an application handler's signature sinking into `domain` "for cleanliness", making the domain depend on the shape of an application service. Reading this rule as "no interfaces in domain at all" is the opposite error — it contradicts rule 1 (consumer-defined ports, which the domain often defines).

### 5. The port's contract is a domain entity, never a transport type

When a port hands data to a transport (publish, send, store), its signature uses **domain entities** describing the payload — never a transport library type (broker message structs, SDK request types, `*http.Request`):

- The port: `<consumer>.Publisher.Publish(ctx, items []domain.<Entity>)` — no routing key, no topic, no serialization, and no redundant parameters that duplicate entity fields.
- The adapter converts **internally**: routing derived per entity, value serialization per the entity's shape, grouping and batching per configuration. Transport types are method-local, not part of any signature.
- A port parameter that merely re-states an entity field is a smell: if every entity carries its own routing/type field, the port takes entities only — grouping and routing are the adapter's job.

**Why:** a port carrying a transport type makes the "adapter" a **wrapper** — the consumer must already know topics, keys, and serialization, so the layering is fake and swapping the transport rewrites every consumer. The contract of a published message is *business data*; the transport frame is an implementation detail. Redundant parameters duplicate state the entity already carries and invite inconsistency.

### 6. Ubiquitous Language: domain names are current language, not legacy aliases

Field and type names in `domain` use the team's *current* ubiquitous language. Legacy names (from external systems or old schemas) may survive in **DTO/serialization tags only** — never as domain field names.

- Wrong: `domain.<Entity>.LegacyID` (an external scheme's alias leaking into the aggregate).
- Right: the current term (e.g. `domain.<Entity>.CurrentID`), with the legacy alias kept at the DTO boundary: a `json:"legacy_name"` tag in the adapter's serialization struct, documented as "DTO name of the current field in the external scheme".
- A grep gate: legacy identifiers must not appear in `internal/domain/` — only in adapter DTOs where they document the external contract.

**Why:** the ubiquitous language is the DDD contract between developers and the domain; a legacy alias in the aggregate silently teaches the wrong name to everyone reading the code, and every new consumer repeats it.

### 7. Value Object behaviour lives on the VO; the aggregate enforces the invariant

If a concept is a Value Object (immutable, identified by value — e.g. a data-type enum), its *own* behaviour stays on it (encoding rules, validation, predicates). The aggregate owns the **invariant**: it applies the VO behaviour in its factory so every assembled aggregate is valid.

- Wrong: encoding of a value by its type living in an adapter helper — the invariant "value is encoded per its type" is enforced wherever the helper happens to be called.
- Right: the behaviour is a method on the VO; the aggregate's factory applies it; callers only assemble and publish.
- Test placement follows ownership: VO behaviour and the aggregate invariant are tested in `domain` (next to the types), not in adapters.

**Why:** behaviour scattered in adapters is behaviour the domain cannot guarantee; the moment a second consumer assembles entities without the helper, the output scheme breaks silently.

### 8. One responsibility per file; co-locate with the consumer

- A port interface lives in the file of the component that consumes it, not in some "misc" file.
- Transport-scheme vocabulary (e.g. a topic/format template type carrying its formatter) belongs to the transport adapter package; the mapping from the business format stays in the business package, and the *concept itself* lives in `domain` (rule 3).
- If a file ends up holding three unrelated things (ports + template + helpers), split it.
- Verifiable check: for each changed file, list its exported declarations (`grep -nE '^(type|func) [A-Z]' <file>`); a file whose declarations span unrelated concerns — a port interface *and* a transport/format type *and* helper funcs — is a split candidate.

**Why:** a file holding several unrelated concepts has no single owner: when one concept moves or is renamed, the reader (and the refactor) cannot tell from the file name which part it should touch, so changes leak into the wrong place and "misc" files accumulate the next violation.

### 9. Application use cases are CQRS command handlers: command struct, own file, shared with the port

Every application-layer service method that expresses a use case is a command handler: its input is a named command struct (`<UseCase>Command`), never bare values — even a single value:

- Wrong: `<Service>.Get(ctx, path domain.<Value>)` — a bare domain value as the use-case input — beside a sibling `Create(ctx, cmd CreateCommand)`; two conventions in one service.
- Right: `<Service>.Get(ctx, cmd GetCommand)` with `GetCommand{Path}`.

Three consequences follow from the command being the use case's public contract:

- **One use case = one file.** The command, the handler, and the test live together in `<use_case>.go` / `<use_case>_test.go`. A command declared in `service.go` or a handler appended to a sibling's file breaks the convention (rule 8).
- **A consumer port reuses the provider's command type.** A port that declares such a use-case method takes the command type from the provider package: `<consumer>.<Port>.Do(ctx, cmd <provider>.DoCommand)`. A port-local duplicate command struct breaks structural DI bindings (e.g. `wire.Bind`) — the binding requires identical signatures.
- **The command is the extension point.** The signature reads without opening the implementation, sibling use cases share one input convention, and a new input (an extra path, a flag) is a field, not a port/signature change.

**Why:** a bare value next to a sibling that takes a command silently teaches two use-case conventions in one service and leaves no extension point — the second input would force a port, mock, and caller change. A duplicate command type in the port looks like "clean boundaries" but is worse: two structs that must stay field-for-field equal, and a binding that fails to compile the moment either drifts. Note the trade-off: the consumer port referencing the provider's command type deliberately couples the port to the provider package — a conscious trade-off; the alternative (a handler behind an interface with a port-local DTO) is rejected because two structs that must stay field-for-field equal are worse than the coupling.

Verifiable checks: (a) for each new/changed application service method, compare with siblings — if they take a `*Command` struct and the new one takes a bare value, introduce the command struct; (b) new command? its file is `<use_case>.go` and holds exactly the handler; (c) port declaring a provider use-case method — its signature references the provider's command type, not a locally declared lookalike.

### 10. Domain vocabulary lives in the domain; adapters derive it, never retype it

When infrastructure needs domain enum values — in SQL, JSON payloads, broker keys — it derives them from the domain constants via the canonical wire serializer (e.g. a stringer with `linecomment`), never retyping the names as literals. A domain *set* or *predicate* ("active" items, "finished" statuses) is domain knowledge: it is exported from the domain package, not left implicit in an adapter's query.

- Wrong: e.g. `WHERE status IN ('a', 'b', 'c')` in a SQL repository, or a hardcoded status list in a JSON payload / broker message — the set of "active" statuses had no domain definition at all; it existed only as a transport literal in the adapter.
- Right: the domain exports the set and the predicate (e.g. `Statuses()` returning a fresh slice per call, `Status.IsActive()`); the adapter builds the query by quoting each value's `String()`.

Verifiable checks: (a) no enum-value literals repeated in adapter queries/payloads — grep for the adapter's quoted value lists; (b) each domain enum serialized to storage has exactly one owner of the wire format (the domain serializer); (c) a domain set consumed by an adapter is exported from the domain and returns a copy.

**Why:** the wire format already has one owner — the domain type's serializer (`String()` on write, `FromString` on read). Retyping the names as literals creates a second owner: when the domain gains a new value, the adapter's copy silently keeps the old set, and nothing — not the compiler, not a test — reports the drift.

**Boundary:** the rule targets retyped **domain vocabulary**. Strings that are not domain vocabulary — table names, topic names, SQL keywords — stay literals in the adapter; promoting them to domain helpers would push infrastructure concerns into the domain (rules 2 and 4).

## Quick self-check before declaring a change complete

1. New interface? → declared in the package that calls it; implementer does not import it.
2. New import crossing a layer? → direction check per rule 2.
3. New infra→infra import? → forbidden (rule 3); move the shared concept to `domain`.
4. New port signature with a transport type (broker message, `*http.Request`, …)? → replace with a domain entity, move conversion into the adapter (rule 5).
5. Legacy identifier in `internal/domain/`? → move to an adapter DTO tag (rule 6).
6. New VO behaviour or invariant enforced outside `domain`? → move to the VO/aggregate factory (rule 7).
7. New/changed application service use case taking a bare value while its siblings take a `*Command` struct? → introduce the command struct; command + handler live in one `<use_case>.go` file; a consumer port declares the method with the provider's command type, not a local lookalike (rule 9).
8. SQL/payload literal in an adapter retyping domain enum values or a status set? → the domain exports the set/predicate and the adapter derives the literal from the domain serializer (rule 10).
9. General hygiene (dead code, duplicated computation, wrapper structs)? → `go-code-quality` skill.
10. `golangci-lint run ./...` and `gofmt -l .` are clean.