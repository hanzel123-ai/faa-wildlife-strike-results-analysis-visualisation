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

## AI use statement — results analysis and visualisation

OpenAI Codex assisted with troubleshooting notebook execution and data-loading issues, generating draft code for post-modelling evaluation and visualisation, and drafting explanations of PCA, ROC-AUC, average precision, and convergence warnings. This contribution includes AI-assisted code and text.

As stated in the notebook, the reported metrics and figures were obtained by executing the notebook on the project data. The added results analysis reads existing fitted models and predictions; it does not retrain the models or select thresholds using evaluation results.

The group remains responsible for reviewing the code, checking interpretations against the actual outputs, and ensuring that the final submission complies with the course's AI-use requirements. This disclosure describes the results-analysis contribution; it does not establish the AI-use practices of other members.

Codex also assisted with preparing this GitHub README, the inferred dependency list, and the repository packaging. No analysis was rerun during packaging.

## Files

- `Assignment_Grp_38.ipynb`: supplied notebook, including saved outputs and its AI use statement; the file is copied without modifications.
- `results/`: supplied evaluation tables, ROC/PR figures, PCA figure, convergence audit, and speaking notes.
- `requirements.txt`: dependencies inferred from notebook imports; versions are not pinned because the original environment was not supplied.
- `dataset/`: instructions for supplying the source workbook separately.

## Run in Google Colab

1. Open `Assignment_Grp_38.ipynb` in Google Colab.
2. Extract `Public.xlsx` from your original `dataset.zip` and upload it to `/content/dataset/Public.xlsx`. Create the `dataset` folder first.
3. Run the notebook cells in order. The notebook includes Colab-specific Drive mounting, installation, and download cells.
4. The initial setup requires the workbook to exist before the first code cell runs.

Local Jupyter execution needs adaptation of the Colab imports and `/content` paths. Existing outputs were supplied with the project; they have not been regenerated or independently validated during packaging.

## Dataset

Source named in the notebook: [FAA National Wildlife Strike Database](https://wildlife.faa.gov/home).

The source workbook is approximately 158 MB and is excluded from this upload package. Use the exact `Public.xlsx` from the supplied archive to reproduce the saved analysis; a later download may contain different records. Keep large data separately or configure Git LFS before adding it to version control.

## Results

See `results/E1_model_metrics.csv` for supplied metrics and `results/E5_speaking_notes.md` for interpretation. Saved figures and tables are preserved as supplied. Consult the notebook for convergence caveats, evaluation design, author attribution, and the AI use statement.
