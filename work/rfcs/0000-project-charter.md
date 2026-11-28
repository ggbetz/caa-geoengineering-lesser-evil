---
title: "RFC 0000: Project Charter"
status: living
owner: governance-steward
---

# RFC 0000: Project Charter

This charter records the onboarding decisions behind `work/spec.md`. The
spec itself is authoritative for what the rules *are*; this charter records
*where they came from* and *what was considered*.

The principal's interview answers are recorded here **verbatim** — the
charter is the audit trail of onboarding; there is no other record of the
interview. The onboarding agent's close-out check requires a Section
Decision row per parameter section and a Compiled Sources entry per
source; a decision without a recorded answer fails it.

## Profile

- Chosen profile: constructive (2026-11-28)
- Corpus at onboarding time: 2 files, 1248 lines / 28,237 words:
  - `corpus/gardiner_arming-the-future.md` — Gardiner (2010), ethical critique of the "lesser evil" / "Arming the Future" argument for stratospheric aerosol injection.
  - `corpus/keith_geoengineering.md` — Keith (2000), historical/technical review of geoengineering proposals and their evaluation.
- Principal's aim (initial briefing): "identify and analyse the up to three most important, prominent and plausible arguments in favour of stratospheric geoengineering, and to reconstruct their critical discussion (objections and defences)."

## Section Decisions

| Section | Decision | Principal's answer (verbatim) | Rationale |
|---|---|---|---|
| goals | deviation from profile default (per principal's revision) | "This opens up analysing whatever the agents consider to be key issues. But I really want this to focus on and include only up to 3 arguments for stratospheric geoengineering, plus their controversial discussion. No need to refer to \"key issues\" in general." | Goals now center solely on the up-to-three pro-SAI arguments and their critical discussion (objections and defences); the constructive baseline's generic "key issues" bullets were dropped. |
| rationality-standard | profile default | "Keep (Recommended)" | Deductive validity in classical logic, strictly applied; strengthening encouraged and recorded. |
| documentation | profile default | "Keep (Recommended)" | Constructive decisions in RFCs; minor decisions in commits or undocumented. |
| scope | deviation from profile default (per principal's revision) | "Keep (Recommended)" initially; revised: "I also think that this focus on the three most important arguments is not yet well and fully reflected in the Scope and Scale sections later on." | Scope now tied to the three main arguments and their critical discussion instead of "key issues"; text beyond that debate is annotated with sections only. |
| scale | deviation (addition + revision per principal) | "Coarse annotation spans; fine-scale map/reconstruction for the constructed case; coarse pre-existing debate. PLUS: text outside scope of debate around three main arguments is annotated with sections only" — later revised: "I also think that this focus on the three most important arguments is not yet well and fully reflected in the Scope and Scale sections later on." | Fine-scale map and reconstruction explicitly cover the three main arguments, their critical discussion, and constructed arguments. |
| exactness | profile default | "Keep (Recommended)" | Moderate annotation precision; highly precise map; maximal precision for reconstructions of key arguments. |
| accuracy | profile default | "Keep (Recommended)" | Systematic plausibility over textual fidelity; minimal corpus anchoring; nodes may deviate from source wording. |

## Front-matter Settings

- `profile: constructive`
- `approve_breaking_changes: false` — principal chose "No (default)": breaking spec changes do not wait for approval.
- `screening.enabled: true` — principal chose "Yes (default)"; screens run when a screening model is named in `models.yaml`.
- `formalize: selected` (shipped default, unchanged).

## Compiled Sources

None. The principal named `method/background/critical_thinking/bowell_kemp_ctcg.txt` as a complementing textbook but stated "there's no need to compile it"; it remains a background document only.

## Consistency Check

`check-spec-consistency` run on the compiled sections against the *Alignment Requirements*: no conflicts found (R1–R6 consistent; annotation scope confined to the map's reach with sections beyond it; relation departures carried into annotations; fine-scale map and reconstruction demands coincide on the constructed case).

## Follow-ups for the Plan

Tasks the project-manager shall mirror into `work/plan.md` (checked off
there, not here):

- [ ] After M1 (coarse synopsis exists): stage-two spec checkpoint —
      revisit `scope` and `scale` against the synopsis with the principal
      (governance-steward, RFC route); record changes here and in the spec.
- [ ] Identify the up to three key pro-stratospheric-geoengineering
      arguments from the corpus (principal's aim; RFC for the selection
      decision).
