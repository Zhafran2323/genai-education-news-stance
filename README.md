# Stance of Indonesian News on Generative AI in Education

Data, labels, code, and results for the paper **"Sentiment Analysis of Indonesian News Coverage on Generative Artificial Intelligence in Education Using Support Vector Machine"** (Muhammad Abyan Revanza, Alya Hasna, Muhammad Zhafran, Ali Gunawan; Information Systems Department, Bina Nusantara University).

The study labels 1,262 Indonesian online news articles (December 2022 to November 2026) by their overall **stance** toward generative AI in education (positive, neutral, negative), validates the LLM labels against human labels on a 253-article test set, and compares a TF-IDF + linear SVM with Naive Bayes, logistic regression, and IndoBERT.

## Repository structure

```
data/
  articles_labels.csv        1,262 articles: metadata, URL, LLM label and code, split
  human_labels_test253.csv   human labels for the 253 test articles
  split_indices.csv          train (1,009) / test (253) split used by every model
  search_log.csv             Google News queries and periods
  search_candidates.csv      2,614 candidate articles found by the searches
annotation/
  codebook_prompt.md         codebook (P1-P4, N1-N4, T1-T3), mixed-article rule, LLM prompt
  annotator_guide.md         guide followed by the human annotator
  llm_labels_raw.jsonl       raw LLM output per article (label, code, reason, model, timestamp)
notebooks/
  Relabel_OpenSource_1262.ipynb          LLM labeling (Llama-SEA-LION-v3-8B-IT, Colab T4 GPU)
  Model_Evaluasi_SVM_NB_LR_IndoBERT.ipynb  models, cross validation, bootstrap CI, kappa, RQ3 terms
results/
  HASIL_MODEL.xlsx           test-set scores, 10-fold CV, top-15 terms, best parameters
  best_params.json           grid-search parameters of the TF-IDF models
  indobert_setting.json      IndoBERT settings, CV scores, selected learning rate, library version
  predictions/pred_*.csv     test-set predictions of each model
```

## Labels

| Source | Articles | Positive | Neutral | Negative |
| --- | --- | --- | --- | --- |
| LLM, all articles | 1,262 | 843 (66.8%) | 149 (11.8%) | 270 (21.4%) |
| LLM, test set | 253 | 169 | 30 | 54 |
| Human, test set | 253 | 127 (50.2%) | 64 (25.3%) | 62 (24.5%) |

- **LLM labels:** `aisingapore/Llama-SEA-LION-v3-8B-IT` (revision `8c47429ff91723eb72dc2845e6d6f47ef6d49e18`), 4-bit NF4 quantization, greedy decoding, zero-shot prompt in `annotation/codebook_prompt.md`.
- **Exceptions (ten longest articles, GPU memory):** KOR-0202 and KOR-0216 were labeled by the same model with the text cut to the first 1,500 words. Eight articles (KOR-0274, 0419, 1438, 1917, 2581, 2690, 3077, 3574) were labeled with the same codebook by Claude Opus 5.5 (claude.ai) from the full text. These cases are marked in `Model_Label` and `Catatan_Label`.
- **Human labels:** one author labeled all 253 test articles with `annotation/annotator_guide.md`, without seeing the LLM labels.
- **LLM vs human agreement (test set):** Cohen's kappa = 0.627, 78.3% agreement. Most disagreements are articles a human judged neutral that the LLM labeled positive (38 of 64).

## Main results (test set, human labels)

| Model | Accuracy (95% CI) | Macro F1 (95% CI) |
| --- | --- | --- |
| IndoBERT | 0.723 (0.668-0.779) | 0.640 (0.576-0.704) |
| Linear SVM | 0.664 (0.605-0.719) | 0.551 (0.488-0.612) |
| Logistic regression | 0.660 (0.601-0.719) | 0.558 (0.501-0.614) |
| Naive Bayes | 0.621 (0.561-0.680) | 0.477 (0.424-0.526) |
| Majority class | 0.502 | 0.223 |

Bootstrap (1,000 resamples) differences in macro F1: SVM - IndoBERT = -0.090 (95% CI -0.152 to -0.025); SVM - logistic regression = -0.008 (-0.057 to +0.045); SVM - Naive Bayes = +0.073 (+0.030 to +0.121). Full tables, including scores against the LLM labels, are in `results/HASIL_MODEL.xlsx`.

## Reproducing the results

1. Open `notebooks/Model_Evaluasi_SVM_NB_LR_IndoBERT.ipynb` in Google Colab (T4 GPU for IndoBERT) and run it from the repository root.
2. The notebook needs the full article texts in `RAW_DATA_TARIKAN_SEMUA.xlsx` (sheet `TEKS_PENUH_MENTAH`, columns `ID_Korpus`, `Teks_Penuh`). This file is **not** included; rebuild it by retrieving the articles from the URLs in `data/articles_labels.csv` (for example with Trafilatura).
3. Set `RUN_INDOBERT = False` to skip fine-tuning and evaluate the saved `results/predictions/pred_IndoBERT.csv`.

Environment of the reported run: Python 3.13.18, scikit-learn 1.6.1, Transformers 5.24.1, Google Colab.

## Copyright and ethics

The news articles remain the copyright of their publishers, so full texts and lead paragraphs are not redistributed; this repository holds metadata, URLs, labels, code, and results only. The study used publicly available news, involved no human participants, and contains no personal data.

## License

- **Code** (`notebooks/`): MIT License, see `LICENSE`.
- **Data, labels, and results** (`data/`, `annotation/`, `results/`): CC BY 4.0, see `LICENSE-DATA.md`. Please cite the paper when using them.

Both licenses cover only the authors' own work. Article headlines, URLs, and outlet names remain the property of their publishers.
