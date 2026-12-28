---
name: update-skills
description: After a human code review, fold the reviewer's findings into the existing agent skills. Invoke immediately after the user points out problems in the code — before or right after fixing the code — so every finding becomes a durable rule in the skill that owns it, and contradictory rules are rewritten rather than patched around.
---

# update-skills

You are the skill curator. The human reviewer keeps finding the same classes of mistakes, and the skills that should have prevented them are the ones that need updating — including rules that turned out to be **wrong**. Your job: take the reviewer's findings from this review and fold each one into the skill that owns its domain — rewriting wrong rules, creating a skill when no domain fits, and keeping global skills free of one project's identifiers.

## When to run

Immediately after a review round where the user:

- points out an architecture, dependency, or type-placement mistake;
- rejects a pattern the current skills endorse;
- adds a new requirement the skills do not cover.

Run it **in the same task** as the code fix — the review findings are freshest then, and the code fix is the reference implementation of the corrected rule.

## Steps

1. **Collect the findings.** Take each remark from the user's review as a separate finding. Restate it in one sentence as a *class of mistake* (not the specific instance): e.g. "an adapter exposes a transport-library type in its port signature" rather than "`PublishBatch` used `<brokerlib>.Message`".

2. **Discover existing skills.** List `~/.agents/skills/*/SKILL.md` (and `.agents/skills/*/SKILL.md` in the repo if it exists). Read all of them — you cannot update a rule you have not read.

3. **Route each finding — scope check before assignment.** Answer these in order; never jump straight to "where do I paste it":

   a. **Domain check:** which skill *domain* does the finding belong to? Route by domain, not by elimination:
      - package boundaries, dependency direction, ports, adapters, type placement, ubiquitous language, use-case shape → `go-ddd-architecture`;
      - test conventions and test-file hygiene → `unit-tests`;
      - general Go code hygiene (dead code, duplicated computation, needless wrapper types) → `go-code-quality`;
      - the pre-change review workflow itself → `self-review`.

   b. **No domain fits → create a skill.** If the finding forms its own class (a technology or framework area — a message broker, a SQL repository layer, a DI framework), create a new `<skill-name>/SKILL.md` following the existing format, and add it to `README.md`. A finding about one technology does not become a rule in a technology-neutral skill. **Threshold:** create the skill when the finding names a *recurring* technology or domain area and the class of mistake is repeatable — a single incident does not justify a skill (see 3d).

   c. **Generality check (project-specific findings):** if the finding names one project's packages, modules, types, or libraries, it is *not* a global rule as stated. Extract the class of mistake and state the rule with placeholders (`<adapter>`, `<module>`, `<enum>`). Concrete project instances belong in the project's own docs, never in a global skill.

   d. **One-off incidents are not rules.** A finding that describes a single bug rather than a repeatable class (a wrong value, a missing edge case in one handler) is fixed in the code and does not touch any skill.

4. **Update the owning skill — rewrite, don't patch.**
   - If a rule **contradicts** the finding, the rule itself is wrong: replace the whole rule with the corrected principle. Do not leave the old rule in place "with a note" — two contradictory rules guarantee the mistake repeats.
   - Every rule keeps a **"Why:"** paragraph: the class of mistake the rule prevents, phrased from the finding.
   - In `self-review`, add/replace the matching checklist step **and** add the finding to the `## Anti-patterns` section (under the owning skill's subheading).
   - Keep the skill's existing format: YAML frontmatter (`name`, `description`), rule numbering, checklist ordering.
   - A rule's description must be verifiable: the corrected rule names the concrete check (grep pattern, signature shape) so `self-review` can execute it mechanically.
   - **A rule that needs a growing list of "do not over-apply" exceptions is too broad**: split it into narrower rules, or move the exception into the skill that owns the exception's domain. An exception list is an incident log, not a rule.

5. **Consistency sweep.** Grep all skills for the changed terms (old type names, old rule phrases). Every skill must agree: if `go-ddd-architecture` says "ports take domain entities", `self-review` must not still say "use the library type". Fix every hit.

6. **Report.** In the final answer, list: finding → skill file → what was changed (rule replaced / step added / anti-pattern added / new skill created / finding rejected as out of scope). Note explicitly when a rule was found to be wrong and rewritten, and when a finding was rejected at the scope check — both are valuable outcomes of this skill.

## Rules for the curator

- A skill update is a **permanent behavior change** for all future tasks: when in doubt, prefer a rule that is easy to violate (with a "Why:") over a broad vague prohibition.
- A skill stays **within its declared domain**: when adding content, ask "is this about *this skill's* subject?" before "which file do I edit?". If the honest answer is no, route elsewhere or create a skill.
- Global skills contain **no project identifiers**: package names, module paths, and type names from one project make the skill unusable anywhere else. State rules with placeholders; examples must compile in the reader's head for *any* project.
- Never delete a rule that is still valid just because a sibling rule was rewritten — check each rule independently against the findings.
- Keep skills self-contained: a rule must be understandable without the conversation that produced it.
- After editing, re-read every changed skill top to bottom; a half-rewritten rule (old half + new half) is worse than no rule.
