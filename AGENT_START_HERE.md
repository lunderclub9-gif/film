# CINEDOC STUDIO — START HERE (for coding agents)

Read this file before inspecting or changing the repository.

## Current status
This repository is the working home for CINEDOC STUDIO. The product is in specification/planning stage unless verified code and tests prove otherwise. Do not assume features exist.

## Required first steps
1. Read `docs/specification/CINEDOC_STUDIO_AGENT_BRIEF.md` completely.
2. Read all Architecture Decision Records in `docs/decisions/` if present.
3. Inspect the repository tree, branches, commits, existing implementation, tests, and build scripts.
4. Report the current state, gaps, risks, available tests, and a small phased plan.
5. Wait for explicit owner approval before implementation, migrations, destructive changes, branch changes, paid services, or external data transfers.

## Product in one paragraph
CINEDOC STUDIO is a local-first documentary production workbench that connects research claims to evidence and source locators, then to script segments, scenes, shots, media assets and rights, timeline clips, project versions, and final exports/QC reports. It is not an opaque one-click generator.

## Hard constraints
- No mandatory paid services, APIs, subscriptions, or cloud accounts. No silent paid fallback.
- AI off by default; manual workflows must remain complete.
- Windows 11 target with about 4 GB RAM: lightweight UI, proxies, one heavy job at a time, bounded cache, resumable jobs, autosave and backups.
- French application UI; documentary content supports Arabic RTL, French, English, and future languages.
- Original media is immutable. Never delete/overwrite user data without explicit approval.
- Never invent sources, rights, licenses, performance numbers, or test results.
- Architecture candidates are provisional until benchmarked and license-checked.
- MVP target is 720p-first. 1080p must be measured; 4K/local generative video are not MVP promises.

## Release sequence
0. Feasibility spikes (desktop/RAM, RTL, SQLite, FFmpeg, proxy playback, backup/restore).
1. Project foundation and recovery.
2. Research, claims, evidence and script.
3. Media rights and storyboard.
4. Timeline and export.
5. Voice and quality control.
6. Portability and release.
7+. Optional API/CLI/MCP, Skills, PWA, source adapters and AI.

## Agent safety
Every implementation proposal must state scope, files, migrations, dependencies/licenses, tests, acceptance criteria, risks and rollback. After implementation, report exact files, commands, results, measurements, limitations and commit status. If a request conflicts with this brief or requires cost, destructive work, migration, or unverified legal assumptions, stop and ask.

**Do not start coding just because this file exists. The owner must approve the phase and step first.**
