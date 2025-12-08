# SteamSentiment

SteamSentiment fine-tunes compact Transformer models to classify Steam game reviews (Recommended vs Not Recommended) and to examine where the written sentiment disagrees with user votes.

## Highlights
- End-to-end in a single notebook (`steamSentiment.ipynb`) covering data prep, modeling, evaluation, and reflection.
- Baseline DistilBERT vs stronger RoBERTa with matched training settings for a fair comparison.
- Interpretable outputs: metrics tables, learning curves, confusion matrices, and qualitative notes on sarcasm/label-noise cases.

## Dataset
- Source: Kaggle `andrewmvd/steam-reviews`.
- Quality filter: keep reviews with `review_votes >= 1` before splitting.
- Split: stratified train/validation/test = 8/1/1.

## Modeling
- Tokenizers/models: `distilbert-base-uncased` and `roberta-base` with a unified `max_length` chosen after inspecting text lengths.
- Training: AdamW (lr?2e-5), batch size 16, warmup, weight decay; fixed seeds for reproducibility.
- Evaluation: accuracy, precision, recall, F1; confusion matrix; learning curves; targeted error analysis for sarcasm and mislabeled votes.

## Results (summary)
- RoBERTa outperforms DistilBERT across all metrics while retaining stable generalization on the test split.
- Most misclassifications come from sarcastic positives labeled ¡°Not Recommended¡± and noisy votes on short reviews.
- Longer texts benefit more from RoBERTa¡¯s richer representations; short, neutral texts show minimal lift.

## How to reproduce
1) Download data with Kaggle CLI (PowerShell example):
   ```powershell
   cd C:/Users/itisyijy/Desktop/SteamSentiment/data
   kaggle datasets download andrewmvd/steam-reviews -p . --unzip
   ```
   *PowerShell maps `curl` to `Invoke-WebRequest`, so `-L` will not work as expected.*
2) Open `steamSentiment.ipynb` in Jupyter/Colab and run sections in order (data prep ¡æ tokenization ¡æ DistilBERT ¡æ RoBERTa ¡æ evaluation/error analysis ¡æ conclusion).
3) Keep notebook outputs/plots so results remain reproducible.

## Repository map
- `steamSentiment.ipynb` ? main notebook (code + report).
- `plan.md` ? project plan.
- `guideline.md` ? course requirements/rubric.
- `data/` ? downloaded dataset (not tracked).
- `outputs/` ? saved artifacts/plots (not tracked).
