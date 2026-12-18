# EDA: Name That LLM — Extra Claude Passages

Exploratory data analysis using Python, Pandas, NumPy, Matplotlib and Seaborn.

## Dataset
This project uses the accompanying `data/` CSV files:
- `ntl_extra_passages_claude.csv` — 4,998 model-generated passages.
- `prompts.csv` — 1,000 prompts with domain, task type and topic metadata.

See [DATASET_README.md](DATASET_README.md) for provenance, collection methodology and limitations. The data documentation identifies this as synthetic data generated through the official Claude API in October 2026. The two dropped refusal responses are documented in the source README.

## Run
```bash
python -m pip install -r requirements.txt
jupyter notebook eda_llm_passages.ipynb
```

Run the notebook from the repository root so the relative `data/` paths resolve.

## Contents
- Data inspection and cleaning
- Missing-value, duplicate and join checks
- Model/domain/task distributions
- Passage-length distributions
- Requested-vs-actual word count analysis
- Domain/model and task/model heatmaps
- Numerical correlation analysis
- Findings and limitations

## Important note
The analysis describes this dataset only. It does not establish that one model is better than another, and synthetic outputs may contain factual errors.
