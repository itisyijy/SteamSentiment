# SteamSentiment

A mini project that fine-tunes Transformer models to classify Steam game reviews (Recommended vs Not Recommended) and analyze mismatches between text sentiment and user vote.

## Progress So Far
- Built Markdown structure in `steamSentiment.ipynb` following guideline/plan: topic, data prep/tokenization, model/training, evaluation/error analysis, conclusion/future work.
- Dataset chosen: Kaggle `andrewmvd/steam-reviews`; plan to filter rows with `review_votes >= 1` for quality.
- Modeling plan: compare DistilBERT (baseline) vs RoBERTa (improved), using AdamW (lr=2e-5), batch size 16, warmup/weight decay.
- Evaluation plan: accuracy/precision/recall/F1, learning curves, confusion matrix, and failure cases (sarcasm, label noise) template prepared.
- Download note: In PowerShell, use Kaggle CLI instead of `curl -L` (see run guide below).

## Next Actions (Update Checklist)
- [ ] Authenticate Kaggle CLI (`%USERPROFILE%/.kaggle/kaggle.json`, perm 600) and download/unzip data.
- [ ] Load data -> apply `review_votes >= 1` filter -> stratified train/val/test 8:1:1 split with code/outputs.
- [ ] Apply tokenizers (`distilbert-base-uncased`, `roberta-base`); decide/document `max_length`.
- [ ] Fine-tune DistilBERT; capture key hyperparameters/logs/metrics table.
- [ ] Run RoBERTa variation; compare with same metrics and update tables/plots.
- [ ] Add confusion matrix, learning curves, and failure cases (sarcasm/label noise) to the notebook.
- [ ] Reflect observations in conclusion/future work and keep README updated.

## Run Guide
- Preferred download:
  ```powershell
  cd C:/Users/itisyijy/Desktop/SteamSentiment/data
  kaggle datasets download andrewmvd/steam-reviews -p . --unzip
  ```
  *PowerShell maps `curl` to `Invoke-WebRequest`, so `-L` will not work as expected.*
- Notebook: run `steamSentiment.ipynb` in Colab/local Jupyter in section order; keep outputs.

## Reference Files
- `plan.md`: project master plan
- `guideline.md`: Transformer Mini Project requirements
- `steamSentiment.ipynb`: combined code/report notebook (in progress)

## Update Note
Keep this README in sync as progress, run steps, or checklist items change.

