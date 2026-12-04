# PrecodeOS Support Runbook
<!-- ANCHOR: precode-support-runbook -->

> AUTHORITY: Public-safe support-engineer field guide for helping a new user capture initial intent, adopt PrecodeOS into a new or existing project, reach a valid first session, and learn the safe operating loop.
> NOT_AUTHORITY: Active memory, product truth, PRD approval, task selection, implementation acceptance, bead transition approval, private support operations, customer records, credentials, dashboard operations, or private roadmap tactics.
> LOAD_WHEN: Supporting a first-time PrecodeOS adoption, guiding a user from idea capture into setup, helping a user run their first safe session, or coaching an agent that is assisting support.
> CLASS: reference

Creator: Dan Sears / Recode
License: Apache-2.0
Copyright: (c) 2026 Dan Sears / Recode
Document version: v0.1.55
Last updated: 2026-09-06

## Purpose

Use this runbook when you are helping someone else adopt PrecodeOS.

This runbook is helper-facing. It does not replace Guided Setup for setup, Daily Cockpit for normal operation, Troubleshooting for symptom lookup, or the Recovery Protocol for the recovery contract.

For a self-serve builder, route first by situation: not installed goes to Guided Setup, installed or working goes to Daily Cockpit, rough ideas use Daily Cockpit `Ideation: use First PRD Walkthrough for my rough idea.`, and broken or confusing state goes to Troubleshooting or `I am stuck, help me.` Support uses this runbook to coach that route, not to create another start path.

When a builder needs a linear view of what happens when, use `tasks/templates/PRECODE-FIRST-SESSION-CARD.md` as the compact builder build-order card behind Guided Setup and Daily Cockpit. Do not create or maintain a separate side doc for the same path.

Use this route order on support calls: this runbook owns helper triage and live-call sequencing, Guided Setup owns setup mechanics and copy/apply rules, the First Session Card owns compact builder build order after setup validates, the Daily Cockpit owns normal operation after validation, and Prompt Patterns only supplies copyable prompts.

The support posture is:

- the user owns product facts, approvals, and risk decisions
- support asks, reflects, challenges, and routes
- the agent may inspect, summarize, propose, and validate
- durable state belongs in Precode owner files, beads, recorded checks, and generated evidence
- no separate support handoff artifact is required

PrecodeOS is not an app to launch. It is a repo-native operating layer: Markdown authority files, task contracts, adapters, scripts, and generated-evidence rules that live inside a project folder.

When users ask where to put reference files, notes, documents, screenshots, research, or design exports, route them to root-level `project-evidence/` in the target project. It is project-owned raw evidence, not active memory, not task approval, and not implementation instruction. Use Local Source Intake before promoting any conclusions into owner files.

## Fast Support Slot Flow

Use this flow when a support engineer has a short onboarding, setup, or unblocker slot.

1. Name the case in plain English: new project, existing project, first-use confusion, local app blocker, auth/demo blocker, or damaged setup.
2. Confirm the user owns product direction, scope, approval, and acceptance. Support owns technical diagnosis and narrow unblocking.
3. Identify the package source, target project, current folder, and current `git status` before copying or editing.
4. If the user is unsure whether PrecodeOS belongs in the project yet, run the fit check from `docs/PRECODE-GUIDED-SETUP.md` before installing or deferring PrecodeOS.
5. If Precode setup is the issue, run `python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root>` from the package checkout. Use the setup diagnosis fields to name source/target clarity, target state, partial setup classification, recommended route, validation-after-apply, and forbidden next actions before proposing setup repair, package refresh, first-session orientation, or product work. Use `--preview-manifest` when the user needs a dry-run view, `--supervised-setup-plan` before fresh-target setup approval, `--existing-project-adaptation-plan` after Existing Repo Intake, `--upgrade-preview` for existing Precode targets, `--update-plan-preview` when support needs grouped current `UP-ID` evidence before discussing refresh options, and `--recovery-guidance` when setup is partial or confusing. For empty or nearly empty targets only, use `--apply-supervised-setup --approve-action <SP-ID>` after the user approves specific copy action IDs. For existing Precode targets, use `--apply-upgrade-preview --approve-action <UP-ID>` only for missing package-owned files that the upgrade preview marks as `review_package_copy_candidate`; approved missing-file copies remain allowed when other package files differ, because they do not overwrite those files. Do not copy actions marked `blocked_identity_collision` or package development PRDs/beads deferred from upgrade copy. If state is confusing, use `docs/PRECODE-TROUBLESHOOTING.md`.
6. Run only the narrow checks that match the symptom, then explain the result in plain language.
7. Close by naming the current bead or blocker, the next safe prompt, what remains unapproved, and where the builder should go next. If the builder is lost in the doc sequence, route them to the first-session card as the build-order index, then back to the owning doc for the actual prompt or command.

For a 10-15 minute setup target, use a fast verified setup lane rather than a side process:

1. Confirm source, target, target kind, and `git status`.
2. Run the Python/local checkout path first: `bootstrap-check.py --fast-verified-setup-preview`, `--supervised-setup-plan` for empty or nearly empty targets, or `--upgrade-preview` for existing Precode targets.
3. Approve only the specific `SP-ID` or `UP-ID` copy actions needed for package-owned setup files.
4. Apply those approved copy actions with the matching apply mode.
5. For fresh setup, create the target's fresh active work state, author exactly one setup or orientation bead marked `in_progress`, point `tasks/todo.md` at it, and adapt owner files from package templates with preserved anchors and authority contract fields.
6. Confirm installed files are not hidden by target `.gitignore` rules. A `git check-ignore` sweep can exit nonzero when no files are ignored, so treat no output as the clean result.
7. Run `bash scripts/validate-memory.sh` and `python3 scripts/file-inventory.py --check` from the installed Precode root. Do not run `python3 scripts/prd-html.py` as first setup validation.
8. Hand the builder to `tasks/templates/PRECODE-FIRST-SESSION-CARD.md` or Conviction Packet / First PRD intake.

Optional npm commands are allowed on a live call only after an external availability preflight succeeds:

```bash
npm view @precodeos/precodeos version
```

If that command fails, returns a 404, or cannot be verified during the call, use the adjacent `python3 scripts/bootstrap-check.py ...` or `python3 scripts/precode_cli.py ...` command from a clean local package checkout. Npm availability only means the facade can run; it does not approve copy, overwrite, owner-file adaptation, update, rollback, registry freshness, dist-tag resolution, release-channel behavior, or package-manager behavior.

The target must include the reusable support files `tasks/beads/BEAD-SCHEMA.md`, `tasks/prds/PRD-000-template.md`, and `tasks/prds/PRD-SHARD-SCHEMA.md`. If Bootstrap Confidence says an existing Precode target is missing them, treat that as setup completeness repair before product work, even if active-memory validation passes.

A prepared support branch or starter target can be used for a cohort only as a clearly labeled support convenience. It is not the canonical PrecodeOS package path, not an update channel, not package-manager behavior, not public package authority, and not a zero-mistake guarantee. Validate it before intake, and do not let it hide defects in the normal setup or refresh flow.

Support-call prompt packets, copied call scripts, and teammate notes are evidence and convenience material only. Do not treat them as public setup authority, a replacement for Guided Setup, a reason to skip Bootstrap Confidence, or permission to make a project-specific `precode/` subfolder topology the default setup shape.

## Support Command Triage

Keep the builder's daily command surface small. Start normal work in the Daily Cockpit with `session-start.sh`, `next-step.py`, `loop-health.py`, `os-health.py`, and recorded checks. Move to the support command family only when setup, active state, file scope, proof, or transition readiness is the actual blocker.

Support setup and recovery commands include `bootstrap-check.py`, `existing-repo-intake.py`, `validate-memory.sh`, `file-inventory.py --check`, `state-check.py`, `files-in-play-check.py`, `completion-check.py`, and `bead-transition.py --json`. They are diagnostic or advisory unless their owning protocol and explicit user approval allow a narrow mutation. In refresh work, run `validate-memory.sh` before the builder's first Start; duplicate PRD/bead IDs after a refresh are a refresh blocker, not normal first-session work. Do not use support command triage to approve repair, accept implementation, activate beads, approve transitions, install hooks, run app commands, or create package-manager behavior.

## Recurring Existing Precode Refresh

Use this when a user already has PrecodeOS in a project and wants to refresh package-owned surfaces without walking through setup manually every time.

Start with the Existing Precode Refresh prompt in `tasks/reference/PROMPT-PATTERNS.md` or the copyable version in `docs/PRECODE-GUIDED-SETUP.md`. The support stance is still read-only first:

- confirm the PrecodeOS package source, target project, current folder, and target `git status`
- run `bootstrap-check.py --upgrade-preview` before any copy action, or `bootstrap-check.py --update-plan-preview` when the user needs grouped current action IDs and validation prompts
- use setup diagnosis to separate missing reusable setup support files from product work or app-code repair
- explain clean, dirty, mixed, unknown, blocked, identity-collision, deferred package-development, and updater compatibility policy states in plain English
- show candidate `UP-ID` actions only for missing package-owned files; those non-overwriting actions may be applied even when other package files require manual review
- stop before mutation unless the user approves specific `UP-ID` actions
- run validation before the user's first normal Start after a refresh

Do not turn recurring refresh support into an automatic updater. Do not overwrite dirty files, adapt owner files, install hooks, change CI, run app commands, write app code, renumber PRDs or beads, define executable release channels, query npm registry freshness, resolve dist-tags, create package-manager behavior, expose broad npm apply behavior outside `apply-package-owned`, or automate rollback. Approved missing-file copy remains limited to explicit non-overwriting `UP-ID` actions; owner edits, identity collisions, and overwrite requests remain blocked. Upgrade preview may show advisory package version, stable/latest/pinned language, and compatibility policy metadata from the local source package; update-plan preview may group current `UP-ID` evidence and validation prompts. That metadata is evidence only; `latest` is not overwrite permission, policy metadata is not update permission, and update-plan preview is not copy approval.

For a user who needs a consolidated agent-executed refresh, use the Safe Existing-File Refresh prompt in `docs/PRECODE-GUIDED-SETUP.md`. It runs `--refresh-existing-preview`, presents `RF-ID` actions for existing package-owned files only, waits for explicit approval, applies only approved Git-clean files with `--apply-refresh-existing`, runs validation, reruns the comparison, and writes `logs/precode-refresh-audit.md`. Missing files, user-created files, locally modified files, owner files, active memory, app files, generated evidence, secrets, CI, hooks, PRDs, and beads remain protected. If the reserved report path is occupied, preserve it and use the external report path printed by the command.

## Stuck User Recovery

Use this when a beginner says `I am stuck`, `I am stuck, help me`, or cannot name the symptom.

Support should help the user get a prescriptive diagnosis without taking over product authority or approving repair:

1. Stop implementation.
2. Restate the symptom in plain English, or say the symptom is not known yet.
3. Name the first safe move: stop implementation and diagnose before repair.
4. Name the likely owner surface, or say it is unknown until active memory and checks are inspected.
5. Choose up to three read-only or advisory checks.
6. Give the next safe prompt or action.
7. State forbidden actions: no delete, overwrite, regenerate, transition approval, rollback, setup/update mutation, or destructive command without explicit approval.

Good first checks are usually `bash scripts/session-start.sh`, `python3 scripts/next-step.py`, `python3 scripts/state-check.py`, `python3 scripts/files-in-play-check.py`, `python3 scripts/completion-check.py`, or `python3 scripts/os-health.py`, depending on the symptom.

OS Health, Doctor Dashboard output, `next-step.py`, and stable-fix eligibility help diagnose only. Doctor Dashboard triage labels may say what to ask and what not to approve, but they do not approve repair, acceptance, transition, rollback, setup/update mutation, destructive commands, or generated-report regeneration.

For small repair claims, use the Bugfix Spec Lane before implementation. Ask the agent to name current behavior, expected behavior, unchanged behavior, owner file, root cause if known, fix approach, regression proof, and route decision. If the owner file, route, or proof path is unclear, keep the work in diagnosis instead of repair.

When the user can name the symptom but cannot choose the recovery path, route them to the No-Engineer Fallback Prompt Pack in `tasks/reference/PROMPT-PATTERNS.md`. It gives public-safe prompts for agent-lost, checks-failed, app-will-not-start, approved-too-much, copied-wrong-files, and stop-or-continue moments. Do not treat the pack as support approval, repair approval, app-code approval, secrets handling, external mutation, rollback, setup/update mutation, transition approval, or a replacement for the Recovery Protocol.

Support can say:

```text
I am going to separate product questions from technical blockers. If this is about who the product serves or what should be built, I will route you back to product coaching. If this is about setup, repo state, validation, local runtime, or auth blocking a demo, I will help diagnose and unblock it narrowly.
```

## Precode Fit Check

Use this short check when a builder is unsure whether to use PrecodeOS or stay in plain VS Code with Claude Code.

Route the builder to PrecodeOS now when the work is a real product build, customer-facing or collaborator-supported, multi-step, likely to continue across sessions, or in need of scope control, evidence, recovery, or handoff.

Let the builder stay in plain VS Code and Claude Code for now when the work is a throwaway prototype, a first-time coding practice session, a learning-only demo, early design exploration, or when setup basics are still blocking confidence.

Name the decision as reversible: the builder can practice basics first and add PrecodeOS later, but should add PrecodeOS before serious multi-session product development. Once real development starts in VS Code, coach the builder to keep development there instead of switching the product back and forth between design, prototype, web chat, and local coding surfaces.

## Repo-Layout-Specific Support Notes

Some target projects intentionally keep PrecodeOS files in a subfolder or keep app code in sibling folders. That can be a valid project-specific convention, but it is not a universal PrecodeOS topology rule and must be recorded in `PROJECT-CONTEXT.md` or `CODEBASE-GUIDE.md` before support treats it as durable state.

When the repo layout differs from the default target-root setup, support should first confirm:

1. The installed Precode root where `AGENT.md`, `DECISIONS.md`, `OPERATING-CONSTRAINTS.md`, `tasks/`, and `scripts/` live.
2. The app directories that checks should run against.
3. Whether any expected app directory is intentionally absent until an approved bead creates it.

If the Precode control layer intentionally lives under a `precode/` subfolder, create that folder before Bootstrap if it does not exist, then run Bootstrap, fast verified setup, and existing-Precode refresh commands with `--target <repo-root>/precode`, because that is the installed Precode root. Record the app directories and check roots separately in `PROJECT-CONTEXT.md` or `CODEBASE-GUIDE.md`; do not treat `precode/` as the universal PrecodeOS topology.

Do not start intake, create files, write code, move project material, author the first setup bead, or adapt owner files until these boundaries are clear and the user has approved the exact setup action. If the layout conflicts with active memory, `PROJECT-CONTEXT.md`, `CODEBASE-GUIDE.md`, or the current bead, surface the conflict before editing.

### One Question At A Time

```text
Ask one blocking question at a time. Wait for the builder's answer before asking the next one. Include a recommended answer when useful, but do not decide product direction, scope, acceptance, or repo topology for the builder.
```

### Bead And Git Hygiene

```text
Before activating a new bead or starting a new support session, check git status and tell us whether current changes are clean, committed, generated evidence, or unfinished work from the current bead.

Bead boundaries should normally align with commit boundaries. If completed checked work is uncommitted, stop and propose a commit summary before moving forward. Push when the builder's repo has a remote and the support workflow expects remote backup or collaboration.

Use `origin` as the conventional remote name when possible. Stop before creating a GitHub repository, adding a remote, changing remote visibility, or pushing; show the exact command and wait for user approval. If a builder is moving from one GitHub repository to another, consolidating multiple remotes, renaming remotes, or moving the project folder, inspect first and use the Repository Topology Migration prompt from `tasks/reference/PROMPT-PATTERNS.md`. Do not change remotes, push, pull, move folders, delete old repositories, or edit project-local command wrappers until the canonical repository, support access impact, rollback path, and validation plan are explicit and approved.

Do not treat this chat instruction as durable state by itself. If the rule needs to persist, put it in the appropriate Precode owner or support document.
```

### Build-Stage Error And Control-Layer Protocol

```text
During build work, diagnose ordinary app errors only inside the active bead and its files in play.

Stop and explain the issue before changing anything when the error appears to involve the Precode control layer, active memory, task state, validators, scripts, protocols, adapters, modes, generated reports, repo boundary confusion, secrets, CI, Git hooks, deployment, auth, payments, or personal data.

Do not modify files inside precode/ except when the active bead explicitly allows that exact Precode control-layer change. If a Precode framework file appears to cause the error, surface the symptom and escalation path to the support lead or maintainer instead of patching it casually.
```

### Commit-Hook Or OS-Integrity Triage

If a builder shows a screenshot or agent summary that claims the commit hook, `write-guard.sh`, or `os-integrity-check.py` is broken, treat it as indirect evidence until the current terminal output is available. The validation path supports PrecodeOS installed at a repository root or beneath an enclosing Git work tree and reports package-relative paths. Do not recommend reinstalling PrecodeOS, overwriting files, using `--no-verify`, or patching hook scripts from a screenshot alone.

Support can say:

```text
That screenshot is not the actual Precode error output. It looks like an old maintainer/Codex note about a commit-hook gap, and the latest PrecodeOS repo should include the hook dependency files.

Please do not reinstall or overwrite anything yet.

From the PrecodeOS package folder, run:

git status --short --branch
test -f scripts/os-integrity-check.py && echo "os-integrity-check present"
test -f scripts/os-checkpoint.py && echo "os-checkpoint present"
test -f scripts/write-guard.sh && echo "write-guard present"
bash scripts/pre-commit-validate.sh

Then send me the full terminal output. If you installed Git hooks and the failure happens during commit, say that too. Git hooks are not part of normal first setup unless explicitly approved.
```

If hooks were installed and the failure is a strict OS Integrity warning, explain that protected PrecodeOS-owned source edits require a scoped checkpoint. That warning is not package-manager behavior, auto-repair permission, or evidence that the builder's project should be reinstalled.

## Case Priority

Support usually sees these cases in this order:

| Case | Default posture |
|---|---|
| New project | Mainline walkthrough. Capture enough user-owned intent, then set up Precode before product implementation. |
| Existing project | Variant. Preserve existing code, docs, checks, and conventions; adapt Precode around them. |
| First-use operation | Always included. Setup is not done until the user can run a first safe session. |
| Incorrect copy or damaged setup | Rare repair path. Stop, identify the symptom, consult troubleshooting, and validate before resuming. |

## Non-Negotiables

Do not paste or store secrets, credentials, billing details, customer records, private dashboard values, private transcripts, or sensitive personal data in Precode files or prompts.

Do not run broad overwrite commands, install Git hooks, change CI, edit app code, approve a bead transition, or mutate external systems during first setup unless the user explicitly approves a narrow action and the active setup work allows it.

Do not create product truth for the user. If the product is fuzzy, help the user capture a Conviction Packet / Precode Ingestion Packet or PRD-ready source summary. That packet is evidence only until it is reviewed and placed in the right Precode owner file after setup.

Do not treat `OS-HEALTH.md`, `PRECODE-HELP.md`, `PROGRESS.md`, or files under `logs/` as authority. Generated reports are evidence only. The Doctor Dashboard inside OS Health explains warning sources, plain-English triage labels, and repair paths, but it does not approve commands, task selection, transitions, or acceptance.

Public GitHub Issues are available for narrow PrecodeOS feedback and package-bug intake. Support may route adoption friction, confusing docs, setup friction, workflow questions, or package bugs to the issue templates when public sharing is appropriate, but issues are source evidence only. Do not use issue status, labels, comments, pull requests, reviews, checks, or project boards as product truth, support approval, task selection, merge approval, release approval, GitHub mutation approval, or a replacement for Local Source Intake and maintainer review.

When support or cohort helpers capture usage evidence, keep it explicit and sanitized. Use `python3 scripts/usage-evidence-review.py`, `python3 scripts/precode_cli.py usage-evidence-review`, or, after npm availability is confirmed, `npx @precodeos/precodeos usage-evidence-review` only when the user or maintainer explicitly wants local usage-learning evidence from safe local ledgers and generated freshness signals. The review writes nothing, submits nothing, calls no network, and treats missing ledgers as unknown rather than zero usage. Use the PrecodeOS Usage Evidence Notes in `tasks/templates/BUILDER-COMPLETION-EVIDENCE-PACKET.md` for cohort completion snapshots. When the evidence will be shared through GitHub feedback, a package-bug issue, or a private maintainer channel, use `tasks/templates/SANITIZED-SUBMITTED-EVIDENCE-PACKET.md` and optionally run `python3 scripts/sanitized-evidence-pack.py --review <packet-file>` before sharing. After multiple explicit packet files exist, use `python3 scripts/cohort-support-evidence-rollup.py --packet <packet-file>` or `precode cohort-support-rollup --packet <packet-file>` to compare repeated patterns; add `--setup-friction` only when reviewing setup-specific support friction from explicit packet files after fast verified setup, setup diagnosis, or existing-Precode refresh sessions. Sparse packet volume is unknown, not no friction. These helpers are local advisory review only; they do not submit, create issues, write records, approve evidence, authorize telemetry, prove adoption, choose roadmap work, create support records, grade builders, or mutate external systems. Record setup friction, source/target clarity, target kind, missing reusable setup support files, approval latency or blockers, command sequence confusion, validation failures, prepared support artifact usage, next safe route, confusing docs or prompts, support intervention type, what Precode helped the builder control, and what remains unknown because it was not logged. Do not collect raw private transcripts, secrets, dashboard values, app data, user identity records, support case records, contributor scoring, productivity ranking, or automatic outbound telemetry.

## Mainline Walkthrough: New Project

### 1. Frame The Session

Start by naming what will and will not happen.

Support can say:

```text
We are going to capture enough of your intent to set up Precode safely. You will own the product facts and approvals. I will help organize them, point out gaps, and stop before anything risky. We are not coding the product yet.
```

Agent guardrail:

```text
Treat this as PrecodeOS support setup, not app implementation. Ask for user-owned facts, summarize them as evidence, and do not edit, copy, overwrite, install hooks, run setup scripts, or write app code until the user approves a narrow setup step.
```

### 2. Capture User-Owned Intent

Ask for enough context to seed owner files later:

- product promise
- intended user
- painful before moment
- better after moment
- smallest useful version
- known constraints
- obvious risks or unknowns

Use plain language. Challenge gently when the answer is broad, solution-first, or unsupported.

Support can say:

```text
I am not going to decide the product for you. I am going to reflect what you said, name assumptions, and ask which parts feel true enough to carry into setup.
```

The output at this point is a Conviction Packet / Precode Ingestion Packet or PRD-ready source summary in the conversation. It is not a durable PRD yet and does not approve implementation.

### 3. Confirm Source And Target

Before copying anything, identify:

- the clean PrecodeOS package checkout
- the target project folder
- whether the target is empty, nearly empty, or already has project material
- the public file groups that may be copied
- private, generated, local, and secret material that must not be copied
- the validation commands to run after setup

Safe inspection commands:

```bash
git status
find . -maxdepth 2 -type f | sort
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root>
```

Stop if the source package and target project are unclear. Mixing them up is the easiest first-time failure.

Bootstrap Confidence is read-only by default. It names target kind, public file groups, exclusions, conflicts, missing dependencies, first safe next action, and stop conditions. Its output is generated evidence only, not permission to copy, overwrite, install hooks, change CI, edit active memory, or write app code.

When the builder does not yet have a clean package checkout or the support call needs one visible preview command, use the optional npm entry for the same read-only setup checklist only after `npm view @precodeos/precodeos version` confirms the package is available. If npm is unavailable, unverified, or failing, use the Python command from a clean local package checkout instead.

```bash
npx @precodeos/precodeos setup-preview --target <target-project-root>
npx @precodeos/precodeos fast-setup-preview --target <target-project-root>
```

This is not a support-only install path. Fast verified setup preview exposes the underlying Bootstrap command sequence for the target state and writes nothing. It has no postinstall behavior and does not approve copying, owner-file adaptation, dirty-file overwrite, hook installation, CI changes, app commands, app-code edits, executable release-channel behavior, package-manager updates, rollback, task selection, PRD approval, or bead activation.

When the user needs the next setup checklist before approving manual work, run:

```bash
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --supervised-setup-plan
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --fast-verified-setup-preview
```

The supervised setup plan includes the manifest preview, action IDs, approval gates, exclusions, blockers, and validation steps. It is generated evidence only, not permission to copy, adapt owner files, overwrite target material, install hooks, change CI, edit active memory, run app commands, or write app code.

For an empty or nearly empty target, apply only the specific copy action IDs the user approves:

```bash
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --supervised-setup-plan --apply-supervised-setup --approve-action <SP-ID>
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --fast-verified-setup-apply --approve-action <SP-ID>
npx @precodeos/precodeos fast-setup-apply --target <target-project-root> --approve-action <SP-ID>
```

This copies only approved `review_copy_candidate` actions and reports copied, skipped, blocked, and validation next steps. The fast facade delegates to the same Python copy path and prints fresh-setup validation prerequisites before the target validation command: copied package files, fresh active work state, exactly one setup or orientation `in_progress` bead, owner-file template adaptation with preserved anchors and authority contracts, and git trackability review. It is not an owner-file adaptation engine, existing-repo migration, overwrite command, hook installer, CI installer, app-command runner, app-code writer, release channel, package-manager flow, rollback tool, or setup approval shortcut.

After Bootstrap Confidence, choose the first adoption fork:

- Fresh install for empty or nearly empty targets.
- Existing Repo Intake for repos with app code, docs, CI, product history, or active work.
- Existing Precode refresh for targets that already contain Precode active memory; use `npx @precodeos/precodeos fast-setup-preview --target <existing-precode-root>`, `npx @precodeos/precodeos upgrade-preview --target <existing-precode-root>`, `npx @precodeos/precodeos update-plan-preview --target <existing-precode-root>`, `npx @precodeos/precodeos fast-setup-apply --target <existing-precode-root> --approve-action <UP-ID>`, `npx @precodeos/precodeos apply-package-owned --target <existing-precode-root> --approve-action <UP-ID>`, or the equivalent `bootstrap-check.py` preview/apply mode before any approved `UP-ID` copy action. Treat release-reference, compatibility-policy, and update-plan metadata as advisory only: no registry lookup, dist-tag resolution, channel selection, copy approval, or updater permission. `fast-setup-apply` and `apply-package-owned` delegate only approved current missing package-owned `UP-ID` copy actions and are not package update permission.

For existing apps, run:

```bash
python3 scripts/existing-repo-intake.py --source <precode-package-root> --target <target-project-root>
```

Existing Repo Intake is read-only by default. It names repo topology, likely app directories, stack, docs, likely checks, CI/deploy hints, generated and sensitive surfaces, owner-file gaps, conflicts, first safe next action, and stop conditions. Its output is evidence only, not permission to copy, overwrite, run checks, change CI, approve product facts, activate beads, or write app code.

### 4. Set Up By Supervised File Group

Use `docs/PRECODE-GUIDED-SETUP.md` as the setup guide and `docs/PRECODE-PACKAGE-FILE-INVENTORY.md` as the public package file dictionary.

For a new project, copy public package files by supervised group, not by blind overwrite:

- active memory templates: `AGENT.md`, `DECISIONS.md`, `OPERATING-CONSTRAINTS.md`
- active work state: create target `tasks/todo.md` from `tasks/templates/PRECODE-TODO-TEMPLATE.md`; the npm package excludes PrecodeOS's live active-work file
- product and project owner files
- public orientation docs, including committed `docs-html/` generated reading pages
- agent shims and adapters
- PRD/bead schemas and templates, modes, memory templates, and reference protocols
- `project-evidence/PROJECT-EVIDENCE-GUIDE.md` as the marker and user guidance for project-owned raw evidence
- scripts, hooks, and workflows only when approved for the target repo
- `logs/LOG-EVIDENCE-TAXONOMY.md`

If a fresh install has `docs/` but no `docs-html/`, treat that as a Precode package-copy bug or incomplete supervised setup copy, not as client error. `docs-html/` is a committed reading surface; do not regenerate it during setup unless a maintainer is repairing the package source.

Do not copy PrecodeOS's package development PRDs or beads into the target project. Numbered package files such as `tasks/prds/PRD-001...` or `tasks/beads/B000...` describe PrecodeOS itself and can collide with the target project's own future PRD and bead IDs.

Exclude private local planning material, generated reports, generated logs, local agent/editor state, caches, virtual environments, env files, secrets, credentials, keys, and certificates.

If Bootstrap Confidence reports blockers, stop setup until they are resolved. If it reports conflicts, name each conflict and get user approval before adapting or copying anything.

### 5. Adapt Owner Files And Re-Validate

Use reviewed intake output and captured user-owned facts to propose minimal setup adaptations:

- `PRODUCT.md`: product promise, users, smallest useful version, success signals, and voice
- `PROJECT-CONTEXT.md`: app directory, stack if known, checks, conventions, integrations, and sensitive boundaries
- `DECISIONS.md`: hard decisions already known
- `tasks/todo.md`: first setup or orientation bead and current state

Before editing, run Source-To-Promotion Hygiene Review or the owner-file promotion prompt from `tasks/reference/PROMPT-PATTERNS.md`. Name exact candidate owner-file changes, source refs, evidence strength, open conflicts, proposed owner, promotion action, approval required, stop condition, and validation command.

Support may draft, but the user approves the facts. If a fact is uncertain, mark it as an assumption or open question in the proper owner file rather than presenting it as settled. Do not invent facts, overwrite owner files, adapt owner files automatically, approve a PRD, activate a bead, update `tasks/todo.md` as task approval, or code from intake evidence.

After approved owner-file edits, re-run validation before PRD shaping or first use. If no owner-file facts need promotion, say so and continue only after the user approves the next step.

### 6. Validate Before First Use

From the installed Precode root, run:

```bash
bash scripts/validate-memory.sh
python3 scripts/file-inventory.py --check
```

If the full script set was not copied, explain which validation is unavailable and why. Do not treat missing validation as success.

### 7. Guide The First Safe Session

Run or ask the agent to run:

```bash
bash scripts/session-start.sh
python3 scripts/next-step.py
```

Then ask the agent to explain:

- active memory
- current bead
- primary authority
- files in play
- checks
- stop conditions
- blockers
- generated-report warning

First safe prompt:

```text
Before editing, load only Precode active memory: AGENT.md, DECISIONS.md, and tasks/todo.md. Then tell me the active bead, primary authority, files in play, checks, stop conditions, and anything blocked. Do not start coding yet.
```

Setup is not complete until the user can explain what the active bead is and when they should stop.

## Existing Project Variant

For an existing project, preserve the project before adapting Precode. Treat this as the existing-app branch at the first adoption fork, not as a fresh install with extra conflicts.

Run Existing Repo Intake after Bootstrap Confidence and before copying or adapting Precode files:

```bash
python3 scripts/existing-repo-intake.py --source <precode-package-root> --target <target-project-root>
```

Inspect first:

- current `git status`
- existing README and docs
- package manager and framework files
- real app directory
- test, lint, build, and typecheck commands
- CI and GitHub Actions
- generated folders and ignored paths
- secrets and environment boundaries
- owner-file gaps and proposed adaptation points
- stop conditions before setup mutation

Do not overwrite existing project docs or app files. Instead, propose how existing facts should be reflected in Precode owner files.

Support can say:

```text
I found existing project material. I will not overwrite it automatically. I will run Existing Repo Intake, name each conflict, propose where the fact belongs in Precode, and stop for your approval before changing anything.
```

If the project already has active work, make the first Precode bead setup or orientation. Do not turn setup into product implementation.

## First-Use Coaching

Teach the user this loop:

```text
orient -> decide -> plan -> build -> prove -> stop or approve the next transition
```

Key ideas to reinforce:

- active memory is only `AGENT.md`, `DECISIONS.md`, and `tasks/todo.md`
- one bead is active at a time
- generated reports are evidence only
- recorded checks are stronger than agent confidence
- the user approves risk and task transitions
- unclear state is a reason to stop, not push through

If the user feels lost, use `docs/PRECODE-TROUBLESHOOTING.md` before editing files.

### Claude Checkpoint False Approval

Use this procedure when a builder reports that Claude ran a checkpoint, claimed a bead was complete, invented manual verification, or seemed to approve its own work.

First separate the three actions:

- `bash scripts/checkpoint.sh` reports current state; it does not accept a bead.
- `python3 scripts/bead-transition.py` proposes whether a next bead is eligible.
- `python3 scripts/bead-transition.py --approve` mutates bead state and must require explicit human approval.

Ask the builder for the exact Claude transcript around the checkpoint, especially lines where Claude claimed checks passed, manual verification happened, or the bead was approved. Then run only read-only diagnostics from the project root:

```bash
python3 scripts/bead-transition.py --json
python3 scripts/completion-check.py
git status --short
```

Compare Claude's claims with the active bead Closeout Evidence and `logs/check-results.jsonl`. If Claude claimed manual verification it did not actually perform, treat that closeout as untrusted. Repair the Closeout Evidence to say what was actually checked, record remaining uncertainty plainly, and use `revise`, `blocked`, or `manual_testing` instead of `accepted`.

Support can say:

```text
A checkpoint is a status report, not approval. We are going to compare Claude's claims with recorded checks and manual verification. If the evidence was invented or overstated, we will mark the bead honestly and stop before activating anything new.
```

### Accepted-Hold Re-entry

Use this procedure when a builder reports that every new session re-discovers that the previous bead was already accepted, but cannot transition because the next bead is missing or not ready.

First separate the state from the next action:

- accepted closeout means the prior bead does not need more implementation
- an active `in_progress` or `review` bead can still be held because the next bead is not named, authored, ready, or transition-approved
- `accepted-hold` is generated routing help only; it does not mark the bead `done` or activate the next bead

Run only read-only diagnostics from the project root:

```bash
python3 scripts/next-step.py
python3 scripts/bead-transition.py --json
```

If `next-step.py` says to author the next bead, stop re-reviewing the accepted bead. Help the builder scope or author the next bead, then show the transition proposal. Do not approve the transition or activate the next bead without explicit user approval.

If `next-step.py` or `bead-transition.py --json` shows next-work source reconciliation, compare the router-proposed next bead, Closeout `next_bead`, Handback or Noticed recommendation, and existing bead-file readiness before naming the next action. A conflict means the support step is reconciliation with the builder, not more implementation on the accepted bead and not transition approval.

### Implemented Bead Reversal Support

Use this when a builder or builder says already-implemented work needs to be undone, removed, or superseded.

First keep history intact:

- the prior bead remains `done` historical evidence
- generated evidence, journal entries, and transition logs are not deleted or rewritten
- Git revert is not proof by itself

Support can say:

```text
We are not going to hide the old bead or treat a Git revert as proof. We will name the superseded bead, reversal target, reversal reason, preserved behavior, checks, manual verification, and approvals still required, then route the undo work into a separate reversal bead.
```

Do not approve rollback, destructive commands, setup/update mutation, transition-log edits, evidence deletion, GitHub mutation, external mutation, or next-bead activation from the support conversation.

## Engineer Initiation From User Packet

Use this section when an engineer receives a user's Conviction Packet / Precode Ingestion Packet, Builder Experience Ingestion Packet, frontend design files, and optional existing PRD.

Treat the packet, Experience artifacts, design files, screenshots, Figma exports, design-system notes, and existing PRDs as source evidence unless the guided cohort explicitly marks a PRD-like input as builder-approved product direction. Even then, the combined packet does not automatically activate a bead or authorize coding.

The initiation path is:

```text
ingestion packet + Experience artifacts + optional PRD
  -> Local Source Intake
  -> owner-file map
  -> PRD readiness or amendment
  -> Experience/core-spine impact check
  -> candidate bead for the core spine
  -> user-approved active bead
  -> implementation
```

Start by classifying the project state:

| Entry state | First move | Do not do |
|---|---|---|
| Fresh Precode setup | Set up and validate Precode first, then ingest the packet and design files. | Do not let source inputs skip setup validation. |
| Existing non-Precode project | Inspect the repo, existing docs, existing PRD/design, app directory, checks, and conflicts before adapting Precode. | Do not overwrite project conventions or treat the external PRD as already approved Precode authority. |
| Existing Precode project | Load active memory, identify the active bead, then intake the new packet, design, or PRD as local source evidence. | Do not widen the active bead, amend a PRD, or start coding without the normal approval path. |

### Precode Ingestion Close Gate

An engineer setup session is not complete until the Precode ingestion state is explicit.

Before closing, confirm:

- the entry state was classified
- setup validation ran, or the exact validation blocker is named
- source inputs were treated as evidence, not authority
- Local Source Intake or Client Engagement Intake was completed when packets, design files, backend handoffs, backend plans, sprint plans, or existing PRDs are present
- affected owner files or the next safe action are named
- no PRD, bead, implementation, repo topology, or product decision was approved by implication
- in guided cohort Experience handoffs, Claude Code creates or proposes a bounded bead before coding starts

If any item is missing, close on the blocker and next safe prompt instead of calling setup done.

Copyable engineer prompt:

```text
I am initiating PrecodeOS from user-provided source inputs.

Inputs:
- Conviction Packet / Precode Ingestion Packet: [path or pasted reviewed summary]
- Builder Experience Ingestion Packet, if present: [path or pasted reviewed summary]
- Experience artifacts, frontend design files, screenshots, Figma export, or design-system notes: [paths or links]
- Existing PRD, if any: [path]

If there are no Experience artifacts, frontend design files, screenshots, Figma export, prototype, or design-system notes, write `None / not provided` for that input. Do not invent or substitute an artifact to satisfy the prompt.

Treat these inputs as evidence, not automatic implementation authority. Do not write code yet.

First classify the entry state: fresh Precode setup, existing non-Precode project, or existing Precode project.

Then use Local Source Intake to summarize stable facts, assumptions, conflicts or stale inputs, privacy redactions, Experience/core-spine implications, Core Spine Gate status, open questions, candidate requirements, candidate non-goals, candidate acceptance signals, feedback gathered, feedback still needed, and affected owner files.

Tell me whether the next safe action is setup validation, owner-file adaptation, PRD drafting, PRD amendment, Experience/core-spine review, decomposition into one candidate core-spine bead, or a narrow unblocker.

Stop before updating authority files, approving a PRD, activating a bead, or coding.
```

For design-heavy inputs, the engineer should explicitly identify:

- visual intent
- target user and minimum value moment
- core workflow spine
- Core Spine Gate status
- screens, states, and user flows
- interactions, empty states, loading states, and error states
- responsive expectations
- feedback gathered before coding and feedback still needed after prototype
- design-system constraints or missing design-system decisions
- accessibility concerns
- unresolved design decisions that could change implementation

Do not let frontend design files become implementation instructions until design facts are mapped to owner files and PRD requirements. If a design conflicts with current code, active memory, an approved PRD, `PRODUCT.md`, `PROJECT-CONTEXT.md`, or another owner file, current authority wins until the user approves an amendment.

### Discarded Prototype As Design Evidence

Use this when a prototype exists but the team has decided not to preserve it as implementation.

If the prototype has useful UI, flow, screen, copy, state, or integration clues, list it under Experience artifacts or frontend design files only as source/design evidence. Label it explicitly:

```text
Prototype: [path/link]. Use as design/source evidence only. Do not reuse the code, preserve the implementation, treat it as coding evidence, treat it as implementation authority, or treat it as PRD, bead, review, transition, or acceptance approval.
```

If the prototype is misleading, obsolete, low-signal, or likely to confuse the agent, write `None / not provided` and proceed from the Conviction Packet, intake facts, or approved PRD-like input instead.

### Backend-Only With Existing Frontend

Use this when the builder or client says the frontend is already completed and Precode should help build the backend only.

Treat the completed frontend as existing source evidence and an integration boundary. It can show current routes, UI states, design-system conventions, API expectations, and user flows, but it does not automatically create frontend implementation scope.

Support can say:

```text
Frontend is already completed. Orient Precode toward backend work first.

Treat the existing frontend as source evidence and an integration boundary, not automatic frontend implementation scope. During intake, identify the current frontend routes, UI states, data needs, API expectations, auth/session assumptions, and integration points that the backend must support.

Bias owner-file mapping, PRD shaping, architecture/API/data/security review, and candidate bead derivation toward backend, API, data model, auth, integration, and verification work.

Preserve the existing frontend unless a frontend touch is needed to connect, adapt, or verify backend behavior, or unless I explicitly approve a frontend scope change.

Do not create frontend beads just because frontend files exist. Do not treat this prompt as PRD approval, bead activation, implementation acceptance, repo-topology approval, or permission to code.
```

### Experience Design To Claude Code

Use this path when a builder has approved PRD-like input and Experience artifacts from Claude Design, an AI-assisted UI builder, or an equivalent AI-assisted UI/UX canvas.

Before the builder opens the design canvas, have them use the packet's Design Canvas Input Prompt to turn approved PRD input, idea-shaping notes, reference images, workflow examples, and not-yet boundaries into a short design-tool brief. The brief should focus the rough artifact on the minimum workflow that gives the target user value; it is not approval for extra screens, visual polish, or future platform scope.

The builder-facing output is `tasks/templates/BUILDER-EXPERIENCE-INGESTION-PACKET.md`. The first Claude Code action should be creating one bounded Precode bead for the core spine, not immediate coding.

Support engineers may work in parallel on local environment and scaffold readiness. They should not own product direction, PRD decisions, Experience artifacts, acceptance, feedback interpretation, or scope.

Copyable parallel-readiness support prompt:

```text
Check whether this builder's local environment and scaffold are ready for Claude Code implementation.

You may inspect:
- local environment setup
- repo and scaffold shape
- package source and target folder boundaries
- dependency, runtime, local app, or auth blockers
- setup validation state
- the narrow technical unblock needed next

Do not change PRD direction, Experience artifacts, product scope, acceptance, feedback interpretation, bead activation, or design direction. Do not implement starter screens from product judgment.

Report:
- environment status
- scaffold status
- runtime or auth blockers
- setup validation status
- exact next technical unblock
- builder-owned product or acceptance decisions still blocking implementation
- confirmation that support did not change product scope, design direction, acceptance, or feedback interpretation
```

Before Claude Code creates or proposes the bead, the packet should record the Core Spine Gate status and any target-user feedback gathered before coding. If the gate is blocked, stop on the missing workflow evidence instead of turning the design into implementation scope.

Copyable builder handoff prompt:

```text
Use this approved PRD-like input and Builder Experience Ingestion Packet to create one Precode bead for the core spine implementation.

First inspect the "Complete Before Claude Code Handoff" checklist and the packet fields.

If any required field is missing, ambiguous, or marked unknown in a way that changes implementation scope, ask me for the missing information and stop. Do not create a bead yet.

If this packet has a formal Precode PRD shard in tasks/prds/, you may draft one ready candidate bead file for the core spine. Do not update tasks/todo.md, activate the bead, or code.

If this packet only has approved PRD-like input and no formal Precode PRD shard, produce a candidate bead proposal only and stop. Tell me that normal Precode intake or PRD promotion is required before activation.

Summarize the core scope, minimum value moment, Core Spine Gate status, files likely in play, acceptance checks, key screen states, responsive behavior to verify, feedback gathered before coding, manual verification steps, stop conditions, and what is explicitly not included.

Preserve the approved PRD intent and Experience core spine.

Do not code until I approve the bead through Precode.
```

After the coded prototype exists, route demo notes, target-user feedback, and minimum-value observations into the Builder Completion Evidence Packet or normal closeout evidence. Do not treat demo notes as implementation acceptance or product validation by themselves.

## Client Engagement Intake

Use `tasks/reference/CLIENT-ENGAGEMENT-INTAKE-PROTOCOL.md` when a client arrives with an existing project, external PRD, frontend design files, external handoff agent artifacts, `backend implementation plan`, backend sprint plans, or an existing codebase.

Support and engineers should answer immediate engagement questions this way:

- Separate backend repo, monorepo, or single repo is a client-owned topology decision. Precode records the decision in `PROJECT-CONTEXT.md` and layout conventions in `CODEBASE-GUIDE.md`; it does not prescribe the topology.
- External PRDs and product specs feed Local Source Intake and PRD normalization. They do not replace Precode PRD shards.
- Backend handoff artifacts and backend sprint plans feed Local Source Intake and Decomposition. They do not become parallel Precode execution tracks by default.
- Existing codebases are valid source inputs, inspected read-only first, then mapped to owner files, conflicts, and setup or PRD/adaptation needs.
- Client PRDs that do not match Precode's PRD shape are normalized through Local Source Intake first, then the PRD Protocol creates or amends a Precode PRD shard.

Copyable client engagement prompt:

```text
Use the Client Engagement Intake Protocol.

Client materials:
- Existing project or repository: [path/link/status]
- Client PRD or product spec: [path/link]
- Frontend design files, screenshots, Figma export, or design-system notes: [path/link]
- external handoff agent or backend plan, including backend implementation plan if present: [path/link]
- Sprint plan or implementation task list: [path/link]

Treat all client materials as evidence, not authority. Do not write code, approve a PRD, create or activate beads, change repo topology, run installers, mutate external systems, or overwrite project files.

First classify the entry state, repo topology, existing codebase facts, source conflicts, privacy or secrets redactions, owner files likely affected, and whether the client PRD needs normalization into a Precode PRD shard.

Tell me the next safe action: setup/adaptation, Local Source Intake, PRD draft, PRD amendment, architecture/API/data/security owner-file update, decomposition into candidate beads, or a narrow unblocker.
```

## Demo And Engineering Readiness

Use this section when a builder is preparing to show or hand off a prototype during a cohort, workshop, or support slot.

Before a demo or engineer session:

- refresh or start the local app early enough to catch slow reloads
- have auth, login, and required test accounts ready
- skip onboarding during the demo unless onboarding is the product being tested
- keep the demo focused on the value proposition and feedback-worthy slice
- ask the builder what exact feedback or technical unblock they need
- separate "prototype runs" from "idea is validated"

If the app does not start, loads slowly, or auth blocks the demo, move to `docs/PRECODE-TROUBLESHOOTING.md`. Do not use a demo deadline as a reason to skip active memory, validation, secrets boundaries, or user approval.

For builder-by-builder completion evidence, use `tasks/templates/BUILDER-COMPLETION-EVIDENCE-PACKET.md`. The packet is the shared progress artifact for the builder, instructor, and support engineer. It should stay short, public-safe, and evidence-only: instructors can help summarize product evidence, support engineers can note narrow technical unblocks, and the builder owns product decisions, approvals, acceptance, and next direction.

For cross-builder or cross-support pattern review, use `tasks/templates/COHORT-SUPPORT-EVIDENCE-ROLLUP.md` only after explicit packet files exist. The rollup helps compare repeated setup, docs, prompt, support-intervention, and builder-control signals, but it is still source evidence only and does not prove adoption, grade builders, create support records, choose roadmap work, or replace maintainer review.

## Guided Cohort Role Boundaries

Use this section when PrecodeOS adoption is happening inside a guided cohort, workshop, or similar learning program.

### Beginner Discovery Routing

Use this routing when a builder arrives with messy notes, a Product Brief, guided research, or a Conviction Packet before PRD creation.

First-product spine: `Idea -> Brief -> Packet -> Intake -> PRD -> Architecture? -> Bead -> Proof -> Review -> Close`.

Support should translate that spine plainly: rough idea or messy notes become a Product Brief, then a reviewed Conviction Packet / Precode Ingestion Packet, then Local Source Intake, then human-reviewed PRD shaping and approval, then Architecture Shaping only when the approved PRD touches auth, data, APIs, integrations, dependencies, migrations, external services, multi-step workflows, or multi-system behavior. Inside that bridge, Progressive Production-Readiness Activation may use the existing PRD Handoff Readiness Packet to name only the owner files justified by explicit PRD facts; its output is advisory and cannot approve edits or certify readiness. Then work proceeds to candidate decomposition and one approved active bead, recorded proof, human review, and closeout with explicit Close State. If Claude says an Architecture Brief or every owner template is mandatory for every bead, correct it: the bridge and owner guidance are risk-triggered. Low-risk approved PRDs may proceed to bead decomposition with the skip reason recorded in PRD or bead notes. Do not expose Product Ideation Workbook, Precode Idea Coach, Product Discovery, Candidate Queue, Hypothesis Review, Build-React-Learn, or Review Lanes as peer routes unless the current stage or risk actually calls for one.

Advanced support surfaces such as Release Readiness, Goal Frames, Ralph, Attribution, Artifact Chooser, reversal, team coordination, and proof tracing are also conditional. Use them only when the current stage, risk, support role, recovery path, or explicit user question calls for one.

| Builder state | Support response | Do not do yet |
|---|---|---|
| Messy idea or scattered notes | Route to First PRD Walkthrough. Use the Product Ideation Workbook, Precode Idea Coach, Product Brief, and Conviction Packet as ordered steps inside that path. | Do not create a PRD, bead, or code. |
| Product Brief exists but evidence is weak | Ask the builder/instructor to name current workaround, primary hypothesis or learning target, strongest evidence, weakest assumption, smallest learning step, and whether to proceed, pause, narrow, or kill. | Do not treat excitement or online research as validation. |
| Conviction Packet exists | Bring the reviewed packet into Local Source Intake as evidence. | Do not route directly to PRD drafting or Claude Code implementation. |
| Approved PRD-like input plus Experience artifacts exist | Use `tasks/templates/BUILDER-EXPERIENCE-INGESTION-PACKET.md` before Claude Code creates one bounded bead. | Do not let raw discovery notes substitute for approved PRD-like input. |

Conviction means MVP-ready clarity, not validated demand. A good packet names intended user, painful before moment, better after moment, current workaround or evidence, primary hypothesis or learning target, strongest evidence, weakest assumption, MVP-ready first slice, not-yet list, smallest learning step, and sensitive surfaces.

Instructors own the learning and product-thinking layer:

- help builders move from rough ideas to prototype progress
- ask clarifying and challenging questions
- help the builder summarize evidence
- explain PrecodeOS concepts in plain language
- protect builder ownership of product decisions, approvals, and acceptance
- preserve the distinction between "prototype works" and "idea is validated"
- help builders turn messy notes into a Product Brief or Conviction Packet before PRD shaping

The Builder owns the product direction, decisions, approvals, and acceptance for their prototype.

The Builder should:

- explain the intended user, painful before moment, better after moment, and first useful slice in plain language
- distinguish MVP-ready conviction from validated demand
- make and approve product decisions, scope tradeoffs, non-goals, and acceptance calls
- use PrecodeOS prompts and evidence gates to stay oriented, bounded, and able to verify progress
- summarize what evidence supports continuing, narrowing, pausing, or changing direction
- ask instructors for product-thinking help when the idea, scope, or evidence is unclear
- ask support engineers for technical help when system setup, troubleshooting, or implementation blockers stop progress
- avoid treating "the prototype works" as proof that the idea is validated

Mentors are past guided cohort builders who help first-time builders navigate the cohort as guides, advisors, connectors, peers, and role models.

Mentors should:

- help builders build confidence by sharing lived experience from the guided cohort
- provide light product idea support without owning product direction, scope, approval, acceptance, or evidence interpretation
- help builders understand which role to ask for help: instructor for product thinking, support engineer for technical unblocking
- encourage builders through uncertainty, stuck points, and normal first-time-builder discomfort
- model good PrecodeOS habits such as asking clarifying questions, keeping scope small, and separating working prototypes from validated ideas
- connect builders to relevant cohort resources, examples, instructors, support engineers, or peers
- avoid replacing instructors, performing technical troubleshooting, or becoming the hidden product owner

Support engineers own technical support and unblocking when needed:

- help builders with system requirements installation and maintenance
- perform technical troubleshooting and diagnosis
- implement narrow technical fixes when a builder is blocked
- manage the escalation workflow, ensuring that issues are resolved promptly and efficiently
- explain the technical change plainly
- avoid owning product direction, scope, acceptance, or evidence interpretation

When routing is unclear, ask what decision is actually blocked. Product direction, scope, user evidence, and acceptance go back to the builder with instructor support. Cohort navigation and confidence can involve mentors. Local setup, repo state, validation failures, local runtime, auth, and implementation blockers belong with support engineers. PrecodeOS package defects or unclear official guidance should be escalated to the Precode maintainer or lead support channel.

Mentor involvement may be lightly noted when it materially affects builder confidence, navigation, or routing. Do not turn mentorship into heavy evidence overhead.

For cohort completion, do not count a working prototype as strong PrecodeOS evidence by itself. The Builder should also be able to explain the problem, user, narrowed first useful slice, at least one non-goal, what was verified or demoed, and what evidence supports continuing, narrowing, pausing, or changing direction. Use `tasks/templates/BUILDER-COMPLETION-EVIDENCE-PACKET.md` when the cohort needs a consistent completion snapshot.

## Repair Path For Incorrect Setup

If files were copied incorrectly, overwritten, moved, renamed, or edited casually:

1. Stop implementation.
2. Identify the symptom in plain English.
3. Re-read active memory if it exists.
4. Compare expected files against `docs/PRECODE-PACKAGE-FILE-INVENTORY.md`.
5. Use `docs/PRECODE-TROUBLESHOOTING.md` and `tasks/reference/RECOVERY-PROTOCOL.md`.
6. Explain the repair path before editing anything.
7. Validate before resuming.

Repair is not auto-repair. Do not delete evidence, reset the repo, or rewrite generated reports to make the state look clean.

## Close The Support Session

Do not create a separate support artifact by default. End by orienting the user to existing Precode surfaces:

- what was set up or adapted
- which checks passed or remain blocked
- whether source inputs were ingested, deferred, or named as the next blocker
- the current bead
- the next safe prompt
- what not to approve yet
- where to go for troubleshooting

Support can say:

```text
Your durable project state is in the Precode files, not in my notes. Start next time with session-start, ask the agent to explain the active bead, and stop if generated reports or chat confidence start acting like authority.
```

## Related Guides

- `docs/PRECODE-GUIDED-SETUP.md` for the public setup path
- `docs/PRECODE-TROUBLESHOOTING.md` for symptom lookup
- `docs/PRECODE-USER-GUIDE.md` for day-to-day use
- `docs/PRECODE-PACKAGE-FILE-INVENTORY.md` for the public package file dictionary
- `tasks/reference/RECOVERY-PROTOCOL.md` for conservative repair
- `tasks/reference/CLIENT-ENGAGEMENT-INTAKE-PROTOCOL.md` for client PRDs, external designs, backend plans, sprint plans, and existing codebases
