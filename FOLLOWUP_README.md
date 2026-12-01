# ACIT 2026 revision follow-up release

This extends the original filtered-protocol archive in the repository. Extract both archives separately. The original release remains necessary for historical preparation, training, identifiers and negative controls. This follow-up supplies the additional official-source runs, AraBERT seed extensions and retrospective statistical analysis. No raw tweet/rephrase text, model weights, author correspondence or private revision records are distributed.

## CPU reproduction of reported analyses

Install NumPy, pandas and scikit-learn. From this directory run:

```text
python analysis_nov30/analyze_revision.py --root . --resamples 20000
```

The run index identifies 104 distinct protocol/condition/seed models plus 12 separate transfer exports. Included outputs report ROC-AUC, average precision, fixed and validation-selected thresholds, validation-fitted calibration and an explicitly oracle test-prevalence sensitivity analysis. The ten retrospective comparisons use 20,000 paired crossed seed/group bootstrap draws, 95% intervals and nominal 99.5% Bonferroni intervals for that ten-comparison family only. This does not correct every historical exploratory analysis. Historical AraBERT software/model-version gaps remain and cannot be removed by seed resampling. Not all conditions have five seeds. Mawqif remains exploratory.

## Memberships, rephrases and negative controls

`training/followup/prepared/{ara,official}` provides the exact split manifest, original source metadata and group hashes without text (`data.identifiers.csv`), accepted pair identifiers (`pairs.csv`), and every replacement-negative mapping (`negative_replacements.csv`) by seed, epoch, batch and slot. Epoch/batch/slot indices are zero-based. The Ara extension uses seeds 45–46; original 42–44 memberships and mappings are in the original archive. Official-source runs use seeds 42–44. Official source membership retains all 3,102 released training rows across 2,791 training and 311 validation rows; the official test has 1,400 rows. This is an internal holdout protocol, not training on all 3,102 rows or an official leaderboard submission. The accepted official-source rephrase count is 667; the earlier filtered protocol has 666.

## Restore text for GPU retraining

Obtain datasets through their original distributions under their applicable terms; this repository grants no third-party dataset licence. Original release preparation scripts reconstruct the filtered data; `training/official_initial/prepare_data.py` prepares the unfiltered source from `data/train_train.Ar.csv` and `data/test_task_A_Ar_test.csv` under its own directory. Preserve source order and compare source/data hashes to the released manifests. The new preparation script is included unchanged. Metadata CSVs are not substitutes for text-bearing training data.

For authors or researchers with exact prepared files, run:

```text
python restore_prepared_data.py --source-root "D:\Paper with Dr. Qutaibah\ACIT 2026"
```

This copies only SHA-256-matching data into the training folders and fails if exact data are missing. It does not download or infer text from hashes. Run `python training/followup/validate_inputs.py` after restoration.

## GPU retraining entry points

The original six-run suite and later nine-run suite source are preserved separately in `training/official_initial` and `training/followup`. Original orchestration can expect historical files/paths; for a clean replication use individual workers and fresh output directories. Install compatible CUDA PyTorch, transformers, NumPy, pandas and scikit-learn. The recorded follow-up environment is Python 3.11.9, torch 2.6.0+cu124, transformers 5.4.0, NumPy 2.1.3, pandas 3.0.1, scikit-learn 1.8.0, CUDA 12.4, NVIDIA RTX A1000 Laptop GPU. Select the PyTorch distribution separately for the local CUDA environment. No newly validated GPU lockfile or bitwise equivalence is claimed.

Run from `training/followup`, with one CUDA job at a time:

```text
python train_worker.py --profile official --condition plain_baseline --seed 42 --phase train --light-after 99999999999
python train_worker.py --profile official --condition plain_baseline --seed 42 --phase evaluate --light-after 99999999999
```

For official-source comparisons repeat seeds 42,43,44 and conditions `plain_baseline`, `baseline_matched`, `rephrase_augmented`. For the Ara extension use profile `ara`, seeds 45,46, conditions `baseline_matched`, `rephrase_augmented`, `pairwise_uniform`, and add `--revision 016fb9d6768f522a59c6e0d2d5d5d43a4e1bff60`. Complete all intended training before test evaluation. The MARBERTv2 revision is pinned inside the worker. Training is four epochs with validation checkpoint selection, logical batch four, fixed original-training class weights; official microbatch one/gradient checkpointing and Ara physical batch four are explicitly different. The included `training/run_records` preserves recorded settings, histories and result summaries. No new GPU training was performed while packaging this release.

## Integrity

Run `python verify_release.py` before use. `CHECKSUMS.sha256` covers all payload files. The repository root checksum records the archive hash. The saved-output analysis was rerun during the prior revision; this release additionally verifies split membership, pairs, replacement mapping consistency and payload hashes. Further reruns may differ numerically with different library environments.
