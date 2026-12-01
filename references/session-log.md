# Session log (optional, light)

Applies only if `LOG_ROOT` is set. Goal: save tokens — the log is **one write at the end of the session**.

## When
| Situation | Log |
|---|---|
| SolidCraft design, STEP/3MF or files on the PC changed | Yes |
| Only reading, Q&A, analysis, suggestions | No |
| User says "log it" | Yes |

## During the session
- Don't write to disk for the log; keep the lines in mind. One line = one **task** (not a step).

## At the end of the session
1. File: `LOG_ROOT/<slug>/YYYY-MM/YYYY-MM-DD_HHMM_<short-topic>.md` (local time, lowercase, hyphenated, ASCII). Session without a project → `<slug>` = `general`.
2. Folder not connected → request access **once**. Refused / no tool → don't write; one line: "Couldn't write the log, I can send it if you want."
3. Last line of the report: the log file name. Total target: ≤ 3 extra requests.

## Format (in `DOC_LANG`)
```
# Session log — YYYY-MM-DD (HH:MM–HH:MM, <time zone>)
Project: <slug> · Device: <deviceName>

| Time | Task | Result | Changed |
|---|---|---|---|

## Assumptions
- HH:MM — <assumption> — reason: <Skip / no answer / unclear>
(none: "None.")
```
- "Changed": parameters / timeline features / file names. No command lists. Never secrets (passwords, tokens).
- The devlog entry doesn't repeat this log; 3–5 summary lines.
- Logging is silent; don't mention it during the session.
