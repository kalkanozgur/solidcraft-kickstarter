---
name: solidcraft-kickstarter
description: Parametric model revisions, checks and STEP/3MF export through the SolidCraft MCP, with an optional hardware project skeleton. Use when working on a SolidCraft design. Use its project skeleton only when the user names this skill.
---

# SolidCraft Kickstarter — project + model workflow

Two modes, one project layout. The folders Mode A creates decide where Mode B's outputs go.

| Mode | Trigger | Guide |
|---|---|---|
| **A — Project start** | The user names this skill and asks for a project skeleton, a new module or a handoff file | `references/project-skeleton.md` |
| **B — SolidCraft parametric** | Design revision, checks, STEP/STL/3MF export, recipe library | `references/solidcraft-workflow.md` |
| Session log (optional) | End of a session that changed a model or files, if `LOG_ROOT` is set | `references/session-log.md` |

Read only the guide you need; never load them all.

## Settings (ask on first use, never again in the same session)
| Name | Meaning | Example |
|---|---|---|
| `ROOT` | Root folder of projects | `C:\Users\<name>\Projects`, `~/projects` |
| `DOC_LANG` | Language of the documents written into a project: `en` or `tr`. README is always EN + TR | `en` |
| `RECIPE_LIB` | Shared SolidCraft recipe library across projects. If empty, copy this skill's `recipes/` there | `C:\Users\<name>\Documents\solidcraft-recipes` |
| `LOG_ROOT` | (Optional) Claude session logs. Empty → no session log, project devlog only | `C:\Users\<name>\Documents\Claude\Logs` |

Take them from the user's CLAUDE.md / memory / project instructions if given there. An existing project's `CLAUDE.md` > General > Language overrides `DOC_LANG`.

## Shared rules
- **Don't assume, ask.** Decisions via option cards (AskUserQuestion): title `[Topic] short question`, 2–3 real options with the recommended one first, then `Remind / Skip` last. Skip or no answer → state the assumption in the next message and add it to the devlog (and session log, if any) under `Assumptions`.
- **Step by step:** short tabular report after each step. Ask before overwriting, deleting or exporting over a file, and before expensive design decisions; routine, reversible steps go ahead.
- Folder and file names English, kebab-case, ASCII only. Documents in `DOC_LANG`; README EN + TR. Chat reports follow the user's language.
- SI units; mechanical mm, angles °, tolerances ±. Dates ISO `YYYY-MM-DD`.
- Never overwrite the original: `file.save_as` a working copy, a new revisioned file on disk.
- SolidCraft MCP not reachable → stop; tell the user to start SolidCraft (or the MCP server) and reconnect. A headless session is fine for checks, but the user can't watch it: say so.

## Mode A ↔ Mode B mapping
| Mode B output | Place in the project |
|---|---|
| Design file (plain JSON, diffable) | `mechanical/cad/<model>.json` |
| Model document (parameter table, timeline, checks, revisions) | `mechanical/cad/<model>.md` |
| Build / walk / check scripts for this project (`{"commands": [...]}`) | `mechanical/cad/scripts/YYYY-MM-DD_<topic>.json` |
| Reusable recipes | `RECIPE_LIB/` + `RECIPE_LIB/INDEX.md` |
| STEP | `mechanical/export/step/<slug>_<part>_rNN.step` |
| STL / 3MF | `mechanical/export/stl/`, `mechanical/print/3mf/` |
| Progress summary (3–5 lines) | `docs/devlog/YYYY-MM-DD.md` |
| Expensive design decision (material, assembly method, split) | `docs/decisions/ADR-XXXX-<topic>.md` |
| Release note | `CHANGELOG.md` → `cad(mech): …` |
| End-of-session handoff | `HANDOFF.md` |

Project not set up with Mode A (old/foreign layout): use its existing names, don't rename; ask the user once for the equivalents of the places above.

## End of session (if a model or files changed)
1. Revision section in `mechanical/cad/<model>.md` (Mode B §7).
2. Devlog entry + CHANGELOG if needed.
3. Update `HANDOFF.md` (state, open issues, next 3 steps, do-not-touch list).
4. Session log if `LOG_ROOT` is set (single write).
5. Commit on user approval: `cad(mech): <summary>`.
