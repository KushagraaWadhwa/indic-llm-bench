# SwitchPoint | Does the language of a fact matter more when the answer depends on it?

**31 December 2026 · Research decision** — Continue design review. Do not commit to a large benchmark or claim priority yet.

[Evidence matrix](matrix.csv) · [Working bibliography](references.bib) · [Search log and unresolved checks](SEARCH.md)

The 32 manuscripts and separate report map to S01–S33 in the matrix. Each row links to a source. Findings below belong to prior work. All design choices and calculations below are proposals, with no SwitchPoint data collected.

## What would a reviewer challenge?

| Prior evidence | What it rules out as a broad contribution | What remains to test |
|---|---|---|
| [Qi et al., S30](https://aclanthology.org/2025.mrl-main.15/) vary relevant and distracting passage language. Their multi-passage comparison holds gold evidence outside the query language and varies distractors and counts. [XRAG, S31](https://aclanthology.org/2025.findings-emnlp.849/) annotates relevant documents. | First test of evidence relevance and language. Even a positive gap could reflect ignoring foreign-language distractors. | Can one identical update change its apparent language cost when only the query changes its relevance? |
| [XHotpotQA, S28](https://arxiv.org/abs/2608.27481) explicitly labels bridge, answer-bearing and distractor roles. The abstract reports conditional F1 differences. | First benchmark to assign languages by reasoning role. | Inspect full methods before claiming even the narrower comparison. Association across items and an intervention within items answer different questions. |
| [Foroutan et al., S18](https://aclanthology.org/2023.findings-emnlp.632/) split question from logic context. [Lost in the Mix, S06](https://aclanthology.org/2026.acl-long.2080/) varies direction, swaps nouns and compares ratio-based switches. [Tan and Joty, S11](https://aclanthology.org/2021.naacl-main.282/) search for harmful substitutions. | First controlled switch, targeted perturbation or mixed logical reasoning evaluation. | Predefine answer dependence independently of model errors and grammatical category. |
| [Minimal pairs, S02](https://aclanthology.org/2025.acl-long.910/) find strong closed-class effects. [CSPref, S17](https://aclanthology.org/2026.cdl-1.1/) shows generation direction matters. | Treating a translated negation versus a descriptive noun as a clean manipulation. | Match predicate class, source direction, acceptability and discourse position. |
| [CodeMixQA, S04](https://arxiv.org/abs/2601.07153) uses SimpleQA Verified with native judgments. [CodeMixBench, S05](https://aclanthology.org/2025.emnlp-main.109/) already includes mixed GSM8K. [Indi-RomCoM, S13](https://arxiv.org/abs/2606.30790) varies intensity. [CodeMixTax, S33](https://sthanika.ai/research/codemix-tax-2026) aligns five forms. | Novelty from Hinglish, eight conditions or number of model runs. | S33 emphasizes Romanization costs while S04 found no consistent script preference across its Indic comparisons. Tasks, models and transliteration differ. Test script as a separate interaction. |
| [Li et al., S01](https://aclanthology.org/2025.emnlp-main.1654/) manipulate generated reasoning. [Lin and Jurgens, S12](https://arxiv.org/abs/2604.15490) study training. | Inferring that input switching must harm reasoning from the language of a generated trace. | Hold inference policy fixed. A behavioral result cannot by itself locate a hidden reasoning failure. |
| [Mondshine et al., S26](https://aclanthology.org/2025.findings-naacl.73/) translate prompt components. [Kang et al., S07](https://aclanthology.org/2026.findings-acl.1586/) gate translation by predicted failure. S08–10 and S14 cover routing, rewriting and protected spans. | Selective translation as a new general idea. | Can predicted necessary clauses beat matched random translation after counting detection, translation and verification? |
| [Anonymous submission, S32](https://openreview.net/pdf?id=03XIi5yeCb) and [OLA, S19](https://aclanthology.org/2026.acl-long.2162/) separate task completion from language choice. | Treating English output or successful normalization as evidence of pragmatic success. | Keep user wording intact, score numbers separately and evaluate register if answers become free text. |

## A test that could fail

Rahul's starting quantity is necessary. Switching it compares two necessary facts. Replacing it with scenery introduces a different problem because scenery rarely contains numbers or the same syntax as a mathematical operation. Instead use two independent, parallel events.

| Part | English | Romanized Hindi candidate |
|---|---|---|
| Fixed setup | Asha has 20 books. Ravi has 18 books. | Keep setup in English. |
| A | Asha sells 5 books. | Asha 5 kitaabein bechti hai. |
| B | Ravi sells 7 books. | Ravi 7 kitaabein bechta hai. |
| Query A | How many books does Asha have left? | Gold 15 |
| Query B | How many books does Ravi have left? | Gold 11 |

This is a schematic example pending bilingual review. Balance name, gender and morphology across worlds. Both questions are asked in separate fresh sessions. Changing the query creates a second problem. Within each query all language versions preserve meaning and the answer.

Define necessity by intervention on a verified solution. Changing the number sold in A from 5 to 6 changes A's answer from 15 to 14 and leaves B's answer at 11. Also test the reverse and change the operation. Deleting a necessary fact should underdetermine the answer. Reject shortcuts, duplicate solutions, ambiguous references, equal answers and cases where the wrong operation accidentally gives the right result. A plausible irrelevant update is a distractor, not neutral background. Reserve neutral filler and no-distractor comparisons for a follow-up.

## Preserve the response budget

For each of 50 independent scenarios, cross two queries with four update assignments. E means English and H means Romanized Hindi. The setup, question language and response instructions stay fixed. HH is bilingual at the prompt level.

| Updates A/B | Ask A | Ask B |
|---|---|---|
| EE | Baseline | Baseline |
| HE | Necessary switched | Distractor switched |
| EH | Distractor switched | Necessary switched |
| HH | Both switched | Both switched |

This changes the original 50 questions × eight forms to 50 scenarios × two questions × four forms. Three models still give 1,200 responses. The two questions are correlated. The design gives up broad script coverage for identification. It tests sentence-level language assignment, not spontaneous Hinglish or token-level boundaries. Match syllable or word length where practical, keep digit notation constant and balance discourse order across scenarios. Use independent names in separate clauses. Match language-switch counts with English material before and after both slots. Rotate name order and event order independently. Include addition and subtraction symmetrically. Avoid making relevance synonymous with a last-mentioned name. Later test indirect queries to remove exact name matching.

## What the metric means

For one model, let Y(q, form) be binary correctness. Average each of the following over scenarios.

- B = [Y(A, EH) + Y(B, HE)] / 2, when only the distractor switches.
- C = [Y(A, HE) + Y(B, EH)] / 2, when only the necessary event switches.
- E and H are the corresponding two-query averages for EE and HH.
- Primary contrast Δ = B − C = (E − C) − (E − B). Positive values favor switching the distractor. Multiply by 100 for percentage points.

The same HE prompt body contributes once in each role. A stable preference for translating A rather than B cancels under equal weighting. Query-specific lexical overlap, salience and comprehension can still interact with language. We estimate the total effect of these particular renderings on answer correctness. We cannot infer a failure of the internal arithmetic algorithm.

Report E − C and E − B alongside Δ. Hypothetically E = 80%, B = 85%, C = 80% gives Δ = 5 points with zero critical loss. E = 80%, B = 80%, C = 75% gives the same Δ through critical loss. H − C − B + E describes nonadditivity on the accuracy scale. HH also changes adjacent language boundaries, so interpret that interaction cautiously.

For a single pair Δ equals the probability of B correct and C wrong minus the reverse. Report both counts, both-correct and both-wrong, invalid responses and wrong-answer agreement. Agreement alone can reward a consistent mistake. Freeze numeric parsing and report malformed answers as incorrect with a sensitivity analysis.

## Inference and feasibility

- Select one primary checkpoint and one two-sided contrast before confirmatory collection. Report the other checkpoints separately. Preserve all responses from a scenario when bootstrapping. If templates repeat, sample independent template families first and show the number of families. Few families make intervals fragile. An exact McNemar test applies to independent pairs, not pooled queries or models. Use Holm adjustment for a prespecified family of secondary comparisons.
- For one independent pair per item with discordance probability d, the difference takes values −1, 0, 1. Its second moment is d, so the variance is d − Δ². For illustration only, d = 0.20 and Δ near zero yield a normal 95% half-width of about 12.4 points at n = 50. This is not the precision of the crossed design. Estimate the variance of the scenario average and simulate clustered power over plausible discordance and family correlations. Choose a smallest meaningful effect before inspecting outcomes. Keep pilot items out of confirmation.
- H1 becomes a two-sided test with a predicted positive sign. H2 is exploratory unless comparing several sizes within families under matched tuning and quantization. H3 concerns the number of necessary operations, independent of domain and prompt length. H4 requires a held-out selector. H5 concerns association with token expansion, a possible consequence of switching. Adjusting for it in the primary model could remove part of the effect. A correlation alone cannot establish mediation.
- Begin with arithmetic and a small separate logic authoring check. Treat depth as a factor and negation as an operator. Defer commonsense when multiple valid explanations prevent reliable necessity labels. Use unseen templates, archive original authorship and source rights, and check near-duplicates against common benchmarks. Novel wording cannot certify absence from pretraining.
- Have two independent bilingual readers solve variants blind to hypotheses, review translations for quantities, scope and reference, and judge fluency separately. Randomize presentation so one reader does not see all siblings consecutively. Log disagreements, agreement, exclusions and adjudication before inference. Seek institutional guidance on consent, compensation and review before recruitment.
- Screen hardware, licenses and Hindi competence before choosing checkpoints. Pin revision, tokenizer, chat template, decoding, precision, seeds, dependencies and hardware. Record failures, retries, raw answers, input and output lengths, warm-up and latency. Compute costs remain unmeasured. No paid runs are authorized.
- To separate reading from computation, ask which event applies, then separately request the equation and numeric answer. Use independent prompts. Correct equation but wrong number suggests a different failure than choosing the wrong actor. Supplying a gold equation is an intervention that bypasses language understanding. Keep such probes separate from primary scoring.

## Decision after the evidence audit

Proceed only if prior work leaves the crossed comparison open and blinded reviewers can reliably distinguish necessary from irrelevant updates without asymmetric translation errors. A promising international submission would need held-out template replication, credible uncertainty, an independent reasoning domain or language direction, and useful errors or a precise null. A single small pilot is better suited to feedback at a workshop. No venue outcome is predictable.

If the exact design exists, prioritize an independent replication that tests whether an apparent critical penalty is actually distractor suppression. If the effect tracks script, cross Romanization and Devanagari with the same roles. If it vanishes under review, publish the failed manipulation and uncertainty in the log. Avoid a mechanism claim without a reliable behavioral target.

For mitigation, evaluate unchanged prompts, full translation, translating the whole context, random equal-length clauses, an input-level translation gate, predicted relevant clauses and a gold-label oracle. Use held-out templates. Never expose gold answers or solutions to the predicted selector. Charge all calls and latency, including selection and failed translations. Test a translation-free emphasis control and record semantic corruption. Only pursue hidden-state experiments after replication. Use matched controls and interventions on answer behavior, not attention plots alone.
