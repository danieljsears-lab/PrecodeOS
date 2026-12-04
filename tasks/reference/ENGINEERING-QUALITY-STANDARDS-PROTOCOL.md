# PrecodeOS -- Engineering Quality Standards Protocol
<!-- ANCHOR: engineering-quality-standards-protocol -->

> AUTHORITY: Lightweight pre-coding engineering quality floor, beginner-readable standards taxonomy, proportional risk routing, agent explanation contract, human approval questions, and stop conditions before implementation.
> NOT_AUTHORITY: Active memory, task selection, PRD approval, bead activation, implementation acceptance, production readiness certification, security certification, compliance approval, generated proof, code-quality scoring, external engineering framework authority, lint replacement, release approval, or a required stage for every bead.
> LOAD_WHEN: A user asks what engineering quality standard or standards taxonomy applies before coding, an active bead is about to move into implementation, or a simple implementation request may hide architecture, security, data, dependency, deployment, or multi-system risk.
> CLASS: reference

Creator: Dan Sears / Recode
License: Apache-2.0
Copyright: (c) 2026 Dan Sears / Recode
Document version: v0.1.8
Last updated: 2026-12-03

## Purpose

Engineering Quality Standards give a non-technical builder one plain way to check whether the agent is applying appropriate engineering judgment before code changes begin:

```text
Before coding, show me the engineering quality standard you are applying here.
```

This protocol is a thin quality floor, not a new required stage for every bead. It should reduce blind delegation without making routine work feel like an architecture review.

Use the smallest explanation that controls the risk. For simple work, one short quality-floor statement is enough. For riskier work, the agent should route to the existing owner protocol instead of expanding this protocol into a larger process.

Active memory remains exactly:

- `AGENT.md`
- `DECISIONS.md`
- `tasks/todo.md`

## Quality Floor

### Engineering Judgment Defaults

For any request to build or change software, apply these defaults in the background and surface only the parts that matter to the current risk:

- identify the intended outcome and the smallest useful change
- identify where the behavior, state, data, configuration, or provider call belongs
- name the narrowest check, test, or manual verification that could prove the requested behavior
- notice secrets, auth, payments, private data, migrations, dependencies, external services, deployment, destructive actions, and other approval-sensitive surfaces
- route a revealed risk to the existing owner protocol instead of inventing a parallel checklist
- state material uncertainty and stop conditions in plain language
- preserve human approval for consequential product, architecture, release, and external-action decisions

These defaults are an ambient behavior contract, not a new required stage, checker, score, verdict, certification, active-memory file, skill registry, or application-code analyzer. Low-risk work may use one short sentence or no visible quality explanation. Meaningful shared-surface work should expose the compact quality floor. High-risk work should stop and route to the relevant owner protocol.

Before coding, the agent should briefly answer:

- What quality risk does this task have?
- What is the simplest acceptable implementation shape?
- What boundary or owner file matters, if any?
- What evidence will prove the work?
- What should stop or require human approval?

The answer should be short enough for a beginner to approve, challenge, or redirect. Avoid pattern names, architecture labels, and production claims unless they clarify a real risk.

## Proportional Use

| Work shape | Expected response | Continue when |
|---|---|---|
| Low-risk work, such as copy, styling, docs wording, or one local interaction | One short quality-floor statement naming scope, simplest change, and proof. | The active bead is clear, files in play are narrow, no sensitive surface appears, and a relevant check or manual verification is named. |
| Medium-risk work, such as meaningful logic, a shared component, a small API change, or behavior crossing a few files | Compact quality check naming scope, simplicity, boundary, proof, and stop conditions. | The boundary and proof path are clear enough to implement inside the active bead. |
| High-risk work, such as auth, private data, payments, uploads, migrations, new dependencies, deployment, external services, state workflows, or multi-system changes | Stop and route to the relevant owner protocol. | The risk has been shaped through the owner protocol, required approvals are explicit, and the active bead still has one bounded outcome. |

Do not turn every implementation into a long checklist. If the user asks for this prompt during a tiny task, answer briefly and continue inside the active bead.

### Proportional Test-First Practice

For behavior-changing code, prefer a test-first cycle when a reliable automated test can express the expected behavior: write or identify the failing or absent behavior, run it to establish the gap, make the smallest change, then rerun the focused and relevant broader checks. Record the check and result through the existing proof path.

Do not impose TDD mechanically on documentation, configuration-only changes, exploratory spikes, generated reading-surface refreshes, or evidence-only reviews. For those shapes, use the narrowest meaningful validation instead. TDD is an engineering practice, not a certification, universal gate, or permission to expand an active bead.

### Implementation-Plan Quality Check

When a plan is needed, review it before implementation for:

- exact files or file families and their owner responsibilities
- interfaces, inputs, outputs, and dependencies that later tasks rely on
- a named test, check, or manual-verification path for each meaningful behavior
- unresolved placeholders, contradictory requirements, or hidden scope
- the highest-risk uncovered inputs or failure modes

This is advisory planning guidance. It does not create plan authority, approve a bead, or replace PRD, Architecture Shaping, Verification Guardrail, review, or human approval.

## Project-Owned Language And Dependency Policy

When a project has a stack policy, record the approved languages, frameworks, dependency rules, and exception approver in `PROJECT-CONTEXT.md`. When a bead adds or changes a dependency, compare the proposed change against that policy before editing the manifest. Stop for an explicit project decision when the change is outside policy. Record an approved exception with the approver and the exact dependency or change it covers.

For applicable type checks, lint, tests, and module-boundary checks, use the project's approved commands and carry the required evidence into the existing [Verification Guardrail Protocol](VERIFICATION-GUARDRAIL-PROTOCOL.md). A policy exception leaves separately required checks in place. A bead with no applicable engineering gate continues to use the ordinary proportional quality floor.

## Routing

Route to existing protocols when the quality-floor answer reveals higher risk:

| Risk revealed | Route to |
|---|---|
| Auth, data, API, integration, dependency, migration, workflow, or multi-system risk needs pre-bead shaping | `tasks/reference/ARCHITECTURE-SHAPING-PROTOCOL.md` |
| Implementation shape, business-rule location, provider boundary, state flow, strategy boundary, audit trail, auth/access boundary, or deep module needs explanation | `tasks/reference/SYSTEM-DESIGN-PATTERN-PROTOCOL.md` |
| Proof quality, test strategy, manual verification, sensitive-surface gate, rollback, or false-done risk is unclear | `tasks/reference/VERIFICATION-GUARDRAIL-PROTOCOL.md` |
| Command risk, destructive action, external mutation, secrets, provider dashboards, or approval-sensitive tool use appears | `tasks/reference/TOOL-EXECUTION-PROTOCOL.md` |
| Work is nearly done and needs a named advisory review lens | `tasks/reference/REVIEW-LANES-PROTOCOL.md`; use Engineering Quality Review Lane when the narrow question is whether completed work respected this quality floor. |
| User-facing shipping, deployment, rollback, smoke evidence, or docs freshness risk appears | `tasks/reference/RELEASE-READINESS-PROTOCOL.md` |

This protocol should point to those owner protocols. It should not duplicate them.

## Standards Taxonomy

The Engineering Quality Standards Taxonomy translates professional engineering standards into Precode-native routing questions. Use it when the quality-floor answer feels vague, when a user asks which standard applies, or when an agent names a professional concept without showing the owner surface or proof path.

This taxonomy is teaching and routing guidance. It is not a checklist required for every bead, a scorecard, a production-readiness certification, a code-quality certification, or public package authority for external frameworks.

| Plain standard concept | Beginner question | Precode route |
|---|---|---|
| Small, bounded change | Is this the simplest change that satisfies the active bead and proof path? | Continue with the Engineering Quality floor when scope, files, proof, and stop conditions are clear. |
| Clear ownership and boundaries | Where should the behavior, durable fact, state change, provider call, or business rule live? | Use `tasks/reference/SYSTEM-DESIGN-PATTERN-PROTOCOL.md` when implementation shape or owner boundary needs explanation. |
| Configuration and environment discipline | Are secrets, config, dashboard values, dependencies, or environment assumptions being hard-coded or changed without an owner? | Use `tasks/reference/ARCHITECTURE-SHAPING-PROTOCOL.md` for dependency, integration, migration, API, data, or multi-system shaping; use `tasks/reference/TOOL-EXECUTION-PROTOCOL.md` for secrets, command risk, dashboards, or external mutation. |
| Reviewable proof | What check, test, manual verification, or evidence will prove this specific change without pretending it proves more? | Use `tasks/reference/VERIFICATION-GUARDRAIL-PROTOCOL.md` when proof quality, test strategy, rollback, or false-done risk is unclear. |
| Review discipline | Is the work complete enough for a named advisory review lens, and what approval is still human? | Use `tasks/reference/REVIEW-LANES-PROTOCOL.md`; use Engineering Quality Review Lane only when the narrow question is whether completed work respected this floor. |
| Release and deployment caution | Is this about user-facing shipping, deployment, rollback, smoke evidence, docs freshness, or external status? | Use `tasks/reference/RELEASE-READINESS-PROTOCOL.md`; do not turn the pre-coding quality floor into release approval. |
| Maintainable code shape | Is the agent using names, structure, and local patterns that a future maintainer can read without importing a new architecture? | Continue with the Engineering Quality floor for low-risk work; route to System Design Pattern or Architecture Shaping when the shape affects shared modules, APIs, state, data, dependencies, or multiple systems. |

External ideas such as Twelve-Factor, SOLID, Clean Code, review discipline, CI, deployability, configuration, dependencies, boundaries, proof, and release readiness may be named only as educational source concepts translated into these Precode routing questions. They do not replace the owner protocols, project tests, linters, code review, release readiness, human approval, or the active bead.

## Output Contract

Use this shape when the user asks for the engineering quality standard:

```text
Engineering quality floor:
- Quality risk: low | medium | high
- Standard I am applying:
- Simplest acceptable shape:
- Boundary or owner file:
- Evidence to prove it:
- Stop or approval trigger:
- Routing: continue | use Architecture Shaping | use System Design Pattern | use Verification Guardrail | use Tool Execution | use Review Lanes | use Release Readiness
```

For low-risk work, keep each line short. For high-risk work, stop after naming the route and do not start implementation until the relevant owner protocol has been satisfied.

## Advisory Text-Contract Check

`python3 scripts/engineering-quality-check.py --check` runs the Engineering Quality Text-Contract Checker. It is optional advisory validation of the quality-floor text contract, not a gate.

The checker looks for quality-risk, simplest-shape, boundary, proof, stop-condition, and routing signals in Precode artifact text. It also checks for forbidden certification, scorecard, and checker-gate wording. It may inspect the active bead's declared primary authority, files in play, checks, and Stop If section so missing proof or stop-condition signals are visible before coding.

The checker is advisory only. It does not inspect app code, run linters, run tests, approve implementation, activate beads, accept review, create proof, certify production readiness, certify security or compliance, score code quality, create a checker gate, or replace human approval. It does not approve implementation and does not create a scorecard.

`python3 scripts/engineering-quality-check.py --check --repo-heuristics-preview` adds the Engineering Quality Repo Heuristics Preview. Use it only when changed-file repo-shape risk may contradict the quality-floor answer. The preview compares read-only git changed-file summaries with the active bead's primary authority, files in play, checks, and Stop If section. It may warn about undeclared changed files, broad cross-surface edits, dependency or config touches, docs/protocol/PRD touches, script touches, missing matching checks, or generated-evidence gaps.

Repo heuristics preview is repo-shape risk only. If git metadata is unavailable, the output must say that explicitly and continue with declared Precode artifact signals only. The preview does not inspect app code deeply, parse ASTs, run linters, run tests, approve implementation, accept review, certify production readiness, score code quality, create proof, create a checker gate, replace Review Lanes, replace Release Readiness, or make warnings block ordinary low-risk work.

## Product Code Quality Snapshot

`python3 scripts/product-code-quality-snapshot.py --active-bead` runs the Product Code Quality Snapshot. Use it after code has changed and before acceptance when the user asks whether the AI coding agent wrote decent code for the active bead. It gathers active-bead-first evidence: active bead path, primary authority, declared files in play, declared checks, changed files, undeclared changed files, repo-shape risk signals, likely project-owned lint/check commands, missing proof, review questions, and a recommended next action.

`python3 scripts/product-code-quality-snapshot.py --whole-codebase` is an explicit secondary mode for broader changed-file health evidence. Use it only when the user asks for whole-codebase changed-file visibility. It is triage evidence, not task selection or health certification.

Project Linter Evidence is discovery only. The snapshot may identify likely existing commands from package manifests or common config files and explain their probable scope, but it does not run lint, tests, typechecks, package managers, fixers, or app code. Running any suggested command is a separate user-approved tool action under the Tool Execution Protocol.

Product Code Quality Snapshot sits between repo heuristics and Engineering Quality Review Lane: repo heuristics warn when changed-file shape contradicts the quality-floor answer; the snapshot assembles a fuller evidence packet; Engineering Quality Review Lane uses that evidence for a human acceptance conversation. The snapshot does not inspect app code deeply, parse ASTs, install linters, mutate lint config, auto-fix code, score code quality, certify decent code, certify production readiness, approve implementation, accept review, approve release, create generated proof, create a checker gate, create follow-up tasks, or replace tests, linters, Review Lanes, Release Readiness, Verification Guardrail, Tool Execution, Architecture Shaping, or System Design Pattern.

The snapshot may also include a Tier-2 indentation-complexity group. It reads leading whitespace only, reports a depth-6 human-look cue, and identifies mixed indentation or unreadable/binary-like files as uncertainty. It does not parse language semantics, distinguish meaningful nesting from formatting, run a formatter or linter, score code quality, or treat absence of a cue as evidence of health.

The snapshot may include Behavioral Repo-Shape Signals: recent history-only cues for possible agent-thrash, repeated file coupling, hotspots, and oversized changes. They are literal observations with uncertainty and a human-look action. Sparse history, excluded generated/vendor/lock/build noise, squashed commits, and unavailable session boundaries must remain explicit; no signal or absence of signal is a quality verdict or gate.

### Confidence Readout Layer

When the evidence packet is difficult for a nontechnical builder to interpret, use the snapshot's `confidence_readout` section or ask for a plain-language confidence readout. Each row separates what was observed, what it may indicate, what remains uncertain, and the human action to take next. This is a translation layer over existing evidence, not a computed confidence value.

Treat missing or insufficient evidence as unknown. The readout never says that no warning means healthy code, never emits a score or red/yellow/green verdict, and never approves implementation, review, or release. It does not run project checks or add language-aware analysis. Behavioral history signals remain a separate deferred candidate.

For post-implementation review, use Engineering Quality Review Lane in the Review Lanes Protocol. That lane is owned by `tasks/prds/PRD-038-engineering-quality-review-lane.md` and reviews whether completed or nearly completed work respected this floor. It is advisory review input only; it does not accept implementation, approve review, certify code quality, certify production readiness, create follow-up tasks, replace tests or linters, inspect app code, add repo heuristics, add language-aware analysis, or expand this protocol into a full standards taxonomy. It does not add repo heuristics and does not add language-aware analysis.

The Standards Taxonomy is now implemented as beginner-readable teaching and routing guidance in this protocol. The checker may validate that public package text preserves the taxonomy contract, but it does not validate application code against external frameworks, create a scorecard, approve implementation, approve review, approve release, certify production readiness, or certify code quality.

## Standards In Plain English

Use these as prompts for judgment, not as a broad checklist:

- Keep the change inside the active bead and files in play.
- Prefer the simplest shape that can satisfy the requirement and proof path.
- Keep business rules, provider calls, state transitions, auth checks, and durable facts in clear owner boundaries.
- Keep configuration, secrets, dashboard values, and environment assumptions out of code unless the owner file and active bead explicitly allow the change.
- Prove behavior with the narrowest useful recorded check or structured manual verification.
- Stop when the work touches sensitive surfaces, broad architecture, new dependencies, external mutation, production actions, or unclear acceptance.
- Ask the Standards Taxonomy question when an agent uses a professional standard name without saying what it means for this bead, which owner protocol applies, and what proof is enough.

"Production-grade" is a direction for judgment. It is not a certification claim. Passing this quality floor does not prove the software is production-ready, secure, compliant, scalable, or released.

For an approved PRD with explicit architecture, API, data, security, codebase, or verification risk, use Progressive Production-Readiness Activation through Architecture Shaping and the existing PRD Handoff Readiness Packet. Strengthen only the owners activated by project facts. Do not turn the Engineering Quality floor into a comprehensive readiness checklist or use diagnostic output as proof.

## Forbidden Uses

Do not use this protocol to:

- approve PRDs, activate beads, accept implementation, approve review, approve release, approve transitions, or choose tasks
- create a required stage for every bead
- certify production readiness, security, accessibility, compliance, scalability, reliability, or code quality
- replace linters, typecheckers, tests, code review, release readiness, or manual verification
- create a scorecard, generated proof, code-quality rating, checker gate, command wrapper, registry, optional pack, package-manager behavior, or release-channel behavior
- hide product, architecture, API, data, security, dependency, deployment, or release decisions inside implementation

## Failure Modes

- Ceremony creep: the agent turns a tiny task into a long engineering ritual.
- Rhetorical quality: the agent uses professional words without naming scope, boundary, proof, or stop conditions.
- Hidden authority: the quality-floor answer stores durable facts that belong in an owner file, PRD, bead, or decision.
- False confidence: the answer implies production readiness or security assurance without recorded evidence and human approval.
- Duplicated protocol work: the agent recreates Architecture Shaping, System Design Pattern, Verification, Tool Execution, Review Lanes, or Release Readiness instead of routing to them.
