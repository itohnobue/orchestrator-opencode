# Agent Directory (10 agents)

Quick selection reference. All workflow instructions live in `AGENTS.md` — the Tier rule (PLAIN/researched), research coverage map + routing, second-opinion rules, verification pipeline. Read it before delegating.

## Workflow-internal agents (process roles)

| File | Agent | Role |
|------|-------|------|
| agentic-planner.md | Planning agent | Phase 0 triage: returns `MODE: single-session` and stops, or classifies the task, builds the Research Coverage Map + Routing Table, assigns per-agent tiers (PLAIN/researched) and FOCUS angles, produces the workflow manifest |
| agent-organizer.md | Plan organizer | Structural plan review (orchestrate plans only): tiers, routing precision, FOCUS complementarity, exclusion lists, MUST ANSWER redistribution |
| verification-analyst.md | Extraction + synthesis | Deduplicates/tags findings (both-found/single-found/boundary-found, Req/AC-n attribution), routes HIGH/CRITICAL-claim investigated-and-rejected items into adversarial batches, compiles the verification grid (severity challenges, mechanism categorization, fix-quality metric). Knowledge harvesting is NOT its job — that is knowledge-harvester's. |
| knowledge-harvester.md | Knowledge harvester | PATTERN/INCIDENT classification of CONFIRMED findings, dedup against knowledge.md, PATTERN entries with prevention recommendations, supersede-evaluate existing entries; writes tmp/knowledge-harvest-report.md |
| adversarial-reviewer.md | Adversarial reviewer | Falsification gate — the single distinct quality gate; CRITICAL (1:1), HIGH (1:3), MEDIUM (1:10) batch sizes are volume controls — CONFIRMED/REJECTED/WEAKENED; Findings-Review Mode challenges investigated-and-rejected lists; prioritizes unique findings on merged s2 outputs |

## Research agents (producers — never receive research data)

| File | Agent | Role |
|------|-------|------|
| web-searcher.md | Web researcher | RESEARCH brick — internet research (standards, formats, versions, ecosystems, advisories) |
| research-analyst.md | Research analyst | RESEARCH brick — structured analysis/synthesis and dataset research (discovery, collection, quality assessment, pattern mining); mid-execution research |

## Executor (all execution roles)

| File | Agent | Role |
|------|-------|------|
| executor.md | Executor | The ONE generic executor: DISCOVER, IMPLEMENT, REVIEW, FIX, TEST, TEST-UPDATE, quick-fix, build-gate, final gate, single-session tasks. Post-fix review is NOT its job — that is postfix-reviewer's. PLAIN (task file carries the research) or researched (digest injected as RESEARCH DATA + full report path). Adopts the report's FOCUS as its standpoint. May search the web when the briefing lacks a fact. |
| postfix-reviewer.md | Postfix reviewer | Post-fix review ONLY (strictly read-only): verifies applied fixes against their design (correctness, minimality, new bugs, test breakage, race conditions; verdict APPROVED / NEEDS-FIX). Never used for any other task. |

## Single-session-suite agents (for the single-session-workflow skill — not used by the orchestrator pipeline)

| File | Agent | Role |
|------|-------|------|
| prepare-agent.md | Prepare agent | Research generation (single-session workflow): researches every technology to coverage (no fixed query budget), full research report (no size cap) + compact digest. FOCUS parameter = specialist identity. |
