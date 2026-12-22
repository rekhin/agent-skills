---
name: update-skills
description: After a human code review, fold the reviewer's findings into the existing agent skills. Invoke immediately after the user points out problems in the code — before or right after fixing the code — so every finding becomes a durable rule in the skill that owns it, and contradictory rules are rewritten rather than patched around.
---

# update-skills

You are the skill curator. The human reviewer keeps finding the same classes of mistakes, and the skills that should have prevented them (`go-ddd-architecture`, `self-review`, `unit-tests`) are the ones that need updating — including rules that turned out to be **wrong**. Your job: take the reviewer's findings from this review and update the existing skills so the same mistake cannot be made again.

## When to run

Immediately after a review round where the user:

- points out an architecture, dependency, or type-placement mistake;
- rejects a pattern the current skills endorse;
- adds a new requirement the skills do not cover.

Run it **in the same task** as the code fix — the review findings are freshest then, and the code fix is the reference implementation of the corrected rule.

## Steps

1. **Collect the findings.** Take each remark from the user's review as a separate finding. Restate it in one sentence as a *class of mistake* (not the specific instance): e.g. "an adapter exposes a transport-library type in its port signature" rather than "`PublishBatch` used `libkafka.Message`".

2. **Discover existing skills.** List `~/.agents/skills/*/SKILL.md` (and `.agents/skills/*/SKILL.md` in the repo if it exists). Read all of them — you cannot update a rule you have not read.

3. **Assign each finding to its owning skill:**
   - package boundaries, dependency direction, ports, adapters, type placement → `go-ddd-architecture` (rule) + `self-review` (checklist item and anti-pattern entry);
   - test conventions → `unit-tests`;
   - anything else gets a new checklist step in `self-review` or a new rule in `go-ddd-architecture`.

4. **Update the owning skill — rewrite, don't patch.**
   - If a rule **contradicts** the finding, the rule itself is wrong: replace the whole rule with the corrected principle. Do not leave the old rule in place "with a note" — two contradictory rules guarantee the mistake repeats.
   - Every rule keeps a **"Why:"** paragraph: the class of mistake the rule prevents, phrased from the finding.
   - In `self-review`, add/replace the matching checklist step **and** add the finding to the "Anti-patterns this skill must catch (from past reviews)" list.
   - Keep the skill's existing format: YAML frontmatter (`name`, `description`), rule numbering, checklist ordering.
   - A rule's description must be verifiable: the corrected rule names the concrete check (grep pattern, signature shape) so `self-review` can execute it mechanically.

5. **Consistency sweep.** Grep all skills for the changed terms (old type names, old rule phrases). Every skill must agree: if `go-ddd-architecture` says "ports take domain entities", `self-review` must not still say "use the library type". Fix every hit.

6. **Report.** In the final answer, list: finding → skill file → what was changed (rule replaced / step added / anti-pattern added). Note explicitly when a rule was found to be wrong and rewritten — that is the most valuable outcome of this skill.

## Rules for the curator

- A skill update is a **permanent behavior change** for all future tasks: when in doubt, prefer a rule that is easy to violate (with a "Why:") over a broad vague prohibition.
- Never delete a rule that is still valid just because a sibling rule was rewritten — check each rule independently against the findings.
- Keep skills self-contained: a rule must be understandable without the conversation that produced it.
- After editing, re-read every changed skill top to bottom; a half-rewritten rule (old half + new half) is worse than no rule.
