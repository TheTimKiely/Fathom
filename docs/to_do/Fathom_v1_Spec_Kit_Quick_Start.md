# Fathom v1 — A Spec Kit learning run

**PyCharm · Junie · Core Spec Kit only**

The goal is to deliver one useful, working Fathom capability and learn how specification-driven AI engineering works. Use the full core Spec Kit workflow, including its optional quality checks, but **do not install Dyno, Assess, or other methodology extensions** for this exercise. You make the decisions; Junie produces and updates the artifacts.

## 0. Establish the environment

Your existing `C:\code\Fathom` Git repository and Python 3.14.7 `.venv` are already present. Open that project in PyCharm. Exclude local-only `.idea/` files in `.gitignore` (the `.venv` is already ignored), review the working tree, and create a recoverable Git baseline using PyCharm's Git interface. Consider a separate feature/setup branch. Do not recreate the repository or environment.

**PyCharm integrated terminal** (not an external PowerShell window):

```powershell
python -c "import sys; print(sys.executable)"
specify version
```

Confirm the interpreter points to `C:\code\Fathom\.venv\Scripts\python.exe`. If `specify` is unavailable, install it in that environment:

```powershell
python -m pip install specify-cli
specify version
```

If `.specify/` does not exist, initialize from the Fathom root after reviewing your Git baseline:

```powershell
specify init --here --force --integration junie --script py --ignore-agent-tools
specify integration status
```

`--force` permits setup in a nonempty repository and can overwrite conflicting managed files. `--ignore-agent-tools` skips the standalone Junie executable check when you are using the agent within PyCharm; omit it if you have the standalone CLI on PATH. For an existing Spec Kit installation, do not reinitialize; verify the integration instead.

Open a **Local Junie session** through PyCharm/Air. In chat, enter `/commands`. Confirm that the nine commands below are available. If one is absent, check the installed version and official integration guide before proceeding. Review the initialization files and commit the baseline through PyCharm.

**Decision:** Is the environment ready? No application architecture or code has been authorized yet.

## Choose the one feature before specifying it

**Proposed Fathom v1: trace and verify Sunstone's cost per successful outcome for one use case.**

The reviewer needs to understand a reported figure, determine how it was produced, and judge whether the supporting evidence is sufficient. I recommend this specific metric because Sunstone already documents its formula and has a provenance-aware CLI. Its README documents both `sunstone metrics summarize` and `sunstone metrics explain UC-COMPLAINT-TRIAGE`; its architecture describes effective cost divided by successful outcomes, with failed attempts still included in cost.

Use a single result from an actual Sunstone run, preferably from its isolated test database with known sample inputs. An executed result is real execution evidence even when the inputs are synthetic; it is **not** proof of real business impact. Do not use the retired complaint CRM fixture (`complaints_crm_labor.csv`) for an operational comparison. Sunstone explicitly warns against that example in its README.

Open Sunstone separately in PyCharm, verify which database the project is connected to, and ask Junie to capture an authorized, redacted example using the two documented commands above. Do not load sample records into a real billing database, modify Sunstone, or expose credentials. If the database is unavailable, use a clearly labeled synthetic fixture for development and reserve actual end-to-end verification until an authorized run is available.

The evidence should cover one result:

- Business question, use case, period, units, denominator and calculation definition.
- Reported result, relevant source records, database/view or table references, and ingestion identifiers if available.
- Relevant implementation module, function or SQL references and source revision; distinguish static code relationships from observed execution.
- A small set of source values that can be independently reconciled to the output. Missing evidence must remain explicitly missing.

**v1 boundary:** One result, one source evidence package, one interactive local visualization. Show the business meaning, conceptual workflow, source-to-result data flow, and linked software/database details. Select a node to inspect its evidence. Recalculate the supported metric deterministically. No universal lineage engine, live integration, full runtime tracing, or Sunstone writes. Where a runtime function call cannot be evidenced, label it documented or unknown rather than observed.

**Decision:** Accept or revise this proposed scope. Choose the exact result and evidence package yourself before the specification is finalized.

## 1. Constitution — agree enduring engineering principles

**All slash commands from here onward go into Junie chat, one at a time.** Read each artifact and resolve concerns before sending the next command. These are conversational review stops, not Dyno-style executable approval gates.

```text
/speckit-constitution Fathom is an independent Python application
for understanding and verifying software-produced information.
Prioritize business meaning, source provenance, deterministic
calculations and tests, explicit evidence gaps, and separation
of intended, documented and observed behavior. Prefer simple,
readable architecture, absolute imports and appropriate domain
boundaries. Keep access to Sunstone read-only. Ask me before
making consequential architectural choices or widening scope.
```

**Artifact:** `.specify/memory/constitution.md`.

**Your decision:** Which principles are non-negotiable? Remove technology preferences or rules that aren't appropriate. Don't mandate a frontend framework, database, or deployment architecture yet.

## 2. Specify — establish what Fathom must do and why

```text
/speckit-specify Build Fathom v1 for an architect or business
reviewer who needs to understand and verify one Sunstone cost
per successful outcome result. Let the reviewer load the agreed
evidence package, explore a connected visualization from the
business decision through the workflow, inputs, database records,
transformations and relevant code references, select a node for
details, and compare the reported result with an independent
recalculation. Clearly distinguish observed evidence, documented
relationships and missing evidence. Show matched, discrepant or
unverifiable results without presenting missing facts as certain.
One use case and one local reviewer; exclude live connectors,
generic discovery, full runtime tracing and Sunstone writes.
Define user stories, measurable acceptance scenarios, edge cases
and non-goals. Do not choose technologies or implement.
```

**Artifact:** `specs/<feature>/spec.md`; Spec Kit selects the feature directory. `<feature>` is a placeholder, not a literal directory name. Verify the active feature in `.specify/feature.json` rather than assuming that changing Git branches switches features.

**Your decision:** Does the spec describe a useful product? Can you follow one business result to its inputs and see why it can or cannot be trusted? Reject scope creep and requirements that don't serve that objective.

## 3. Clarify — eliminate consequential ambiguity

```text
/speckit-clarify Focus on the definition of a successful outcome,
cost basis, reporting window, source identifiers, currency and
rounding, evidence completeness, what qualifies as observed versus
documented, and how the viewer handles absent or conflicting data.
Ask me questions rather than inventing the business rules.
```

**Artifact:** Refined `spec.md` with explicit answers and assumptions.

**Your decision:** What does the metric actually mean? Which sources are authoritative? What must count as missing or inconsistent? How will a reviewer distinguish a numeric match from independently authenticated source evidence?

Use simple independently derived acceptance examples. For example, a **synthetic** effective cost of $12 across three successful outcomes gives $4 per success. A reported $5 must be flagged as discrepant, and a missing or zero denominator must not yield a fabricated cost per success. Confirm the precise business rules against Sunstone's actual implementation and evidence.

## 4. Plan — make the architectural decisions

First ask Junie in ordinary chat to compare the simplest viable approaches, with a proposed data/evidence model and one sketch of the user interaction. For v1, prefer a local single-process Python application and a manually supplied evidence package unless a real requirement justifies more. A separate database or tracing service is not assumed necessary.

Choose the approach; then invoke:

```text
/speckit-plan Use Python and the local UI and evidence format we
just agreed on. Design the smallest vertical slice that meets the
spec. Separate evidence loading and validation, domain meaning
and deterministic reconciliation, and the visualization. Model
stable identifiers, links, provenance and evidence status.
Show the data flow and component boundaries from input to output.
Include a concrete test strategy, the local run procedure, and an
independent expected-value example. No product implementation yet.
```

**Artifacts:** `plan.md` and, as applicable, `research.md`, `data-model.md`, contracts and `quickstart.md` within the feature directory.

**Your decision:** Is this architecture simple, explainable, and testable? Can you trace a concrete evidence record across its components? Choose the evidence representation, UI approach and verification method. Ask Junie to justify dependencies and defer unnecessary ones.

## 5. Checklist — review requirements quality

```text
/speckit-checklist Create a focused requirements-quality checklist
covering business meaning, evidence provenance, missing or
contradictory records, reconciliation, trace navigation and
measurable acceptance scenarios.
```

**Artifact:** Feature `checklists/` files, including custom requirements-quality criteria. These check completeness and clarity of requirements, not whether code already works.

**Your decision:** Are the requirements sufficiently unambiguous and verifiable? Review each item. Mark custom checklist items complete only when the underlying criterion is satisfied. Fix missing requirements before proceeding.

## 6. Tasks — approve the implementation breakdown

```text
/speckit-tasks Organize work into one runnable vertical slice.
Include explicit tests for the calculation and evidence validation
before their implementations, then integration with the viewer.
Include a matching case, mismatch, missing or invalid denominator,
missing source evidence, and a demo of the source-to-result trace.
Do not implement anything in this stage.
```

**Artifact:** `tasks.md`, dependency-ordered with exact work items.

**Your decision:** Does the task plan deliver the smallest usable Fathom increment? Are the tests explicit and linked to the requirements? Does every task have a reason to exist? Record the phase you authorize first, rather than giving Junie a blank check.

## 7. Analyze — find contradictions before coding

```text
/speckit-analyze
```

**Artifact:** Read-only consistency report across specification, plan and tasks.

**Your decision:** Are there critical gaps, inconsistencies, untested requirements or constitution violations? Correct problems in their originating artifacts and rerun analysis before implementation. Approve the implementation baseline when you are satisfied.

## 8. Implement — observe the agent's engineering work

```text
/speckit-implement Implement the approved tasks in dependency
order. Follow the agreed test-first approach where practical.
Run tests and report actual outcomes. Stop and ask before changing
the business rules, architecture, evidence contract or scope.
Do not modify Sunstone or commit changes without authorization.
```

For a larger plan, tell Junie to execute only the approved phase and stop, then review before continuing. Do not treat this instruction as a programmatic enforcement mechanism.

**Artifacts:** Working code, tests, updated completion state in `tasks.md`, and executable test results. Use PyCharm to inspect Junie's diffs and run the agreed test/run configurations.

**Your decision:** Is the implementation faithful to the approved plan? Inspect changed business logic, test assertions, unexpected dependencies and the demo. A passing test suite is not evidence of quality if the expected values are derived from the same implementation under test. Demand an independently calculated expected result.

## 9. Converge and accept — verify the delivered feature

```text
/speckit-converge
```

**Artifact:** Assessment against the spec, plan and tasks; convergence may append gap-filling tasks to `tasks.md`. Review those additions. Re-run `/speckit-implement` for approved gaps, then converge again.

**Your final acceptance decision:** A Converged result is not a substitute for your review. Launch Fathom in PyCharm using its generated `quickstart.md` or agreed run configuration. Walk through this acceptance test:

1. Load the evidence for the selected Sunstone result and see the business question and reported metric.
2. Trace the source records through the calculation and relevant database, module and function references to the displayed result.
3. Select each important node and inspect its meaning, value, source, status and links.
4. Compare the result to your independent calculation. Demonstrate a deliberate mismatch and a missing-evidence case using a separate test fixture.
5. Confirm Fathom identifies unknown data and distinguishes static documentation from runtime observation; Sunstone is unchanged.

If the actual authorized Sunstone evidence is unavailable, acknowledge the demo's limitation. It proves the workflow on test data, not actual Sunstone reconciliation. Do not call it verified end to end until tested on the intended evidence.

Run the automated checks again, review the diff and commit the accepted feature through PyCharm. Keep the spec and decision artifacts in Git for the next learning cycle.

## The learning exercise: review what Spec Kit actually gave you

| Stage | Artifact you inspect | Decision you own |
|---|---|---|
| Constitution | Principles | What rules govern development? |
| Specify | Feature spec | What problem and outcome are worth addressing? |
| Clarify | Refined spec | What precisely must the product do? |
| Plan | Architecture, data model, test approach | How should it be built and verified? |
| Checklist | Requirements-quality checklist | Are the requirements good enough? |
| Tasks | Delivery plan | What work is authorized? |
| Analyze | Consistency report | Is the plan ready for implementation? |
| Implement | Code, tests, demo | Is the work consistent with our intent? |
| Converge | Gap report and demo | Is the feature complete and acceptable? |

After each stage, make a brief note of where the artifact was useful, where it missed the business or information problem, what you had to verify yourself, and what additional control might have helped. These notes—not a theoretical comparison—will show which parts of Dyno are worth adopting later.

**Official references:** [Spec Kit SDD quickstart](https://github.github.io/spec-kit/quickstart.html), [installation](https://github.github.io/spec-kit/installation.html), [existing projects](https://github.github.io/spec-kit/how-to/existing-projects.html), [Junie integration](https://github.github.io/spec-kit/integrations/junie.html), [Junie in Air](https://junie.jetbrains.com/docs/junie-in-air.html). Local reference: Sunstone's `README.md` and `docs/ARCHITECTURE.md`.

This is a proposed learning path, not a generated Fathom implementation. The local Fathom environment and Sunstone documentation were inspected; no live Spec Kit/Junie execution, database queries or repository modifications were performed. The selected metric and architectural preferences are recommendations for you to review.
