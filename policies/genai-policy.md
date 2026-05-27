---
title: Generative-AI policy for the open-source corruption-detection pipeline
version: 1.0
in_force_from: 2026-05-16
maintained_by: Jorge Mario Salazar Rios (Project Genesis B.V.)
related: NLnet Policy on the use of Generative Artificial Intelligence (2025-12-08, updated 2026-01-26)
---

# Generative-AI policy — corruption-detection OSS pipeline

This document is the project-level policy on the use of generative AI for the open-source corruption-detection pipeline (the four-stage `Critic` / `Editor` / `Fact-Guardian` / `Multimodal Consistency Evaluator` pipeline) and all materials produced to apply for or report on NLnet funding for that pipeline.

It applies NLnet's [Policy on the use of Generative Artificial Intelligence](https://nlnet.nl/foundation/policies/generativeAI/) to this project's specific workflow and commits the project to procedural guarantees that go beyond simple disclosure.

## 1. Scope

**In scope.** This policy governs:

- The open-source pipeline source code (Stages 1–4) once the corresponding repositories are public.
- The benchmark dataset and its annotation tooling.
- Project documentation (README, architecture docs, contributor guides, governance docs).
- All materials produced for the NLnet application (the application itself, brief, outreach materials, landing page, GitHub organisation README, transparency page).

**Out of scope.** This policy does **not** govern Project Genesis B.V.'s commercial activities (commercial publishing platform, TikTok pipeline, book generation, internal prototypes pre-dating this grant). Those are commercial operations and are referenced in the application only as evidence of the founder's prior engineering grounding.

## 2. Foundational principles

This project inherits NLnet's four foundational principles verbatim:

1. **FLOS licence.** All project outcomes — code, documentation, benchmark dataset, specifications — are released under Apache License 2.0 with no open-core carve-outs. Scientific results are published as open access.
2. **No misrepresentation.** Work produced with AI assistance is not claimed as purely human work. Per-commit and per-document provenance is recorded (see §6).
3. **Project quality.** The founder remains accountable for the correctness, clarity, and reproducibility of every output regardless of how much AI assisted in producing it.
4. **Generated content marked as such.** AI-assisted commits, documents, and releases are explicitly labelled with model, version, and prompt-or-summary reference.

## 3. Tools used

| Tool | Role | Provider | When |
|---|---|---|---|
| Claude (Anthropic) via Claude Code CLI | Primary code + prose drafting | Anthropic | Default for all work covered by this policy |
| DeepSeek | Fallback LLM when Claude is unavailable | DeepSeek | Used only when Claude is rate-limited or returns errors |
| Standard non-generative tooling (linters, type-checkers, deterministic generators) | Not covered by this policy | various | NLnet's policy explicitly excludes non-generative automation |

Model identifiers and versions are recorded in commit messages and in the [provenance log](../../outputs/funding/nlnet/genai_log/). No other LLM-based code assistant or chatbot is used on this project.

## 4. What AI does vs. what the founder does

This project operates a **founder-directed, AI-amplified** workflow. The division of labour is:

| AI (Claude / DeepSeek) | Founder (Jorge Mario Salazar Rios) |
|---|---|
| Drafts code under detailed specifications | Defines specifications, sets architectural direction |
| Drafts prose under structural outlines | Defines outlines, validates voice and accuracy |
| Runs analyses against committed data | Validates analysis correctness against the data |
| Generates test scaffolds and refactoring proposals | Decides what to merge; reviews every line before commit |
| Surfaces options at design crossroads | Picks the option; writes the Architecture Decision Record |

The founder is the sole human author, sole accountable principal, and sole signer of every public release. Where AI assistance influenced an artifact, the artifact is marked as such (see §6).

**Founder-attributed prose** (PR descriptions, blog posts, governance decisions, public statements, the founder's signed letters) may use AI as a drafting aid. The founder edits, sets the final voice, and signs. Such artifacts are marked `[ai-drafted, founder-edited]` rather than `[ai-assisted]` so the distinction between drafting and authorship is explicit.

## 5. Governance commitments (the three commitments)

These three commitments are the operational substance of the "founder as accountable principal" framing. They are real procedural guarantees, not aspirational language.

### 5.1 Architecture Decision Records (ADRs)

Every non-trivial design decision in the pipeline is recorded as an Architecture Decision Record:

- Written by the founder.
- Committed to the relevant repository under `docs/adr/NNNN-short-title.md`.
- Dated, numbered, and signed by the founder.
- Public from day one.
- Trigger criteria (non-exhaustive): introducing or removing a stage; changing a public API; changing the verdict-tier model; changing the benchmark schema; choosing between two materially different implementation approaches.

ADRs may be AI-drafted under the §4 hybrid rule, but the founder edits, signs, and commits them.

### 5.2 Benchmark spot-checks

For every public release of the benchmark dataset, the founder manually reviews and signs off on:

- **At least 10% of every release**, with a **minimum floor of 100 items per release** regardless of release size.
- Stratified across the release's categories (text-only / image / audio / multimodal).
- Findings — including any items rejected or corrected — are logged in `benchmark/governance/spot_check_NNNN.md` in the dataset repository.

Releases with fewer than 100 items receive a 100% review.

### 5.3 Release sign-off

No automated public releases. Every tagged release of every project repository is signed off by the founder via a release checklist:

- ADRs since the previous release are reviewed and confirmed accurate.
- Spot-check records are present for any benchmark release included.
- The release notes name the AI assistance involved in the release (model, scope).
- The tag and release notes are committed by the founder.

The release checklist template lives at `docs/release/RELEASE_CHECKLIST.md` in each repository.

## 6. Per-commit and per-document provenance

### Per-commit

Commits that include AI-generated content carry the convention recommended by NLnet's policy:

```
[ai-assisted] <short subject>

Model: claude-opus-4-7[1m]
Prompt: <one-line prompt summary or pointer to genai_log entry>
Output: <one-line outcome summary; "this commit" if the diff is the output>

<longer commit body if needed>
```

Founder-attributed prose drafts that are then edited use `[ai-drafted, founder-edited]` instead of `[ai-assisted]`.

Commits with no AI involvement carry no tag.

### Per-document

Standalone documents (specs, ADRs, blog posts, application materials) record their AI provenance in a `genai_provenance` block at the top of the file or in the project's central provenance log when they aggregate many prompts. The provenance log location is `outputs/funding/nlnet/genai_log/v3_provenance.md` (human-readable) and `.jsonl` (machine-readable).

## 7. Contributor policy

External contributors to any repository covered by this policy must follow the same disclosure standard. Specifically:

- PRs that include AI-assisted code must say so in the PR description, naming the model and version and a one-line prompt summary.
- PRs that include AI-drafted prose intended for the project (documentation, design proposals) follow the same disclosure.
- The founder reviews every PR before merge and may request additional provenance information.
- Contributors who use generative AI must have read NLnet's GenAI policy and this project policy before contributing.

This policy will be linked from every repository's `CONTRIBUTING.md` once repositories are public.

## 8. Public log

The full GenAI provenance log is published in two locations to ensure permanence:

- `https://github.com/projectgenesis-bv/.github/tree/main/transparency/` — machine-readable + human-readable, version-controlled.
- `https://projectgenesis.app/open/corruption-detection/genai/` — human-readable summary page.

The log is not hosted on third-party platforms that require login or may disappear, per NLnet's policy.

## 9. Quality, reproducibility, and copyright safety

Per NLnet's principles:

- All AI-generated outputs are reviewed for reproductions of copyrighted or otherwise incompatible material before commit.
- The founder verifies that any code-assistant outputs comply with the assistant's terms of use.
- AI assistance does not reduce the project's quality, clarity, reliability, or reproducibility. Where AI-generated content cannot be defended on the merits by the founder, it is rewritten or removed.

## 10. Policy versioning

This document is itself versioned. Every change is recorded in a changelog at the bottom of this file. Material changes (scope, governance commitments, tools) require a new version number.

---

## Changelog

| Date | Version | Change |
|---|---|---|
| 2026-05-16 | 1.0 | Initial version. In force from this date for the NLnet NGI Zero Commons Fund application (13th call, deadline 2026-06-01) and all subsequent project work. |
