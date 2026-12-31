# SwitchPoint research log

## 2026-12-31 · Phase 1 · Evidence map v0.1

**Decision** — Narrow the hypothesis. Hold implementation. No model responses, evaluation scores, costs or power estimates were generated. The existing main-branch plan used 30 problems in three forms. The proposed new budget is separate.

**Scope** — English-language discovery queries through the review date. Search indexed scholarly pages and arXiv full-text search, then inspect primary records. Include direct mixed-input QA, controlled switch manipulation, language of evidence, translation decisions and concrete controls for arithmetic, script, position, output and mechanistic interpretation. Exclude programming-language mixing, speech-only tasks, generic surveys from the evidence count, unrelated homonyms and duplicate versions. Retain the NAACL paper for Tan and Joty, the CDL version for Kuwanto et al. and proceedings versions where identified. Do not count the independent report as a paper or independent dataset replication.

**Coverage** — 54 logged discovery queries, including failed and noisy searches, plus targeted page opens and the supplied links. The matrix has 23 published or workshop papers, 8 arXiv records, 1 anonymous manuscript and 1 independent report. Check the status column before citing. ArXiv labels describe the version inspected. The bibliography is a working BibTeX index with stable IDs and URLs, not final publisher-formatted entries. The limitations and opportunities are reviewer judgments. Model lists are illustrative. Selected full-text inspection is not a cover-to-cover audit.

**Access and negative results** — ACL Anthology, arXiv, publisher pages, GitHub and indexed OpenReview material were useful. Direct [Google Scholar](https://scholar.google.com/scholar?q=code-switching+reasoning+LLMs) and [Semantic Scholar](https://www.semanticscholar.org/search?q=code-switching%20LLM%20reasoning) results were inaccessible. Domain searches produced generic pages or noisy PDFs. These are outstanding citation searches. The supplied OpenReview PDF and the [indexed manuscript](https://openreview.net/pdf/d9675c8b8c75ba486963021c3ea5da8aa3678ede.pdf) triggered a browser check on direct open. S32 relies on indexed excerpts by title. Verify forum linkage, date and publication decision. S33 also uses the [CodeMixTax repository](https://github.com/sthanika-ai/CodeMixTax), README blob 91c04ed9b42031e6988156942297c75c269efa12. S28 full PDF and HTML were unavailable. Other lower-depth sources are marked in the matrix.

**Interpretation** — Targeted scoping review by one assistant. No independent second screen, frozen search index, exhaustive citation graph or PRISMA flow. Counts below describe queries, not unique search hits. Relevance rankings change. Direct ID checks and illustrative method papers were also used. No claim of absence follows from failed searches.

## Required before a priority claim

1. Retrieve S28 methods and supplements. Check whether both languages of the same facts are crossed with two queries, whether distractor language is independently randomized, and whether reversals are evaluated within a fixed template.
2. Trace citations in both directions for S06, S18, S26, S28, S30 and S31. Search for bilingual distractor suppression, evidence accessibility, relevant sentence translation, role reversal and language-of-evidence interactions. Record paper IDs and exclusion reasons. Resolve S32 and update preprint statuses.
3. Have a second reader independently classify each close study on the unit switched, necessity criterion, role reversal, script and direction controls, and scoring. Archive disagreements. Update matrix, BibTeX and decision together.
4. Stop or reposition as replication if an earlier study already estimates the same crossed contrast. If the evidence remains distinct, review a small blinded authoring sample before selecting checkpoints.

## Logged discovery queries

The three queries marked FT used arXiv literature search. The rest used web search. Order reflects retrieval, not priority.

1. `code mixing reasoning LLM "switch points" critical words selective translation arithmetic benchmark 2026`
2. `"Code-Switching Is Not Noise" LLM 03XIi5yeCb`
3. `"code-switching" "switch location" LLM reasoning position critical information math`
4. `"code-switching" "reasoning" controlled perturbations Hindi English LLM semantic role content words 2026`
5. `site:scholar.google.com code mixing reasoning LLM code-switching`
6. `site:semanticscholar.org code switching llms multilingual reasoning benchmarks`
7. `selective translation keywords multilingual reasoning prompting LLM translate critical tokens`
8. `site:arxiv.org multilingual "partial translation" LLM reasoning key words translate prompt`
9. `site:arxiv.org code switching input position mixing ratio mathematical reasoning multilingual critical spans`
10. `site:arxiv.org controlled code-switching LLM robustness switch type word substitution function content`
11. `site:arxiv.org "code-switching" reasoning switch where tokens semantic reasoning critical 2026 multilingual LLM`
12. `site:aclanthology.org "How and Where to Translate" multilingual prompt translation`
13. `site:aclanthology.org code switching benchmarks reasoning Hindi English Hinglish math code mixed QA LLM`
14. `"Code-switching" LLM linguistic constraints evaluation benchmark controlled minimal pairs`
15. `"selective translation" LLM keywords input multilingual reasoning prompting part words`
16. `"code-switched" reasoning "position" inputs LLM "switches" controlled benchmark 2026 math`
17. `"code-switched reasoning" ENCORE multilingual language models`
18. `CodeMixQA Winata 2026 ACL publication "Can Large"`
19. `"code-switching" mathematical reasoning GSM8K mixed-language questions code-mixed math word problems LLM Hinglish`
20. `"code-switching" "switching points" multilingual LLM reasoning evaluation position "code-mixing" input benchmark`
21. `"CodeMixBench" 18 ACL anthology EMNLP`
22. `"How and Where to Translate?" LLM arxiv`
23. `"code-mixed" adversarial attacks PolyGloss Bumblebee NLP`
24. `"code-mixing" "reasoning" Hinglish benchmark evaluation Indic LLM Hindi GSM8k romanized Hindi`
25. `"reasoning" "code-switching" controlled "switching" multilingual across languages math input switches arxiv benchmark 2026 language mixing mixed language prompts`
26. `cross-lingual reasoning "RuleTaker" code-switched facts query language supporting facts multilingual reasoning logical benchmark`
27. `"code-switched" "reasoning" facts multi-hop questions cross-lingual evidence mix languages XQA benchmark`
28. `"selective" translate question keywords multilingual LLM reasoning "translation" key entities prompts 2026`
29. FT `code-switched input switch position reasoning critical information language mixing LLM`
30. FT `code switching math reasoning benchmark Hinglish language switching position`
31. FT `selective translation multilingual reasoning critical keywords`
32. `"relevant" "irrelevant" "code-switched" reasoning multilingual LLM switch content benchmark math`
33. `"code switching" "distractors" mixed language multi-hop reasoning supporting evidence relevance LLM benchmark`
34. `"Rewrite What Matters" translation multilingual query rewriting`
35. `site:aclanthology.org "Linguistics Theory Meets" Equivalence`
36. `site:aclanthology.org HI-REASO benchmark`
37. `site:aclanthology.org "Code-Mixing on Sesame" NAACL 282`
38. `"Learning When to Translate" reasoning arxiv`
39. `"code-mixed" "math word problems" mathematical reasoning benchmark mixing Hindi English relevance switches`
40. `"code-switching" "critical" keywords important words LLM code-mixing importance targeted evaluation switch nouns language LLM input robustness`
41. `"MGSM" Freda shi ICLR 2023 Language Models are Multilingual`
42. `"Multilingual Language Models Encode Code-Switches" arxiv`
43. `"multilingual" "irrelevant information" GSM-IC multilingual distractors math reasoning different languages`
44. `"mixed-language" "distractors" cross lingual retrieval multilingual language bias relevant documents LLM RAG language evidence`
45. `"code-switched" "multi-hop" multilingual reasoning code-switching mQA question MuSiQue evidence language`
46. `"code-switching" "switch position" language LLM evaluation model word salience content function words switch site`
47. `"XHotpotQA" role counterfactual aligned variants distractors matched languages reader ablation`
48. `"cross-lingual" multilingual reasoning "distractors" language of relevant passages LLM language bias supporting document multilingual RAG evaluation`
49. `"language" "supporting facts" multilingual reasoning "distractors" controlled evidence language assignment cross-lingual QA performance multilingual multi-hop reasoning mRAG language bias`
50. `"Breaking the Language Barrier" Foroutan mBERT XLM RoBERTa ruleTaker`
51. `"Code-Switching Is Not Noise" "Actually Speak" openreview 03XIi5yeCb authors`
52. `"GSM-Symbolic" ICLR 2025 site:iclr.cc`
53. `site:aclanthology.org "Lost in the Middle" TACL Liu 2024`
54. `"CodeMixQA" site:aclanthology.org Winata 2026 "Understand"`
