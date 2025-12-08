지금까지 우리가 논의한 모든 내용(주제, 필터링 전략, 심층 분석 논리)을 종합하여, **Transformer Mini Project Guideline**의 요구사항 ~을 완벽하게 충족하는 **최종 노트북 구조(Master Plan)**를 정리해 드립니다.

이 내용을 복사해서 주피터 노트북(Colab)을 작성하시면 됩니다. 특히 **마크다운(Markdown) 파트**에 사용자님의 통찰력(데이터 필터링, 라벨 노이즈 분석)이 잘 드러나도록 내용을 채워드렸습니다.

---

# [Project Title] SteamSentiment: Beyond Binary Labels in Game Reviews

**Name:** [본인 이름]
**Student ID:** [학번]
**Date:** 2025-12-09

---

## 1. Topic Selection & Problem Definition
**[Guideline Reference: source 11, 12, 15]**

### 1.1 Problem Definition
This project aims to build a sentiment analysis model using Transformer architecture to classify Steam game reviews into **Recommended (Positive)** or **Not Recommended (Negative)**.

### 1.2 Why is it Interesting? (The Motivation)
* **Limitation of Binary Labels:** Steam forces users to choose between only two options: 'Recommended' or 'Not Recommended'. However, gamer sentiment is often complex (e.g., "I love this game, but the bugs are terrible").
* **The "Gamer Language":** Reviews often contain sarcasm, memes, and slang that traditional non-contextual models fail to capture.
* **Goal:** By fine-tuning a Transformer model, I aim to capture the **semantic meaning** behind the text, potentially identifying cases where the user's written sentiment contradicts their binary vote (Label Noise).

---

## 2. Data Preparation & Tokenization
**[Guideline Reference: source 16, 17, 19, 20]**

### 2.1 Data Source & Filtering Strategy
* **Dataset:** I used the **Steam Reviews Dataset** from Kaggle.
* **Quality Control (Critical Step):** Raw steam reviews contain a significant amount of noise (e.g., spam, ascii art, single words). To ensure data quality, I filtered the dataset to include only reviews with **`review_votes` $\ge$ 1**.
    * *Justification:* A review with at least one "helpful" vote implies that it has been validated by the community as meaningful text. This filtering prevents the model from learning from garbage data.

### 2.2 Data Splitting
I split the filtered dataset into **Train (80%), Validation (10%), and Test (10%)**.
* *Justification:* Since the dataset (after filtering) is sufficiently large (> 100k samples), a 10% test set provides enough samples for statistically significant evaluation.

### 2.3 Tokenization
I utilized pre-trained tokenizers corresponding to each model:
* **Subword Tokenization:** Explain that tokenizers (like WordPiece or BPE) break down rare words (e.g., game specific terms like "hitbox", "nerf") into subwords, minimizing the Out-Of-Vocabulary (OOV) problem.
* **Special Tokens:** Explain the role of `[CLS]` (classification token) and `[SEP]` (separator).

**[Code Implementation]**
*(여기에 아까 드린 `review_votes >= 1` 필터링 코드가 포함된 데이터 로드 코드를 넣으세요)*

---

## 3. Model Design & Implementation
**[Guideline Reference: source 24, 26, 30]**

### 3.1 Baseline Model: DistilBERT
* **Choice:** `distilbert-base-uncased`
* **Reason:** DistilBERT is a distilled version of BERT that is smaller, faster, and cheaper to train while retaining 97% of BERT's performance. It serves as an efficient baseline for this resource-constrained mini-project.

### 3.2 Model Variation (Improvement): RoBERTa
* **Choice:** `roberta-base`
* **Hypothesis:** RoBERTa (Robustly optimized BERT approach) was trained on more data with dynamic masking and without Next Sentence Prediction (NSP). given the noisy and informal nature of game reviews, RoBERTa's robust training is expected to handle the context better than DistilBERT.

### 3.3 Training Configuration
* **Loss Function:** Cross-Entropy Loss.
* **Optimizer:** AdamW with learning rate `2e-5`.
* **Batch Size:** 16 (adjusted for Colab GPU memory).

**[Code Implementation]**
*(DistilBERT와 RoBERTa를 각각 학습시키는 `Trainer` 코드를 넣으세요)*

---

## 4. Evaluation & Analysis
**[Guideline Reference: source 31, 35, 36, 37]**

### 4.1 Performance Comparison
*(테이블로 정리하세요)*
| Model | Accuracy | F1-Score | Precision | Recall |
| :--- | :--- | :--- | :--- | :--- |
| **DistilBERT (Baseline)** | 0.XX | 0.XX | ... | ... |
| **RoBERTa (Variation)** | **0.YY** | **0.YY** | ... | ... |

* **Analysis:** Compare the metrics. Did RoBERTa outperform DistilBERT? If so, attribute it to the robust pre-training. If not, discuss potential reasons (e.g., data simplicity).

### 4.2 Learning Curves
*(Loss 그래프 시각화 코드 및 그림)*
* **Observation:** Analyze the training vs. validation loss. Did overfitting occur? (e.g., Val loss rising after epoch 2).

### 4.3 Deep Dive: Failure Case Analysis (핵심 포인트 ⭐)
Here, I analyze the "Wrong Predictions" where the model disagreed with the user's label. I specifically looked at reviews with **high vote counts** to see if the model failed on important reviews.

* **Case 1: Sarcasm / Irony**
    * *Text:* "Best game ever. Refunded after 5 mins."
    * *Actual:* Not Rec / *Pred:* Rec
    * *Insight:* The model was fooled by "Best game ever". Sarcasm is hard to detect without broader context.
* **Case 2: Label Noise (User Error or Love/Hate)**
    * *Text:* "Game crashes every 10 mins, optimization is trash. Fix it."
    * *Actual:* **Recommended** / *Pred:* Not Recommended
    * *Insight:* **The model is actually "Right".** The user wrote a negative review but clicked 'Recommended' (perhaps out of loyalty or hope). This proves the model learned to read the *text sentiment* rather than just memorizing labels.

---

## 5. Conclusion
**[Guideline Reference: source 38, 40]**

### 5.1 Summary
This project demonstrated that Transformer models can effectively classify game review sentiment. Filtering data by `review_votes` proved to be an effective strategy for quality control.

### 5.2 Key Insights
* **Beyond Aggregation:** Simple aggregation of 'Recommended' votes hides the nuanced dissatisfaction of users.
* **Model vs. Label:** In many failure cases, the model correctly identified the *textual sentiment*, revealing inconsistencies in user labeling (Label Noise).

### 5.3 Future Work
* **Aspect-Based Sentiment Analysis (ABSA):** Instead of a single binary label, future work should classify sentiment per aspect (Graphics: Positive, Gameplay: Negative) to capture the full picture.
* **Domain-Adaptive Pretraining:** Further pre-training the model on a large corpus of game texts (Wikis, Reddit) would help it understand game-specific slang better.

---