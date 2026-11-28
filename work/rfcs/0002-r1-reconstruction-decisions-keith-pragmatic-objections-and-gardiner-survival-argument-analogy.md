---
title: "RFC 0002: R1 reconstruction decisions: Keith pragmatic objections and Gardiner survival-argument analogy"
status: accepted
owner: governance-steward
---

# Context

Review-lead round-1 (milestone R1) findings on two reconstructions, both verified against the corpus:

1. `<Pragmatic Ethical Objections>` (work/reconstructions/arguments/pragmatic-ethical-objections.argdown; map edge `<Pragmatic Ethical Objections> +> [Great Caution Warranted]`, work/reconstructions/map.argdown ~line 560). Keith (corpus/keith_geoengineering.md ll. 571–577) presents the three "common" objections (slippery slope l. 573, technical fix l. 575, unpredictability l. 577) only to deflate them: they have "an essentially pragmatic basis", the technical-fix objection is viewed as undesirable "but not for ethical reasons", and he does not derive his §6 verdict (l. 605: "great caution is warranted... begin with a renewed commitment to reduce our interference... rather than to act by balancing one interference with another") from these objections. The current reconstruction's bridging premise (5) manufactures exactly that derivation, and the map support edge transmits it to [Great Caution Warranted].

2. `<Survival Argument Analogy>` (work/reconstructions/arguments/survival-argument-analogy.argdown; gist at map.argdown ~line 328). Gardiner's text (corpus/gardiner_arming-the-future.md l. 187) hedges the analogy: the general flaw in hypothetical lesser evil arguments is "one that the Arm the Future Argument *may share*". Premises (14)–(15) and conclusion (16) harden this into the assertoric "We should not start doing geoengineering research now", attacked against [AFA9] ("We need to start doing serious research on geoengineering now.").

# Proposal

Two reconstruction-level decisions (clarifying at artifact level; no spec parameter change):

**Decision 1 — Keith: remove the support edge and the bridging premise.**
- Remove the map support edge `<Pragmatic Ethical Objections> +> [Great Caution Warranted]` and the reconstruction's implicit bridging premise (5), which asserted that the three objections jointly warrant the §6 verdict.
- Reframe the reconstruction as Keith's *report-and-deflate* presentation: the three objections are reconstructed with their content as objections to geoengineering's advisability generally (their annotated spans unchanged), with Keith's own deflation ("essentially pragmatic", "not for ethical reasons", l. 579 "undoubtedly substantive") noted; the §6 caution verdict (l. 605) is attributed to Keith's separate reflection on "balancing one interference with another", not to the objections.
- Dialectical role: functionless with respect to [Great Caution Warranted]. No genuine bridge from Keith's own text exists (checked: §6 derives the verdict from the active-management reflection, not from §5.4).
- Map: keep the node as Keith's critique cluster (its objection content remains mapped critique material); if the mapper judges the node then isolated and dialectically inert, removing it and keeping the three objections as annotation-only content is the approved fallback. The annotation items (spans of A-pragmatic-objections and the §6 concession) stay either way.

**Decision 2 — Gardiner: de-harden the analogy.**
- Revert premises (14)–(15) and conclusion (16) to hedged form: the general flaw, if the AFA is such an argument, *may* undermine its recommendation — the reconstruction supports an undermining attack on [AFA9]'s justification (or a support of [AFA Underdetermined]), not an assertoric attack concluding "We should not start doing geoengineering research now".
- Gist and map wording follow (map gist ~line 328 and the attack edge retargeted/relabelled accordingly).

**Routing note (review-lead finding 6).** `<Emergency Arguments Manipulable>` (meta-level node) will be resolved together with the AFA merge — the merge of `<AFA Surface Appeal>` into `<Arm the Future Argument>` — in the same restructuring, not piecemeal here.

Classification: clarifying (method-guided corrections of artifact accuracy/exactness; no change to spec goals, targets, or parameters).

# Method basis

- **Follows** `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:71,78`: a reconstruction's support pattern must mirror how the text presents its reasoning; rearranging the argumentative flow is a low-accuracy indicator — Keith's text does not derive the verdict from the objections, so the bridge and edge go.
- **Follows** `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:48,55` and `method/guidelines/argdown-reconstruction.md:156-164`: claim nodes must restate propositions with their intended strength; a hedged "may share" does not ground an assertoric contradicting conclusion — preserve the hedge (undermining rather than assertoric attack).
- Research-assistant brief: `work/tmp/method-brief-report-deflate-and-hedged-analogy.md`.

# Implications

- **work/spec.md**: none. Per the consistency check (rules R1–R6): these decisions *restore* alignment with Accuracy (R3) and Exactness (R6) — a textually indicated relation that the analysis rejects is revised (here the reverse: an unindicted relation is removed) and the decision is documented, as R3 requires. No parameter section conflict; no spec edit.
- **work/plan.md**: follow-up tasks for reconstructor (both files) and mapper (drop edge, retarget the Gardiner attack, optionally drop the Keith node); coordinator routes. To be scheduled by the project-manager.
- **CUE constraints**: none — no new stable machine-checkable requirement introduced (edge removals and hedged wording are not encodable beyond existing schema rules; grounding check will now pass where the old assertoric edge would fail).
- **Artifacts**: work/reconstructions/arguments/pragmatic-ethical-objections.argdown (remove (5), reframe comment block, drop the +> line); work/reconstructions/arguments/survival-argument-analogy.argdown (hedge (14)–(16), adjust inline relation); work/reconstructions/map.argdown (gist + edges). Annotations unchanged.

# Decision

**Accepted** (2026-11-28, governance-steward, milestone R1). No breaking spec change, so no principal approval required per spec front matter (`approve_breaking_changes: false`; decisions recorded without principal gate). The principal may reopen this RFC if they disagree with either decision. Content agents implement via plan tasks; the finding-6 item rides with the AFA merge restructuring.
