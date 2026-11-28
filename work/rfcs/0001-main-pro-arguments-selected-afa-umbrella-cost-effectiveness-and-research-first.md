---
title: "RFC 0001: Main pro-arguments selected: AFA (umbrella), Cost-Effectiveness and Research First"
status: accepted
owner: governance-steward
---

# Context

`work/spec.md` → *Goals and Rationale* fixes the project goal as the "up to
three most important, prominent and plausible arguments in favour of
stratospheric geoengineering" and their critical discussion; *Scope
Requirements*, *Scale Requirements* and *Accuracy Requirements* all key off
"the three main arguments". Which arguments these are was an open selection
decision, recorded as such in `work/synopsis.md` (M1, "Scope of annotations")
and `work/tmp/survey-m1.md` (§4, open question 4).

Candidates identified in the synopsis and verified in the corpus:

1. **[Arm the Future Argument] (AFA)** — Gardiner §IV.1, l. 91–111 of
   `corpus/gardiner_arming-the-future.md` (nine steps AFA1–AFA9, verified).
2. **[Cost-Effectiveness Argument]** — Gardiner §III.1, l. 53–65; Keith
   §5.1 economics (`corpus/keith_geoengineering.md`, Table 2 l. 375–531).
3. **[Research First Argument]** (Cicerone) — Gardiner §III.2, l. 67–81;
   Keith's moral-hazard discussion §5.3, l. 561–567 attacks its premise.
4. **[Fallback Strategy Argument]** — Keith §5.1, l. 537 (verified); no
   Gardiner-side counterpart.

# Proposal

Select the three main pro-arguments as:

1. **[Arm the Future Argument]** — as the *umbrella* main argument and
   constructed key argument: its conclusion (AFA9: serious geoengineering
   research now) is the debate's target claim, and its lesser-evil core
   (AFA4–AFA7) is the overarching pro-stance.
2. **[Cost-Effectiveness Argument]**
3. **[Research First Argument]**

**The AFA is one of the three, not an umbrella *in addition to* them.** The
spec says "up to three"; reading the umbrella as a fourth node would make
the scope phrase indeterminate and leave the fallback argument competing
for the third slot. Instead: the Cost-Effectiveness and Research First
arguments feed the AFA as *premise-supplying* arguments in the map — the
Cost-Effectiveness Argument supports AFA6 (geoengineering is the less bad
option, being cheap and administratively simple), the Research First
Argument supports AFA8–AFA9 (the choice requires prior research). Keith's
**[Fallback Strategy Argument] is *not* selected as a main argument**; it
serves as building-block material, anchored to Keith l. 537 and l. 549, to
strengthen the lesser-evil premise of the umbrella (its "more confidence in
adopting a moderate response" point) and as background for the
self-fulfilling-prophecy objection. Any strengthening of AFA premises thus
supplied must be recorded per *Normative Rationality Standard*.

Justification of the selection:

- **Prominence.** The AFA is the debate's central pro-argument — Gardiner's
  entire paper is an interrogation of it (central claims, l. 25, 227);
  Keith's pro-considerations (cost, fallback) are the scaffolding the later
  lesser-evil debate takes up. The Cost-Effectiveness and Research First
  arguments are the two rationales Gardiner himself stages as "the main
  argument (pro, as presented)" standing behind the AFA.
- **Plausibility.** Gardiner concedes the AFA surface appeal: it accepts
  the burden of proof, cites preventing catastrophe, and appears to meet
  intergenerational obligations (l. 113). Cost-effectiveness is
  quantitatively grounded in Keith (§5.1). Research First is independently
  plausible and distinct (research ≠ deployment).
- **Coverage in both texts.** Each of the three has material on both the
  pro side and the critical side in *both* documents: Cost-Effectiveness
  (Gardiner §III.1 vs. Keith §5.1 + §5.2/§5.3 caveats), Research First
  (Gardiner §III.2 vs. Keith's moral hazard §5.3), AFA (Gardiner §§IV–VI vs.
  Keith's overall caution, l. 605). The Fallback Strategy Argument is
  Keith-only and lacks a Gardiner-side critical counterpart — a poor fit
  for "their critical discussion (objections and defences)".
- **Suitability for deductive reconstruction.** All three are short,
  premise-explicit chains that meet the spec's deductive standard after
  strengthening (each strengthening recorded). The AFA has a canonical
  nine-step statement; Cost-Effectiveness and Research First are clean
  one-premise suppliers for the umbrella via groundable entailment edges
  (see Method basis), avoiding relevance-only edges
  (`argdown-mapping.md` [MAP-EDGES-GROUNDABLE]).

**Classification: clarifying (selection), not breaking** — it fills the
spec's own placeholder ("the three main arguments (to be selected)",
`work/synopsis.md` l. 169–177 note) without altering goals, targets, or
standards. Consequences for content work: Keith's history (B.3) and
taxonomy (B.4) remain section-only; the selection determines the map's
scope, not its granularity.

Critical discussion mapping: Gardiner's [Which Nightmare],
[Other Options] and [Additional Liabilities] objections, the
refining-the-AFA section (l. 149–155), and the lesser-evil worries
(Opacity, Denial, Unthinkable, Marring Evils) map against the umbrella;
Gardiner's critiques of Cost-Effectiveness (l. 57–65) against argument 2;
his critiques of Research First (l. 73–81) and Keith's moral-hazard point
(l. 561–567) against argument 3. Keith's risk and politics/law caveats
(§5.2–5.3) serve as background objections where they bear on the selected
arguments.

# Method basis

- **Follows** `method/guidelines/argdown-reconstruction.md:149–158`
  ([RECON-GROUNDING-RELATIONS]) and
  `method/guidelines/argdown-mapping.md:173–183`
  ([MAP-RELATIONS-VIA-CLAIMS]): several arguments jointly supporting one
  target are modelled as premise-edges into one umbrella argument (each
  edge grounded: A's final conclusion entails a premise of B) or via a
  shared claim node — the umbrella-AFA structure is compatible with map
  conventions; nesting must stay ≤ 3 levels ([MAP-SHALLOW-NESTING],
  `argdown-mapping.md:85–88`).
- **Follows** `method/profiles/constructive.md:49–50, 63–64`: corpus
  arguments as building-block material (the Fallback Strategy Argument)
  need no standard-form reconstruction; the three selected main arguments
  are the constructed key arguments requiring fine-scale analysis.
- **Silent**: research-assistant asked how the method operationalises
  ranking candidates by importance/prominence/plausibility; no guidance
  found beyond the spec's own criterion (`work/spec.md:108`) — the ranking
  argument is given above from the corpus.
- **Follows** `method/profiles/constructive.md:84–86, 89`: systematic
  accuracy over verbatim fidelity; corpus anchoring via annotation
  cross-references.

# Implications

- `work/spec.md`: no edit required — all parameter sections already key off
  "the three main arguments (see *Goals and Rationale*)"; this RFC supplies
  the referent.
- Consistency check (`check-spec-consistency`, loaded): R1–R6 verdicts all
  *consistent*. R1 scope: argument and claim spans only where the map
  reaches, i.e. the three main arguments and their critical discussion;
  sections elsewhere (Keith B.3, B.4). R2/R3: annotation relations at map
  granularity; map departures from textual indication (e.g. the fallback
  material feeding the AFA) are revised in the annotations too. R4–R6:
  all three constructed key arguments are reconstructed at fine scale;
  gists fit premise–conclusion structure.
- `work/plan.md`: annotation, mapping and reconstruction tasks should
  target the three selected arguments; the umbrella structure means the
  mapper should plan the Cost-Effectiveness → AFA6 and Research First →
  AFA8–AFA9 support edges with groundable bridge arguments.
- CUE constraints: none needed; existing constraints do not encode the
  selection.
- Synopsis/survey: no modification (their open question 4 is answered by
  this RFC; the annotator should treat the Fallback Strategy Argument as
  building-block material).
- The principal may reopen this decision: `approve_breaking_changes` is
  false and the principal has not been consulted in this session; the
  selection is recorded as accepted under the spec's default route
  (*Breaking / goal-shifting spec change*, step 4) and revisable via a
  future RFC if the principal disagrees.

# Decision

**Accepted** (2026-11-28, governance-steward). The three main pro-arguments
are the [Arm the Future Argument] (umbrella), the [Cost-Effectiveness
Argument] and the [Research First Argument]; Keith's [Fallback Strategy
Argument] is building-block material. Recorded without principal approval
per spec default; the principal may reopen the decision at any time.
