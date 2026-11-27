---
title: "RFC 0002: Map connectivity deviation — grounded-edges-only law leaves 8 components; M7 bridging candidates"
status: accepted
owner: governance-steward
---

# Context

`work/spec.md` (Goal, l. ~104) requires "a single, connected argument map". The actual map, `work/reconstructions/map.argdown`, has **8 connected components and 6 isolated nodes** (`just map-stats`, M6). The M6 connectivity review (mapper, per project law) checked every isolated node for a groundable edge — an annotated relation, or a relation declared in a reconstruction — and found **none**; per the project law that only edges a reconstruction or annotation can back up may be drawn (cf. the A-survival-critique precedent), no bridge edges may be invented.

The review-lead's M6 report recommends **option (a)**: an RFC recording the deviation and naming M7 bridging candidates, rather than rewording the spec goal. This RFC records that decision, made by the project-manager.

This is a **clarifying** change (invariants §4): the goal stays as written; the RFC documents the current, lawful deviation from it and the path to closing it. No goal, target, or standard is changed, and no artifact content is modified.

# The deviation

The spec goal's connectivity ideal is not currently met: 8 components, 6 isolated nodes.

**Cause.** The project's grounded-edges-only law (every map edge must be grounded in an annotated relation or a declared reconstruction relation; cf. [MAP-EDGES-GROUNDABLE], `method/guidelines/argdown-mapping.md`) forbids drawing relations the corpus material does not back. Cross-corpus tensions and convergences between Gardiner and Keith live in the synopsis prose, not in annotated relations or declared reconstruction relations, so no lawful bridge edge exists yet. Fabricating bridge edges would violate the grounding law and count as low accuracy under Framework of Reference D.2 (edges "introduced where the corpus provides no plausible basis").

**The 6 isolated nodes and why each stands isolated** (per-node candidate comments in `work/reconstructions/map.argdown`):

1. **[G-lesser-evil-idea]** — g:89 presents the lesser-evil idea as the basis of "one promising approach" (the AFA); a support edge into the AFA family (`<Arm the Future dilemma argument>` / [AFA7 choose geoengineering]) is plausible but *motivational, not entailment*; needs an annotated relation or a reconstruction declaring it (map.argdown:124–128).
2. **[K-albedo-feasibility]** — the modeling-feasibility claim (k:4.2.1, "skeptical… must be reexamined") has no annotated relation and no reconstruction; no entailment to a mapped node located (map.argdown:136–138).
3. **[Stronger arguments needed]** — g:81 ends "this is where lesser evil arguments enter the discussion": a relevance bridge into `<Lesser-evil appeal>`; *transitional, not entailment*; needs an annotated relation (map.argdown:205–207).
4. **[Lesser-evil obstacles preview]** — g:155 announces "more general worries about lesser evil arguments which strengthen this conclusion". A direct support edge into [G-conclusion] was drawn for the M6 annotation update, then removed: the annotator deleted the corresponding relation — the strengthening is *mediated* by the obstacle arguments (opacity, denial, unthinkable), which carry their own support edges into [G-conclusion]; a direct edge double-counted and is ungroundable. No candidate edge remains (map.argdown:215–222).
5. **[Geoengineering marring scope]** — a scope qualification on the marring line (g:207); it asserts no entailment to or from a mapped node; the annotations declare no relation (map.argdown:251–253).
6. **[K-caution]** — no annotated relation; the suggested K-qualitative-risk route is not declared (C-qualitative-risk supports C-testability only). Keith's caution *converges* with Gardiner's underdetermination verdict (synopsis item 5), but convergence of verdicts is not entailment, so no support edge is sketched (map.argdown:771–777).

# M7 bridging candidates

Bridging is scheduled for M7, by *reconstructing arguments* whose declared relations can then ground the edges (per [MAP-RELATIONS-VIA-CLAIMS], `method/guidelines/argdown-mapping.md`), not by drawing ungrounded edges:

1. **A reconstructed K-caution convergence argument**: reconstruct the convergence of Keith's caution with Gardiner's underdetermination verdict as an explicit argument; its declared relations would ground an edge from [K-caution] into the Gardiner verdict cluster.
2. **The g:81/g:89 lesser-evil-sketch bridge**: map the five annotated Gardiner I–II spans in M7 (plan m-7: A-lesser-evil-sketch, A-conclusions-preview, A-crutzen-inertia, A-perfect-moral-storm, C-guiding-question — currently unmapped); the resulting reconstruction of the lesser-evil sketch can declare the relations that ground the [G-lesser-evil-idea] → AFA-family edge (g:89) and the [Stronger arguments needed] → `<Lesser-evil appeal>` relevance bridge (g:81).
3. **A K-12-vs-G-3 tension argument**: reconstruct the tension between Keith's claim that substantial mitigation-driven progress is unlikely (K-12 cluster) and Gardiner's AFA3 ("little reason to think that substantial progress… will be made in the near future" — actually a *convergence*; the tension candidate is Keith's opposition to framing research as a last resort against Gardiner's nightmare-choice framing); once reconstructed, its declared attack/support relations ground an edge between the Keith and AFA components.

Each candidate requires work in M7 (reconstruction or annotation change request) before any edge is drawn; if a candidate fails grounding, the node stands isolated and the deviation is re-documented.

# Explicitly NOT chosen

**Rewording the spec goal** (weakening "a single, connected argument map" to e.g. "as connected as grounding permits") was considered and rejected: the goal functions as an ideal target that drives the M7 bridging work; weakening it now would lower the standard instead of closing the gap. Rewording would also be a breaking change (goal shift, invariants §4), requiring the RFC lifecycle for a weaker outcome. The method is silent on map connectivity as a requirement (no guideline prescribes components or isolated nodes), and Accuracy D.2 counsels dropping rather than forcing edges — so documenting the deviation while keeping the goal is the method-consistent course.

# Method basis

- **Follows** `method/guidelines/argdown-mapping.md:189, 206–208` ([MAP-EDGES-GROUNDABLE]): every edge must later be grounded; where "no faithful reading supports the relation", retarget or drop the edge — never draw an ungrounded bridge. Matches the cause and the no-invented-edges decision.
- **Follows** `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:51, 58` (Accuracy D.2): edges are not to be "introduced where the corpus provides no plausible basis"; fabricated associations are a low-accuracy failure. Matches the rejection of bridge edges.
- **Follows** `method/guidelines/argdown-mapping.md:202–203, 205` ([MAP-RELATIONS-VIA-CLAIMS]): bridge arguments via claim/reconstruction machinery — the pattern the M7 candidates use.
- **Departs from** `work/spec.md` (Goal, l. ~104) "a single, connected argument map": the map currently has 8 components / 6 isolated nodes because the grounding law forbids the missing edges; this RFC documents the deviation instead of changing the goal.
- **Silent**: research-assistant asked "Do the mapping/reconstruction guidelines or the Framework of Reference require map connectedness, and how should deviations from such an ideal be handled?" No guideline mentions connectivity, components, or isolated nodes as a map requirement; the framework flags unconnectedness as a failure only "where clear dialectical relations are present" in the corpus (D.2). Deviations from goals/success criteria are routed through RFCs per `method/guidelines/invariants.md:147–154` — which is what this RFC does.

# Implications

- `work/spec.md`: **no change** (onboarding-immutable here); the goal stands, deviation documented.
- `work/plan.md`: M7 already carries the bridging candidates (plan m-7 and the M6 review item); no new plan tasks required beyond what m-7 lists.
- CUE constraints: no change; no stable, machine-checkable connectivity requirement is introduced (a component-count constraint would contradict this RFC's documentation-only scope and would block lawful intermediate states).
- Artifacts: none modified; the map keeps its candidate comments and "isolated by choice" markers.
- Front matter `approve_breaking_changes` untouched; no breaking change made here. If M7 bridging fails for all candidates, a *breaking* RFC (goal rewording) would then be the honest route.

# M7 outcome (2026-11-27)

After the M7 bridging work, the deviation picture changed. Current state (`just map-stats`): **9 components / 6 isolated nodes**. The stale picture in this RFC's earlier sections (8 components / 6 isolated; [Stronger arguments needed] and [K-caution] listed as isolated) is superseded here.

**Candidate 1 (K-caution convergence) — DONE.** `work/reconstructions/k-caution.argdown` reconstructs `<K-caution convergence>`, which grounds [K-caution] `+>` gist `+>` [G-conclusion] (faithful: k:605, k:595, k:549, g:227). [K-caution] is no longer isolated.

**Candidate 2 (Gardiner I–II spans) — PARTIAL.** All five spans were mapped with symmetric labels and `annotation_ids`; A-perfect-moral-storm → C-guiding-question is annotated (g:43) and mirrored; [Stronger arguments needed] `+>` `<Lesser-evil sketch>` was drawn. **Not grounded:** the RFC-envisaged [G-lesser-evil-idea] → AFA edge was *not* grounded — the sketch was left gist-only, because the sketch's content *is* the AFA statement itself, so a separate edge into the AFA family would duplicate the connection rather than add one. The earlier framing (a distinct lesser-evil-sketch → AFA bridge) overstated the gap.

**Candidate 3 (K-12-vs-G-3 tension) — DECLINED.** k:549 explicitly declines the comparison, and Gardiner g:65/g:137 are compatible with Keith's claims; no tension to reconstruct. Recorded in `work/plan.md` (M7 entry) and now here.

**New connectivity picture (9 components / 6 isolated):**

- [K-caution] joined the main component (candidate 1).
- Two new 2-node components: {Perfect moral storm diagnosis, Guiding question} and {Stronger arguments needed, Lesser-evil sketch}.
- Two new isolated gist nodes: `<Conclusions preview>` and `<Crutzen inertia motivation>` — edgeless by reconstruction choice (A-crutzen-inertia is relationless by design: g:33 is Crutzen's motivation only). **Open simplification question from the M7 review** (trade-off, kept for now): whether these edgeless gists earn their connectivity cost, or should be dropped to reduce isolated-node count. Recorded as a trade-off, not decided here.
- Remaining isolated nodes: [K-albedo-feasibility], [Lesser-evil obstacles preview], [Geoengineering marring scope] (unchanged from the M6 analysis, each with its per-node reason above).

**M-1 outcome (PM decision).** The Keith claim-to-claim fan edges were converted to premise-usage edges into `<K-explicit-debate case>` (option (a): drop the six per-premise `+>` declarations; option (b), a weak-support RFC, rejected as it would weaken the entailment standard). The annotated claim-to-claim relations now surface as **accepted alignment edge-missing warnings**, same convention as the AFA set.

The spec goal remains unreworded; the deviation (9/6) stays documented and lawful under the grounded-edges-only law.

# Decision

**Accepted** (project-manager, per the review-lead's M6 recommendation option (a); documented by governance-steward, 2026-11-27). The deviation is recorded as lawful under the grounded-edges-only law; M7 bridging candidates are named above; the spec goal is not reworded.
