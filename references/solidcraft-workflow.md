# Mode B — SolidCraft MCP parametric work

SolidCraft MCP core tools: `inspect_design`, `batch`, `call_command`, `find_commands`, `measure`, `body_topology`, `skill_reference`, `pending`. Every other action is a command (`find_commands {"query": …}` → `call_command` or a `batch` step). Tools deferred → load them with ToolSearch first.

**Don't duplicate SolidCraft's own skills.** Command shapes, plane axes, ids, edge picks and version traps live in SolidCraft:
| Need | Read |
|---|---|
| Building / commands / traps | `skill_reference {"skill":"solidcraft-modeling"}` (`file: "SKILL.md"` for the workflow) |
| Changing an existing design | `skill_reference {"skill":"solidcraft-editing"}` |
| Parameter ranges, walks, STEP compare, designs in git | `skill_reference {"skill":"solidcraft-checking","file":"SKILL.md"}` |
| Assemblies / joints, sheet metal, reports | `solidcraft-mechanisms`, `solidcraft-sheetmetal`, `solidcraft-reporting` |

Read only the one you need, once per session. This file adds the project process around them.

## 1. Way of working
- Step-by-step reports, when to ask, option cards, "don't assume, ask": SKILL.md > Shared rules.
- User says "let's talk before touching SolidCraft" → no commands.
- Reports short, technical, table-heavy, in the user's language.
- User proposes a method → first inspect the existing reference design **read-only**, then apply.
- In the project folder first read `CLAUDE.md`, `HANDOFF.md`, `mechanical/cad/<model>.md`; for calculations and brainstorming don't connect to SolidCraft.
- Backend: the server instructions end with `Backend: connected to the SolidCraft app` (user watches) or `Backend: headless` (user can't see). Say which one is in use; for design work the user wants to watch, ask them to start the app first.

## 2. Step 0 — File
| Check | How | Note |
|---|---|---|
| Open designs, active one, unsaved | `document.list` (`dirty`) | Unsaved changes → **ask before saving or opening** another file (`open` / `new_design` discard unsaved work) |
| Timeline health | `inspect_design {"measure":false,"sketches":false}` | Each feature's `error` / `warning`; suppressed features listed separately |
| Parameters | `parameters.list {"filter":"user"}` | Differences from `mechanical/cad/<model>.md` → **design file wins**; report the diff as a table |
| Sketch dof | `sketch.solve` per sketch | Every sketch must be at dof 0 |
| Copy or this file | Ask. Default: `file.save_as` → `mechanical/cad/<model>_rNN.json` | Never write to the source; confirm the copy is active and the source unchanged |
| Undo point | `edit.checkpoint` before every write batch | Note the id; `edit.restore_checkpoint` goes back exactly (last 16 kept) |
| File access | First save/export into the project | The MCP server writes only inside its allowed folders; `outside the folders this agent may use` → ask the user to restart it with `--allow-path <ROOT>` |
| Try first | `batch {dry_run: true}` | Runs the steps, measures, then rolls everything back; refuses save/export steps |

## 3. Command and batch rules
- First look at the **§8 recipe library**; don't write a long batch from scratch when a recipe exists.
- Plan in numbers first: parameters, expected volume and bbox after each stage, the world point for each edge/face pick.
- Build in a few `batch` calls with `verbose: false`; a batch is all-or-nothing, the reply names the failing step → fix that step only and resend.
- An error with `failing` but no `failed` = steps kept, a feature fails → fix it (`timeline.edit` / `parameters.change`), **don't resend**.
- A risky step (boolean between touching curved faces, anything new) goes in its own batch.
- Units: mm, deg, mm³ in expressions and replies (no internal-unit conversion needed).
- A call that errors with `still running:` was not cancelled → `pending`, never resend.
- Cost: when presenting a plan, estimate the number of calls; if very high, suggest steps the user could do by hand.

## 4. Parametric modelling principles
- New size = **named parameter** (English snake_case: `wall_t`, `clr_fit`), derived expression where possible (`L/2 - 10`, `boss_d/2 + 2.5 mm`). Each parameter's comment states its allowed range ("whole number, 4 or more"); mark driving parameters favourite (`parameters.favorite`). A plain number left in a feature → mark it "unparameterised" in the document.
- Positions that must follow a parameter: expression fields, sketch dimensions to `"origin"` or an edge, pattern spacing. A plain number never follows.
- Sketches at **dof 0**; dimensions bound to parameters. Choose the origin so no sketch dimension reaches 0 within any parameter's range.
- Fragile items into the document: edge/face picks (snap once, then follow; a topology change upstream can move them), imported geometry. Write the pick rule ("vertical corner edge at [w/2, d/2, h/2]").
- Primitives with expression fields (`solid.box`, `solid.cylinder`, `solid.hole`, patterns, mirror) before sketches. Fillet outside edges before shelling; inside features after the shell; then holes and cuts.
- Repeated cuts: one tool feature → `solid.mirror` / pattern. A mirror or pattern can't be mirrored/patterned again.
- Reversible change → `timeline.suppress` (feature or timeline folder); permanent → delete with its parameters. Before deleting, check dependents (`parameters.list` → `used_by`).
- Timeline: every feature named (`Prefix_Function_Sk` → `Prefix_Function`), logical timeline folders.
- Ask before touching features the user added by hand (suppress > delete).

## 5. Checks (no model change)
| Check | Method | Pass |
|---|---|---|
| Volume / faces / bbox | `measure {}` (`{"summary":true}` for many bodies) | Equals your computed numbers; a cut that leaves the volume unchanged has missed |
| Hole / boss position, Ø | `body_topology {"body":…, "faces":"cylinders"}` | `origin`, `axis`, `radius` match parameters 1:1 |
| Interference | `inspect.interference {bodies, against}` | No pairs (overlap volume 0) |
| Clearance / wall | `inspect.clearance {clearance: 2}` | No pair closer than the limit |
| Symmetry / identity | `recipes/symmetry-check.json` | Difference volume 0 |
| Parameter test | `parameters.change` in a `batch` with `coalesce_parameters: true` → `measure` → set back the same way | COM / bbox move by the computed amount, `errors: []` |
| Range walk | `solidcraft-checking` step 3: each driving parameter to both ends and back | Every state clean: no failing feature, no sketch above dof 0, volumes as computed |
| Print faces | `body.print_faces` | `all_set: true` for every body to print |

## 6. Export
1. Confirm folder and file names. Default: `mechanical/export/step/<slug>_<part>_rNN.step`, `mechanical/export/stl/…`, `mechanical/print/3mf/…`.
2. STEP: `file.export_step {path, bodies}` (exports as modelled, no reorientation).
3. STL / 3MF for printing: `recipes/print-export.json` — `body.print_face` per body → `body.print_faces` (`all_set`) → `file.export {path, lay_on_print_faces: true}`. Compare the reply's `print_faces` with the bodies you meant to lay.
4. Verify: exact compare against a reference or the previous rev with SolidCraft's `compare_step.py` (`solidcraft-checking` step 4); otherwise report the export's bytes plus the `measure` volume/bbox of the exported bodies.
5. Report: bodies exported, orientation, size, volume, file.

## 7. Save and documentation
- Design: `file.save {path: "mechanical/cad/<model>.json"}` (plain JSON, diffable; saving over leaves `.json.bak`, ignored by `*.bak`). Assembly of linked designs: `file.save {linked_bodies: false}`. Ask before saving.
- Add a section to the model document (`mechanical/cad/<model>.md`), title `# rNN — topic (date, SolidCraft: file name)`:
  - Source file / save-as chain, SolidCraft version
  - Parameter table: Old | New | Note
  - Timeline features and folders
  - Check table (volume, bbox, interference = 0, clearances, symmetry)
  - Files: name | source/orientation | size | volume
  - Open issues
- Revisions timestamped (`## Revision YYYY-MM-DD HH:MM — topic`); add "superseded by …" to an invalidated revision; strike through a resolved open issue.
- Devlog 3–5 lines, CHANGELOG if needed (`cad(mech): …`), expensive decision → ADR, update `HANDOFF.md` (SKILL.md > End of session). Documents in `DOC_LANG` / the project's language.
- Session log only if `LOG_ROOT` is set: `references/session-log.md`.

## 8. Recipe library
Location: `RECIPE_LIB` (SKILL.md > Settings) → `INDEX.md` (index), `*.json` recipes. Project-specific scripts stay in the project: `mechanical/cad/scripts/`.
First setup: `RECIPE_LIB` empty → copy this skill's `recipes/` there (the skill folder may be read-only; don't grow the library there).

A recipe holds `settings` and a `commands` list with `{NAME}` placeholders; after substitution the list is exactly what `batch` (or `solidcraft-cli run`, as `{"commands": [...]}`) takes. A placeholder that stands for a whole value (`"{PRINT_FACE_POINT}"`) is replaced by the JSON value, not the string. Most checks need no recipe — they are one command (§5). Recipes are for multi-step jobs.

**When a multi-step job comes up:**
1. Read `INDEX.md` (only the index). A matching recipe → read only it, change **only the values under `"settings"`**, substitute them into the steps, run as one `batch`.
2. None → write the batch:
   - Reusable at low cost (body names, paths, values move into `"settings"`; extra work ≤ ~30 %) → `RECIPE_LIB/<function>.json`.
   - Too specific → save it in the project anyway: `<project>/mechanical/cad/scripts/YYYY-MM-DD_<topic>.json` (not in INDEX).
3. It worked → save it and add one line to `INDEX.md`: file | mode | what it does | settings | status (✅ design + SolidCraft version + date).
4. Saving a failed or untested recipe → mark `⚠ untested`; fixed a library recipe → update the file and its status.
5. No access to the library → run it, add saving it to `HANDOFF.md` > Next steps as `pending`.

**Recipe file format:**
```json
{
  "name": "symmetry-check",
  "purpose": "one line",
  "mode": "R | R* | W* | W",
  "settings": { "BODY": "Body1" },
  "commands": [ { "command": "…", "params": { "body": "{BODY}" } } ]
}
```
- `{NAME}` placeholders in `commands` take the values of `settings`; no other literal values in `commands`.
- Modes: R = read-only; R* = temporary features inside a checkpoint, restored at the end (net no change); W* = writes files to disk, model untouched (approval); W = changes the design (approval + checkpoint first).
- A recipe step's shape follows `find_commands`; after a SolidCraft upgrade re-run the recipes and refresh their status.
