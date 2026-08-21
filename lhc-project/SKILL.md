---
name: lhc-project
description: Build, reorganize, and extend software or robotics projects with a maintainable layered architecture, isolated environments, staged validation, navigable README files, and mandatory experiment records. Use when scaffolding a repository, learning or cleaning up an unfamiliar codebase, implementing a feature, adding data pipelines or demos, documenting project structure, recording experimental results, or keeping README/status documentation synchronized after code changes.
---

# Develop Documented Projects

Build projects as an evidence-backed development loop. Treat architecture, executable entry points, tests, README navigation, and experiment history as one deliverable.

## Enforce the completion rule

Do not call a feature complete until all applicable items are done:

1. Implement the smallest end-to-end vertical slice.
2. Validate it at the highest practical level.
3. Create an EXP document containing commands, evidence, limitations, and artifacts.
4. Update every README or schema index made stale by the change.
5. Report what is verified, what remains a scaffold, and the next gate.

If runtime validation is blocked, document the blocker and label the feature `implemented, unverified`; never promote it to `verified`.

## Start with repository discovery

Before editing:

1. Locate repository boundaries, `AGENTS.md`, package manifests, lock files, root README files, configs, tests, scripts, and existing experiment conventions.
2. Inspect `git status` and preserve unrelated user changes.
3. Read existing README files from root toward the target module.
4. Find actual entry points and trace imports into reusable modules.
5. Identify external repositories, device documentation, schemas, generated assets, and runtime outputs.
6. Run cheap read-only checks to establish the baseline.

Prefer `rg --files`, `rg`, manifests, and focused file reads. Do not infer architecture solely from directory names.

Summarize the baseline as:

- What already works and has evidence.
- What exists but remains a scaffold or TODO.
- What is missing.
- Which environments and external systems are involved.
- Which source of truth governs paths, names, transforms, schemas, and versions.

## Design a layered project

Adapt this structure to the language and domain; do not reproduce empty folders mechanically:

```text
repository/
├── README.md                  # outcome, quick start, status, navigation
├── pyproject.toml/package.*  # installable package and dependency boundaries
├── Makefile/justfile         # stable developer commands
├── source/<package>/
│   ├── constants.*             # paths, names, transforms, schema constants
│   ├── domain/                 # domain behavior, models, algorithms
│   ├── controllers/            # control and state transitions
│   ├── sensors/                # external observations and synchronization
│   ├── integrations/           # ROS, APIs, devices, third-party adapters
│   ├── tasks/                  # formal task/environment definitions
│   └── utils/                  # genuinely shared utilities
├── scripts/
│   ├── validation/             # smoke and integration checks
│   ├── demos/                  # observable deterministic examples
│   ├── data/                   # collect, validate, convert
│   └── learning/               # train and evaluate
├── configs/                    # versioned experimental parameters
├── tests/                      # CPU/unit/regression tests
├── docs/
│   ├── README.md               # documentation index
│   ├── architecture.md         # stable system relationships
│   ├── data_schema.md          # versioned interfaces and units
│   └── experiments/            # append-only EXP evidence
├── assets/                     # source and generated assets, clearly separated
└── datasets/                   # ignored runtime data plus tracked README
```

Apply these boundaries:

- Keep scripts thin: parse arguments, initialize runtimes, and orchestrate workflows.
- Put reusable logic in the installable package.
- Centralize fragile constants instead of scattering paths, indices, frames, or transforms.
- Map cross-system arrays by stable names, not assumed numeric indices.
- Separate source assets from generated assets and record provenance/version.
- Keep large data and runtime outputs out of Git; track their schema and location.
- Separate simulator, training, conversion, CAD, ROS, or hardware environments when dependency stacks conflict.
- Pin versions that affect binary compatibility or data meaning.
- Preserve a compatibility wrapper only when existing commands need it; point new documentation to the canonical entry point.

## Develop through vertical slices

Avoid building every layer before anything runs. Use this order when applicable:

1. Load/parse: prove assets, configs, imports, or APIs resolve.
2. Smoke: start the runtime and exercise one component.
3. Single-side or single-item demo: establish one known-good path.
4. Multi-component integration: add the second side/device/service without changing the first path's semantics.
5. Data recording: reuse the validated control path and record actual commanded actions plus resulting observations.
6. Validation: add structural, temporal, visual, and success checks.
7. Conversion/training: operate on validated data in a separate environment.

At each slice, preserve a reproducible command. Prefer deterministic demos before generalized frameworks or parallel data generation.

## Use a validation ladder

Run the cheapest meaningful checks first, then climb only as required:

```text
static/schema checks
    -> CPU unit tests
    -> asset/import smoke test
    -> headless integration
    -> GUI visual inspection
    -> short recording
    -> long-sequence validation
    -> downstream conversion/reload
```

Record exact commands and outputs. Distinguish:

- `scaffold`: interface exists but intentionally raises TODO/not implemented.
- `implemented`: code path is complete but runtime evidence is unavailable.
- `verified`: the relevant test or runtime command passed.
- `limited`: verified under stated conditions with a known limitation.

Never describe a target command as currently runnable unless it was executed or its prerequisites were independently verified.

## Maintain an environment boundary

When tools have incompatible dependency stacks:

1. Inventory Python/runtime/GPU/driver constraints.
2. Create one named environment per responsibility, such as simulation, CAD, dataset conversion, and training.
3. Keep simulator-owned packages out of generic project dependencies when the simulator manages them.
4. Add installation and verification commands to the relevant folder README.
5. Record package versions in EXP documents.
6. Test the interpreter path explicitly before long jobs.

Do not modify another project's environment merely because it already contains a useful package.

## Build a README hierarchy

Use README files as navigation and operational contracts, not as duplicated design essays.

### Root README

Include:

- Project outcome in one paragraph.
- Current verified capabilities and important limitations.
- Minimal environment setup.
- Fastest known-good command sequence.
- Compact project tree linking to useful folders.
- Data/schema and external dependency links.
- Status table using the standard status vocabulary.

### Folder README

Create one only for a folder with a distinct workflow or interface. Include:

- Purpose and ownership boundary.
- Useful files/entry points and their status.
- Inputs, outputs, schema, and side effects.
- Minimal commands.
- Preconditions and environment name.
- Known limitations and link to canonical detailed docs.

Typical useful README locations are `scripts/`, `configs/`, `datasets/`, `tests/`, `docs/`, and complex integration modules.

### Documentation index

Use `docs/README.md` to link stable design documents and EXP records. Do not duplicate their full contents. Group EXP records by date or feature and show their conclusion/status in one line.

### Avoid README drift

- Keep each fact in one canonical file and link to it elsewhere.
- Update status tables when evidence changes.
- Update command paths after moving scripts.
- Update project trees after adding useful folders or canonical entry points.
- Avoid exact test counts unless the project commits to updating them after every run.
- Mark future commands explicitly as targets.

## Generate an EXP document after every feature

Treat feature completion, bug resolution, environment stabilization, dataset collection, performance tuning, and external integration as EXP-producing events.

### Select the path

Respect an existing established convention such as `docs/notes/`. Otherwise create:

```text
docs/experiments/EXP-YYYYMMDD-NNN-<short-slug>.md
```

Determine `NNN` by scanning records for that date and choosing the next integer. Use lowercase hyphenated slugs. Never overwrite a previous EXP record; append a correction section or create a new record.

### Write the EXP record

Use this template and remove inapplicable fields:

```markdown
# EXP-YYYYMMDD-NNN: <feature or experiment>

## Conclusion

State the outcome first: verified, implemented/unverified, failed, or limited.

## Objective

Describe the user-visible or research objective and acceptance criteria.

## Context

- Repository revision/branch:
- Environment/interpreter:
- Important package/runtime versions:
- Hardware/GPU/driver/external service:
- Input assets or datasets:

## Changes

List changed modules and explain interface or behavior changes, not raw diffs.

## Reproduction

```bash
# exact commands from repository root
```

## Results

Record tests, measurements, shapes, frame counts, timestamps, screenshots, or observable behavior.

## Artifacts

List paths/URIs, sizes, schema versions, hashes, checkpoints, or generated assets.
Do not commit large artifacts unless the repository policy permits it.

## Limitations and failures

Describe known failure modes, invalid data, unverified assumptions, and conditions under which results hold.

## Decisions

Record non-obvious choices and rejected alternatives that future developers might otherwise repeat.

## Next gate

Name the smallest next validation or feature step.
```

Use evidence, not a chronological diary. Include failed attempts only when they explain a decision, limitation, or reproducibility hazard.

### Synchronize documentation immediately

After writing the EXP record, inspect the change and update all applicable locations:

1. Add the EXP link and one-line conclusion to `docs/README.md`.
2. Update the target module/folder README status and runnable commands.
3. Update `scripts/README.md` when an entry point is added, moved, deprecated, or verified.
4. Update `tests/README.md` when test scope or invocation changes.
5. Update `configs/README.md` when a tracked configuration is added or versioned.
6. Update `datasets/README.md` and the canonical schema when data layout or collection behavior changes.
7. Update the root README only when user-visible capability, setup, quick start, project tree, or major limitation changes.
8. Update code comments/docstrings that now contradict the implementation.

Perform this synchronization in the same change as the feature. Do not defer it to a later cleanup task.

## Apply schema discipline

For data-producing projects:

- Define shape, dtype, units, coordinate frames, ordering, timestamps, action semantics, and success meaning.
- Store stable names alongside arrays.
- Version the schema when semantics change, not only when shapes change.
- Validate episodes/files independently before batching or training.
- Record collection mode and assists in metadata; never silently mix fundamentally different data.
- Keep conversion scripts deterministic, local by default, and non-overwriting unless explicitly requested.
- Reload converted output with the downstream library before declaring conversion verified.

## Finish every development request with an audit

Before handing off:

1. Run `git diff --check` on changed text files.
2. Run proportional tests and retain concise evidence.
3. Inspect `git status` and identify unrelated pre-existing changes.
4. Confirm every new README link resolves.
5. Search changed feature names and old entry-point paths for stale documentation.
6. Confirm an EXP record exists for the completed feature.
7. Confirm relevant README indices and statuses reference it.
8. State large/untracked artifacts and whether they are reproducible.

Lead the final response with the achieved outcome. Link the canonical files, report validation evidence, state limitations, and give only the next useful command or gate.

## Avoid these failure modes

- Creating an attractive project tree with no executable vertical slice.
- Putting runtime orchestration and reusable logic in one giant script.
- Copying third-party examples without identifying hardware-only behavior.
- Installing conversion/training dependencies into a fragile simulator environment.
- Hardcoding joint, column, or device indices across systems.
- Recording observations but not the action actually applied.
- Calling a scaffold `available` because its CLI exists.
- Maintaining several README copies of the same schema.
- Reporting only successful tests while omitting runtime limitations or filtered failures.
- Finishing code first and promising to write the EXP/README updates later.
