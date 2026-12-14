# Fieldwork Studio

[![Fieldwork Studio · 30-second walkthrough](media/portfolio-walkthrough.gif)](media/portfolio-walkthrough.mp4)

[Open the live workbench](https://fieldwork-studio-app.vercel.app/) · [Download the 30-second recording](media/portfolio-walkthrough.mp4)

**Trace every judgment back to the original words.**

Fieldwork Studio is a research calibration workbench anchored in interview transcripts. The most error-prone step between multi-market interviews and product decisions is a model grouping surface-similar feedback under one cause, while the transcripts point to entirely different buying thresholds. This workbench lets researchers verify AI first-pass judgments line by line, reassign themes, keep counter-evidence visible, and turn every human correction into a traceable evaluation sample.

## What it does

| Module | Capability |
|---|---|
| Source Transcripts | Bilingual transcripts from China, Singapore, and the US, switchable by respondent, with market, role, team size, buying stage, and deal context on one screen. Every citation jumps to its timestamp in the original passage. |
| Research Board | Theme cards and a cross-market matrix in two views. Supporting evidence and counter-examples stay separate, themes are editable, and evidence lineage expands in one click. |
| Human Review & Re-attribution | Verify AI first-pass judgments one by one, drag evidence between themes. First pass, human revision, and the supporting quote sit side by side, so every correction leaves a trail. |
| Evidence Matrix | Theme × respondent coverage at a glance: supporting fragments, counter-examples, and missing evidence, each cell linked back to the transcript. |
| Product & Anti-Roadmap | Product decisions before and after calibration, side by side. When attribution changes, the Anti-Roadmap shows which strategies to push and which to kill. |
| Sales Battlecard | Calibrated customer objections become sales talk tracks and next actions, each line carrying its interview source. Handoff payloads are reviewable and sendable. |
| AI Eval & Audit | Human corrections export as a JSONL evaluation set, model judgments bound to human labels and transcript fragments. Audit view and Agent Trace cover the full run. |
| Workspace | Global search, shortcuts, guided tour. Evidence coverage, conflicts, and confidence changes are recorded live; state persists in the browser and resets on demand. |

## One complete calibration path

Singapore case, "price sensitive" theme card, click **P02 · 02:44**. The transcript shows budget language masking compliance and legal-approval constraints, not price. Re-attribute the signal, then check the theme card and Anti-Roadmap: how much evidence is left for a discount? Finish in the Sales Battlecard and the AI Eval JSONL, where every revision is locatable, reviewable, and exportable.

## Public Community Benchmark

**r/Notion 2026 AI Credits Backlash**: 12 real community complaints dissected line by line, original quote, V1 failure, V2 answer, evidence fragment, and human verdict side by side. Three guardrails toggle independently; pass rate, attribution hallucination rate, and failure classes recalculate live. All guardrails on: **11/12 pass (91.7%)**, 1 routed to human review. **Export Eval JSONL** downloads the full evaluation set.

## Next

Real transcript import and multi-user calibration, turning a single-researcher workbench into a research team's evidence hub: interviews in, judgments out, every judgment traceable to the original words.
