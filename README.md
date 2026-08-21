# code_skill

Reusable coding-agent skills.

## Available skills

| Skill | Status | Purpose |
| --- | --- | --- |
| [`lhc-project`](lhc-project/) | verified | Build and extend documented software or robotics projects with layered architecture, staged validation, README synchronization, and EXP evidence records. |

## Install `lhc-project`

Clone this repository, then copy the complete skill directory into your user-level skills folder:

```bash
git clone https://github.com/Aron-64/code_skill.git
mkdir -p ~/.agents/skills
cp -a code_skill/lhc-project ~/.agents/skills/
```

Restart Codex if the newly installed skill does not appear automatically. Invoke it with `$lhc-project`.

## Documentation

- [Experiment and publication records](docs/README.md)
