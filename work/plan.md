---
title: Dynamic Project Plan
owner: project-manager
---

# How To Use This Plan

This plan defines current and near-term work. It grows iteratively — start with a few tasks, add more as work unfolds.

**Status markers**: `[ ]` planned, `[~]` delegated / in progress, `[x]` completed

**Task format**: One task per line, short verb phrase. Optional tags in parentheses:
- `agent:` project-manager | research-assistant | annotator | mapper | reconstructor | governance-steward | review-lead
- `milestone:` M0–M7, R<n>

**As you work**: Mark progress, adapt dynamically, delete obsolete tasks (keep `[x]` tasks in place until their milestone is reached), reopen completed ones when later work warrants it, add new tasks or milestones, make generic tasks concrete with specific targets (file names, section IDs, page ranges).

# Current Project Phase

*Label:* complete

*Legend:* nascent (initialization) → growing (building toward first viable prototype) → mature (iterating with fallback) → complete (stable)

# Project Milestones

Milestones count as reached only when the named validators are green (definition of done — attach validator output when marking complete).

**Adapting milestones.** Revise milestones freely — reword, split, merge, add, re-sequence, redefine what counts as reaching one. They're your tool for tracking progress toward the spec. Just two limits: never edit `work/spec.md` (if it needs to change, propose an RFC via the governance-steward — `invariants.md §4`); and keep milestones honest — reaching one must mean real progress on actual spec requirements, so that finishing them all means the spec is met. Milestones measure coverage, not freeze points: reaching M3 or M4 may reopen the synopsis, annotations or map, and such revision tasks belong in the plan like any other.

**Restructuring milestones.** An accepted major revision opens one: `R<n> <what changes>`, with the current `just all-stats` and the numbers you expect to drop. While it is open, validate checks may be red; lint stays green. It closes when `just all-validate` is green again and the review-lead confirms the finding is resolved; a consolidation pass follows.

- [x] **M0** Project initialized (corpus normalization checked, working files in place) — `just corpus-lint` green; project charter `work/rfcs/0000-project-charter.md` consulted if present (its absence means the shipped spec defaults are in effect)
- [x] **M1** Corpus surveyed, key issues identified (coarse synopsis) — synopsis drafted, `just synopsis-lint` green; survey in `work/tmp/survey-m1.md`
- [x] **M2** First aligned slice (annotations + argument map) — `just annotation-lint`, `just annotation-validate`, `just map-lint`, `just map-validate`, `just alignment-validate` green (all run green, 2026-11-28)
- [x] **M3** First end-to-end slice (1–3 reconstructions, grounded, no formalization) — M2 validators plus `just reconstruction-lint`, `just reconstruction-validate` green (all green, 2026-11-28)
- [x] **M4** Formalization of key arguments (spec `formalize`, scale and exactness requirements) — `just formalization-lint`, `just formalization-validate` green (all green, 2026-11-28)
- [x] **M5** Baseline CAA coverage for entire corpus — `just all-validate` green: passed (0 errors, 11 warnings): 10 formalization.relation-unknown warnings (quoted undeclared target formulas, Z3 unknown constants) + 2 accepted keith alignment.edge-missing warnings (2026-11-28)
- [ ] **M6** Consolidated CAA with baseline quality — `just all-validate` green; the review-lead's report answers every judgment question of `just all-evaluate` with evidence, at baseline quality (a passing `all-evaluate` covers the checks only); consolidation pass done, and the review finds no Accumulation, Near-duplicates or Comment bulk flaw
- [x] **R1** Restructuring closed — all 4 major + 10 minor findings verified resolved by review-lead round 2; `all-validate`/`all-evaluate`/`all-screen` green; consolidation pass done
- [x] Review-lead re-review: R1 findings resolved; M6 reachable (agent: review-lead; milestone: R1)
- [x] **M6** Consolidated CAA with baseline quality — `just all-validate` green (0 errors, 11 warnings); all 32 judgment questions answered with evidence; no Accumulation, Near-duplicates or Comment-bulk flaw (review-lead round 2, 2026-11-28); consolidation pass done
- [x] M7 close: full RRS assessment by review-lead — verdict: **M7 reached**; all checks green, residuals documented and accepted (agent: review-lead; milestone: M7)
- [x] **M7** CAA fully meeting the RRS in spec.md — as M6, against the full RRS. `just all-validate` green (0 errors, 11 warnings); all RRS requirements assessed met (review-lead final report, 2026-11-28); residuals: 2 permanent keith `edge-missing` warnings (bridge-routed supports, documented)

---

# Current Sprint

<!-- Complete: M0–M7 reached 2026-11-28 -->

- [x] Project complete — all milestones M0–M7 reached; see Milestones section

# Backlog

<!-- Longer-term ideas and milestone-related work -->

- [x] Identify the up to three key pro-stratospheric-geoengineering arguments from the corpus — RFC 0001 accepted: [Arm the Future Argument] (umbrella) + [Cost-Effectiveness Argument] + [Research First Argument]; [Fallback Strategy Argument] = building-block material (agent: governance-steward; milestone: M1)
- Decision (RFC 0001): three main pro-arguments = AFA (umbrella), Cost-Effectiveness, Research First; Keith's Fallback Strategy Argument serves as building-block material, not a main argument.
- [x] After M1 (coarse synopsis exists): stage-two spec checkpoint — verdict: shipped scope/scale defaults fit the corpus, no RFC needed (agent: governance-steward; milestone: M1)
- [x] M7 remaining minors: (2) resolved — decision: the two pending wirings ([AFA9]+>[Research Suffices]/[Research Alone Required]; [Administratively Simple]+>[Unilateral Implementability]) are honestly NOT groundable (entailment fails both directions); document as intentionally unwired (agent: project-manager; milestone: M7)
- [x] M7 remaining minors: (1) conjunctive-premise splits executed (4 §III evil-verdict branches split into own argument files; bundling cases kept with rationale); (3) the two keith bridges reconstructed (`<Simplification Buys Confidence>`, `<Unreviewed Interference Warrants Caution>`); the 2 keith `edge-missing` warnings persist because they are claim-to-claim routed supports — declaring a direct claim relation would be false (bridge case per [RECON-GROUNDING-RELATIONS]); decision: accept as permanent documented residuals (agent: reconstructor, mapper; milestone: M7)
- [ ] Optional (governance-steward): CUE comment marker recognized by `alignment-validate` to suppress `edge-missing` for documented bridge residuals (review-lead suggestion) (agent: governance-steward; milestone: M7)
- [x] Align labels and references between annotations and map for first slice — superseded by the full alignment passes M2–M7 (agent: mapper; milestone: M2)
- [x] Draw only edges a reconstruction can back up — grounding of reconstructed edges verified by `alignment-validate` (agent: mapper; milestone: M3)
- [x] Select 1-3 flagship arguments from map; draft and ground their reconstructions in work/reconstructions/arguments/; no formalization yet — CE + RFA reconstructed, lint/validate green; one grounding error routed: RFA +> [AFA8] ungrounded, fix = split RFA after [AFA8] (agent: reconstructor; milestone: M3)
- [x] Execute the routed split of [Research First Argument] after [AFA8] — serial chain via new `<Research First Argument Now>`; reconstruction lint/validate green (agent: reconstructor, mapper; milestone: M3)
- [x] Annotation-side follow-ups from the RFA split — C-afa9 support removed from A-research-first (chain documented in comment); RFAN left unlinked (constructed node, no guideline provision); all validators green (agent: annotator; milestone: M3)
- [x] Formalize key arguments per spec — CE (FOL subsumption), RFA (contraposition), RFAN (hypothetical syllogism + strengthenings) all formalized; all validators green; flagged for review: premise (8) includes `pm` in the means-end bridge (agent: reconstructor; milestone: M4)
- [x] Reconstruct the [Arm the Future Argument] umbrella — 16-statement serial lesser-evil chain, formalized; [AFA1] does no inferential work (noted); all validators green (agent: reconstructor; milestone: M5)
- [x] Extend annotations to Keith's argumentative sections (5.1 Economics, 5.2 Risk, 5.3 Politics and Law, 5.4 Environmental Ethics, 6 Summary) and add argument/claim items with cross-links to the map — 16 spans annotated, lint/validate green; 14 expected alignment errors routed to the mapper (agent: annotator; milestone: M5)
- [x] Extend map with Keith-side nodes — 13 nodes added, 7 relations mirrored, integration decisions documented; `map-lint`/`map-validate`/`alignment-validate` green (agent: mapper; milestone: M5)
- [x] Reconstruct objection arguments, batch 1: the 4 Cost-Effectiveness critiques and 4 Research First critiques (Gardiner §III) — 8 files, 12 edges grounded, all validators green (agent: reconstructor; milestone: M5)
- [x] Reconstruct objection arguments, batch 2: AFA challenges (Which Nightmare, Self-Fulfilling Prophecy, Other Options, Additional Liabilities, Profound Skepticism, Moral Schizophrenia) — all edges grounded; 2 formula-level warnings from documented mismatches with AFA's unstated assumptions (agent: reconstructor; milestone: M5)
- [x] Make the AFA's unstated research-scope assumptions explicit — assumptions `[Research Suffices]`/`[Research Alone Required]` defined in the objection files, attacks retargeted, cross-linked; `relation-unknown` warnings on those edges cleared (agent: reconstructor, mapper, annotator; milestone: M5)
- [x] Split coarse `<Marring Evils>` map node into 6 argument nodes, distribute annotation_ids, re-label annotation labels — all validators green; 13 relations-unchecked remain (agent: mapper, annotator; milestone: M5)
- [x] Reconstruct Keith-side arguments (batch 4: Fallback Strategy, Moral Hazard, Security and Liability Concerns, Cost Comparison Irrelevant, Pragmatic Ethical Objections) — coarsely reconstructed, no formalization (documented); AFA4 hypothesis edge grounded; 3 map-side grounding errors routed (agent: reconstructor; milestone: M5)
- [x] Fix 3 map-side ungrounded edges + add edge — done: `<Marginal Cost Comparison>` split, bridges `<Simplification Buys Confidence>`/`<Unreviewed Interference Warrants Caution>` wired (verified in artifacts, all validators green) (agent: mapper, reconstructor; milestone: M5)
- [x] Review-lead quality review for M6 — verdict: not yet reachable; 4 major (AFA near-duplicate M1; Pragmatic Ethical attribution M2; Survival Analogy hardening M3; gist mismatches M4) + 10 minor findings + consolidation candidates (agent: review-lead; milestone: M6)
- Decision (R1): M1 accepted (merge surface-appeal node into umbrella); M2 accepted (Keith's pragmatic objections do not support his caution verdict — rework, RFC); M3 accepted (de-harden Survival Analogy to hedged/undermining, RFC); M4 resolved as minor gist rewording. Minor fixes 1–10 and consolidation pass follow R1.
- [x] Draft RFC 0002 (R1) — accepted: pragmatic-objections reframe (no support of caution verdict) + de-hardened Survival Analogy; finding 6 routed into the AFA merge (agent: governance-steward; milestone: R1)
- [x] Execute RFC 0002 — pragmatic reframe (report-and-deflate) and de-hardened Survival Analogy done; reconstruction/formalization validate green; mapper residuals routed (agent: reconstructor; milestone: R1)
- [x] R1 map restructuring — pragmatic edge dropped, Survival Analogy undercut, `<AFA Surface Appeal>` merged into `<Arm the Future Argument>`, `<Emergency Arguments Manipulable>` recast to support [AFA Underdetermined], doubled fallback edge dropped (agent: mapper, annotator; milestone: R1)
- [x] Split `<Arm the Future Argument>` after [AFA7] — serial chain via `<Arm the Future Argument Research>`; all edges retargeted and grounded; annotation chain mirrored; all validators green with only the 2 accepted keith warnings (agent: reconstructor, mapper, annotator; milestone: R1)
- [x] R1 closing: `just all-validate` green (0 errors, 11 warnings) post-restructure (agent: project-manager; milestone: R1)
- [x] Consolidation pass (R1): mapper — comments slimmed (−31 lines), CE/RFA gists reworded to P–C, `<Hubris and Blindness Objection>` renamed, [AFA Not Straightforward] split, only grounded edges wired (AFA9→assumption-claim supports and [Administratively Simple] wiring dropped as ungrounded — unwired nodes documented); map lint/validate green (agent: mapper; milestone: R1)
- [x] Consolidation pass (R1): annotator — A-hubris and C-afa-not-straightforward relabelled; alignment green with only the 2 accepted keith warnings (agent: annotator; milestone: R1)
- [x] Consolidation pass (R1): reconstructor — CCI attack retargeted to [Bridging Cost-Effectiveness]; stale comments removed; all validators green (agent: reconstructor; milestone: R1)
- [x] Consolidation pass (R1): annotator — synopsis staleness fixed (RFC 0001 answers recorded; open questions updated); synopsis lint green (agent: annotator; milestone: R1)
- [x] Review-lead re-review: confirm R1 findings resolved (AFA near-duplicate, pragmatic attribution, survival hardening, comment bulk, accumulation), `just all-validate`/`all-evaluate`/`all-screen` green, remaining judgment questions answered → close R1, reach M6 if clean (agent: review-lead; milestone: R1)

---

**Example of making tasks concrete**: 
- Generic: "Choose first target slice for detailed analysis"
- Concrete: "Choose ch. 2 §2.3–2.5 as first target slice and record in work/synopsis.md"
