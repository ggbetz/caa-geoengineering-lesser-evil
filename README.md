<div align="center">

<img src="docs/assets/logo.png" alt="Argunauts logo" width="120"/>

# Argunauts: Geoengineering as Lesser Evil — Constructive CAA

[![ci](https://github.com/ggbetz/caa-geoengineering-lesser-evil/actions/workflows/ci.yml/badge.svg)](https://github.com/ggbetz/caa-geoengineering-lesser-evil/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Open in GitHub Codespaces](https://img.shields.io/badge/open%20in-Codespaces-24292f?logo=github)](https://codespaces.new/ggbetz/caa-geoengineering-lesser-evil)
[![Built with argunauts-starter](https://img.shields.io/badge/built%20with-argunauts--starter-6f42c1)](https://github.com/debatelab/argunauts-starter)
[![View in argunauts-atlas](https://img.shields.io/badge/view_in-argunauts--atlas-3e8eaf)](https://debatelab.github.io/argunauts-atlas/caa/ggbetz-caa-geoengineering-lesser-evil-showcase-2/)

</div>

## About this repository

A constructive comprehensive argumentation analysis of **arguments for stratospheric geoengineering**: what are the up to three most important, prominent and plausible arguments in favour of injecting sulphate aerosols into the stratosphere, and how do they fare against their objections and defences? The corpus serves as a quarry of building blocks; the analysis may strengthen, replace or add arguments to go beyond the current state of the debate. Built with the [argunauts-starter template](https://github.com/debatelab/argunauts-starter).

**Sources.** Two texts in [`corpus/`](corpus/), verbatim, with notes and references:

- [`gardiner_arming-the-future.md`](corpus/gardiner_arming-the-future.md): Stephen M. Gardiner, "Is 'Arming the Future' with Geoengineering Really the Lesser Evil? Some Doubts about the Ethics of Intentionally Manipulating the Climate System" (2010).
- [`keith_geoengineering.md`](corpus/keith_geoengineering.md): David W. Keith, "Geoengineering the Climate: History and Prospect", *Annual Review of Energy and the Environment* 25 (2000): 245–84.

**What's in the debate.** Gardiner reconstructs and criticizes the "Arm the Future" argument (AFA): mitigation is best but failing, so we may one day face a choice between catastrophe and geoengineering; geoengineering is the lesser evil, so we should research it now. He challenges the argument internally (which nightmare scenario? other options? additional liabilities?) and then questions lesser-evil reasoning as such: it may underestimate the evil done, mar the agents who do it, and flourish in a context prone to moral corruption. Keith, writing a decade earlier, reviews the history and proposals of climate engineering and assesses them in terms of economics, risk, politics and law, and environmental ethics. His treatment of geoengineering as insurance, as a moral hazard, and as open to independent action by single states supplies further pro and con material.

**Setup.** The *constructive* profile in [`work/spec.md`](work/spec.md), tailored in onboarding; decisions and the principal's answers are recorded in the [project charter](work/rfcs/0000-project-charter.md). Changes from the profile defaults:

```diff
The overarching goals of this project are:
-- What are the strongest arguments that can be built on the key issues, drawing on the corpus?
-- Where does the existing debate fall short, and how can it be advanced?
+- What are the up to three most important, prominent and plausible arguments in favour of stratospheric geoengineering?
+- How can these arguments and their critical discussion (objections and defences) be reconstructed?
```

Scope and scale follow this focus instead of the profile's generic "key issues":

- *Annotations* cover the texts insofar as they bear on the three main arguments and their critical discussion; text outside that debate gets sections only.
- *The map* includes all arguments and claims relevant to the three main arguments and their critical discussion, constructed ones included, at fine scale; the pre-existing debate may be mapped coarsely.
- *Reconstructions*: all constructed key arguments, i.e. the three main arguments and the arguments of their critical discussion, are reconstructed at fine scale, with intermediate conclusions and formalizations; background arguments may be coarse.

Rationality standard (deductive validity in classical logic, strictly applied; strengthening allowed if recorded), documentation, exactness and accuracy are the profile defaults. Formalization coverage is `selected`; breaking spec changes need no approval during the run.

**Results.** Complete run: `just all-validate` passes (0 errors, 11 warnings), all milestones in [`work/plan.md`](work/plan.md) are closed, and the review-lead assessed the spec as met. The three main pro-arguments ([RFC 0001](work/rfcs/0001-main-pro-arguments-selected-afa-umbrella-cost-effectiveness-and-research-first.md)) are Gardiner's Arm the Future argument (AFA), from the lesser evil to the call for research now, and the Cost-Effectiveness and Research First arguments, which supply its premises. The [argument map](work/reconstructions/main.argdown) has 46 arguments and 45 claims with 58 support and 30 attack relations. Most objections target specific premises: Gardiner's hit the cost and research premises and the AFA's individual steps; Keith's caveats (novel risk, political tension, moral hazard) hit his own fallback argument, which feeds the AFA. [42 arguments are reconstructed](work/reconstructions/arguments/), 37 formalized and checked with Z3. After onboarding, the run took one unattended session (71 agent sessions, about 100 minutes) with GLM-5.3-Flash (low reasoning effort, medium for the review-lead); logs are in [`runs/`](runs/).

Known weaknesses, measured against the spec:

- **Objections without defences.** The goals ask for the main arguments' critical discussion, "objections and defences". Every attack in the map targets the pro side, and no objection is answered. This mirrors Gardiner's critical text, but the constructive profile would have allowed defences the corpus does not supply.
- **The critics' conclusions hang loose.** The spec's goals call for "a single, connected argument map". The main component holds 75 of the 85 drawn nodes, but Gardiner's verdict that the AFA is underdetermined and Keith's call for great caution sit in separate fragments, and six nodes are isolated.
- **Constructive and exegetic balance.** The spec puts systematic plausibility before textual fidelity and encourages strengthening arguments beyond their textual form, provided each strengthening is recorded. The run uses this latitude sparingly: it mostly makes implicit premises explicit, and where accuracy and strength pulled apart it sided with the text ([RFC 0002](work/rfcs/0002-r1-reconstruction-decisions-keith-pragmatic-objections-and-gardiner-survival-argument-analogy.md) weakens Gardiner's survival analogy back to its hedged form). The arguments are thus reconstructed closer to how the texts state them than to the strongest versions the spec would allow.

[![Argument map of arguments for stratospheric geoengineering and their critical discussion](docs/assets/argument-map.png)](docs/assets/argument-map.svg)

*Argument map rendered from [`work/reconstructions/main.argdown`](work/reconstructions/main.argdown), the map with the reconstructions folded in. Dark nodes are arguments, white nodes claims; green arrows are supports, red arrows attacks. Isolated nodes are not shown. Click for the zoomable SVG.*

**Licence note.** The corpus texts are copyrighted by their authors and publishers and are not covered by this repository's AGPL-3.0 licence. Showcase bundles attached to this repository's GitHub releases (the analysis in `work/` and the run logs in `runs/`) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except for the corpus text they reproduce, which remains under its original copyright.

An earlier run on template v0.1.1 is archived under the tag [`run-1-v0.1.1`](https://github.com/ggbetz/caa-geoengineering-lesser-evil/tree/run-1-v0.1.1) (release [`showcase-1`](https://github.com/ggbetz/caa-geoengineering-lesser-evil/releases/tag/showcase-1)).

---

> [!WARNING]
> Early development.

A team of AI agents that analyses the argumentation in your texts. You put source texts in `corpus/`; the agents produce, in `work/`:

1. **Annotations**: the texts divided into sections, arguments and claims, with the supports and attacks between them.
2. **An argument map** in [Argdown](https://argdown.org): which arguments there are and how they support or attack each other.
3. **Reconstructions**: each argument as premises and conclusion, formalized and checked for validity with Z3.

All three are cross-linked with each other and with the text. The method is *comprehensive argumentation analysis* (CAA). The [system overview](docs/overview.md) shows the parts in figures.


## Quickstart

> [!TIP]
> **Setting up with an AI coding agent?** Point it to [docs/setup.md](https://raw.githubusercontent.com/debatelab/argunauts-starter/main/docs/setup.md).

### 1. Create your repository

*Use this template → Create a new repository* on GitHub, or:

```sh
gh repo create <name> --template debatelab/argunauts-starter --private --clone
cd <name>
```

### 2. Add your API key

```sh
cp .env.example .env
```

Write your key into `OPENROUTER_API_KEY` in `.env` ([OpenRouter](https://openrouter.ai), the default provider). Never commit `.env`.

Another provider: declare it in `models.yaml`, or in `models.local.yaml` (gitignored) to leave the committed file unchanged, and put its key in `.env` ([environment.md](docs/environment.md#models)).

### 3. Open the environment

Choose one. All three install the same tools ([environment.md](docs/environment.md)).

| Environment | You need | Open |
|---|---|---|
| GitHub Codespaces | a GitHub account | *Code → Codespaces → Create codespace*; do step 2 in its terminal |
| Devcontainer | Docker, VS Code | *Reopen in Container* |
| Devbox | [Devbox](https://www.jetify.com/devbox) | nothing extra |

Then, in a terminal at the repository root:

```sh
devbox shell
just env-doctor
```

The first `devbox shell` installs everything and takes a few minutes. `env-doctor` must report no errors; if it says `node_modules missing`, run `just env-setup` and check again.

`devbox shell` reads `.env` only when it starts. After changing `.env`, leave the shell (`exit`) and start it again.

### 4. Add your texts

1. Delete the sample text: `rm corpus/vaccines.md`. Every `*.md` file in `corpus/` is analysed.
2. Add one Markdown file per document, `corpus/<name>.md`: the exact source text, one paragraph per line, a blank line between paragraphs, `#` headings for title and sections.
3. Normalize and check:

   ```sh
   just corpus-fix
   just corpus-lint
   just corpus-stats
   ```

Don't change the corpus after the analysis has started: annotations point into it.

### 5. Optional: tailor the spec

The shipped spec runs the *systematic* profile. To change it, see [Tailoring the spec](#tailoring-the-spec). Check with `just spec-validate`.

### 6. Run the analysis

In the devbox shell:

```sh
opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
```

A session can end before the analysis is complete. Run the same command again: the project-manager picks up from `work/plan.md`.

To keep going until the analysis is complete (at most 20 sessions in a [ralph loop](https://ghuntley.com/loop/)):

```sh
for i in $(seq 20); do
  opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
  just all-validate && ! grep -qE '^- \[[ ~]\] \*\*[MR][0-9]' work/plan.md && break
done
opencode service stop
```

The loop stops when `all-validate` passes and `work/plan.md` has no open milestone. `opencode service stop` ends opencode's background service.

### 7. Check the results

```sh
just all-validate
just all-stats
```

The analysis is complete when `all-validate` passes and `work/plan.md` has no open milestone (`- [ ]` or `- [~]`).

| Path | Contents |
|---|---|
| `work/plan.md` | Plan and milestones |
| `work/annotations/` | Annotated texts |
| `work/reconstructions/map.argdown` | Argument map |
| `work/reconstructions/arguments/` | Reconstructions and formalizations |
| `work/LESSONS_LEARNED.md` | Problems the agents ran into |

## The agents

| Agent | Does |
|---|---|
| project-manager | Plans the run and delegates; never edits artifacts |
| annotator | Synopsis and annotations |
| mapper | Argument map |
| reconstructor | Reconstructions and formalizations |
| review-lead | Runs the checks and reviews quality |
| governance-steward | Spec, project constraints, RFCs |
| research-assistant | Looks things up in the method, docs and on the web |
| onboarding | Tailors the spec with you (optional) |

Each agent may read and write only its own files and run only its own [recipes](docs/recipes.md). The rules all agents follow are in [invariants.md](method/guidelines/invariants.md).

## Tailoring the spec

`work/spec.md` describes the analysis to produce: scope, depth, rationality standard. It ships complete (the *systematic* profile), so you can skip this step. To change it, switch to the **onboarding** agent in opencode (Shift+Tab) before the analysis starts. It interviews you, writes the spec and records your answers in `work/rfcs/0000-project-charter.md`. Later changes go through the governance-steward as RFCs.

By default the governance-steward records breaking spec changes as RFCs in `work/rfcs/` and goes on without asking you. To approve them before they apply, set `approve_breaking_changes: true` in the front matter of `work/spec.md`; an unattended run then waits for you at each one.

## Repository

| Path | Contents |
|---|---|
| `corpus/` | Your source texts |
| `work/` | The analysis: spec, plan, annotations, reconstructions |
| `models.yaml` | LLM providers and models ([environment.md](docs/environment.md#models)) |
| `method/` | Guidelines, schemas, templates and a worked example ([index](method/index.md)) |
| `harness/` | The machinery: agent definitions (`agents/`) and skills (`skills/`), independent of the agent framework; the checks behind the recipes (`toolkit/`, [README](harness/toolkit/README.md)); the generator of the opencode config (`adapters/`, [adapters.md](docs/adapters.md)) |
| `justfile` | The [recipes](docs/recipes.md) |
| `docs/` | [System overview](docs/overview.md), environment, recipes, adapters, [contributing](docs/contributing.md), design RFCs |

## License

[GNU Affero General Public License v3.0](LICENSE)
