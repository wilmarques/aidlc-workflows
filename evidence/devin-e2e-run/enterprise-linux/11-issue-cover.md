# AI-DLC run data

This folder holds what AI-DLC and the AI tool recorded about one run, gathered on the person's machine. Names, paths
and anything a person or an agent wrote are replaced by labels (the same value, the same label); nothing in it was
judged or summarised. `safe.json` is the data.

## Window

- From 2026-12-14T00:23:51.000Z to 2026-12-14T19:50:00.000Z (UTC); last AI-DLC activity 2026-12-14T19:49:39.000Z.

## Versions

- AI-DLC in .devin: 2.12.0 (devin, native)
- OS: linux 6.8.0-1060-aws x64

## What is in safe.json

- AI-DLC's record: 3084 rows in the window, every field (`audit` → `rows`).
- Intents: 1, with their state as it is now (`intents`).
- AI-DLC doctor: 74 finding(s) (`doctor`).
- Hook drops: 705 (`hooks`).
- The project's languages and frameworks as AI-DLC's workspace scan recorded them.

## Replaced by labels

- dir: 1
- doctor-finding: 17
- file: 310
- hash: 421
- id: 629
- id: one label for every value
- intent: 2
- path: one label for every value
- phase: 1
- project: one label for every value
- sensor: 1
- session: 1
- stage: 1
- text: 953
- unit: 40
- value: 165

## Not in this folder

- Code, document contents, what the person typed, and what an agent wrote (each is a label at most).
- Names of people, companies, customers, Units and intents, and paths outside AI-DLC's own folders.
- AI-DLC's doctor export archive.

## What the records cannot show

- Some refusals write no audit row (fewer from AI-DLC 2.11.2 on, upstream issue #2706); the tool's own log is then the only trace.
- When the audit lock is busy a blocked row can be dropped; only a line in the hook's drops file remains.
- Files written by shell commands get no audit row.
- Hooks that never ran leave nothing but missing heartbeat files.
- Kiro CLI v3 and Kiro IDE keep hook names but not the refusal text.
- VS Code Copilot Chat and Cursor chat stores are not read by this version.
- Devin transcripts are not collected; this report can include AI-DLC records from Devin, not its chat log.
- Names that are not AI-DLC's own (a plugin's or the team's stage, agent, sensor, hook) are anonymous labels.

Each part of `safe.json` is described in the data guide among this skill's references.
