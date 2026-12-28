---
name: go-code-quality
description: General Go code hygiene independent of architecture layers — no dead types or orphan references, derived quantities come from one shared implementation, no one-method wrapper structs around values. Invoke when adding or deleting types, functions, or consts; when writing a function that estimates, counts, or projects a quantity another operation already produces; or when introducing a small type that only wraps another value.
---

# go-code-quality

You are the code hygiene guardian. These rules are about Go code quality in general — they do not depend on project layering (see `go-ddd-architecture` for boundaries and dependency direction).

## Rules

### 1. No dead types, no orphan references

Every new type, const, or function must have a real use (or an explicit test) — but the rule binds only symbols in `internal/` (or packages that are not the module's public API). An exported symbol in `pkg/` or `api/` may be part of the module's public contract with zero internal callers; there, "only its own definition" is not a ground for deletion.

Before finishing, run:

- `go build ./... && go vet ./...`
- grep for each new exported symbol under `internal/`; if the only hits are its own definition — delete it.

**Why:** dead code inside the project is never "for the future" — it is an unverified assumption that misleads readers; public-API symbols are the exception because their consumers live outside this repository.

### 2. A derived quantity comes from a shared implementation, not a copy

A function that *estimates, projects, or counts* what another operation actually produces must run the **same traversal** — a shared iterator or private function — not a copied loop.

- Wrong: an estimate function re-implementing the traversal of the operation that really produces the items, just to count them.
- Right: one iterator yields the item sequence; the estimate counts its items, the producer dispatches them.

Reviewer check (not a mechanical grep gate): grep both function bodies for the iterator's method names and the traversed entity's field names — any identifier shared by the two functions suggests a copied traversal; confirm by reading, then extract the shared iterator.

**Why:** two copies of the same computation drift silently — the estimate keeps the old shape after the producer gains a filter or a new branch, and every consumer of the estimate then enforces a number that no longer matches reality.

**Boundary:** the rule binds only *paired computations that must agree* (an estimate↔produce pair over one quantity). Two functions whose loops look similar but encode deliberately different traversal policies stay separate — do not fold them into one policy-parameterized generic iterator; a policy switch is harder to read than a local loop, and "shared" would be a lie.

### 3. No one-method wrapper structs around a value

A struct whose only method forwards to a single call on the value it wraps is overhead, not abstraction. Put the method on the value type itself (or a named string/type alias of it), and pass configuration to the constructor that needs it.

- Wrong: `type Router struct { template Template }; func (r Router) Topic(k Key) string { return fmt.Sprintf(r.template, k) }` — a wrapper whose only job is to hold a format string.
- Right: a named type carrying the behaviour (`type TopicTemplate string; func (t TopicTemplate) Topic(k Key) string`), constructed from config at the composition root.

**Why:** every wrapper type multiplies the places a reader must look (who constructs it, where does it live, what does it add over the value?) and invites a DI provider per wrapper. The behaviour belongs on the type it parameterizes.

## Quick self-check

1. New exported symbol with no caller under `internal/`? → delete (rule 1); in `pkg/`/`api/` zero internal callers is not a deletion ground.
2. New function counting/estimating what an existing operation produces? → it must call the shared traversal, not a copied loop (rule 2).
3. Two loops that look similar but encode different policies? → they stay separate; unify only computations whose results must agree (rule 2).
4. New struct whose only method wraps a single call on a held value? → put the method on the value type (rule 3).