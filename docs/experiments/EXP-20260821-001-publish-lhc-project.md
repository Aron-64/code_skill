# EXP-20260821-001: Publish `lhc-project`

## Conclusion

Verified. The complete `lhc-project` skill was copied into this repository, and both source files match the originals byte-for-byte.

## Objective

Publish the existing `lhc-project` skill in `Aron-64/code_skill` without changing its instructions or OpenAI interface metadata.

## Context

- Repository branch: `publish-lhc-project`
- Source directory: `/home/robot/.codex/skills/lhc-project`
- Target directory: `lhc-project/`
- Runtime requirements: none; the skill contains instructions and metadata only

## Changes

- Added `lhc-project/SKILL.md` with the complete skill instructions.
- Added `lhc-project/agents/openai.yaml` with its display metadata and default prompt.
- Added repository navigation and installation instructions.

## Reproduction

```bash
git clone https://github.com/Aron-64/code_skill.git
cd code_skill
find lhc-project -maxdepth 3 -type f -print | sort
sha256sum lhc-project/SKILL.md lhc-project/agents/openai.yaml
```

## Results

The copied files have the following SHA-256 hashes:

- `lhc-project/SKILL.md`: `98509266eeadd56fdf297582c766afae479164461e5716557c3a1e25cc988936`
- `lhc-project/agents/openai.yaml`: `a5dbfedbd0b045dc33a271b72eb44ca73cc857fe51e2bb57107cc367da715a02`

## Artifacts

- `lhc-project/SKILL.md`
- `lhc-project/agents/openai.yaml`

## Limitations and failures

No runtime workflow was executed because this release copies an instruction-only skill with no scripts or runtime dependencies.

## Decisions

The complete skill directory is kept under `lhc-project/` so the repository can host additional skills later without changing this skill's internal structure.

## Next gate

Install the published directory in a clean Codex environment and confirm `$lhc-project` appears and loads successfully.
