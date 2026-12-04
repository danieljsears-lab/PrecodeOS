# PrecodeOS -- Bootstrap Closeout Protocol
<!-- ANCHOR: bootstrap-closeout-protocol -->

> AUTHORITY: Final staged closeout contract for PrecodeOS bootstrap adoption, existing-project adaptation planning, package upgrade preview, safe existing-file refresh, support-assisted recovery guidance, and narrowly approved package copy actions.
> NOT_AUTHORITY: Active memory, target-project truth, broad installer behavior, owner-file adaptation approval, dirty package-file replacement, hook installation, CI mutation, app commands, app-code edits, release channels, package-manager behavior, rollback automation, task selection, PRD approval, bead activation, or generated evidence truth.
> LOAD_WHEN: A user, support engineer, maintainer, or agent needs the final P0 bootstrap lane behavior after Bootstrap Confidence, Existing Repo Intake, manifest preview, supervised setup plan, and supervised setup apply.
> CLASS: reference

Creator: Dan Sears / Recode
License: Apache-2.0

## Persistent package baseline

Existing-file refresh also requires the target-local package metadata file `.precode/package-baseline.json`. It records verified source hashes from fresh approved setup or approved package-owned refresh. A target file is refreshable only when it matches that baseline and differs from the current source. A file differing from both is preserved as a committed customization. Missing, malformed, stale, or unsupported baseline metadata blocks refresh; Git cleanliness, `HEAD`, the source tree, and refresh audit reports never establish a baseline. Baseline updates merge only verified copied/current package hashes and never erase evidence for preserved customizations. Preview remains read-only, RF-ID approval remains mandatory, and the target and baseline hashes are revalidated before apply.
Copyright: (c) 2026 Dan Sears / Recode
Document version: v0.2.0
Last updated: 2026-10-01

## Purpose

The Bootstrap Closeout Protocol finishes the P0 Installer / Bootstrap Experience without creating a broad installer.

It answers four setup questions:

```text
How should an existing project plan owner-file adaptation?
What package upgrade state is visible before mutation?
What recovery guidance should support give when setup is partial or confusing?
Which missing package-owned files may be copied after explicit action approval?
```

All preview and guidance modes are non-mutating generated evidence. They do not approve setup mutation, owner-file adaptation, package updates, hook installation, CI changes, app commands, app-code edits, executable release-channel behavior, package-manager behavior, or rollback automation.

## Commands

Use npm as the canonical agent-operated path after source and target are clear. Local Python modes remain the transparent advanced fallback:

```bash
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --existing-project-adaptation-plan
npx @precodeos/precodeos fast-setup-preview --target <target-project-root>
npx @precodeos/precodeos fast-setup-apply --target <target-project-root> --approve-action <SP-ID|UP-ID>
npx @precodeos/precodeos upgrade-preview --target <existing-precode-root>
npx @precodeos/precodeos update-plan-preview --target <existing-precode-root>
npx @precodeos/precodeos apply-package-owned --target <existing-precode-root> --approve-action <UP-ID>
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --upgrade-preview
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --update-plan-preview
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --refresh-existing-preview
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --refresh-existing-preview --apply-refresh-existing --approve-action <RF-ID>
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --fast-verified-setup-preview
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --fast-verified-setup-apply --approve-action <SP-ID|UP-ID>
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --recovery-guidance
```

Npm is the canonical agent-operated acquisition and setup path. Its previews delegate to non-mutating Bootstrap evidence; apply delegates only explicitly approved current `SP-ID` or `UP-ID` copy actions. GitHub/local Python is the advanced fallback. No PrecodeOS command may treat a registry version or `latest` as overwrite permission, adapt owner files without separate approval, mutate CI or hooks, automate rollback, choose work, approve PRDs or beads, or make generated output authoritative.

For existing Precode targets, missing package-owned files marked `review_package_copy_candidate` may be copied only by explicit action ID:

```bash
python3 scripts/bootstrap-check.py --source <precode-package-root> --target <target-project-root> --upgrade-preview --apply-upgrade-preview --approve-action <UP-ID>
```

Structured output is available with `--json`. Generated evidence remains explicit and source-side only through `--write-evidence`; the helper must not write target files unless an apply mode is explicitly requested.

## Existing-Project Adaptation Plan

`--existing-project-adaptation-plan` applies to targets with app code, docs, CI, product history, or active work.

It must:

- route the target through Existing Repo Intake before any owner-file edit
- identify owner-file creation or adaptation candidates
- preserve existing project truth and conflicts
- defer package copying, hooks, CI, app commands, and app-code edits
- require explicit user approval for each owner-file adaptation

The plan is not copy approval or edit approval.

## Package Upgrade Preview

`--upgrade-preview` applies to targets that already contain Precode active memory.

For support-assisted upgrades of an existing Precode target with important active work, known local package edits, or unclear recovery state, prefer a clone-first preview: preserve the current environment as the backup, run `--upgrade-preview` against a fresh clone, and review dirty or customized paths before any approved copy action. This is a support safety posture, not rollback automation or package-update permission.

Updater compatibility policy is governed by `tasks/prds/PRD-041-npm-updater-evidence-and-compatibility-policy.md`. Compatibility exists only as review evidence when upgrade preview has source/target confirmation, package-state classification, release-reference metadata, dirty-path lists, identity-collision checks, deferred package-development identities, candidate `UP-ID` actions, and explicit non-authority warnings. Update-plan preview is governed by `tasks/prds/PRD-042-npm-update-plan-preview.md`; it adds grouped planning evidence, same-session freshness, optional registry metadata status, and validation prompts. Approved npm package-owned apply is governed by `tasks/prds/PRD-047-npm-approved-package-owned-apply.md` and stays limited to delegated Python upgrade apply for explicit approved `UP-ID` values.

## npm Update Plan Preview

`--update-plan-preview` applies to targets that already contain Precode active memory. It implies upgrade-preview evidence and adds an `npm_update_plan_preview` object.

The plan must include:

- package-state classification
- advisory release-reference metadata
- updater compatibility policy metadata
- optional registry metadata status with `registry_lookup_performed: false` and `dist_tag_resolution_performed: false`
- action summary counts
- grouped current `UP-ID` lists for candidate package copy, manual review, blocked, and deferred actions
- coupled package review groups that identify related action IDs and require the group to be reviewed together before any separate copy approval
- same-session freshness requirement
- validation prompts
- next manual gate
- generated-evidence and non-authority warnings

The plan is not copy approval, package update permission, npm apply behavior, registry freshness, dist-tag resolution, release-channel behavior, package-manager behavior, rollback automation, owner-file adaptation approval, or generated-output authority.

When multiple package-owned actions belong to the same declared file group, update-plan preview must expose that relationship as review evidence. Grouping does not create a bulk-apply permission: each eligible `UP-ID` remains subject to the current preview, explicit approval, and the existing Python apply refusal rules.

## Safe Existing-File Refresh

`--refresh-existing-preview` compares only files present in both the public PrecodeOS source checkout and an existing Precode target. It resolves Git from the enclosing repository, including when the Precode target is a repository subdirectory, and produces `RF-*` actions for existing package-owned files that differ and are clean according to current target Git evidence. Current Git cleanliness does not establish that a differing file has never been customized and committed; approved setup and approved refresh establish persistent package-baseline provenance for future refreshes. Older installs without a baseline may use `--legacy-baseline-preview`, which classifies every package-owned path and remains read-only. `--apply-legacy-baseline` requires explicit approval for every eligible `LB-*` action, a non-trivial operator attestation, and target-hash revalidation before writing the baseline. The attestation accepts present-state provenance only; it does not prove historical pristine state. Missing legacy package files remain excluded from baseline adoption and must first be copied through explicit non-overwriting `UP-*` actions. Such missing-file copies may proceed while other package files differ, but dirty owner edits, ambiguous paths, identity collisions, and overwrites remain blocked. After copying, rerun legacy-baseline preview/apply to establish a complete baseline. It excludes user-created files, locally modified files, owner and active-memory files, app files, generated or sensitive files, PRDs, beads, hooks, and CI.

`--apply-refresh-existing` requires a fresh preview and explicit `--approve-action <RF-ID>` values. It may replace only approved existing package-owned files whose target hashes still match the preview. It refuses unknown Git state, local modifications, path changes, missing files, uncertain ownership, and all protected surfaces. It is separate from `--apply-upgrade-preview`, which remains limited to approved missing package-owned files.

After apply, the command runs the relevant local Precode validation checks, reruns the refresh preview, and writes `logs/precode-refresh-audit.md`. If that path is already occupied, it preserves the existing file and writes the report to a temporary external path. The report records source and target provenance, action IDs, planned/approved/refreshed/skipped/blocked files, before/after hashes, validation results, residual differences, and recovery guidance.

The audit report is generated evidence only. It does not approve a future refresh, become package or project authority, authorize rollback, or replace source Markdown and protocols.

Upgrade preview is ID-aware for PRD and bead Markdown files. It reads incoming `prd_id` / `bead_id` values and target IDs before proposing copy actions. If an incoming package file declares an ID that already exists at another target path, the action must be `blocked_identity_collision`, name the incoming path, incoming ID, and existing target path, and remain non-copyable.

For existing Precode targets, package development PRDs and beads are not normal upgrade-copy material. Preserve target PRDs and beads; copy only `tasks/prds/PRD-000-template.md`, schema/reference files such as `tasks/prds/PRD-SHARD-SCHEMA.md` and `tasks/beads/BEAD-SCHEMA.md`, or other non-identity package files when they are marked copyable. Do not auto-renumber incoming beta PRDs or beads.

It must classify package state as one of:

| Classification | Meaning |
|---|---|
| `clean` | No dirty package-owned files were detected; missing package-owned files may still need explicit copy approval. |
| `dirty_package_edits` | Package-owned files differ from the source package and require manual review before update mutation. |
| `dirty_project_or_owner_edits` | Owner or active-memory surfaces differ from package templates or are missing; preserve project truth and review manually. |
| `mixed_or_unknown` | Package-owned files and owner/project surfaces both need review, or path shape is unclear. |
| `blocked` | Source, target, or target kind prevents safe preview. |

Preview actions use stable IDs and categories:

| Category | Meaning |
|---|---|
| `current` | Target package-owned file matches the source package. |
| `review_package_copy_candidate` | Missing package-owned file may be copied after explicit approval. |
| `manual_package_review` | Existing package-owned path differs or has a path-type conflict; do not overwrite automatically. |
| `preserve_owner_edit` | Owner or active-memory surface differs from the package template; preserve and review manually. |
| `review_owner_creation_candidate` | Owner or active-memory surface is missing; create only from confirmed target truth. |
| `preserve_existing` | Existing target material should stay in place. |
| `deferred` | Hooks, CI, or other out-of-scope setup remains a separate approval path. |
| `deferred_package_dev_identity` | Package development PRD/bead file is missing in the target but is not an upgrade-copy candidate. |
| `blocked_identity_collision` | Incoming PRD/bead ID already exists at a different target path; preserve target identity and do not copy. |

## Upgrade Apply

`--apply-upgrade-preview` is deliberately narrow. It may copy only approved `review_package_copy_candidate` actions when all are true:

- target kind is `existing_precode`
- preview state is not `dirty_package_edits`, `mixed_or_unknown`, or `blocked`
- each approved ID exists in the current upgrade preview
- each approved action is for a missing package-owned file
- the source file exists and the target path does not exist

It must refuse dirty package states, unknown action IDs, non-copy actions, identity-collision actions, package dev PRD/bead copy actions, existing target paths, owner-file adaptation, overwrites, hooks, CI, app commands, app-code edits, executable release-channel behavior, package-manager behavior, rollback automation, registry lookup, dist-tag resolution, and channel selection.

The package keeps fixture coverage for these upgrade-apply refusals in `scripts/bootstrap-check.py --self-test`, including missing approval, unknown IDs, dirty or unknown package state, missing source files, and overwrite refusal. The fixtures are regression evidence only; they do not approve package updates or dirty-file replacement.

## Recovery Guidance

`--recovery-guidance` gives support-assisted next steps for partial or confusing setup states. It includes setup diagnosis, validation-after-apply, and forbidden next actions so a support helper can separate wrong source/target, fresh setup, existing project intake, existing Precode refresh, missing reusable setup support files, recovery, first-session orientation, and product work.

When required reusable setup support files are missing from an existing Precode target, recovery guidance should route to package-owned refresh and validation. Approve only current `UP-ID` actions for missing package-owned schema/template files, then run `bash scripts/validate-memory.sh` before normal Precode work resumes.

It must not automate rollback, run destructive cleanup, overwrite dirty files, install hooks, change CI, create a new setup command, create a support-only setup path, approve setup/update mutation, approve product work, or treat generated preview output as authority.

## Guardrails

- Preview output is generated evidence only.
- Existing projects must complete Existing Repo Intake before owner-file adaptation or package copy decisions.
- Dirty package-owned files require manual review; they are not safe update candidates.
- Owner and active-memory files preserve project truth and are never automatically adapted.
- Target PRD and bead IDs are project truth; package refresh must not manufacture duplicate IDs or auto-renumber incoming files.
- Hooks and CI require separate explicit approval.
- No command in this protocol creates executable release channels, package-manager semantics, registry behavior, optional-pack installation, or rollback automation.
- The optional npm `precodeos` entry must remain a setup/upgrade/update-plan preview surface plus approved package-owned copy delegation, not a postinstall mutation path, broad updater, executable release channel, package-manager flow, registry freshness source, dist-tag resolver, channel selector, or support-only hidden install process.

## Builder Prompt

```text
Close out PrecodeOS bootstrap safely.
Use the PrecodeOS checkout as the source and my project folder as the target.
Run the relevant non-mutating preview first: existing-project adaptation plan, upgrade preview, or recovery guidance.
Do not copy, edit, overwrite, install hooks, change CI, run app commands, adapt owner files, define executable release channels, provide package-manager behavior, or automate rollback.
If a missing package-owned file can be copied, show the action ID and wait for my explicit approval.
Treat all preview output as evidence only, not authority or permission to mutate.
```
