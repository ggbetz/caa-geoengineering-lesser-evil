---
title: Lessons Learned Documentation
owner: project-manager
---

## Lessons

- 2026-11-28 · Alignment warnings can be "accepted residuals" if each one maps to a deliberate artifact-level decision · therefore record the acceptance rationale in the plan at first appearance and re-verify it at every re-review instead of chasing zero-warning state.
- 2026-11-28 · A reconstruction split or merge leaves annotation labels pointing at the old node · therefore plan an annotator micro-task (label + relation retarget) for every restructuring in the same cycle, before validation.
- 2026-11-28 · Map edges must mirror annotated relations, but relations can be realized through chains (serial argument splits, bridges) · therefore when an annotated claim-to-claim support is not entailed, route a bridge argument rather than an edge or a false declaration.

## Tooling and method feedback

- 2026-11-28 · project-manager · nice-to-have
  - situation: `just annotation-lint` fails project-wide while any corpus file lacks an annotation file, so a partial-coverage milestone cannot show a clean lint run (reported by annotator).
  - workaround: none — accept the red lint until coverage completes.
  - suggestion: per-file or "expected missing" mode for annotation-lint.
- 2026-11-28 · project-manager · costly
  - situation: the mapper role is not granted the `read-annotation` skill though delegations reference it; `work/tmp/` is not writable for reconstructor/mapper despite AGENTS.md's conditional allowance (reported by mapper and reconstructor).
  - workaround: mapper reads annotation YAML directly; shared-vocabulary briefs carried inside delegation prompts.
  - suggestion: grant `read-annotation` to mapper and a scratch exemption to content-agent coordinators.
- 2026-11-28 · project-manager · costly
  - situation: no recipe lists isolated nodes or connected components (`map-stats` counts only); `just map-inspect 'Title' --depth 0` is refused.
  - workaround: grep map.argdown to reconstruct the isolated set (review-lead).
  - suggestion: a `just map-isolated` listing and `--depth 0` support for map-inspect.
- 2026-11-28 · reconstructor · costly
  - situation: Argdown argument-file grammar rejects top-level statement definitions after an argument's structure ("Expecting EOF"), though the guidelines show claim definitions below the structure as a grounding device; `implicit_premises` numbers must be premise positions (a conclusion position makes `map-validate` fail with a CUE conflict).
  - workaround: define assumption claims as inline relation targets in the attack files; implicit lists edited to premise-only.
  - suggestion: permit top-level statement definitions in argument files, or document the restriction in `argdown-reconstruction.md`; add an example of an argument-to-argument attack with inline target formula and the per-sentence `declarations:` metadata format.
- 2026-11-28 · mapper · nice-to-have
  - situation: outgoing attack/support edges can only be expressed as incoming edges under the target claim, and adjacent relation blocks need a blank line; inline comments inside an `annotation_ids` block are absorbed into the value.
  - workaround: trial-and-error lint iterations.
  - suggestion: document both syntax rules in `argdown-core.md`/`refine-node-wording`.
- 2026-11-28 · reconstructor · nice-to-have
  - situation: `reconstruction-lint` accepts only one ARG per call (two-file invocation exits 2 with "argument not found").
  - workaround: run per-ARG.
  - suggestion: accept multiple ARG values.
- 2026-11-28 · reviewer/PM · nice-to-have
  - situation: `just map-inspect 'Title'` rejects the bracket form its own error message displays (critic pass).
  - workaround: use the bare title form.
  - suggestion: accept both forms consistently.
- 2026-11-28 · annotator · nice-to-have
  - situation: `validate-alignment`'s `edge-missing` lookup is purely label-based, so an argument split leaves stale labels pointing at the old node with only a warning as signal.
  - workaround: routing note in delegations.
  - suggestion: a hint in `validate-alignment` docs describing the label-change routing after splits.

<!--
One short entry per lesson, newest first. Record only insights that
generalize beyond a single task: mistake patterns, convention gaps,
validator blind spots. Format: date, one-line lesson, one-line
consequence ("therefore, from now on ...").
-->

## Tooling and method feedback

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
