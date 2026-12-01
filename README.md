# solidcraft-kickstarter

A Claude skill for hardware / CAD projects: one workflow from project kickoff to parametric SolidCraft revisions and STEP / 3MF export.

Türkçe: [README.tr.md](README.tr.md) · Sibling for Fusion 360: [fusion-kickstarter](https://github.com/kalkanozgur/fusion-kickstarter)

| Mode | What it does |
|---|---|
| A — Project start | English-named modular skeleton (firmware / pcb / mechanical / software / research), README EN+TR, `CLAUDE.md`, `HANDOFF.md`, devlog, CHANGELOG, ADR, git (+ optional LFS). Project documents in English or Turkish (`DOC_LANG`) |
| B — SolidCraft parametric | Step-by-step, approval-gated design revisions via the SolidCraft MCP: working copy + checkpoints, parameters, `measure` / interference / clearance checks, parameter walks, STEP export + exact comparison, designs kept as diffable JSON, small recipe library |

Mode B writes into the structure Mode A creates (`mechanical/cad/<model>.json` + `<model>.md`, `mechanical/export/step/`, devlog, ADR, HANDOFF).

## Requirements
- Claude (desktop app / Claude Code) with access to your computer
- SolidCraft with its MCP server connected (for Mode B)
- `git` (optional `git lfs`)

## Install
**Claude app:** download `solidcraft-kickstarter.zip` from [Releases](../../releases) → Settings → Capabilities → Skills → Upload.

**Claude Code:**
```bash
git clone https://github.com/kalkanozgur/solidcraft-kickstarter ~/.claude/skills/solidcraft-kickstarter
```

## First run
Claude asks once for:
| Setting | Meaning |
|---|---|
| `ROOT` | Your projects root folder |
| `DOC_LANG` | `en` or `tr`: language of the documents written into projects |
| `RECIPE_LIB` | Where to keep the shared recipe library (seeded from `recipes/`) |
| `LOG_ROOT` | Optional: per-session logs |

Put them in your global `CLAUDE.md` / memory to skip the question.

## Layout
```
SKILL.md                            # router + shared rules + mode A↔B mapping
references/project-skeleton.md      # Mode A templates
references/solidcraft-workflow.md   # Mode B rules
references/session-log.md           # optional session log
recipes/                            # SolidCraft command recipes (INDEX.md + *.json)
```

## License
MIT, see [LICENSE](LICENSE).
