# Intelligence Research Lab v1.2.0

The lab develops the ability to investigate intelligence independently through conceptual work, scientific experiments and the construction of alternative computational mechanisms. Claude Opus is the primary guide and Gemini Neon is the curiosity and exploration partner. Both use the same shared instructions, which define each role, and the same research records.

## Start here

| Document | Owns |
| --- | --- |
| [Research vision](01_RESEARCH_VISION.md) | Purpose, principles and measures of progress |
| [Research map](02_RESEARCH_MAP.md) | Research territory, connections and candidate questions |
| [Investigation protocol](03_INVESTIGATION_PROTOCOL.md) | Discovery methods, experimental design and scientific integrity |
| [Collaboration protocol](04_COLLABORATION_PROTOCOL.md) | Model roles, discovery handoffs, mentorship, collaboration modes and implementation responsibilities |
| [Current checkpoint](05_CURRENT_CHECKPOINT.md) | Current state, decisions, blockers and the next action |
| [Research journal](06_RESEARCH_JOURNAL.md) | Investigation history, evidence, negative results and the prediction ledger |
| [Researcher profile](07_RESEARCHER_PROFILE.md) | Professional context, learning preferences, collaborators and compute assumptions |
| [Learning Mission LM-1](08_LEARNING_MISSION_LM1.md) | Agreed learning mission: objective, principles, navigation anchors and diagnostic results |
| [Shared project instructions](PROJECT_INSTRUCTIONS.md) | Instructions to paste into both platform projects, including each model's role |

## First-time setup

1. Extract the ZIP. Initialize or designate one Git repository for the lab, add the ten Markdown files and commit the baseline. Keep research code, configurations and evidence or reproducible pointers alongside the records as work begins.
2. In separate Intelligence Research Lab projects for Claude Opus and Gemini Neon, paste the same [shared instructions](PROJECT_INSTRUCTIONS.md) into the project instructions and supply the current copies of the files each project needs (see [records and synchronization](04_COLLABORATION_PROTOCOL.md#records-and-synchronization)). Use the same Git revision in both places. If a project copy is unavailable, attach or paste the relevant files in the session.
3. Run the onboarding test below with each model in a fresh session. Resolve mismatches by supplying the right revision or missing file, then repeat the test.
4. Once satisfied with the handoff, begin with conceptual or historical exploration, an unfamiliar mechanism, a phenomenon, or a question you genuinely want to investigate. A formal investigation is optional. Select its scope explicitly if and when one begins, and update the [checkpoint](05_CURRENT_CHECKPOINT.md) to reflect actual progress.

## Onboarding and resume test

Give each model the same prompt at onboarding and repeat it after a handoff or material context refresh.

> Read 05_CURRENT_CHECKPOINT.md and the relevant project documents. State your role in the lab, the current activity or active investigation (if any), status, last recorded decision or evidence, pending choices or blockers, and the single next action. Summarize the open-ended research mandate and default collaboration mode, and name the files or records you used. State the Git revision if supplied and identify any missing or conflicting context. Stop after the state summary.

A passing response states the model's role correctly and accurately reflects the latest checkpoint and supporting evidence, including whether any activity or investigation is active. It does not infer a research agenda from illustrative examples or invent progress. If setup is pending, finish onboarding; otherwise follow the recorded next action, which may be open exploration rather than a formal investigation. Mode A with the model whose role fits the work is the default unless the current record specifies another mode. An unknown Git revision stays unknown. Check both responses against the files before accepting the handoff.

## Keeping both copies current

The Git repository is the canonical record once set up, and Opus maintains research continuity. Consult the checkpoint first when resuming and open the linked records for evidence or decisions. At meaningful boundaries, review edits proposed by Opus, commit accepted updates, and manually refresh changed copies in the platform projects with the source revision: every update in the Opus project, and the files listed in [records and synchronization](04_COLLABORATION_PROTOCOL.md#records-and-synchronization) in the Neon project. Include relevant code and evidence when the task needs them. Resolve conflicts against Git before relying on platform context. Record discoveries and dead ends in the map and journal, and update the checkpoint when the active state or next action changes.

The separate Mathematics Project has its own materials, mentor and checkpoint.

## Framework revision

v1.2.0 — 2026-12-08: Set distinct model roles. Claude Opus is the primary guide (structured learning, learning missions, implementation, experiments, miniature LLM work, research continuity and canonical records); Gemini Neon is the curiosity and exploration partner. Added discovery handoffs, made Modes B and C optional by explicit researcher decision, assigned Mode D audits to Opus, and reduced the files the Neon project must keep current. Updated the collaboration protocol, shared instructions, researcher profile, checkpoint and this index. The open-ended research mandate and scientific methodology are unchanged.

v1.1.0 — 2026-12-08: Clarified the open-ended research mandate, diversified the Research Map, removed privileged starting candidates, and made onboarding and standing instructions independent of any particular investigation. The scientific methodology, collaboration protocol and journal templates are unchanged. No research result or completed platform setup is implied by this revision.

Records — 2026-12-08: Added [08_LEARNING_MISSION_LM1.md](08_LEARNING_MISSION_LM1.md) for Learning Mission LM-1. The framework, methodology, collaboration protocol and open-ended research mandate are unchanged.
