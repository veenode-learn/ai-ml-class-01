# Veenode AI/ML Engineering - Class 1

Extract this folder. Start Jupyter here and open starter.ipynb.

Windows (Python and Git installed):
```
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m jupyterlab
```
macOS/Linux: replace `.venv\Scripts\python` with `.venv/bin/python` (use python3 to create venv if required).

Browser fallback: upload starter.ipynb and both CSVs. The notebook looks in data/raw or the notebook root. Install pandas/numpy if unavailable; save/download your notebook before ending the session. Local Git work is still required.

## Submit before the next class
Repository link, working notebook with five answers, documented cleaning decisions, README with setup, tested dependency versions and three meaningful commits (setup, cleaning, answers). Use the class submission channel specified by your tutor.

This dataset is fictional. One row means one single-product order. Negative quantities represent returns. All money is synthetic USD. Do not invent missing quantities or prices. Preserve raw files. Do not commit secrets or personal data.

Instructor: instructor_solution.ipynb contains executed code and expected answers. Keep it separate from the starter until learners attempt the task. Review the slides' speaker notes for the two-hour facilitation plan.
