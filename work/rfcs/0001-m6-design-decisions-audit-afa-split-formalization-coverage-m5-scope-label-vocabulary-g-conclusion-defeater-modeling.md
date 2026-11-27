---
title: "RFC 0001: M6 design-decisions audit: AFA split, formalization coverage, M5 scope, label vocabulary, G-conclusion defeater modeling"
status: accepted
owner: governance-steward
---

# Context

`work/spec.md` (Documentation, l. 130–137) says major — and only major — design decisions and refactoring steps shall be explicitly documented in RFCs. Until M6, `work/rfcs/` was empty while the project made several consequential decisions during M2–M5 (recorded only in `work/plan.md`). The M6 reconstructor audit flagged this documentation gap. This RFC documents the retroactive audit of the five candidate decisions: it records, per decision, whether it qualifies as major (documented here) or minor (left as-is, documented in `work/plan.md`).

This is a **clarifying** change (invariants §4): it records decisions already taken and implemented; it changes no goals, targets, or standards, and no artifact content.

# Proposal

Record the five decisions as follows (all were already implemented before this RFC; statuses record the audit judgment):

1. **AFA split into dilemma + preparation parts (M3).** Major — path-dependent structural decision affecting map and reconstruction layout. Splitting `arm-the-future-argument.argdown` into `arm-the-future-dilemma.argdown` (AFA1–AFA6 + forced-choice principle → AFA7) and `arm-the-future-preparation.argdown` (AFA7 + AFA8 + principles + ought-need bridge → AFA9), with one gist per part in the map, follows the guidelines' split-at-intermediate-conclusion prescription. **Accepted.**
2. **Formalization approach (M4).** Major — interprets the spec's `formalize: selected` front-matter setting as: the two AFA parts are fully formalized (SMTLIB, classical logic, Z3-valid, no redundant premises), all other reconstructed arguments remain coarse-scale per spec Scale/Exactness requirements. **Accepted** (this is the operative reading of the spec, not a spec change).
3. **M5 coverage/scope decisions.** Major — initial identification of coverage scope, a spec-Documentation example of RFC-worthy decisions. Keith history 51–255 and 4.3 sequestration are context-only; Gardiner V/VI included at minimal scope (justified by corpus l. 155: V/VI worries strengthen the conclusion); 30 relations-unchecked edges involving unreconstructed gists accepted. **Accepted.**
4. **Label vocabulary.** Major — introduces a project-wide convention with path dependencies. Canonical: `G-*`/`K-*` claim labels and angle-bracket gist titles (`<...>`) are the canonical node titles; reconstruction argument titles may differ from map claim nodes to avoid title collisions (e.g. `<The opacity problem>` gist vs `[Opacity obstacle]` claim node), consistent with the guideline that an argument and a claim never share a title. **Accepted.**
5. **G-conclusion modeled as defeater of AFA decisiveness, not exclusion of research-now (M-4, M5 consolidation).** Major — a choice of interpretation of a central argument among plausible alternatives (premise-attack/exclusion vs undercut/defeater). The M5 consolidation recast the G-conclusion attack as a defeater of AFA decisiveness (`<_`-style) rather than an exclusion of the research-now conclusion. **Accepted.**

Decisions judged **minor** and left to `work/plan.md` / commit messages: intra-AFA claim-chain annotations kept (textually accurate), unexpressed premises not mapped as claim nodes, `<Moral schizophrenia>` gist rewording, `[K-caution]` isolation, and the direction reversals of hubris/symptom-treatment and marring edges (corpus-verified corrections, not interpretive choices).

No spec change is required: the Documentation section already mandates exactly this. The RFC is the missing documentation itself.

# Method basis

- **Follows** `method/guidelines/argdown-reconstruction.md:178-206` ([RECON-GROUNDING-RELATIONS] "Split"): split at an intermediate conclusion; the intermediate conclusion becomes the final conclusion of part 1 and a premise of part 2, with a support edge between the parts — matches decision 1.
- **Follows** `method/guidelines/argdown-mapping.md:12-15` ([MAP-ONE-ARGUMENT-PER-NODE]): one argument node with its own gist per argument part — matches decision 1's map representation.
- **Follows** `method/guidelines/argdown-core.md:221-233` ([CORE-OBJECT-LEVEL]): criticism is recast on the object level as premise attack or undercut (defeater of decisiveness); bare verdicts are not nodes — matches decision 5's defeater modeling.
- **Follows** `method/guidelines/argdown-core.md:107,116` and `method/guidelines/annotation.md:104-124` (§5.2–5.3): arguments are `<Label>` nodes, claims `[Label]` truth-apt sentences; an argument and a claim never share a title; identity is expressed via shared labels — matches decision 4.
- **Silent**: research-assistant asked "Do the guidelines provide for several argument parts of a split argument sharing one annotation ID?" No guidance found; guidelines route identity through shared labels. The project accordingly keeps one annotation ID per map node (A-arm-the-future id on both parts is an annotation-label pairing, not a shared-ID convention to extend).

# Implications

- `work/spec.md`: no change (Documentation section already satisfied by this RFC).
- `work/plan.md`: no change required; decisions remain recorded there in parallel.
- CUE constraints: no change needed; all five decisions are already consistent with `just map-validate` / `just alignment-validate` as green at M5/M6.
- Artifacts: none modified; the RFC documents implemented state.
- Front matter `approve_breaking_changes: false` (spec l. 7): any future *breaking* spec change (goals, targets, standards) cannot be approved by the governance-steward alone and requires the principal's explicit approval. All decisions audited here are clarifying/retrospective and need no such approval.
- Dangling reference noted: spec front matter l. 8 cites "RFC 0012" for screening, but `work/rfcs/` contained no files before this RFC. Flagged to the project-manager for verification (possible template artifact); no spec edit made in this invocation.

# Decision

**Accepted** (governance-steward, M6 audit, 2026-11-27). All five decisions documented as major and accepted; the listed minor decisions remain undocumented per spec l. 137. A follow-up RFC is required only if the review-lead's M7 evaluation challenges the coarse-scale formalization of non-AFA arguments or the G-conclusion defeater modeling.
