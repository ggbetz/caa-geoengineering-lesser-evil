---
title: Reconstruction Requirements Specification (RRS)
subtitle: "Project: Geoengineering as Lesser Evil — Constructive CAA"
owner: governance-steward
profile: constructive
formalize: selected  # selected | all — see "Normative Rationality Standard"
approve_breaking_changes: false  # true: breaking changes wait for principal approval (set by the principal only)
screening: {enabled: true}  # screens run in review via just all-screen (RFC 0012)
---

<!--
This boilerplate is a complete, valid specification (the "systematic"
profile) — the project runs with it as shipped. To tailor it, run the
optional onboarding agent before content work starts: it interviews the
principal (onboard-project skill) and compiles their choices into this
file and the project charter (work/rfcs/0000-project-charter.md; absent
charter = shipped defaults in effect). Once content work exists, spec
changes go through the governance-steward's RFC route instead.
-->

<!-- FRAMEWORK ZONE (onboarding-immutable): from here to the PROJECT
SPECIFICATION heading, this file defines the formal framework — artifact
kinds, file layout, validator wiring. Onboarding and spec revisions must not
weaken it; the validators always rule. -->

# DEFINITIONS


## Resources

*Primary Documents*
- Argumentative texts to be analysed
- Stored in `corpus`

*Background Documents*
- Context for primary documents
- Textbooks on argument analysis 
- Technical documentation
- Stored in `method/background`


## Artifacts

*Annotation Documents*
- Free-form argumentative synopsis of primary texts 
  - File path: `work/synopsis.md`
- Annotation files
  - Mirror the *primary document* files 1:1, with identical base filenames. 
  - Mark sections, arguments and claims of *primary documents* as spans to explicate argumentative structure of texts
  - File paths: `work/annotations/**/*.yml`; renderings (generated): `work/annotated/**/*.xml`
  - Scheme and ID convention: `method/schemas/annotation.cue` (style guide: `method/guidelines/annotation.md`)
  - Reference example: `method/examples/censorship/annotations/`

*Argdown Documents*
- Contain *informal argument maps* and *formal logical reconstructions*
- Follow Argdown syntax rules and conventions
- Single central entrypoint (frontmatter and `@include` lines only; maintained by reconstructor)
  - File path: `work/reconstructions/main.argdown`
- Argument map (claims, argument gists, dialectical structure; owned by mapper)
  - File path: `work/reconstructions/map.argdown`
- Logical reconstructions (owned by reconstructor; default organization: one file per reconstructed argument, see `[FILE-SKELETON]` in `method/guidelines/argdown-core.md` for alternatives)
  - File paths: `work/reconstructions/arguments/*.argdown`
- Reference example: `method/examples/censorship/reconstructions/`

*Informal Argument Map (Argdown Snippet)*
- Part of an *Argdown document*
- Defines claims (`[label]: proposition`) and arguments (`<label>: gist`)
- Describes support (`<+`) and attack (`<-`) relations between claims and arguments
- Represented as nested list in plain text 

*Formal Logical Argument Reconstruction (Argdown Snippet)*
- Part of an *Argdown document*
- Presents the internal inferential structure of an argument in standard form
- Identifies an argument's conclusion, premises, and intermediate conclusions
- Details how the conclusion is inferred from the premises
- May provide logical formalizations

*Comprehensive Argumentative Analysis*
- Collection of *Annotation* and *Argdown* documents
- Contains annotations, argument maps, and logical reconstructions mutually referencing each other
- Represents the state of analysis of the primary corpus

*RFCs*
- Used to plan, discuss, review, refine and document major interpretative decisions or revisions of existing analyses 
- Stored at `work/rfcs`

## Attributes

See [Framework of Reference](method/guidelines/framework_of_reference/)


<!-- PARAMETER ZONE: the sections below hold this project's methodological
choices — the shipped systematic-profile defaults, unless tailored by the
onboarding agent or revised via RFC. Subsections explicitly marked as
framework remain onboarding-immutable. -->

# PROJECT SPECIFICATION


## Goals and Rationale

This project aims to create a constructive CAA that develops systematically plausible and potentially decisive arguments by using ideas from the primary corpus as building blocks, and shall include
1. argumentative text annotations,
2. a single, connected argument map, and
3. logical reconstructions of the individual arguments.

The overarching goals of this project are:
- What are the up to three most important, prominent and plausible arguments in favour of stratospheric geoengineering?
- How can these arguments and their critical discussion (objections and defences) be reconstructed?

The CAA shall help us to clearly advance our epistemic enterprises and must therefore go beyond the current state of debate.


## Normative Rationality Standard

*Type of standard and primary focus*
This project treats core arguments as aiming at deductively valid inferences in classical logic, applied strictly: constructed key arguments must actually meet the standard, not merely aim at it.

*Criterion for correctness of inference*
An inference is considered correct if, after suitable reconstruction, the conclusion is a deductive consequence of the premises, and no premise is redundant. Strengthening arguments (streamlining premises, replacing weak connecting premises with defensible ones) is encouraged, provided each strengthening is recorded.

*Formalization coverage* (front matter `formalize`, typed in `method/schemas/spec.cue`)
`selected`: which arguments are formalized follows the scale and exactness requirements below; formalization checks apply to every argument that carries formulas and skip the others. (`all` would require every reconstructed argument to be fully formalized.)


## Documentation

Major, and only major, design decisions and refactoring steps shall be explicitly documented in RFCs to keep the constructed case revisable, covering, for example:
- Initial identification and subsequent revisions of the central claims (and issues)
- Decisions to strengthen, generalize, or replace an argument found in the corpus, with the corpus material used as building blocks
- Decisions to drop corpus arguments as beyond repair
- Introduction of novel arguments not present in the corpus, and their systematic motivation

Minor decisions and deliberation may be documented in commit messages or left undocumented altogether.


### Machine-checkable Constraints

<!-- FRAMEWORK (onboarding-immutable): validator wiring. Onboarding may add
project-specific CUE constraints (tighten-only), never relax shipped checks. -->

Some structural and alignment requirements from this RRS are (partly)
expressed as CUE constraints: `method/schemas/argdown.cue` + `work/constraints/argdown.specs.cue` (`just map-validate`) and `method/schemas/annotation.cue` + `work/constraints/annotation.specs.cue` (if present; `just annotation-validate`). The project files also
serve as a place for temporary, project- or sprint-specific checks that
are useful to enforce automatically. When stable requirements change
and are amenable to automatic checking, contributors are encouraged to
update them accordingly.


## Scope Requirements

*Scope of Annotations*
- Primary texts shall be covered insofar as they bear on the three main arguments (see *Goals and Rationale*) and their critical discussion; other passages may be left unannotated, provided the selection is recorded in the synopsis.
- Arguments and claims are annotated as spans where they are mapped; the rest of the texts is covered by sections.
- Text outside the scope of the debate around the three main arguments (see *Goals and Rationale*) is annotated with sections only.

*Scope of Argument Map*
- All arguments and claims relevant to the three main arguments and their critical discussion (objections and defences) shall be mapped, including constructed arguments not explicitly present in the corpus.
- Argumentative material related to other topics may be omitted.

*Scope of Logical Reconstructions*
- All constructed key arguments are logically reconstructed.
- Corpus arguments serving only as background or building-block material do not have to be reconstructed in standard form.


## Scale Requirements

*Scale of Annotations*
- Annotated argumentative sections shall usually cover extended passages; coarse spans marking idea-bearing passages suffice.
- Support and attack between spans are annotated at the granularity of the map.

*Scale of Argument Map*
- The map aims at a fine-scale representation of the three main arguments and their dialectical environment (objections, defences, and constructed arguments).
- The pre-existing debate may be mapped coarsely, at a high level of aggregation.

*Scale of Logical Reconstruction*
- Fine-scale analysis is required for all constructed key arguments, i.e. the three main arguments and the arguments of their critical discussion, with intermediate conclusions and consistent formalizations throughout.
- More coarse-scale analysis without intermediate conclusions and formalizations is permitted for background arguments.


## Exactness Requirements (Precision)

*Exactness of Annotations*
- Moderate resolution is acceptable: spans shall reliably locate idea-bearing passages; carefully worded descriptions are required only where annotations feed constructed arguments.

*Exactness of Argument Map*
- Highly precise argument maps are required for the constructed case, with carefully worded gists and propositions, and a precise layout of attack and support relations.

*Exactness of Logical Reconstructions*
- Maximal precision is required for constructed key arguments: complete formalizations, carefully worded premises and conclusions, and explicit inference steps.
- Less precise reconstructions of background arguments are acceptable.


## Accuracy Requirements

*Accuracy of Annotations*
- High accuracy and exact fit of spans and descriptions to the source text are required; annotated relations follow the map where it departs from the text (*Accuracy of Argument Map*).

*Accuracy of Argument Map*
- Constructed arguments and claims shall reference the corpus passages that inspired them where such passages exist; purely novel nodes are permitted and marked as such.
- Wording of argument map nodes may deviate substantially from primary texts to achieve systematic clarity.
- Mapped support and attack relations should reflect actual (rather than intended or textually indicated) support and attack relations between argument map nodes. Where the map departs from a textually indicated relation, the annotated relation is revised accordingly, so that annotations and map agree (*Alignment Requirements*).

*Accuracy of Reconstructions*
- Logical reconstructions prioritize systematic accuracy throughout: inferential correctness and overall plausibility take precedence over textual traceability; verbatim fidelity is not required.
- Minimal corpus anchoring: for each constructed argument, the corpus ideas used as building blocks are identified (via annotation cross-references) where they exist.
- Logical reconstructions should introduce inference steps and provide formalizations in function of the argument's systematic complexity (avoiding logical over-engineering).


## Alignment Requirements

<!-- FRAMEWORK (onboarding-immutable): alignment discipline is part of the
formal framework and is mechanically checked; onboarding does not touch it. -->

Annotations, argument maps, and logical reconstructions shall be tightly aligned so that discrepancies can be used to cross-check and improve the analysis:
- Unique labels for claims and arguments consistently shall be used throughout CAA components.
- Explicit cross-references between CAA components are required at first occurrence, per `[LINK-XML-AT-FIRST-OCCURRENCE]` in `method/guidelines/argdown-core.md`: Argdown nodes carry `annotation_ids`, annotation spans carry matching `labels`, symmetrically.
- Argument gists in maps shall fit the corresponding reconstruction’s premise–conclusion structure.
- Support and attack relations in maps shall mirror annotated argumentative cross-span links.
- Support and attack relations in maps need to be grounded in the relations declared in the argument files, reflecting how conclusions and premises are logically related.

Mechanical checks (all run by `just all-validate`): cross-linking and label consistency are checked by
`just alignment-validate`; annotation-text fit by
`just annotation-validate`; structural constraints on
Argdown exports by `method/schemas/argdown.cue` + `work/constraints/argdown.specs.cue` (`just map-validate`) and on annotation files by `method/schemas/annotation.cue` + `work/constraints/annotation.specs.cue` (if present; `just annotation-validate`). Grounding of
map edges (`argdown-reconstruction.md [RECON-GROUNDING-RELATIONS]`) is checked by
`just alignment-validate`; edges with unreconstructed arguments are not checked.
