# SustAInable

ZIP-code heat-illness risk model (XGBoost) from the Equitech Futures CTI 2026 cohort. Jupyter notebooks in `Notebooks/`, run in order 01 to 06. No website.

## Setup
- `pip install -r requirements.txt`, then `jupyter notebook`.

## Rules
- The training data is synthetic. Any chart, metric, or claim must say so until real data replaces it. Never describe synthetic results as real-world performance.
- The 0.30 decision threshold and recall-first threshold selection (README, "Equity" design choices) are deliberate, along with the framework in `EQUITY_FRAMEWORK.md`. Don't "optimize" them away; changing them needs matching README and doc updates.
- Every statistic in the README, `POLICY_BRIEF.md`, and `CLIMATE_CONTEXT.md` needs a citation.
- Use identity-first language: "Disabled people", "Disabled residents". Never "people with disabilities", except in official names.
- Clear notebook outputs that contain large data dumps before committing. Don't commit `.ipynb_checkpoints/` or `__pycache__/`.
