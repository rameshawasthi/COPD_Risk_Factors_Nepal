# COPD Risk Factors in Nepal — Exploratory Machine Learning

An educational research-oriented project exploring classification models for chronic obstructive pulmonary disease (COPD) with a Nepal-focused dataset. It includes a data exploration/training notebook, serialized classifiers and a Flask demonstration application.

**Research demonstration only. Not clinically validated and not intended for diagnosis, treatment or medical decision-making.**

## Project structure

| Path | Role |
| --- | --- |
| [Final_Project_COPD_NEPAL.ipynb](Final_Project_COPD_NEPAL.ipynb) | Data exploration and modeling notebook |
| `COPD_Data_Nepal.csv` | Existing analysis dataset; provenance and privacy require review |
| [app.py](app.py) | Flask demonstration application |
| [templates/](templates/) | Application templates |
| `*.pkl` | Existing serialized model and encoder artifacts |
| [requirements.txt](requirements.txt) | Python dependency list |

## Observed approach

The prior project documentation describes demographic, lifestyle, history and environmental inputs and a binary classification target. Multiple classifier artifacts are present, including logistic regression, decision tree and random forest files. The earlier README did not supply verified numeric performance metrics.

## Reproducibility and research limitations

- Confirm the original dataset sources, consent, permitted use, de-identification and ownership before processing or redistribution.
- Inspect the notebook's data split, preprocessing, evaluation and potential leakage before interpreting results.
- Do not load untrusted pickle artifacts. Create a clean virtual environment rather than reusing the committed environment folders.
- The Flask source uses debug mode; do not expose it publicly.
- Any clinical use would require independent validation and appropriate ethical, privacy and regulatory review.

**Status:** Historical experimental project. Dataset provenance, model performance, clinical validity and deployment status have not been independently verified.
