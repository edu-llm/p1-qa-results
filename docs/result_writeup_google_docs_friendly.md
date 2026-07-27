# P1 QA Augmentation Result

## Summary

We tested whether facts and educational claims become easier for a model to retrieve when the training data includes diverse question-answer renderings instead of only diverse prose renderings.

The answer is yes for QA-shaped retrieval.

In the synthetic Stage 1 run, the diverse QA model answered `7,081 / 12,000 = 59.01%` held-out questions correctly, while the diverse prose model answered `0 / 12,000 = 0.00%`.

In the real educational Stage 2 run, the diverse QA model answered `7,681 / 11,774 = 65.24%` held-out OpenStax claim questions correctly, while the diverse prose model answered `14 / 11,774 = 0.12%`.

The strongest claim is narrow.

QA augmentation improves QA-shaped retrieval over trained facts and trained educational claims.

The result does not yet prove format-independent knowledge, unseen-claim generalization, or that QA is better than every structured educational data format.

## What We Were Testing

The original question was whether QA-style augmentation makes knowledge more extractable.

This was motivated by Allen-Zhu and Li's work on knowledge storage and extraction.

Their core lesson is that a language model can memorize biography text but still fail to answer a differently phrased question about the same fact.

Our Stage 1 tested that idea with synthetic fictional people.

Our Stage 2 tested the applied version with real OpenStax educational passages and source-grounded claims.

## Stage 1 In Plain English

Stage 1 used fake people and controlled facts.

Every answer was known exactly.

The model saw the same kind of facts in two main formats.

C2 showed diverse prose renderings.

C3 showed diverse QA renderings.

Evaluation used held-out question wording, so the model could not simply repeat an exact training question.

The primary metric was first-answer accuracy.

Full exact-match scoring was too strict for this run and stayed at `0.00%` for both arms.

### Stage 1 Result

C2 diverse prose:

- Tokens consumed: `1,084,577,661`
- Pretrain final loss: `0.3448078036`
- Held-out first-answer score: `0 / 12,000 = 0.00%`

C3 diverse QA:

- Tokens consumed: `967,188,232`
- Pretrain final loss: `0.2138365420`
- Held-out first-answer score: `7,081 / 12,000 = 59.01%`

C3 consumed fewer pretraining tokens than C2 and still won by `59.01` percentage points.

That makes the result unlikely to be explained by QA simply receiving more tokens.

### Stage 1 Post-QA Finetune

We also tried a post-QA finetune.

That finetune did not preserve the raw C3 advantage.

C2 after post-QA finetune:

- Post-QA loss: `0.1141475563`
- Held-out first-answer score: `247 / 12,000 = 2.06%`

C3 after post-QA finetune:

- Post-QA loss: `0.1497608796`
- Held-out first-answer score: `251 / 12,000 = 2.09%`

The raw C3 advantage went from `+59.01` percentage points to `+0.03` percentage points.

We interpret this as interference from the tested finetune recipe, not as failure of the raw QA-pretraining mechanism.

## Stage 2 In Plain English

Stage 2 used real educational content.

The source material came from OpenStax-derived passages.

We extracted source-grounded claims and generated matched training renderings.

The main comparison was q1 diverse prose versus q3 diverse QA.

Both conditions used the same claim release.

The held-out evaluation asked new question wordings about the trained claims.

The model was a scratch GPT-2 style causal LM with `162,462,720` parameters.

The final comparison used the same prompt shape for both arms:

```text
Question: {question}
Answer:
```

## Stage 2 Dataset

Release name:

`openstax_stage2_v4_llm_augmented_k4_no_pack_300m`

Dataset counts:

- Source passages: `1,962`
- Claims: `5,886`
- Training documents: `70,632`
- Documents per arm: `23,544`
- Held-out eval questions: `11,774`
- Exact q3 training-probe questions: `23,544`
- Variants per claim: `4`
- Packing: disabled
- Sequence length: `512`

The q1 and q3 rewrites were generated through TrueFoundry using `openai-group/gpt-5.4-mini`.

The generation prompt excluded held-out questions.

Validation checked source grounding, coverage, condition structure, and held-out wording leakage.

## Stage 2 Base Run

q0 normal fact:

- Tokens consumed: `300,002,224`
- Final loss: `0.1651674807`
- Held-out first-answer score: `0 / 11,774 = 0.00%`

q1 diverse prose:

- Tokens consumed: `330,923,069`
- Final loss: `0.3406253159`
- Held-out first-answer score: `137 / 11,774 = 1.16%`

q3 diverse QA:

- Tokens consumed: `352,465,893`
- Final loss: `0.4242473245`
- Held-out first-answer score: `6,116 / 11,774 = 51.94%`

The base q3 result was already strong.

The exact q3 training probe before continuation was `20,999 / 23,544 = 89.19%`.

## Stage 2 Final Continuation

We continued q1 and q3 from their completed base checkpoints.

q0 was not continued because the decisive comparison was q3 diverse QA versus q1 diverse prose.

q1 diverse prose final continuation:

- Continuation tokens: `190,959,058`
- Total observed tokens: `521,882,127`
- Final loss: `0.2124182135`
- Final held-out first-answer score: `14 / 11,774 = 0.12%`
- W&B run ID: `9dec5bb6e32fa6ef`

q3 diverse QA final continuation:

- Continuation tokens: `203,389,251`
- Total observed tokens: `555,855,144`
- Final loss: `0.3213637769`
- Final held-out first-answer score: `7,681 / 11,774 = 65.24%`
- Final exact match: `7,664 / 11,774 = 65.09%`
- W&B run ID: `045ca59f34b90fda`

The final q3 versus q1 first-answer gap was about `65.12` percentage points.

q3 improved by `13.29` percentage points from its base held-out result.

q1 declined by about `1.04` percentage points from its base held-out result.

## Exact Q3 Training Probe

The exact q3 training probe asks whether the q3 model can answer questions that match its own training QA examples.

Before continuation:

- `20,999 / 23,544 = 89.19%`

After continuation:

- `23,193 / 23,544 = 98.51%`

This passes the `95%` exact-training gate.

That matters because it shows q3 learned its own QA training format and still transferred strongly to held-out question wording.

## Format Evaluation

The format evaluation tested whether the answer survives when we change the prompt interface.

q3 was strong under the current QA prompt:

- `qa_current`: `7,681 / 11,774 = 65.24%`

q3 was also strong when given only the question text:

- `question_only`: `6,314 / 11,774 = 53.63%`

q3 was weak under several other formats:

- `short_answer`: `0 / 11,774 = 0.00%`
- `answer_is`: `0 / 11,774 = 0.00%`
- `chat`: `355 / 11,774 = 3.02%`
- `prose_prefix`: `142 / 11,774 = 1.21%`

This is the main limitation.

The model learned a QA-conditioned retrieval behavior.

It did not learn a fully format-independent fact representation.

## What We Proved

We proved that diverse QA augmentation can strongly improve QA-shaped retrieval over trained facts and trained educational claims.

We proved that the result survives held-out question wording.

We proved that diverse prose was not competitive under the current QA-shaped evaluator.

We proved that the final q3 model learned its own QA examples.

We also proved that the effect is format-sensitive.

## What We Did Not Prove

We did not prove that QA creates format-independent knowledge.

We did not prove that QA improves broad educational reasoning.

We did not prove unseen-claim generalization.

We did not prove unseen-source generalization.

We did not prove that QA beats every structured educational rewrite.

We did not prove the strict equal-token version of the hypothesis.

We did not run enough independent seeds to claim a confidence interval.

## Final Decision

The P1 QA direction should move forward as a positive result for QA-shaped retrieval.

We should not spend the next run repeating q3 versus q1 under the same `Question: ... Answer:` evaluator.

That comparison is answered strongly enough for the current research decision.

The next experiment should target one of the remaining gaps:

- Add a q4 tutorial or other structured educational control.
- Train or finetune with mixed prompt formats to test format robustness.
- Build an unseen-claim or unseen-source split.
- Run a strict equal-token isolation if the exact causal claim requires it.
- Run seed replication if we need statistical confidence instead of a directional decision.

## One-Minute Version

The QA result is real and large, but narrow.

In Stage 1 synthetic facts, diverse QA reached `59.01%` held-out first-answer accuracy while diverse prose reached `0.00%`.

In Stage 2 OpenStax educational claims, diverse QA reached `65.24%` while diverse prose reached `0.12%`.

The final QA model also reached `98.51%` on exact training QA questions, so it had really learned the QA examples.

The limitation is prompt format.

The QA model works when asked question-like prompts, but mostly fails under several non-QA prompt formats.

So the supported claim is QA-shaped retrieval over trained facts and trained educational claims.

It is not yet proof of format-independent knowledge or general educational reasoning.

