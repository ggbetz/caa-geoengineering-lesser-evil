---
title: Lessons Learned Documentation
owner: project-manager
---

## Lessons

- 2026-11-27 · project-manager · Mirroring annotated claim-to-claim relations as declared `+>` relations in reconstructions to silence edge-missing warnings can violate the entailment standard ([S] +> [T] only if S makes T true) — the screen and alignment-validate caught it (M-1). Therefore, from now on: when an annotated claim-to-claim relation's entailment runs through a bridge premise, mirror it as a premise-usage edge into the argument's gist node and accept the edge-missing warning (documented convention), never declare a relation the statements don't bear.
<!--
One short entry per lesson, newest first. Record only insights that
generalize beyond a single task: mistake patterns, convention gaps,
validator blind spots. Format: date, one-line lesson, one-line
consequence ("therefore, from now on ...").
-->

- 2026-11-27 · project-manager · After an aborted subagent run (completed without a text response), do not just send "Deliver your final report now" — if the report suggests the work was never done (e.g. "I had only just loaded the skill"), the session ended mid-work; re-send the full task context instead. Therefore, from now on: first ask for the report; if it reveals unfinished work, re-engage with the complete task description.

## Tooling and method feedback

- 2026-11-27 · multiple roles (mapper, annotator, review-lead) · costly
  - situation: the `read` tool intermittently ignores the `offset` parameter (returns lines 1–N regardless), forcing repeated retries and full-file reads.
  - workaround: re-issue the call (often unbatched), or fall back to `just file-grep` to locate ranges.
  - suggestion: investigate the read tool's offset handling; make offset+limit honoring deterministic.
- 2026-11-27 · multiple roles (reconstructor, review-lead) · nice-to-have
  - situation: `just file-grep` truncates long lines ("…") and has no context flag, so verifying a candidate relation needs one `read` per passage.
  - workaround: `reconstruction-inspect` / targeted reads.
  - suggestion: add a `--context N` and/or no-truncate option to `file-grep`.
- 2026-11-27 · governance-steward · nice-to-have
  - situation: `just rfc-new` permission-refused for the governance-steward role; `method/templates/` not in its file-grep allowlist.
  - workaround: RFC modeled on the existing RFC 0001.
  - suggestion: grant governance-steward `rfc-new` (or add `method/templates/` to its grep allowlist).
- (mapper) `read-annotation` skill file permission-denied for mapper role; worked from YAML directly. Generalizes: verify role skill grants vs manifest.
- (mapper) `argdown-core.md`/docs omit that consecutive statement-with-relations blocks in a map section need a blank line between them; `map-lint` fails with misleading "Expecting Dedent" otherwise.
- (reconstructor) Inline `annotation_ids` syntax in argument files is fragile/undocumented: `{annotation_ids: X}` passed lint/validate but silently created phantom claims with 31 bogus references, only surfaced by `alignment-validate`. Docs should state the legal inline form and whether argument-file claim nodes may carry annotation_ids.
- (reconstructor) Subagent sessions end on the first message without a tool call; caller must send follow-ups to continue.
- (mapper) Edit tool once reported success without applying (oldString mismatch); grep-based verification after edits catches this.

- 2026-11-27 · mapper · nice-to-have
  - situation: a delegation asked to mirror "how the other unexpressed premises are represented as claim nodes" in map.argdown, but no such pattern existed (unexpressed premises are not mapped at all).
  - workaround: quick file-grep to establish the actual convention before editing.
  - suggestion: document artifact conventions in one place (e.g. a header note in map.argdown: "unexpressed premises are not mapped as claim nodes").
- 2026-11-27 · reconstructor · nice-to-have
  - situation: assignment described a map edge as "currently relations-unchecked" when in fact no such edge existed in map.argdown (only a comment block), forcing direction guessing; also alignment-validate's error message for a reverse-duplicate edge inverts source/target relative to how the file is written.
  - workaround: verified actual edge state by reading map.argdown before reconstructing.
  - suggestion: assignments should state actual edge state; validator messages could quote edges as written.
- 2026-11-27 · reconstructor · nice-to-have
  - situation: formalize-smtlib lacks a note that a conditional main conclusion makes premises about the situation arising globally redundant under the global-relevance check, costing several design iterations.
  - workaround: modeled the deontic step as a dyadic, situation-indexed ought instead.
  - suggestion: add that note to the formalize-smtlib skill.

<!--
Feature requests for the boilerplate (toolkit, recipes, skills, guidelines,
agent permissions), collected from the agents' "Tooling feedback" reports
(invariants §3) and harvested by the boilerplate maintainer after a run.
Not for this project's spec or constraints (those go to the
governance-steward). One entry per issue, newest first; merge duplicates.
Format:
- date · reporting role · impact (blocking | costly | nice-to-have)
  - situation: what blocked or was cumbersome (recipe/skill, case, error id)
  - workaround: what was done instead, or "none"
  - suggestion: the improvement that would have helped
-->
