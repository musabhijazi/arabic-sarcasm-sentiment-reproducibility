# Revision follow-up release — 2 December 2026

[Download ACIT_2026_Followup.tar.xz](ACIT_2026_Followup.tar.xz?raw=true) (2.67 MiB). See [FOLLOWUP_README.md](FOLLOWUP_README.md) for the complete inventory, preparation and training commands, and statistical limitations.

This follow-up adds unfiltered official-source experiments with an internal validation holdout, AraBERT core-condition seed extensions, exact memberships and accepted pairs, per-epoch replacement-negative mappings, training sources/run records, and the 104-model saved-output statistical analysis. It complements the original archive below. Obtain corpus text from the original dataset sources; text and model weights are not redistributed. No new GPU training or bitwise GPU reproduction is claimed during packaging.

Extract the follow-up archive and run `python verify_release.py` from `ACIT_2026_Followup`. For CPU analysis, install NumPy, pandas and scikit-learn and run `python analysis_nov30/analyze_revision.py --root . --resamples 20000`. Check [ARCHIVE_SHA256SUMS.txt](ARCHIVE_SHA256SUMS.txt) for both archive hashes.

The historical package description below applies to the original filtered release, not the new follow-up. In particular, its three-seed AraBERT and conditional-bootstrap statements describe that older archive. The follow-up adds two seeds for three core AraBERT conditions and paired seed/group intervals for ten retrospective contrasts; other AraBERT conditions remain three-seed. Historical environment gaps and exploratory limitations remain explicitly documented.

---

# Download the reproducibility package

[Download ACIT_2026_Reproducibility.tar.xz](ACIT_2026_Reproducibility.tar.xz?raw=true) (4.36 MiB).

Extract with 7-Zip or run the following Python command in the download directory:

```text
python -c "import tarfile; tarfile.open('ACIT_2026_Reproducibility.tar.xz').extractall('.')"
```

Then enter `ACIT_2026_Reproducibility` and run `python verify_package.py`. The archive SHA-256 is `178b2cfffe45d972336f3f61b9020f895b2f232336ade89bacdf09a88a474b06`.

# Reproducibility materials for Arabic sarcasm detection

This package accompanies **Sentiment Integration and Rephrase Augmentation for Arabic Sarcasm Detection**. We provide the archived experimental code, exact partition membership, accepted author-rephrase identifiers, negative-sample mappings, saved probability exports and run configurations. These materials document the filtered-training experiments reported in the manuscript; they do not constitute a new official-protocol submission.

## Contents

- `splits/`: explicit original and augmented partition membership, source row identifiers where available, the 666 accepted rephrase pairs, and both 666-row surface-matched and distinct-negative mappings.
- `protocols/arsarcasm/`: original grouped preparation, auxiliary supervision, frozen-feature fusion, and BiLSTM code and archived run outputs.
- `protocols/isarcasm/`: filtered preparation, frozen-input controls, author-rephrase/ranking suite, surface matching, and transfer evaluation code and outputs.
- `protocols/marbert_mawqif/`: MARBERTv2 and Mawqif seed-extension code, original data manifests and archived outputs.
- `protocols/diversity/`: distinct-negative selection, scheduling, training and analysis code, mapping and archived outputs.
- `metadata/validation_report.json`: independently checked partition counts and coverage.
- `metadata/source_provenance.json`: source-relative locations and file hashes. Some free-form JSON paths were redacted; the record distinguishes source and packaged hashes. Hash-sensitive data manifests and source scripts remain byte-identical.
- `SHA256SUMS.json` and `verify_package.py`: package integrity and partition checks.

## Data representation and identifiers

We distribute corpus membership and rephrase lists as identifiers, without redistributing tweet or rephrase text. Files ending in `.identifiers.csv` are metadata companions; they are **not** replacements for the original training CSVs. Prepared positions are zero-based positions in the archived prepared CSV. `row_id` is an experiment identifier, not necessarily a Twitter/X identifier. For iSarcasmEval, `source_partition` and `source_row` identify the original official file and zero-based source row. Each pair links the sarcastic original to the accepted non-sarcastic counterpart. Preserve source row order when reconstructing these files. Original raw and prepared text hashes are included where available. Obtain corpus text through the original corpus distribution under its applicable terms.

Repository: https://github.com/musabhijazi/arabic-sarcasm-sentiment-reproducibility. This package has no assigned DOI. The authors' private revision record is excluded.

## Verify and reproduce saved-prediction analyses

Verification uses Python's standard library and does not require a GPU:

```text
python verify_package.py
```

For saved-prediction metrics, install NumPy, pandas and scikit-learn, then run from this directory:

```text
python analyze_saved_predictions.py --root protocols
```

The analysis creates an output directory and reports fixed-threshold scores, ROC-AUC, average precision, and validation-selected threshold scores where a sibling validation export exists. Export copies from earlier and later collection folders are provenance copies, not independent experimental seeds. Group comparisons by corpus, protocol, condition and seed; do not average every discovered file together. Separate transfer exports named `predictions.csv` are retained but are not scanned by this utility. Existing protocol-specific analysis code retains the original conditional bootstrap procedure; no additional training-variance or multiple-comparison correction is claimed.

## Restore exact local data for training

The included preparation/training scripts preserve their original relative layout. To use an existing author working directory containing the prepared data, run:

```text
python restore_local_data.py --source-root "D:\Paper with Dr. Qutaibah\ACIT 2026"
```

This scans for matching SHA-256 content, copies the exact prepared/raw data into the expected package locations, and does not change the source directory. It exits with a missing-file list if required bytes cannot be found. It does not download datasets or recreate missing data from hashes. An external researcher must obtain the original datasets and run the original preparation scripts with the released memberships; inspect each script's `--help` and retain the exact manifests. No third-party dataset licence is granted by this package.

For example, after restoring the prepared data, a MARBERTv2 condition can be trained from its protocol directory with:

```text
python train_experiment.py --stage marbert --condition rephrase_augmented --seed 45 --out new_runs/rephrase_augmented_45
```

An AraBERT pairwise condition can be trained from `protocols/isarcasm/pairwise_protocol` after generating its sentiment cache using the included cache script:

```text
python train_pairs.py --condition rephrase_augmented --seed 42 --out new_runs/rephrase_augmented_42
```

Use each script's supported seed list and argument names. Training requires PyTorch, transformers, NumPy, pandas, scikit-learn, SciPy for distinct-negative assignment, and AraBERT preprocessing dependencies. Select a PyTorch build compatible with the machine's CUDA installation. These are dependency names, not a newly validated lockfile. Archived configurations contain the versions recorded during individual experiments; an exhaustive original environment freeze was not supplied. GPU training and bitwise equivalence have not been tested in the packaging environment.

Trained checkpoint weights and binary sentiment arrays are not included in the release candidate. Generate required caches with the included cache scripts before running frozen-feature experiments. `--evaluate-only` requires a newly trained checkpoint or an independently retained original checkpoint. Seed-extension orchestration may expect prior checkpoints and data at its original relative paths; use individual training entry points when rebuilding from scratch. Do not run all historical scripts blindly or overwrite archived outputs.

## Experimental scope

AraBERT results use seeds 42–44; the final MARBERTv2 and Mawqif analyses use 42–46. Four-epoch training and validation checkpoint selection are encoded in the archived scripts. Some follow-up conditions and seed extensions were retrospective. Model-conditional bootstrap intervals do not incorporate new-training variance. Mawqif's 26 sarcastic test instances support exploratory conclusions. This release does not supply the additional official-unfiltered runs or prior-correction experiments requested for the extended study.
