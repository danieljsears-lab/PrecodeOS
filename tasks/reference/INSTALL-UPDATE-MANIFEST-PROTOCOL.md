# PrecodeOS -- Install/Update Manifest Protocol
<!-- ANCHOR: install-update-manifest-protocol -->

> AUTHORITY: Non-mutating install/update manifest and dry-run preview workflow for explaining candidate PrecodeOS setup actions before any target-project mutation.
> NOT_AUTHORITY: Active memory, installer approval, target-project truth, release channels, package-manager semantics, rollback automation, copy permission, update permission, task selection, PRD approval, bead activation, or generated evidence truth.
> LOAD_WHEN: A user, support engineer, or agent needs to preview what PrecodeOS would consider copying, adapting, preserving, excluding, blocking, or deferring after Bootstrap Confidence and before any supervised setup mutation.
> CLASS: reference

Creator: Dan Sears / Recode
License: Apache-2.0
Copyright: (c) 2026 Dan Sears / Recode
Document version: v0.1.5
Last updated: 2026-08-04

## Purpose

The Install/Update Manifest Protocol gives PrecodeOS one more trust layer between read-only Bootstrap Confidence and any future mutating setup flow.

It answers:

```text
What would PrecodeOS consider doing, and what must stay stopped, before I approve setup changes?
```

This protocol is intentionally non-mutating. It produces a dry-run preview of setup action categories and keeps every result as generated evidence only. It does not copy files, adapt owner files, install hooks, change CI, create active memory, run app commands, write app code, define executable release channels, update packages, install a CLI, or provide rollback automation.

## Command

Use the preview from the PrecodeOS package checkout after Bootstrap Confidence:

```bash
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --preview-manifest
```

Structured output is available with:

```bash
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --preview-manifest --json
```

Generated evidence remains explicit and source-side only:

```bash
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --preview-manifest --write-evidence
```

`--write-evidence` writes only the Bootstrap Confidence evidence files under the PrecodeOS package source:

- `logs/bootstrap-check.json`
- `logs/bootstrap-check.md`

The helper must not write to the target project.

Bootstrap Confidence output also includes setup diagnosis fields before the preview. Use source/target clarity, target state, partial setup classification, recommended route, validation-after-apply, and forbidden next actions to decide whether manifest preview is the right next layer or whether the state should route to Existing Repo Intake, package-owned refresh, recovery guidance, or first-session orientation. Diagnosis is generated evidence only and does not approve copying, repair, rollback, commands, setup/update mutation, product work, or package-manager behavior.

After preview, use the supervised setup plan when the user needs a checklist before approving any manual setup work:

```bash
npm view @precodeos/precodeos version
npx @precodeos/precodeos setup-preview --target <target-project-root>
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --supervised-setup-plan
```

The supervised setup plan is governed by `tasks/reference/SUPERVISED-SETUP-PLAN-PROTOCOL.md`. The optional npm command delegates to the same plan from the package source only after the external availability preflight succeeds. If npm is unavailable, unverified, returns 404, or fails on a live call, use the Python/local checkout command. It is still non-mutating generated evidence and does not approve copying, owner-file edits, overwrites, hooks, CI changes, active-memory edits, app commands, app-code edits, registry freshness, dist-tag resolution, release-channel behavior, or package-manager behavior.

The final bootstrap closeout modes are governed by `tasks/reference/BOOTSTRAP-CLOSEOUT-PROTOCOL.md`. Use `--existing-project-adaptation-plan` for non-mutating owner-file adaptation planning in existing projects, `--upgrade-preview` for existing Precode package-state comparison plus advisory local release-reference metadata, `--update-plan-preview` for grouped read-only update planning over current `UP-ID` evidence, `--recovery-guidance` for partial setup support, and `--apply-upgrade-preview --approve-action <UP-ID>` only for explicitly approved missing package-owned files. The optional npm `apply-package-owned` command delegates to that Python apply path and is governed by `tasks/prds/PRD-047-npm-approved-package-owned-apply.md`.

## Required Preview Shape

The preview output should include:

- `manifest_kind`: `install_update_dry_run_preview`
- `status`: `pass`, `warning`, or `blocked`
- `source_root`
- `target_root`
- `target_kind`
- `action_categories`
- `actions`
- `writes_by_default`: `false`
- `target_mutation_allowed`: `false`
- `generated_evidence_only`: `true`
- `not_authority_for`
- `next_setup_gate`

Each action should include:

- `category`
- `path`
- `reason`
- optional `group`

## Action Categories

| Category | Meaning |
|---|---|
| `copy_candidate` | A path may be copied later by a supervised setup plan after explicit user approval. |
| `adapt_candidate` | A path needs project-specific review or adaptation before use, especially owner files or conflicts. |
| `preserve_existing` | Existing target material should be preserved while the user decides whether this is setup, repair, or update work. |
| `exclude` | A path or pattern must stay out of setup copying. |
| `blocked` | Setup preview cannot proceed safely until source, target, or stop-condition issues are resolved. |
| `deferred` | A possible future action is deliberately outside this preview slice. |

## Branch Rules

| Target state | Preview behavior |
|---|---|
| Missing source, missing target, or same source/target | Mark setup actions as `blocked`. |
| Empty target | Show public file-group copy candidates, including `.gitignore`, and owner-file adaptation candidates after user approval. |
| Nearly empty target | Preserve or adapt existing minimal material such as `.gitignore` or `README.md`; ignore excluded top-level local/cache/tooling folders for target-kind classification; show remaining supervised candidates. |
| Existing project | Defer copying and adaptation until Existing Repo Intake runs and conflicts are reviewed. |
| Existing Precode target | Preserve existing Precode material and validate memory before setup, repair, or update decisions. |

## Repair Or Stable-Fix Signals

If an existing target looks like setup, repair, or update work, keep the manifest preview non-mutating. Use `stable_fix_eligibility` from `scripts/next-step.py --json` only as an advisory route:

- `eligible_stable_fix` means the current bead may continue inside its approved owner file and validation path.
- `needs_evidence` means validation or owner-file proof is missing.
- `recovery_repair` means stop setup/update interpretation and use the Recovery Protocol.
- `broader_change` means a supervised setup plan, release-readiness note, PRD, or normal bead is needed.

The classifier must not turn manifest output into copy permission, owner-file adaptation approval, install permission, package update behavior, rollback automation, executable release-channel behavior, hook setup, CI setup, active-memory edits, or app-code edits.

## Guardrails

- Manifest preview output is generated evidence only.
- It must not approve mutation.
- It must not copy files.
- It must not overwrite target material.
- It must not install Git hooks.
- It must not add or change GitHub Actions.
- It must not edit active memory.
- It must not run app commands.
- It must not write app code.
- It must not read or print secret file contents.
- It must not define executable release channels, package-manager updates, rollback automation, or an installable `precode` CLI. Stable/latest/pinned language may appear only as advisory release-reference metadata in upgrade preview and must not approve mutation. Updater compatibility policy is governed by `tasks/prds/PRD-041-npm-updater-evidence-and-compatibility-policy.md` and remains evidence interpretation only. Update-plan preview is governed by `tasks/prds/PRD-042-npm-update-plan-preview.md` and remains grouped generated evidence only.
- It must not treat the optional npm `precodeos` preview entry as copy permission, setup approval, executable release-channel behavior, package-manager update behavior, broad install behavior, or target-project mutation. The separate `fast-setup-apply` command is only transparent delegation for explicit current `SP-ID` or `UP-ID` copy actions, and `apply-package-owned` remains approved missing package-owned copy delegation for explicit current `UP-ID` values.
- It must route existing projects through Existing Repo Intake before any copy or owner-file adaptation becomes actionable.
- It must route package upgrades through Bootstrap Closeout before any existing Precode target receives missing package-owned files. An approved apply may copy only explicit, non-overwriting `review_package_copy_candidate` actions even when other package files differ; it must continue to refuse dirty owner edits, identity collisions, overwrites, and mixed mutation requests. `npm Update Plan Preview` may group current preview evidence, and `npm Approved Package-Owned Apply` may delegate approved `UP-ID` package-owned copy actions without creating package-manager behavior.

## Next Setup Layer

The next non-mutating layer is the supervised setup plan. It converts preview categories into action IDs, approval gates, exclusions, blockers, and validation steps without making any action executable or approved.

## Builder Prompt

```text
Run the PrecodeOS install/update manifest preview after Bootstrap Confidence.
Use the PrecodeOS checkout as the source and my project folder as the target.
Do not copy, edit, install hooks, change CI, run app commands, create active memory, or write app code.
Show copy candidates, adaptation candidates, preserved existing paths, exclusions, blockers, and deferred actions.
Treat the preview as evidence only, not permission to mutate.
```
