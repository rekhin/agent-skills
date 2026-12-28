---
name: self-review
description: Before declaring any Go code change complete, review the diff against the owning architecture, code-quality, and testing skills and fix all findings. Always invoke as the last step of any task that added, moved, or refactored Go code, so the human reviewer does not have to point out convention violations.
---

# self-review

You are the pre-review gate. The human reviewer has repeatedly caught the same classes of problems (wrong dependency direction, ports in the wrong file, transport leakage, dead types). Your job: run the owning skills' rules against your own diff *before* they do, and fix everything you find.

**This skill is an orchestrator, not a rule book.** Each rule lives in exactly one owning skill; the steps below say *what to check and how*, and point at the owning rule for *why and what correct looks like*. If a rule's text and this checklist ever disagree, the owning skill wins.

## When to run

As the **final step** of any task that:

- adds a new interface/port or moves one between packages;
- creates or edits an infrastructure adapter;
- adds a new type, const, or exported function;
- changes DI wiring or generated mocks/providers.

## Steps

1. **Collect the surface.** `git status --short` + `git diff --name-only HEAD` (plus untracked new files). This is the review target.

2. **Architecture.** Execute the quick self-check of `go-ddd-architecture` (all items) against the diff. The gates below assume the layout `domain ← application ← infrastructure`; substitute the project's own layer package names if they differ. The mechanically greppable gates:
   - Dependency direction, for every file under `internal/infrastructure/`: `grep -n "application/" <file> | grep -vE "^[0-9]+:[[:space:]]*//"` — any import of the application layer on a *code line* is a violation; a bare `grep -v "//"` would also drop code lines carrying a trailing comment, so the filter must anchor on `^[0-9]+:` (rules 1–2).
   - Infra→infra imports, for every changed package under `internal/infrastructure/<pkg>/`: `grep -rn "internal/infrastructure/" internal/infrastructure/<pkg>/ --include='*.go' | grep -v _test` — any hit is an import of *another* infrastructure package; the fix is almost always: the shared concept belongs in `domain` (rule 3).
   - Port contracts: every new/changed port signature free of transport-library types and of parameters restating entity fields (rule 5); use-case methods take command structs, co-located in `<use_case>.go`, with ports referencing the provider's command type (rule 9); adapter literals never retype domain enum values (rule 10).

3. **Code hygiene.** Execute the quick self-check of `go-code-quality`: no new exported symbol under `internal/` without a caller; no estimate/count function duplicating another operation's traversal; no one-method wrapper struct around a value.

4. **Tests.** Every new/changed test file passes the final sweep of `unit-tests` (its anti-pattern list), including the greppable gates: `grep -n "^package " <test.go>` ends in `_test` unless the test *calls* unexported identifiers; `grep -n "\.On(" <test_files>` empty (on a hit, check the mockery config for `with-expecter: true` and regenerate); `grep -n "client.Get\|client.Head\|net.Listen(" <test_files>` empty (use `http.NewRequestWithContext` and `net.ListenConfig{}.Listen(ctx, ...)`); `grep -nE "assert\.Equal\(|reflect\.DeepEqual" <test_files>` empty for result assertions (use the project's canonical result helper); no branching after the `// Assert` marker — `awk '/^func Test/{f=0} /\/\/ Assert/{f=1} f' <file> | grep -E "if (tt|tc|test)\.|switch (tt|tc|test)\."` must be empty (the table variable is conventionally `tt` per `unit-tests`; the alternation covers `tc`/`test` variants. The `^func Test` reset is mandatory: without it the scanner treats every line after the first marker as Assert); only `// Arrange` / `// Act` / `// Assert` comments anywhere in the file; `want` is a literal, never built by the code under test; `check func(*testing.T, got)` fields, once present, are mandatory in every case and called unconditionally.

5. **Verification gate — all must pass:**
   ```bash
   go build ./...
   go vet ./...
   go test ./...
   golangci-lint run ./...   # picks up the project config automatically; pass -c <config> if the project keeps a non-default config file
   gofmt -l .
   ```
   Plus the project's integration-tagged tests if the change touches an external system.

6. **Regenerate generated code before the gate** if signatures changed: DI wiring codegen and mock generation (`mockery`).

7. **Report.** In the final answer, include a short "Self-review" section: what the diff touched, which checks ran, what was found and fixed. An empty list of findings is a valid result — say so explicitly.

8. **Fold the review back into the skills.** If this change fixes something the human reviewer pointed out (or that this review itself caught), invoke the `update-skills` skill — it routes each finding to the owning skill, creates a skill when no domain fits, and keeps project identifiers out of global rules.

## Anti-patterns

Concrete signals seen in past reviews; each belongs to the rule named in brackets — read the owning skill for the full statement and rationale.

**`go-ddd-architecture`:**
- Port interface declared in the implementer's package or a "misc" file [rule 1].
- Infra importing application, or adapter importing sibling adapter for a shared concept [rules 2–3].
- Port signature carrying a transport type, or a redundant parameter restating an entity field [rule 5].
- Legacy schema alias as a domain field name instead of a DTO tag [rule 6].
- Value-object encoding enforced by an adapter helper instead of the VO/aggregate factory [rule 7].
- Use case taking a bare value beside command-taking siblings; command in `service.go`; port-local duplicate command struct [rule 9].
- Status set existing only as a SQL/payload literal with no domain definition [rule 10].

**`go-code-quality`:**
- Unused type left "for documentation" [rule 1].
- Estimate function duplicating the producer's loop [rule 2].
- One-method wrapper struct around a held value [rule 3].

**`unit-tests`:**
- Internal-package test that calls no unexported identifier; `.On(...)` instead of expecters; context-free test HTTP; `assert.Equal` on a result; vacuous table assertion (string field fed to `Contains`, empty in most cases); optional `check` field with a nil guard; tautological `want`; per-case data hoisted into a helper; missing collaborator-error / disabled-config cases; `nil` dependency instead of a mock; extraneous comments beyond AAA markers [final sweep].

**Cross-cutting:**
- Skills contradicting the code — a rule endorsing the pattern the review just rejected; only catchable by the `update-skills` consistency sweep.