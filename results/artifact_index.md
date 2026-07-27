# Artifact Index

## Local Stage 1 Artifacts

C2 result:

`data/stage1_synthetic/results/stage1_scratch_verification/16x_balanced_c2_20260724/result.json`

C2 raw evaluation summary:

`data/stage1_synthetic/results/stage1_scratch_verification/16x_balanced_c2_20260724/raw_pretrain_evaluation/summary.json`

C2 post-QA evaluation summary:

`data/stage1_synthetic/results/stage1_scratch_verification/16x_balanced_c2_20260724/post_qa_finetune/evaluation/summary.json`

C3 result:

`data/stage1_synthetic/results/stage1_scratch_verification/16x_balanced_c3_20260724/result.json`

C3 raw evaluation summary:

`data/stage1_synthetic/results/stage1_scratch_verification/16x_balanced_c3_20260724/raw_pretrain_evaluation/summary.json`

C3 post-QA evaluation summary:

`data/stage1_synthetic/results/stage1_scratch_verification/16x_balanced_c3_20260724/post_qa_finetune/evaluation/summary.json`

Stage 1 analysis:

`data/stage1_synthetic/results/stage1_scratch_verification/analysis_16x_balanced_20260724/report.md`

Stage 1 reliability boundary:

`data/stage1_synthetic/results/stage1_scratch_verification/analysis_16x_balanced_20260724/reliability_summary.md`

## Local Stage 2 Artifacts

Build report:

`data/stage2_educational/artifacts/openstax_stage2_v4_llm_augmented_k4_no_pack_300m/build_report.json`

Validation report:

`data/stage2_educational/artifacts/openstax_stage2_v4_llm_augmented_k4_no_pack_300m/validation_report.json`

LLM rewrite generation report:

`data/stage2_educational/llm_rewrites/openstax_stage2_v4_llm_augmented_k4_gpt54mini_full_20260725/generation_report.json`

Final experiment report:

`data/stage2_educational/stage2_v4_final_experiment_report_20260726.md`

Hypothesis conclusion:

`data/stage2_educational/p1_qa_augmentation_hypothesis_conclusion_20260726.md`

Original versus final conclusion:

`data/stage2_educational/p1_original_vs_final_conclusion_20260727.md`

## Included Repository Artifacts

Dataset release:

`data/openstax_stage2_v4_llm_augmented_k4_no_pack_300m/`

LLM rewrite audit records:

`data/openstax_stage2_v4_llm_augmented_k4_gpt54mini_rewrites/`

q1 final model checkpoint:

`models/q1_diverse_prose_final/`

q3 final model checkpoint:

`models/q3_diverse_qa_final/`

Checksums:

`SHA256SUMS`

## ORCD Stage 2 Root

`/home/ni_lin/orcd/scratch/p1hypothesis_openstax_stage2_smoke_20260725`

## ORCD Stage 2 Results

q0 base result:

`data/stage2_educational/results/openstax_stage2_v4_llm_augmented_k4_no_pack_300m_q0_train_20260725/result.json`

q1 base result:

`data/stage2_educational/results/openstax_stage2_v4_llm_augmented_k4_no_pack_300m_q1_train_20260725/result.json`

q3 base result:

`data/stage2_educational/results/openstax_stage2_v4_llm_augmented_k4_no_pack_300m_q3_train_20260725/result.json`

q3 base exact probe:

`data/stage2_educational/results/openstax_stage2_v4_llm_augmented_k4_no_pack_300m_q3_exact_probe_20260725/summary.json`

q1 final continuation:

`data/stage2_educational/results/openstax_stage2_v4_llm_augmented_k4_no_pack_final_continue_200m_q1_train_20260726/result.json`

q3 final continuation:

`data/stage2_educational/results/openstax_stage2_v4_llm_augmented_k4_no_pack_final_continue_200m_q3_train_20260726/result.json`

q3 final exact probe:

`data/stage2_educational/results/openstax_stage2_v4_llm_augmented_k4_no_pack_final_continue_200m_q3_exact_probe_20260726/summary.json`

q1 final format eval:

`data/stage2_educational/results/openstax_stage2_v4_llm_augmented_k4_no_pack_final_continue_200m_q1_format_eval_20260726/combined_summary.json`

q3 final format eval:

`data/stage2_educational/results/openstax_stage2_v4_llm_augmented_k4_no_pack_final_continue_200m_q3_format_eval_20260726/combined_summary.json`

## W&B

Stage 1:

- Project: `p1hypothesis-stage1-scratch`
- Group: `stage1-scratch-16x-balanced-orcd`
- C2 run ID: `60e797f52bdd09bf`
- C3 run ID: `1344aa80355efb0c`

Stage 2:

- Project: `p1qa`
- Continuation group: `stage2-openstax-v4-final-q1q3-continue-200m-orcd-r1`
- q1 final run ID: `9dec5bb6e32fa6ef`
- q3 final run ID: `045ca59f34b90fda`
- Format-eval group: `stage2-openstax-v4-final-format-eval-orcd-r1`
