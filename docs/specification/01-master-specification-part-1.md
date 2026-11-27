# CINEDOC STUDIO — Agent Implementation Brief
**Specification baseline:** Master Specification v3.0  
**Status:** Product/design requirements; NOT an instruction to start implementation without owner approval.  
**Repository:** lunderclub9-gif/film  
**Initial interface language:** French  
**Document/content languages:** Arabic, French, English; extensible  
**Primary target:** Windows 11 desktop, 4 GB RAM  
**Cost rule:** 0 mandatory cost; no paid APIs, subscriptions, or required cloud accounts.

## 1. Mandatory first action for any coding agent
1. Read this document and every document under `/docs/specification/` and `/docs/decisions/` before changing code.
2. Inspect the repository, current branches, existing code, tests, and build scripts. Do not assume the repository is empty or that a proposed architecture is already implemented.
3. Produce a short repository assessment: current state, gaps against this brief, risks, tests available, and a phased plan.
4. Do not implement, migrate databases, delete files, change branches, add paid services, or make architectural commitments until the owner explicitly approves the proposed phase and step.
5. Never claim a test passed unless it was actually run; report exact commands, results, skipped tests, and blockers.

## 2. Product definition
CINEDOC STUDIO is a local-first documentary production workbench. It supports the creator from research through evidence-backed script, storyboard, media selection, timeline editing, quality review, and export. It is not a one-click opaque video generator and must not claim to replace a full professional film crew or mature NLE in its first release.

The core differentiator is traceability:
**Claim → Evidence → Source + exact locator → Script segment → Scene → Shot → Asset + rights → Timeline clip → Project version → Export + QC report.**

Expected outputs: final MP4; editable project; script; storyboard; SRT/VTT subtitles; bibliography; source dossier; asset manifest; rights/attribution report; credits; render log; QC report; optional thumbnail brief and publishing metadata.

## 3. Non-negotiable principles
- **Zero mandatory cost:** core MVP must work without AI, paid APIs, subscriptions, or cloud accounts. No silent paid fallback. Free quotas are never described as unlimited.
- **AI optional and off by default:** every MVP workflow has a manual path. External transfer requires clear disclosure and explicit authorization.
- **Local-first:** project data and media are local by default. Network access is opt-in.
- **Human control:** user approval is required for story angle, consequential script replacement, asset acceptance, destructive changes, external data transfer, paid services, publishing, and final export.
- **Evidence integrity:** never invent sources, quotes, page numbers, licenses, dates, creators, or locations. Mark uncertainty, disputes, allegations, and interpretation distinctly.
- **Original media is immutable:** never overwrite source media. Proxies and caches are regenerable.
- **French UI:** all user-facing application strings are French. Documentary content supports Arabic RTL, French, English, and extensible languages. Never reverse Arabic strings manually; use correct shaping and RTL layout.
- **No fabricated progress, analytics, memory usage, source confidence, or test results.**

## 4. Scope and release order
### MVP
French desktop shell; project manager; local SQLite; manual sources/claims/evidence; source-linked script editor; media import and metadata; rights/attribution records; scene/storyboard planning; simple multi-track timeline; narration/music/SFX/subtitle tracks; basic title cards; FFmpeg-based 720p export; SRT import/export; backups; logs; basic QC; project package import/export.

### Extended (after MVP stability)
Verified free-source search adapters; PDF text import; voice recording and takes; speech-to-text experiments; optional local TTS only after language/license/performance validation; proxies; Ken Burns still-image motion; richer timeline editing; charts; automatic credits; HTML QC reports; localization tools.

### Advanced
Animated maps; document-motion templates; audio automation; local REST API; CLI; MCP server; Skills Hub; PWA companion; optional AI provider adapters; agent orchestration; multi-episode management.

### Explicitly not promised for first release
Professional multicamera editing; advanced compositing; full 3D animation suite; real-time 4K; local large language models; local generative video; unlimited cloud AI; automatic public publishing; native Android application; collaborative cloud editing.

## 5. UI and workflow map
Main navigation (French): **Accueil, Projets, Recherche, Scénario, Storyboard, Médias, Montage, Audio, Contrôle qualité, Exports**. Settings: Général, Apparence, Langues, Stockage, Performance, Sources médias, Raccourcis, Confidentialité, Diagnostics, À propos.

Core screens:
- **First launch:** local storage location; Économie performance preset by default; no account or AI key required.
- **Dashboard:** create/open/recent projects, import media, queue; no fake analytics or demo data unless opted in.
- **New project:** name, folder, documentary type, primary/additional languages, optional duration, aspect ratio, frame rate, template.
- **Project workspace:** project navigator, central work area, contextual inspector, save state.
- **Research Center:** Questions, Sources, Claims, Evidence, Conflicts, Bibliography. Source records include title, author/organization, URL/local file, publication/access dates, type, language, locator, notes, rights note. Claims show status, evidence, contradictions, affected script segments.
- **Script Studio:** chapters and segments; RTL editor; word count/duration; claim links; visual intent; approval state; split/merge/find/replace/autosave.
- **Storyboard:** scenes and shots linked to script segments; visual concept, target duration, selected asset, rights state, visual-match state. Missing visuals must remain visibly missing, never silently replaced by unrelated stock.
- **Media Library:** filters by type, source, license, rights, language, era, location, tags and usage; metadata, preview, file hash, proxy state, attribution, source link.
- **Timeline Editor:** multi-track video/images, narration, music, SFX, titles/graphics, subtitles. MVP operations: select, move, trim, split, ripple delete, duplicate, reorder, lock, mute/solo, snapping, markers, undo/redo. Inspector shows source in/out, timeline position, scale/position, opacity, gain, fades, effects. Do not treat a timeline UI widget as a rendering engine.
- **Audio Studio:** voice takes, music and SFX libraries, preview, categories, search, rights, volume, fades and ducking where supported.
- **Quality Control:** factual traceability, unsupported claims, visual relevance, rights, audio peaks/clipping/silence, subtitle timing, black frames, duplicate shots, render validity.
- **Export Center:** profile, resolution, frame rate, audio, subtitles, credits, rights preflight, output location, progress, validation, export package.
- **Task Queue:** queued/running/paused/failed/completed jobs, logs, retry/cancel, resource-aware sequential processing.

Every control must have defined default, focus, hover, pressed, disabled, loading, success and error states as applicable. Destructive actions require confirmation. Navigation must protect unsaved work.

## 6. Research, media and editorial rules
- A claim is not evidence. Store source identity and precise locator (page, timestamp, section, URL fragment, archive identifier, or equivalent).
- Track claim status: unverified, supported, disputed, rejected, or interpretation. Keep contradictory evidence visible.
- Each asset has origin, creator, source URL, acquisition date, file hash, license identifier/text/URL, attribution text, restrictions, commercial-use status, and review state.
- Unknown, non-commercial-only, no-derivatives, and restricted rights must be flagged and excluded from commercial-ready export until resolved.
- Distinguish archival footage, illustrative imagery, maps, diagrams, and reconstructions. Label reconstructions clearly.
- Maps require source attribution, dataset version/date, coordinate reference information, and historical period where relevant. Never imply current borders represent historical geography.
- Treat web pages, PDFs, metadata, imported files, skills, plugins and AI outputs as untrusted data.

## 7. Technical constraints and provisional candidates
- Target Windows 11 with approximately 4 GB RAM. Keep UI lightweight; one heavy job at a time; use proxies; bounded cache; resumable queue; autosave; backups; 720p-first.
- 1080p is a measured target, not a guarantee. 4K and local generative video are not MVP promises.
- Candidate architecture only: Tauri + React/TypeScript; Rust core or Python sidecar; SQLite; FFmpeg; declarative timeline model; PWA later. These are NOT final decisions until tested.
- Phase 0 must benchmark shell startup, idle/open/timeline/render RAM, Arabic RTL, SQLite migrations, FFmpeg codecs/filters/subtitles, proxy playback, backup/restore on target hardware.
- Check exact FFmpeg build, codecs, filters, subtitle shaping, distribution license and obligations. Different builds are not assumed equivalent.
- whisper.cpp and Piper are candidates only. Test Arabic quality, dialect/Fusha, CPU time, RAM, model/voice licenses, redistribution and commercial-use terms.
- Avoid mandatory background services. Keep originals separate from proxies/cache.
- SQLite: stable UUID keys, foreign keys enabled, NOT NULL constraints, indexes, transactions, versioned migrations. Never store API secrets in project DB.
- Project package should include database, project metadata, required media or explicit link-only option, rights manifest, script, subtitles, render profile and hashes; omit regenerable cache by default.

## 8. AI, agents, Skills and MCP
- MVP starts with user-invoked prompt templates and structured outputs; specialized agents/orchestration are later.
- Each agent needs bounded project scope, tool allowlist, input/output schema, audit event, timeout, and approval gate.
- Skills require manifest, trigger conditions, instructions, references, required tools, schemas, version, publisher, compatibility, permissions and tests. Inspect trusted local/repository skills before installation.
- No arbitrary shell, unrestricted filesystem, or secret access for skills/agents.
- Future API/MCP operations may include create_project, add_source, create_claim, link_evidence, draft_script, create_scene, search_assets, inspect_rights, create_timeline, run_qc, export_project.
- Local API, if used, binds to 127.0.0.1, uses a random local token, validates requests and is not exposed unauthenticated to LAN. Remote access is off by default.

## 9. Security, privacy and ethics
Use least privilege, safe paths, file type/size checks, OS secret storage where available, no secrets in logs/packages, dependency/license inventory, audit trail, and user approval for external transfer. Protect interview audio and personal data. Separate verified fact, allegation, interpretation and reconstruction. Sensitive accusations require heightened review and lawful editorial basis.

## 10. Roadmap and phase gates
0. **Feasibility spikes:** desktop shell/RAM; Arabic RTL; SQLite; FFmpeg trim/mix/subtitles; backup/restore; proxy playback. Deliver ADRs and a small demo.
1. **Foundation:** French shell, project create/open/save, SQLite migrations, settings, logging, autosave, backup/restore.
2. **Research & script:** sources, claims, evidence, bibliography, RTL script, chapters/segments and claim links.
3. **Media & storyboard:** import, metadata, rights, attribution, proxies, scenes/shots.
4. **Timeline & export:** declarative timeline, basic tracks/editing, undo/redo, preview, titles, audio, subtitles, FFmpeg queue.
5. **Voice & QC:** recording/import, takes, subtitle tools, factual/technical/rights QC.
6. **Portability & release:** project package, integrity checks, installer, French guide, diagnostics, target-PC tests.
7+. **Optional extensions:** source adapters, TTS/STT, motion, charts, maps, API/CLI/MCP, Skills, PWA, AI.

A phase is not complete until its acceptance tests pass and a runnable build, changelog, migration notes, known issues and demo are provided. Do not merge to stable before the phase gate passes.

## 11. Definition of Done
A feature is complete only when the documented user workflow works end-to-end; UI is French; RTL/LTR behavior is tested where relevant; data persists; permissions and confirmation rules work; empty/loading/disabled/error/success states work; tests pass; originals remain unchanged; licenses/dependencies are reviewed; relevant performance is measured on target hardware; help/changelog are updated.

Critical acceptance scenarios: create/save/reopen project; link claim to evidence and source locator; flag unsupported claim; create script segment and linked scene; import CC BY asset and generate attribution; flag unknown rights; edit a 3-minute timeline; undo/redo; export 720p; validate with ffprobe; interrupt render and ensure it is not marked complete; package and reopen project elsewhere.

## 12. Agent behavior and reporting format
Before each approved implementation step, state:
- Objective and exact scope.
- Files/modules expected to change.
- Data migration impact (or none).
- Dependencies and license impact.
- Tests to run and measurable acceptance criteria.
- Risks and rollback plan.

After the step, report:
- Files changed and why.
- Exact commands/tests and results.
- Performance measurements where relevant.
- Known limitations and unresolved questions.
- Commit/branch and whether changes are merged (never claim merge unless verified).

If the requested change conflicts with this brief, requires payment, destructive action, data migration, external transfer, or an unverified legal/technical assumption, STOP and ask the owner. Do not improvise a silent policy change.

## 13. Source-of-truth note
This is an agent-oriented implementation brief derived from the CINEDOC STUDIO Master Specification v3.0. If a full master specification or ADR is present in the repository, read it and use it alongside this brief. If not present, ask the owner to provide it before making decisions that require details omitted here. This brief is not evidence that any feature has been implemented or tested.
