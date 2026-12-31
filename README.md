# Indic LLM Bench

Research plan · Implementation pending

## First experiment

**Does a model change its answer when the same reasoning problem moves between English, Hindi and Hinglish?**

- [ ] Write 30 original multiple-choice problems split evenly across arithmetic, everyday inference and Indian context. Have a bilingual reviewer check all three versions for equal difficulty and identical option order.
- [ ] Run one fixed model revision with greedy decoding and a letter-only response. Score invalid answers as incorrect. Compare against a second model using the same prompts.
- [ ] Report accuracy by language, the fraction of triplets with inconsistent predictions and paired accuracy gaps. Bootstrap by problem ID. Inspect translation errors separately.

### Release criteria

A Hindi and Hinglish pilot with 90 prompts, a scored prediction file and five reviewed disagreements or all disagreements if fewer. Treat this as a pilot.

Save the Git commit, dependency versions, input revision, configuration, seeds and rerun command with the report. Explain at least one limitation before drawing conclusions.
