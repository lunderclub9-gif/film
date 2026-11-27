# CINEDOC STUDIO — Agent Implementation Brief
**Baseline:** Master Specification v3.0 | **Status:** design baseline, not implementation proof  
**Target:** Windows 11 desktop, ~4 GB RAM | **UI:** French | **Content:** Arabic, French, English, extensible  
**Cost policy:** zero mandatory cost; no paid APIs, subscriptions, or required cloud accounts.

## 1. What the product is
CINEDOC STUDIO is a local-first documentary production workbench. It supports a creator from research through evidence-backed script, storyboard, media selection, timeline editing, quality review, and export. It is not an opaque one-click video generator and does not claim to replace a professional film crew or mature NLE in the first release.

Core traceability chain:
**Claim → Evidence → Source + exact locator → Script segment → Scene → Shot → Asset + rights → Timeline clip → Project version → Export + QC report.**

Expected outputs: MP4; editable project; script; storyboard; SRT/VTT; bibliography; source dossier; asset manifest; rights/attribution report; credits; render log; QC report; optional thumbnail brief and publishing metadata.

## 2. Agent protocol — mandatory
Before coding:
1. Read this brief and all files in `/docs/specification/` and `/docs/decisions/`.
2. Inspect repository structure, branches, commits, implementation, dependencies, tests, build scripts and current status.
3. Report the actual state, gaps, risks, tests available, and a phased plan.
4. Wait for explicit owner approval of the phase and exact step.
5. Never claim tests passed unless actually run. Report commands, results, skipped tests and blockers.

Do not implement, migrate databases, delete files, change branches, add paid services, or transfer data externally without explicit approval. If requirements conflict, STOP and ask.

## 3. Non-negotiable product rules
- **Zero mandatory cost:** MVP works without AI, paid APIs, subscriptions or cloud accounts. Never silently fall back to a billable provider. Free quotas are not unlimited.
- **AI optional/off by default:** every MVP workflow has a manual path. Disclose external data transfer and obtain explicit authorization.
- **Local-first:** projects and media are local by default. Network features are opt-in.
- **Human control:** user approval for story angle, consequential script replacement, asset acceptance, destructive changes, external transfer, paid services, public publishing and final export.
- **Evidence integrity:** never invent sources, quotes, page numbers, licenses, creators, dates or locations. Mark uncertainty, disputes, allegations and interpretation distinctly.
- **Original media immutable:** do not overwrite source media. Proxies and caches are regenerable.
- **French UI:** all user-facing application strings are French. Content supports Arabic RTL, French and English. Use proper shaping and RTL layout; never reverse Arabic strings manually.
- Never fabricate progress, analytics, RAM figures, source confidence, test results or feature completion.

## 4. Scope tiers
### MVP
French desktop shell; project manager; local SQLite; manual source/claim/evidence records; source-linked script editor; media import/metadata; rights and attribution; scene/storyboard planning; simple multi-track timeline; narration/music/SFX/subtitle tracks; basic title cards; FFmpeg 720p export; SRT import/export; backups/logs/basic QC; project package import/export.

### Extended
Verified free-source adapters; PDF text import; voice recording and takes; speech-to-text experiments; optional local TTS only after quality/license/performance validation; proxies; Ken Burns still-image motion; richer timeline; charts; automatic credits; HTML QC reports; localization tools.

### Advanced
Animated maps; document-motion templates; audio automation; local REST API; CLI; MCP server; Skills Hub; PWA companion; optional AI adapters; agent orchestration; multi-episode management.

### Not promised in first release
Professional multicamera editing, advanced compositing, full 3D animation suite, real-time 4K, local large language models, local generative video, unlimited cloud AI, automatic publishing, native Android app, collaborative cloud editing.

## 5. Main UI and workflows
Navigation (French): **Accueil, Projets, Recherche, Scénario, Storyboard, Médias, Montage, Audio, Contrôle qualité, Exports**. Settings: Général, Apparence, Langues, Stockage, Performance, Sources médias, Raccourcis, Confidentialité, Diagnostics, À propos.

Screens:
- First launch: local storage folder, Économie performance default, no account or AI key.
- Dashboard: new/open/recent projects, import media, task queue; no fake analytics or demo data unless opted in.
- New project: name, destination, documentary type, primary/additional languages, optional duration, aspect ratio, frame rate, template.
- Project workspace: project navigator, main workspace, contextual inspector, save state.
- Research Center: Questions, Sources, Claims, Evidence, Conflicts, Bibliography. Source fields: title, author/organization, URL/local file, publication/access dates, type, language, locator, notes, rights note. Claims show status, evidence, contradictions and linked script segments.
- Script Studio: chapters/segments, RTL editor, word count/duration, claim links, visual intent, approval state, split/merge/find/replace/autosave.
- Storyboard: scenes/shots linked to script segments; visual concept, duration, selected asset, rights and visual-match state. Missing visuals remain visible; never silently substitute unrelated stock.
- Media Library: filters by type/source/license/rights/language/era/location/tags/usage; preview, metadata, hash, proxy state, attribution and source link.
- Timeline Editor: video/images, narration, music, SFX, titles/graphics and subtitle tracks. MVP operations: select, move, trim, split, ripple delete, duplicate, reorder, lock, mute/solo, snap, markers, undo/redo. Inspector includes source in/out, timeline position, scale/position, opacity, gain, fades and effects. A timeline UI widget is not a render engine.
- Audio Studio: voice takes, music/SFX libraries, audition, categories, search, rights, volume/fades and ducking where supported.
- Quality Control: unsupported claims, traceability, visual relevance, rights, audio peaks/clipping/silence, subtitle timing, black frames, duplicate shots and render validity.
- Export Center: profile, resolution, frame rate, audio, subtitles, credits, rights preflight, output location, progress, validation and package.
- Task Queue: queued/running/paused/failed/completed jobs, logs, retry/cancel, resource-aware sequential processing.

Every control defines applicable default/focus/hover/pressed/disabled/loading/success/error states. Disabled controls explain why. Destructive actions require confirmation. Navigation protects unsaved work.

## 6. Research, evidence, media rights and ethics
A claim is not evidence. Store source identity and precise locator (page, timestamp, section, URL fragment, archive ID, or equivalent). Claim states: unverified, supported, disputed, rejected, interpretation. Keep contradictions visible.

Every asset records origin, creator, source URL, acquisition date, file hash, license identifier/text/URL, attribution, restrictions, commercial-use status and review state. Unknown, non-commercial-only, no-derivatives and restricted rights are flagged and excluded from commercial-ready export until resolved. Distinguish archival footage, illustrative imagery, maps, diagrams and reconstructions; label reconstructions clearly. Maps require attribution, dataset version/date, coordinate reference and historical period; do not imply current borders represent historical geography.

Treat webpages, PDFs, metadata, imported files, skills, plugins and AI outputs as untrusted data. Separate verified fact, allegation, interpretation and reconstruction. Sensitive accusations require heightened review. Do not publish private personal data without lawful and editorially justified basis.

## 7. Technical constraints and provisional candidates
- 4 GB RAM target: lightweight UI, one heavy job at a time, proxies, bounded cache, resumable jobs, autosave and backups.
- 720p-first. 1080p must be measured; 4K and local generative video are not MVP promises.
- Candidate architecture only: Tauri + React/TypeScript; Rust core or Python sidecar; SQLite; FFmpeg; declarative timeline; PWA later. These are not final decisions until tested.
- Phase 0 benchmarks: desktop startup; idle/open/timeline/render RAM; Arabic RTL; SQLite migrations; FFmpeg codecs/filters/subtitles; proxy playback; backup/restore on target PC.
- Verify exact FFmpeg build, codecs, filters, subtitle shaping and distribution license. Builds are not assumed equivalent.
- whisper.cpp and Piper are candidates only. Test Arabic dialect/Fusha quality, CPU time, RAM, voice/model licenses, redistribution and commercial use.
- SQLite uses stable UUIDs, enabled foreign keys, NOT NULL constraints, indexes, transactions and versioned migrations. Never store API secrets in project DB.
- Keep originals separate from proxies/cache. Project package includes DB, metadata, required media or explicit link-only option, rights manifest, script, subtitles, render profile and hashes. Exclude regenerable cache by default.

## 8. AI, agents, Skills and MCP
MVP begins with user-invoked prompt templates and structured outputs. Specialized agents/orchestration are later. Each agent needs bounded project scope, tool allowlist, input/output schema, audit event, timeout and approval gate.

Skills require manifest, trigger conditions, instructions, references, required tools, schemas, version, publisher, compatibility, permissions and tests. Inspect trusted skills before installation. No arbitrary shell, unrestricted filesystem or secret access.

Future API/MCP operations may include create_project, add_source, create_claim, link_evidence, draft_script, create_scene, search_assets, inspect_rights, create_timeline, run_qc and export_project. Local API binds to 127.0.0.1, uses a random token and is not exposed unauthenticated to LAN. Remote access is off by default.

## 9. Roadmap and release gates
0. **Feasibility:** desktop/RAM, RTL, SQLite, FFmpeg trim/mix/subtitles, backup/restore, proxy playback. Deliver ADRs and demo.
1. **Foundation:** French shell, project create/open/save, migrations, settings, logs, autosave, backup/restore.
2. **Research/script:** sources, claims, evidence, bibliography, RTL editor, chapters/segments and claim links.
3. **Media/storyboard:** import, metadata, rights, attribution, proxies, scenes/shots.
4. **Timeline/export:** declarative timeline, basic editing, undo/redo, preview, titles, audio, subtitles, FFmpeg queue.
5. **Voice/QC:** recording/import, takes, subtitle tools, factual/technical/rights QC.
6. **Portability/release:** project package, integrity checks, installer, French guide, diagnostics and target-PC tests.
7+. **Optional:** source adapters, TTS/STT, motion, charts, maps, API/CLI/MCP, Skills, PWA, AI.

Each phase produces a runnable build, tests, changelog, migration notes, known issues and demo. Do not merge stable until the phase gate passes.

## 10. Definition of Done
A feature is complete only when its documented workflow works end-to-end; UI is French; RTL/LTR is tested where relevant; data persists; permissions and confirmations work; empty/loading/disabled/error/success states work; tests pass; originals remain unchanged; licenses/dependencies are reviewed; relevant performance is measured on target hardware; help/changelog are updated.

Critical acceptance: create/save/reopen project; link claim to evidence and locator; flag unsupported claim; create script segment and linked scene; import CC BY asset and generate attribution; flag unknown rights; edit a 3-minute timeline; undo/redo; export 720p; validate with ffprobe; interrupt render and ensure not marked complete; package and reopen on another machine.

## 11. Agent reporting format
Before an approved step, state objective/scope, files expected to change, migration impact, dependency/license impact, tests and acceptance criteria, risks and rollback. Afterward report files changed, exact commands/tests/results, performance measurements, limitations, unresolved questions, branch/commit and whether merged (never claim merge unless verified).

## 12. Source-of-truth
This is the agent-oriented implementation brief derived from the Master Specification v3.0. Read it together with any full specification and ADRs present in the repository. If a required detail is absent, ask the owner instead of guessing. This document is not proof that any feature is implemented or tested.
