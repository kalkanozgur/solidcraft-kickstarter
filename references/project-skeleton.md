# Mode A — Project start

Starts a new project in one go with a consistent skeleton: folder layout (English names), README (EN + TR), rules (CLAUDE.md), cross-tool handoff (HANDOFF.md), progress tracking (devlog, CHANGELOG, ADR), git.

## 0. Prerequisites
- Target root: `<ROOT>\<slug>` (`ROOT` → SKILL.md > Settings). If not given earlier in the session, ask in step 1; adapt path separators and commands to the OS (the PowerShell examples below are for Windows).
- No PC access (no device bridge / shell) → stop, tell the user to connect from the desktop app.
- `<ROOT>` not a connected folder → request access (once).

## 1. Gathering info (AskUserQuestion cards)
Ask in one call:
1. **Modules** (multiSelect): `firmware`, `pcb`, `mechanical`, `software`, `research`
2. **Target platform** (if firmware): ESP32 (PlatformIO) / ESP32 (ESP-IDF) / STM32 (CubeIDE/PlatformIO) / ESPHome
3. **Git LFS** (if pcb or mechanical): Yes (STEP/STL/3MF to LFS) / No (mark as binary)
4. **Document language** (only if `DOC_LANG` is unknown): English / Türkçe

Ask in plain text (no card): project name + 1–2 sentence purpose. If `<ROOT>` is still unknown, ask for it too (once per session).
- `slug`: lowercase, kebab-case, ASCII, **English** (e.g. `filament-dryer`).
- Folder already exists → **don't overwrite**; stop and ask.

## 2. Folder layout (all folder and file names in English)

### Common (every project)
```
<slug>/
├─ README.md            # English
├─ README.tr.md         # Turkish
├─ CLAUDE.md            # project rules (single source)
├─ HANDOFF.md           # cross-tool handoff (last state, next steps)
├─ GEMINI.md            # Gemini CLI pointer -> CLAUDE.md + HANDOFF.md
├─ AGENTS.md            # OpenCode etc. pointer -> CLAUDE.md + HANDOFF.md
├─ CHANGELOG.md
├─ TODO.md
├─ .gitignore
├─ .gitattributes
└─ docs/
   ├─ requirements.md
   ├─ devlog/<YYYY-MM-DD>.md
   ├─ decisions/ADR-0001-project-kickoff.md
   └─ reference/        # datasheets, app notes, PDFs
```

### Module folders (selected ones only)
| Module | Folders |
|---|---|
| firmware | `firmware/src`, `firmware/include`, `firmware/lib`, `firmware/test`, `docs/pinmap.md` |
| pcb | `hardware/pcb/` (KiCad project), `hardware/pcb/fab/` (gerber/BOM/CPL per rev), `hardware/bom/`, `hardware/sim/` |
| mechanical | `mechanical/cad/` (`<model>.json` SolidCraft designs + `<model>.md` model documents), `mechanical/cad/scripts/` (project-specific command scripts), `mechanical/export/step`, `mechanical/export/stl`, `mechanical/print/3mf`, `mechanical/print/profiles` |
| software | `software/src`, `software/scripts`, `software/config`, `software/tests` |
| research | `research/notes`, `research/experiments`, `research/measurements`, `research/sources` |

Module overlaps:
- firmware + pcb → `docs/pinmap.md` is the **single source of truth**; schematic net names and `pins.h` use the same names.
- pcb + mechanical → `docs/interface.md` (PCB outline, hole coordinates, connector positions, mm). SolidCraft parameters that follow it carry the same names.
- pcb selected → calculations in `docs/calculations.md`.

### Creation (PowerShell, device shell)
```powershell
$root = Join-Path "<ROOT>" "<slug>"
if (Test-Path $root) { throw "Folder already exists: $root" }
$dirs = @("docs\devlog","docs\decisions","docs\reference") + $moduleDirs
$dirs | ForEach-Object { New-Item -ItemType Directory -Force -Path (Join-Path $root $_) | Out-Null }
# keep empty folders in git
Get-ChildItem $root -Recurse -Directory | Where-Object { -not (Get-ChildItem $_.FullName) } |
  ForEach-Object { New-Item -ItemType File -Path (Join-Path $_.FullName ".gitkeep") | Out-Null }
```
No shell: generate the files in the workspace, write them through the bridge. Write files as UTF-8.

## 3. File contents

**Language.** The templates below are in English. With `DOC_LANG = tr`, write every document except `README.md` in Turkish: same sections, same order, headings from this table; identifiers, paths, commit types and parameter names stay English.

| EN | TR |
|---|---|
| Project rules | Proje kuralları |
| General / Handoff / Versioning / Mechanical / 3D printing / R&D / Commit messages | Genel / Handoff / Sürümleme / Mekanik / 3D baskı / Ar-Ge / Commit mesajları |
| State / Recently done / Open issues / blockers / Next steps (in order) / Do not touch / Key files / Verification / Constraints / decisions / Coming back | Durum / Son yapılanlar / Açık sorun / blokaj / Sıradaki adımlar (sırayla) / Dokunma / Kritik dosyalar / Doğrulama / Kısıtlar / kararlar / Geri dönüş |
| Done / Decision / Issue / open / Next step | Yapılan / Karar / Sorun / Açık / Sonraki adım |
| Context / Decision / Consequences · Status: Accepted | Bağlam / Karar / Sonuçlar · Durum: Kabul |
| Added / Changed / Fixed | Eklendi / Değişti / Düzeltildi |
| Now / Later / Ideas | Şimdi / Sonra / Fikirler |
| Assumptions | Varsayımlar |

### README.md (English, always)
```markdown
# <Project Name>
<purpose, 1-2 sentences>

Türkçe: [README.tr.md](README.tr.md)

| Field | Value |
|---|---|
| Status | Idea / Design / Prototype / Test / Done |
| Modules | <list> |
| Started | <YYYY-MM-DD> |

## Folder structure
<tree>

## Quick start
<build/flash/print steps - to be filled in later>

## AI agent handoff
See `HANDOFF.md` for current state and next steps. Rules live in `CLAUDE.md`.
```

### README.tr.md (Turkish, always)
Exact Turkish equivalent of README.md (title, purpose, table: Alan/Değer, Durum: Fikir / Tasarım / Prototip / Test / Tamam, Klasör yapısı, Hızlı başlangıç, "Yapay zeka ajanı devri"). On top: `English: [README.md](README.md)`. The folder tree keeps the English names. Keep both READMEs in sync: changing one updates the other.

### CLAUDE.md (rules)
Keep the sections of the selected modules, drop the rest.
```markdown
# Project rules — <Project Name>

## General
- Language: documents <English|Turkish>; README English + Turkish (README.md / README.tr.md). Code: English identifiers.
- Folder and file names English.
- SI units; mechanical sizes in mm, tolerances with ±.
- Dates ISO: YYYY-MM-DD.
- File names: lowercase, kebab-case, ASCII, no spaces.
- Never overwrite the original file; make a new revisioned file.
- After each meaningful change: devlog entry + CHANGELOG if needed.
- Decisions that are expensive to reverse (architecture, part, protocol) → docs/decisions/ADR-XXXX.

## Handoff
- At the end of a session or when "running out of tokens": update `HANDOFF.md` (state, open issues, next 3 steps, do-not-touch list).
- Before applying output from another tool (Gemini/OpenCode), check it against the current code for conflicts.

## Versioning
- Firmware: SemVer (vMAJOR.MINOR.PATCH), git tag.
- PCB: letter revisions (rA, rB…); fab outputs under hardware/pcb/fab/rA/.
- Mechanical: rNN per part (e.g. <slug>_cover_r03.step); revision required in STEP/STL export names.

## Firmware
- Pin definitions only in include/pins.h; source is docs/pinmap.md.
- Secrets (Wi-Fi, tokens) in include/secrets.h → not in git; secrets.example.h tracked.
- No blocking delay; FreeRTOS task/timer or millis-based.

## PCB
- Net names match the pinmap exactly.
- Per rev: gerber zip, BOM (CSV), CPL, schematic PDF → fab/rX/.
- Current/voltage calculations in docs/calculations.md with formula + values.

## Mechanical / 3D printing
- SolidCraft designs saved as plain JSON: mechanical/cad/<model>.json (diffable). Working rules: solidcraft-kickstarter skill, Mode B.
- Named parameters, English snake_case (e.g. wall_t, clr_fit), each with a comment stating its allowed range; no bare numbers where a size must follow a parameter. Every sketch at dof 0.
- One document per model: mechanical/cad/<model>.md (parameter table, timeline folders, checks, revisions).
- STEP name: <slug>_<part>_rNN.step → mechanical/export/step/.
- If print settings change: profile + note under print/profiles (material, nozzle, layer, temperature).

## R&D
- Measurements: research/measurements/YYYY-MM-DD_<topic>.csv + .md with the same name (setup, instrument, conditions).
- Experiment: hypothesis → setup → result → decision.

## Commit messages
Conventional Commits, scope = module:
feat(fw): …  fix(pcb): …  cad(mech): …  exp(research): …  docs: …  chore: …
```

### HANDOFF.md
```markdown
# HANDOFF — <Project Name>
**Updated:** <YYYY-MM-DD HH:MM> · **By:** Claude Code | Gemini | OpenCode

## State (1-2 sentences)
Project started, skeleton ready.

## Recently done
- Project skeleton created

## Open issues / blockers
- None

## Next steps (in order)
1. Fill in docs/requirements.md
2. <...>

## Do not touch
- (none)

## Key files
- `CLAUDE.md` — rules
- `docs/requirements.md` — requirements

## Verification
- Build/run: <command>

## Constraints / decisions
- <hardware limit, pins, voltage, tolerance, library version>

---
## Coming back (to Claude Code)
> Read HANDOFF.md. The output below came from <Gemini/OpenCode>. Check it against the current code for conflicts, then apply it, add a devlog entry and update HANDOFF.md.
```

### GEMINI.md and AGENTS.md (same content)
No symlinks (they need admin on Windows); a plain-text pointer:
```markdown
# <Project Name> — agent pointer
Before working in this repo, read in order:
1. `CLAUDE.md` — project rules and architecture (single source, don't repeat it here)
2. `HANDOFF.md` — last state, open issues, next steps, "Do not touch" list

Rules:
- Missing information: don't assume, ask.
- At the end of a session (or before the context fills): update `HANDOFF.md` and add to the devlog.
- Don't change files on the "Do not touch" list.
```

### CHANGELOG.md
```markdown
# Changelog
Format: Keep a Changelog. Versioning: CLAUDE.md > Versioning.

## [Unreleased]
### Added
- Project skeleton
```

### docs/devlog/<YYYY-MM-DD>.md
One file per day; add later entries of the same day at the bottom. Existing monthly files stay as they are. Entry template:
```markdown
## YYYY-MM-DD — <short title>
- **Done:** …
- **Decision:** … (ADR link, if any)
- **Issue/Open:** …
- **Next step:** …
```
First entry: "Project started" + purpose + selected modules.

### docs/decisions/ADR-0001-project-kickoff.md
```markdown
# ADR-0001: Project kickoff
- Date: YYYY-MM-DD
- Status: Accepted
## Context
<purpose, constraints>
## Decision
<selected modules, platform, tools>
## Consequences
<pros/cons, open risks>
```

### docs/requirements.md
Headings: Purpose · Functional requirements · Electrical (supply, current budget) · Mechanical (size envelope, mounting) · Environment (temperature, humidity) · Acceptance criteria. Write what the user gave, leave gaps as `TBD`.

### TODO.md
```markdown
# TODO
## Now
- [ ] Fill in docs/requirements.md
## Later
## Ideas
```

## 4. Git

### .gitignore (merge the blocks of the selected modules)
```gitignore
# common
Thumbs.db
desktop.ini
~$*
*.tmp
*.bak
.env
_handoff_pack.md

# firmware
.pio/
build/
managed_components/
sdkconfig.old
**/secrets.h
.vscode/c_cpp_properties.json
.vscode/launch.json

# pcb (KiCad)
*-backups/
*.kicad_prl
fp-info-cache
*.lck
_autosave-*

# mechanical (SolidCraft leaves <name>.json.bak on save; covered by *.bak)
*.gcode
*.bgcode

# software
__pycache__/
*.pyc
.venv/
secrets.yaml
```

### .gitattributes
```gitattributes
* text=auto
*.step binary
*.stp binary
*.stl binary
*.3mf binary
*.sc binary
*.pdf binary
```
Designs are kept as `.json` (text, diffable). `.sc` is SolidCraft's container format: binary. LFS selected: `git lfs install` → `git lfs track "*.step" "*.stp" "*.stl" "*.3mf" "*.sc"` (turns those lines into LFS). No `git lfs` → tell the user, continue with binary marking.

### Init
```powershell
cd $root
git init -b main
git add -A
git commit -m "chore: project skeleton"
```
`git` not found: finish the skeleton, skip the git step, tell the user.

## 5. Logging layers
| Layer | Where | When |
|---|---|---|
| Project progress | `docs/devlog/YYYY-MM-DD.md` | Every meaningful progress/decision |
| Cross-tool handoff | `HANDOFF.md` | End of session / low tokens (overwritten, no history) |
| Release note | `CHANGELOG.md` | On a release/rev or a user-visible change |
| Decisions | `docs/decisions/ADR-*` | Expensive / hard-to-reverse decision |
| Claude session log | Only if `LOG_ROOT` is set: `LOG_ROOT/<slug>/YYYY-MM/` | End of session, per `references/session-log.md`. Not set → skip |

The session log uses the **same slug** as the project; the devlog entry doesn't repeat the session log, 3–5 summary lines.

## 6. Finish
- Show the resulting tree (`tree /F` or `Get-ChildItem -Recurse`).
- Short summary: path, modules, document language, git state (commit hash), LFS state.
- Suggest one next step: fill in `docs/requirements.md`.

## Adding a module later
User wants to add a module to an existing project: add only the missing folders, the CLAUDE.md section and the .gitignore block per the same table; write a devlog entry; commit `chore: add <module> module`. Never overwrite existing files. Use the project's existing document language.

## Old (Turkish-named) projects
Projects set up with old names like `gereksinimler.md`, `kararlar/`, `referans/`, `mekanik/`, `yazilim/`, `arge/`: **don't rename**; use the existing names. Rename only if the user asks, as a separate commit (git mv). To add handoff to an old project, add only HANDOFF.md, GEMINI.md, AGENTS.md, the Handoff section in CLAUDE.md and README.tr.md if missing.
