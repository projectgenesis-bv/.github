# Project Genesis — Open Source

Open-source infrastructure for **detecting and repairing corruption in AI-generated long-form content**.

This is the open-source organisation for **[Project Genesis B.V.](https://projectgenesis.app)** (KVK 42029538, 's-Hertogenbosch, Netherlands). It exists separately from our commercial publishing site so that the open-source toolkit has its own home, its own contributors, and its own roadmap.

---

## What lives here

A four-stage pipeline for AI-generated long-form text and multimodal content. Each stage is independently usable. Together they form a complete detect-and-repair system that does not regenerate the document.

| Repository | Stage | Status |
|---|---|---|
| [`critic`](#) | Stage 1 — multi-aspect failure-span detector | populates with M2 (NLnet milestone 2) |
| [`editor`](#) | Stage 2 — surgical, provenance-tracked repair | populates with M3 |
| [`fact-guardian`](#) | Stage 3 — three-tier verdict gating before Tier-1 edits apply | populates with M4 |
| [`multimodal-consistency`](#) | Stage 4 — text ↔ image ↔ audio alignment | populates with M5 |
| [`benchmark-dataset`](#) | D6 — public corrupted-vs-clean benchmark, mirrored to Hugging Face | populates with M2 (v0.1) and M5 (v1.0) |
| [`reproducibility`](#) | D7 — runnable scripts for every published measurement | populates throughout |
| [`docs`](#) | D8 — architecture spec, tutorials, integration examples | populates throughout |

Repositories are created and made public as each milestone ships. This README will be updated as repos go live.

---

## License

**Apache License 2.0** for all code, specifications, documentation, and benchmark datasets. No "open core" carve-outs. No proprietary dependencies. No royalty-bearing components. The Apache 2.0 patent grant explicitly protects downstream users.

---

## Funding

An application is in preparation for the **NLnet NGI Zero Commons Fund** (13th call, deadline 2026-06-01) to fund a 9-month project that would release Stages 1–4, the public benchmark dataset, and the reproducibility scripts. The Edition-2 v7 prototype that informs the project runs internally on Project Genesis's commercial publishing pipeline.

Internal validation as of **2026-05-16**: **184 chapters across three book corpora in two languages, with 86.2% apply rate (2,461 of 2,854 proposed edits applied cleanly) and 2 chapter-level halts.** If funded, the grant would pay for the work to generalise, openly release, and benchmark this prototype.

---

## Transparency & AI use

This project releases an open-source toolkit for detecting and repairing failures in AI-generated long-form content. So it matters how we use AI ourselves.

We operate a **founder-directed, AI-amplified workflow**: Claude (Anthropic, via Claude Code CLI) and DeepSeek assist with drafting code, drafting prose, running analyses, and surfacing options. The founder — Jorge Mario Salazar Rios — sets direction, validates every output, edits the final voice, and signs every public release. Three governance commitments back this up: Architecture Decision Records for every non-trivial design decision; manual founder review of ≥10% of every benchmark dataset release (100-item floor); and founder sign-off on every public release.

Full disclosure, per-prompt provenance log, and project GenAI policy:

- 📜 **Project GenAI policy:** [`policies/genai-policy.md`](policies/genai-policy.md)
- 📋 **Per-prompt provenance log (machine-readable + human-readable):** [`transparency/`](transparency/)
- 🕰️ **Historical summary** for materials produced before per-prompt logging began: [`transparency/historical-summary.md`](transparency/historical-summary.md)
- 🌐 **Public summary page (human-readable):** [`projectgenesis.app/open/corruption-detection/genai/`](https://projectgenesis.app/open/corruption-detection/genai/)
- 📚 **NLnet's GenAI policy that frames this work:** [`nlnet.nl/foundation/policies/generativeAI/`](https://nlnet.nl/foundation/policies/generativeAI/)

External contributors who use generative AI must follow the same disclosure standard. See [`policies/genai-policy.md`](policies/genai-policy.md) §7 for the contributor policy.

---

## Get involved

Repositories will be open to issues and pull requests as each milestone lands. Until then, the fastest way to engage is by email: **`jorge@projectgenesis.app`**.

If you are a researcher working on hallucination detection, structural-corruption analysis, or vision-language consistency and would like to collaborate on the benchmark dataset (D6), we are particularly interested.

---

## Contact

**Jorge Mario Salazar Rios** · Sole director, Project Genesis B.V.
PhD, University of Groningen · Postdoctoral research, Colombia · Six years applied AI consulting

`jorge@projectgenesis.app`

Project Genesis B.V., Hinthamereinde 76 E, 5211PP 's-Hertogenbosch, Netherlands.
KVK 42029538 · BTW NL869382329B01.
