# FAA Wildlife Strike Analysis — Group 38

This repository contains Group 38's collaborative coursework on aircraft damage prediction using the FAA National Wildlife Strike Database. The analysis covers data preparation, exploratory analysis, logistic regression, PCA, and model evaluation.

## Group assignment and division of work

The full notebook combines the work of all four members. Individual responsibilities below follow the attribution in the notebook.

| Member | Part | Responsibility |
|---|---|---|
| Fan Ruoyan | A | Data governance, profiling, cleaning, missing-data handling, feature engineering and encoding, including investigation of a reporting artefact. |
| Zhao Yuhan | B | Raw and prepared exploratory analysis, outliers, multicollinearity, PCA, reporting composition, Simpson checks, and handoff to modelling. |
| Wang Zilai | C | Logistic regression, preprocessing ablation experiments, PCA experiments, and class-weight comparisons. |
| Yuhan Liu | D | Results analysis and visualisation, including post-modelling comparisons, PCA interpretation, ROC and precision–recall analysis, accuracy context, convergence warnings, and evaluation limitations. |

## My contribution — Yuhan Liu, Part D

My assigned contribution is the results analysis and visualisation section. Building on the data preparation and fitted models produced in Parts A–C, this section presents and interprets the evaluation evidence:

- Compare model metrics, placing accuracy alongside ROC-AUC, average precision, and damage-class precision and recall.
- Visualise ROC and precision–recall curves for the main models, preprocessing ablations, PCA, and class-weight experiments.
- Explain PCA compression and retained variance, and compare them with the observed predictive performance.
- Summarise convergence status and explain how optimisation warnings limit interpretation of model comparisons.
- Prepare result tables, figures, and evidence-based presentation notes, including the limits of the internal evaluation.

Part D uses existing fitted models and predictions for post-modelling evaluation. The underlying data preparation, exploratory analysis, and model-training experiments are credited to the members listed above. The `results/` files supplied with this repository correspond to this results-analysis work; their original `E1`–`E5` filenames are retained, although the notebook assigns this contribution to Part D.

## Key results and interpretation

The supplied results evaluate the models on the same internal subset of **39,245 reports**, of which **11.35%** report damage. The following values are rounded from `results/E1_model_metrics.csv`; AP means average precision, and precision and recall refer to the damage class.

| Model | ROC-AUC | AP | Damage precision | Damage recall | Accuracy |
|---|---:|---:|---:|---:|---:|
| Prepared | 0.8231 | 0.4671 | 0.6836 | 0.2086 | 89.92% |
| Prepared + PCA | 0.8147 | 0.4499 | 0.6802 | 0.1882 | 89.78% |
| Prepared + balanced weights | 0.8231 | 0.4624 | 0.2685 | 0.7451 | 74.08% |
| Always no damage | 0.5000 | 0.1135 | 0.0000 | 0.0000 | 88.65% |

PCA reduces **82 encoded features to 35 components**, retaining **95.29% of feature variance**. Relative to Prepared, ROC-AUC falls by **0.0084** and AP by **0.0172**. Retaining most feature variance therefore does not establish that the same amount of predictive information is retained. These are observed internal holdout differences; no statistical significance is claimed. The compression figures are recorded in `results/E2_PCA_comparison.csv`.

![ROC and precision–recall curves comparing Prepared and Prepared + PCA](results/E3_PCA_ROC_PR.png)

Accuracy needs the class-imbalance context: the always-no-damage baseline already achieves 88.65%, while missing every damage report. Balanced weights increase damage recall from 20.86% to 74.51%, accompanied by lower precision and more false positives. These results describe a tradeoff within the supplied evaluation, without establishing a preferred operational threshold.

### Evaluation scope and limitations

- The comparison above uses the filtered A holdout for modelling in Part C and results analysis in Part D. Part B's raw and prepared exploratory analyses have independent splits, so those separate exploratory results do not establish a controlled comparison of preprocessing choices.
- Excluding overlapping records does not remove all prior exploratory exposure. The results do not establish performance on an independent external or future dataset.
- `Minimal` and `No standardisation` reached the 2,000-iteration limit without convergence, as recorded in `results/E4_convergence_audit.csv`. Their metrics remain computable, but comparisons involving these fits cannot separate representation effects from incomplete optimisation. Prepared, Prepared + PCA, and Prepared + balanced weights are recorded as converged.
- No executed cross-validation results are reported. Cross-validation helper definitions and fold allocations in the notebook do not establish that a cross-validation experiment completed. The reported results above are internal holdout results.
- The reports are voluntary, and the target is reported aircraft damage. The analysis does not estimate exposure-adjusted flight risk.

## Group AI-use disclosures

The following summary follows the author declarations in the supplied notebook. It records what those declarations say and does not independently verify their execution or establish compliance with course requirements.

| Part and author | Declared AI tool | Declared assistance |
|---|---|---|
| A — Fan Ruoyan | Claude (Anthropic) | Code drafting and debugging, analytical suggestions, and explanatory Markdown drafting. The author states that the code was run, numerical outputs and transformations were checked, and final decisions were reviewed. |
| B — Zhao Yuhan | OpenAI Codex | Code development and debugging. The author states that results were generated by notebook execution and that outputs and interpretations were reviewed. |
| C — Wang Zilai | Not documented in the supplied notebook | An explicit declaration remains for the Part C author to confirm. This does not imply that AI was or was not used. |
| D — Yuhan Liu | OpenAI Codex | Troubleshooting, post-modelling evaluation and visualisation code drafting, and explanatory text; see the detailed statement below. |

## AI use statement — results analysis and visualisation

OpenAI Codex assisted with troubleshooting notebook execution and data-loading issues, generating draft code for post-modelling evaluation and visualisation, and drafting explanations of PCA, ROC-AUC, average precision, and convergence warnings. This contribution includes AI-assisted code and text.

As stated in the notebook, the reported metrics and figures were obtained by executing the notebook on the project data. The added results analysis reads existing fitted models and predictions; it does not retrain the models or select thresholds using evaluation results.

The group remains responsible for reviewing the code, checking interpretations against the actual outputs, and ensuring that the final submission complies with the course's AI-use requirements. This detailed disclosure describes the results-analysis contribution; the other parts are summarised separately from their authors' declarations above.

Codex also assisted with preparing this GitHub README, the inferred dependency list, repository packaging, and editorial corrections and a results summary in the publication copy of the notebook. No analysis was rerun during packaging; numerical computations, model-training logic, and saved metrics were preserved. Textual labels in saved displays and speaking notes were corrected to match the final section numbering.

## Files

- `Assignment_Grp_38.ipynb`: supplied notebook, including saved outputs and author AI-use declarations, with editorial corrections to section references, the contribution table, and cross-validation wording, plus a results summary and an AI-disclosure summary. Numerical computations, model-training logic, and saved metrics are preserved.
- `results/`: supplied evaluation tables, ROC/PR figures, PCA figure, convergence audit, and speaking notes.
- `requirements.txt`: dependencies inferred from notebook imports; versions are not pinned because the original environment was not supplied.
- `dataset/Public.xlsx`: the source workbook, tracked with Git LFS; see `dataset/README.md` for data verification, upload, and download instructions.

## Run in Google Colab

1. Open `Assignment_Grp_38.ipynb` in Google Colab.
2. Obtain the actual `dataset/Public.xlsx` workbook from this repository using Git LFS, then upload it to `/content/dataset/Public.xlsx`. Create the `dataset` folder first. A Git LFS pointer file is not the workbook and cannot be read by the notebook.
3. Run the notebook cells in order. The notebook includes Colab-specific Drive mounting, installation, and download cells.
4. The initial setup requires the workbook to exist before the first code cell runs.

Local Jupyter execution needs adaptation of the Colab imports and `/content` paths. Existing outputs were supplied with the project; they have not been regenerated or independently validated during packaging.

## Dataset

Source named in the notebook: [FAA National Wildlife Strike Database](https://wildlife.faa.gov/home).

The source workbook is included at `dataset/Public.xlsx` and is tracked with Git LFS. Its size is **157,973,493 bytes** (approximately 158 MB). Use this exact workbook to reproduce the saved analysis; a later download from the source may contain different records.

Upload this workbook through Git with Git LFS installed; GitHub's browser **Upload files** flow cannot upload this file. The repository's `.gitattributes` configures Git LFS for `dataset/Public.xlsx`. After cloning, run `git lfs install` and `git lfs pull` to obtain the actual workbook. See `dataset/README.md` for the expected SHA-256 and verification command. This local package does not establish that the workbook has been uploaded to a remote repository.

## Results

See `results/E1_model_metrics.csv` for supplied metrics and `results/E5_speaking_notes.md` for interpretation. Saved figures and tables are preserved as supplied. Consult the notebook for convergence caveats, evaluation design, author attribution, and AI-use declarations. The key-results summary above was checked against the supplied CSV files; this packaging check did not rerun model training or independently reproduce the analysis.
