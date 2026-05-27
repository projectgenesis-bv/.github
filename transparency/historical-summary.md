---
title: Historical summary — AI use in pre-v3 application materials
covers: NLNET_APPLICATION_DRAFT.md (v1, 2026-04-27), NLNET_APPLICATION_DRAFT_v2.md (v2, 2026-05-11), and all supporting artifacts produced in April–May 2026 before per-prompt logging began
applies_to: NLnet NGI Zero Commons Fund application, 13th call (deadline 2026-06-01)
written_by: Jorge Mario Salazar Rios
date: 2026-05-16
---

# Historical summary of generative-AI use before per-prompt logging

This document discloses generative-AI use in the preparation of v1 and v2 of the NLnet application package, prior to the project starting its per-prompt provenance log on 2026-05-16.

It is published as a companion to the [v3 provenance log](./v3_provenance.md) and the [project GenAI policy](../../../docs/reference/GENAI_POLICY_OSS_PIPELINE.md). It is referenced from the application's GenAI disclosure field and from the public transparency page at `projectgenesis.app/open/corruption-detection/genai/`.

## What was produced in v1 and v2

| Artifact | Path in repo | First written |
|---|---|---|
| Application draft v1 | `docs/reference/NLNET_APPLICATION_DRAFT.md` | 2026-04-27 |
| Application draft v2 | `docs/reference/NLNET_APPLICATION_DRAFT_v2.md` | 2026-05-11 |
| Landing page source | `outputs/funding/nlnet/landing_page/index.md` | 2026-05-11 |
| Landing page HTML (deployed) | `outputs/store/website/open/corruption-detection/index.html` | 2026-05-11 |
| GitHub org README | `outputs/funding/nlnet/github_org/README.md` | 2026-05-11 |
| Estefanía Talavera outreach package | `outputs/funding/nlnet/letter_of_support/{project_brief,outreach_email,letter_of_support_template}.md` | 2026-05-11 |
| Funding strategy + supporting docs | `docs/reference/FUNDING_STRATEGY.md` and related | March–April 2026 |

## How these artifacts were produced

These artifacts were drafted in a founder-directed, AI-amplified workflow using Claude (Anthropic) through the Claude Code CLI, across many sessions spanning approximately six weeks (early April through mid-May 2026). The founder directed every session, set the structural outline for every document, validated every claim, and edited the final voice. Where Claude proposed approaches the founder disagreed with, the founder's direction prevailed.

The workflow shape was identical to what is now documented in the [project GenAI policy](../../../docs/reference/GENAI_POLICY_OSS_PIPELINE.md) and logged per-prompt for v3. The only difference is that per-prompt records were not retained during v1 and v2 production.

## Why the per-prompt log is not available retroactively

Two reasons:

1. **The NLnet GenAI policy was published on 2025-12-08 and updated on 2026-01-26**, after substantial parts of v1 had been outlined. At the time of v1's drafting in April 2026, the project had general-policy awareness but had not yet implemented per-prompt logging tooling.
2. **Per-session Claude Code transcripts exist on the founder's local machine** as JSONL files in `~/.claude/projects/`, but they intermix work on this OSS pipeline with unrelated commercial work (TikTok pipeline, book generation, internal commercial prototypes). Reconstructing a clean, in-scope-only prompt log from those transcripts would require manual classification of thousands of prompts across overlapping sessions, with non-trivial risk of disclosing unrelated commercial activity. The cost-benefit of such reconstruction is poor.

The NLnet policy explicitly allows for **alternative methods of logging with equivalent results**:

> *"The goal of disclosure is to inform NLnet, users and contributors about the extent to which GenAI was used to generate project results. If you prefer to use different methods for logging with equivalent results, this can be acceptable too. Use common sense to determine such equivalence and make sure you are able to answer questions about the use of GenAI from our team."* — NLnet Policy on the use of Generative Artificial Intelligence, §"Alternative methods for logging"

This document is the project's alternative-method record for the v1 and v2 period. It is an honest acknowledgment, not a reconstruction.

## What the founder can answer

The founder is able to answer NLnet's questions about v1 and v2 production, including:

- Which sections were AI-drafted vs. founder-written from scratch.
- Which prompts were used at major drafting milestones (summarised below).
- What the founder accepted, edited, or rejected at each round.
- Which numerical claims and citations were verified by the founder against the repository.

If NLnet requires more detail on any specific section of v1 or v2, the founder will reconstruct that section's prompt history from local transcripts on request.

## Summary of major prompt categories used in v1 and v2

The following categories of prompts were used; per-prompt verbatim records are not retained for this period.

1. **Structural outline prompts.** "Draft a section that addresses NLnet's evaluation rubric for [technical novelty / cost-effectiveness / sustainability / etc.]" — founder set the structure, Claude proposed prose.
2. **Numerical-claim ledger prompts.** "Extract every numerical claim in [draft section] and trace each to a file in the repository" — founder validated each trace.
3. **Hostile-reviewer pass prompts.** "Read [draft] as a sceptical reviewer and surface the three weakest claims" — founder decided what to fix and what to keep.
4. **Comparator-research prompts.** "Identify open-source projects that overlap with [pipeline stage]; for each, state what they do that we don't and what we do that they don't" — founder verified comparators existed and read each project's documentation before accepting the comparison.
5. **Editing-pass prompts.** "Tighten [section] to ≤180 words without losing the load-bearing claims" — founder reviewed the cut.

## Where the project goes from here

From 2026-05-16 onward, all generative-AI use on materials in scope is logged per-prompt in [`v3_provenance.md`](./v3_provenance.md) (human-readable) and [`v3_provenance.jsonl`](./v3_provenance.jsonl) (machine-readable). The project's full [GenAI policy](../../../docs/reference/GENAI_POLICY_OSS_PIPELINE.md) is in force from the same date.

This historical-summary document is a one-time exception that the project does not intend to repeat. The project intends to remain in full per-prompt compliance for the duration of the grant period and beyond.

— Jorge Mario Salazar Rios, sole director, Project Genesis B.V.
2026-05-16
