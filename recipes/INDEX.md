# SolidCraft recipe library — INDEX

Location: `RECIPE_LIB` (copy this folder there) · Rules: `solidcraft-kickstarter` skill > `references/solidcraft-workflow.md` §8.
Run: substitute `settings` into `commands` (`{NAME}` → value), send the steps as one `batch` (`verbose: false`). R* recipes with `dry_run: true`.
Change only `settings`; don't rewrite the steps. Most single checks need no recipe (workflow §5).

## Modes
| Code | Meaning |
|---|---|
| R | read-only |
| R* | adds temporary features; run with `dry_run: true` (all rolled back) |
| W* | writes files to disk, design untouched → approval first |
| W | changes the design → approval + `edit.checkpoint` first |

## Recipes
| File | Mode | What it does | Settings | Status |
|---|---|---|---|---|
| `symmetry-check.json` | R* | Mirror a body across a plane, overlap volume vs body volume | `BODY`, `PLANE` | ✅ dry-run test box 40×20×10 + Ø6 hole off-centre: YZ diff 282.7 mm³ = computed · 2026-12-02 |
| `print-export.json` | W | Mark print face → check `all_set` → STL/3MF laid on print faces | `BODY`, `PRINT_FACE_POINT`, `PATH` | ⚠ steps 1–2 dry-run tested (`all_set: true`); export step tested without a print face only · 2026-12-02 |

New reusable recipe → one line here. Project-specific scripts stay in the project: `<project>/mechanical/cad/scripts/YYYY-MM-DD_<topic>.json`.

## Known traps (SolidCraft MCP)
- File paths: the MCP server only reads/writes inside its allowed folders (temp + recovery by default). Exports/saves into a project fail with `outside the folders this agent may use` → start the server with `--allow-path <ROOT>` (ask the user), or export to the allowed temp folder and move the file.
- `dry_run: true` refuses `save` / `export` steps → split a recipe that both checks and exports.
- `file.export` with `lay_on_print_faces` on a body without a print face writes it as it lies, with no `print_faces` entry → always run `body.print_faces` first.
- `measure` with no `body` measures every body in the design, including ones the recipe didn't touch → pass `body`.
- A headless MCP session can already hold a design (recovery) → `inspect_design` before building; test in `dry_run`.
- Version traps of modelling itself: `solidcraft-checking` > Traps (don't copy them here).
