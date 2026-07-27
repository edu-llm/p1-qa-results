# P1 QA Augmentation Results

This repository contains the results, dataset artifacts, model checkpoints, and evaluation summaries for the P1 QA augmentation experiment.

The core finding is positive but narrow.

Diverse question-answer augmentation strongly improved QA-shaped retrieval over trained synthetic facts and trained OpenStax educational claims compared with matched diverse prose.

The result does not show format-independent knowledge, unseen-source generalization, broad educational reasoning, or superiority over every structured educational rewrite.

## One-Minute Summary

We tested whether a language model retrieves trained facts more reliably when the training data presents those facts as diverse question-answer examples instead of diverse prose.

In a controlled synthetic Stage 1 preflight, diverse QA reached `59.01%` held-out first-answer accuracy while diverse prose reached `0.00%`.

In the main Stage 2 OpenStax experiment, diverse QA reached `65.24%` held-out first-answer accuracy while diverse prose reached `0.12%`.

The final QA model also reached `98.51%` on exact training QA questions.

This means the QA-trained model learned the QA examples and transferred strongly to new question wordings about the same trained claims.

The limitation is prompt format.

The QA model performed well under QA-like prompts, but it mostly failed under several non-QA prompt formats.

So the supported conclusion is QA-shaped retrieval, not general format-independent knowledge.

## Research Question

The motivating question was:

> Does QA-style augmentation make factual knowledge easier for a model to retrieve than prose-only augmentation?

The experiment was motivated by the observation that a model can appear to store information in text form while still failing to answer questions that ask for the same information in a different form.

Our practical question was whether converting source-grounded claims into diverse QA renderings improves answerability under held-out question wording.

## Hypotheses

### H1: QA augmentation improves QA-shaped retrieval.

Supported.

Both Stage 1 and Stage 2 showed a large advantage for QA-form training when evaluation used question-like prompts.

### H2: QA augmentation creates format-independent knowledge.

Not supported by this run.

The format evaluation showed strong performance for QA-like prompts and weak performance for several non-QA prompt formats.

### H3: QA augmentation improves retrieval on real educational claims, not only synthetic facts.

Supported within the tested boundary.

Stage 2 used OpenStax-derived educational passages, source-grounded claims, and held-out question wording.

### H4: QA augmentation beats all structured educational formats.

Not tested.

A source-grounded tutorial or worked-explanation control was not included in the final continuation comparison.

### H5: QA augmentation generalizes to unseen claims or unseen sources.

Not tested.

The held-out questions ask about trained claims using new question wording.

They do not test claims or sources that were absent from training.

## Experiment Design

### Stage 1: Synthetic Mechanism Preflight

Stage 1 used synthetic fictional-person facts with controlled answers.

The goal was to test whether the QA-versus-prose mechanism appears in a small fully controlled setting.

The main comparison was:

- C2 diverse prose.
- C3 diverse QA.

Evaluation used held-out question wording.

The primary metric was first-answer accuracy.

Stage 1 is a mechanism and pipeline check, not the main real-world evidence.

### Stage 2: Main OpenStax Educational-Claim Study

Stage 2 used OpenStax-derived educational passages.

The dataset contains source passages, extracted source-grounded claims, accepted answers, training renderings, and held-out evaluation questions.

The main comparison was:

- q1 diverse prose.
- q3 diverse QA.

Both q1 and q3 used the same claim release.

The final evaluator used this prompt shape:

```text
Question: {question}
Answer:
```

The model was a scratch GPT-2 style causal language model with `162,462,720` parameters.

## Dataset

Dataset release:

`openstax_stage2_v4_llm_augmented_k4_no_pack_300m`

Stage 2 counts:

| Item | Count |
| --- | ---: |
| Source passages | `1,962` |
| Claims | `5,886` |
| Training documents | `70,632` |
| Documents per arm | `23,544` |
| Held-out eval questions | `11,774` |
| Exact q3 training-probe questions | `23,544` |
| Variants per claim | `4` |
| Sequence length | `512` |

Packing was disabled.

The q1 and q3 rewrites were generated through TrueFoundry using `openai-group/gpt-5.4-mini`.

Validation checked source grounding, coverage, condition structure, source-ledger integrity, evaluation-manifest integrity, and held-out wording leakage.

## Main Results

### Stage 1 Synthetic Facts

| Arm | Tokens | Final loss | Held-out first-answer accuracy |
| --- | ---: | ---: | ---: |
| C2 diverse prose | `1,084,577,661` | `0.3448078036` | `0 / 12,000 = 0.00%` |
| C3 diverse QA | `967,188,232` | `0.2138365420` | `7,081 / 12,000 = 59.01%` |

C3 consumed fewer pretraining tokens than C2 and still won by `59.01` percentage points.

This makes the Stage 1 result unlikely to be explained by QA simply receiving more tokens.

### Stage 2 Base Runs

| Arm | Tokens | Final loss | Held-out first-answer accuracy |
| --- | ---: | ---: | ---: |
| q0 normal fact | `300,002,224` | `0.1651674807` | `0 / 11,774 = 0.00%` |
| q1 diverse prose | `330,923,069` | `0.3406253159` | `137 / 11,774 = 1.16%` |
| q3 diverse QA | `352,465,893` | `0.4242473245` | `6,116 / 11,774 = 51.94%` |

The base q3 result was already strong.

Before continuation, q3 reached `20,999 / 23,544 = 89.19%` on exact training QA questions.

### Stage 2 Final Continuation

| Arm | Total observed tokens | Final loss | Held-out first-answer accuracy |
| --- | ---: | ---: | ---: |
| q1 diverse prose | `521,882,127` | `0.2124182135` | `14 / 11,774 = 0.12%` |
| q3 diverse QA | `555,855,144` | `0.3213637769` | `7,681 / 11,774 = 65.24%` |

The final q3 versus q1 held-out first-answer gap was about `65.12` percentage points.

The final q3 exact-match score was `7,664 / 11,774 = 65.09%`.

The final q3 exact training-probe score was `23,193 / 23,544 = 98.51%`.

## Format Evaluation

The format evaluation tested whether the answer survives when the prompt interface changes.

| Prompt format | q1 diverse prose | q3 diverse QA |
| --- | ---: | ---: |
| `qa_current` | `0.12%` | `65.24%` |
| `question_only` | `0.06%` | `53.63%` |
| `chat` | `0.12%` | `3.02%` |
| `prose_prefix` | `1.90%` | `1.21%` |
| `short_answer` | `0.08%` | `0.00%` |
| `answer_is` | `0.18%` | `0.00%` |

This is the key boundary of the result.

QA augmentation made trained claims much easier to retrieve under QA-like prompts.

It did not produce robust format-independent answerability.

## What This Proves

This run supports the claim that diverse QA augmentation can substantially improve QA-shaped retrieval over trained facts and trained educational claims.

It also supports the claim that the effect survives held-out question wording.

The Stage 2 q3 model did not merely memorize exact training questions.

It performed strongly on held-out question wordings and reached near-complete performance on exact training QA probes.

## What This Does Not Prove

This run does not prove that QA augmentation creates format-independent knowledge.

It does not prove broad educational reasoning.

It does not prove unseen-claim generalization.

It does not prove unseen-source generalization.

It does not prove that QA beats all structured educational rewrites.

It does not prove a strict equal-token causal isolation.

It does not provide seed-level statistical confidence.

## Interpretation

The most defensible interpretation is that QA-form training teaches a model a highly usable retrieval interface for facts it has already trained on.

The model becomes much better at answering questions about those claims.

However, the learned behavior is still tied to the prompt format.

That matters because a stronger knowledge claim would require the answer to remain accessible across multiple natural interfaces.

## Repository Contents

```text
.
|-- README.md
|-- SHA256SUMS
|-- data/
|   |-- README.md
|   |-- dataset_manifest_summary.json
|   |-- openstax_stage2_v4_llm_augmented_k4_no_pack_300m/
|   `-- openstax_stage2_v4_llm_augmented_k4_gpt54mini_rewrites/
|-- docs/
|   `-- result_writeup_google_docs_friendly.md
|-- models/
|   |-- README.md
|   |-- model_summary.json
|   |-- q1_diverse_prose_final/
|   `-- q3_diverse_qa_final/
`-- results/
    |-- artifact_index.md
    `-- metrics_summary.json
```

`data/` contains the frozen Stage 2 dataset and rewrite audit records.

`models/` contains the final q1 diverse prose checkpoint and final q3 diverse QA checkpoint.

`results/` contains the machine-readable metrics summary and artifact index.

`docs/` contains the longer narrative report.

`SHA256SUMS` contains checksums for the released files.

## Future Work

The next experiment should not simply repeat q3 versus q1 under the same `Question: ... Answer:` evaluator.

The next experiment should target at least one of the remaining gaps:

- Add a q4 tutorial or worked-explanation control to compare QA against another structured educational format.
- Train or finetune with mixed prompt formats to test whether the QA advantage can become format-robust.
- Build an unseen-claim split to test generalization beyond trained claims.
- Build an unseen-source split to test transfer beyond trained passages.
- Run strict equal-token controls if the causal claim requires exact token matching.
- Run seed replication if the result needs statistical confidence instead of a directional decision.

## Bottom Line

The P1 QA direction should move forward as a positive result for QA-shaped retrieval.

The next phase should focus on robustness, controls, and generalization rather than proving the same q3-over-q1 result again.
