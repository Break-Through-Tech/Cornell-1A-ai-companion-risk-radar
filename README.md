# AI Companion Risk Radar

---

### 👥 **Team Members**

**Example:**

| Name         | GitHub Handle | Contribution                                                            |
| ------------ | ------------- | ----------------------------------------------------------------------- |
| Linh Tran    | @linh567      | Model selection(SVM Ensemble), model training, and optimization         |
| Shipra Kalve | @shipra-kalve | Created code book, class imbalance analysis, model error visualizations |
| Sophia Ye    | @             |                                                                         |
| Crystal Low  | @             |                                                                         |
| Areeba Ali   | @areebaa-ali  | Model selection(Naive Bayes), model trianing, and optimization          |
| Angel Rivera | @             |                                                                         |

---

## 🎯 **Project Highlights**

**Example:**

- Developed a multi-label text classification pipeline using **Logistic Regression**, **Multinomial Naive Bayes**, and an **SVM blend (TF-IDF + Sentence Embeddings)** to detect behavioral and safety risk themes in mental health app reviews
- Achieved **0.484 Macro-F1** and **54.7% risk recall** with the SVM blend (reaching **~0.70 F1** on *Attachment* and **0.71 F1** on *Crisis-Response Frustration* with Naive Bayes), demonstrating a viable screening tool for Trust & Safety teams
- Generated actionable insights showing that automated review monitoring can surface user harms—such as emotional attachment and crisis-handling failures—that traditional 1–5 star ratings miss
- Implemented a dual-annotator codebook methodology across **600 hand-labeled reviews** (filtered from **200,972** Google Play reviews) to establish clear boundaries between healthy app usage and psychological risk

---

## 👩🏽‍💻 **Setup and Installation**

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Break-Through-Tech/Cornell-1A-ai-companion-risk-radar.git
   cd Cornell-1A-ai-companion-risk-radar
   ```
2. **Set up and activate a virtual environment:**

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

   Key packages include `pandas`, `numpy`, `scikit-learn`, `sentence-transformers`, `matplotlib`, `seaborn`, and `jupyter`.
4. **Use the project datasets:**
   The repository includes the raw MHARD dataset at `data/MHARD_dataset.csv` and the 600-review labeled dataset at `data/annotated_training_test_set_600_samples.csv`.
5. **Run the notebooks:**

   ```bash
   jupyter notebook
   ```

   Use `notebooks/EDA_Data.ipynb` for data exploration. To train the SVM blend, open `notebooks/svm_review_classifier.ipynb` and run sections 1–3; the notebook tunes and trains the model on the 600 labeled reviews. Run sections 1, 2, and 4 to load the saved model and label new reviews.

---

## 🏗️ **Project Overview**

**Describe:**

- Program: This project was completed as part of the Break Through Tech AI Program's AI Studio, where teams of fellows work on a machine learning challenge project pitched by a partner.
- Partner: The project was pitched by a challenge advisor at Cornell University's Jeb E. Brooks School of Public Policy.
- Objective: Build an interpretable NLP classifier that reads reviews of AI mental health chatbot apps and flags four user-reported risk themes: dependence, attachment, isolation/displacement and crisis-response frustration.
- Scope: The model identifies patterns in public reviews. It does not diagnose users, evaluate clinical effectiveness, or show that an app caused harm.
- Why it matters: More people are turning to AI companions for emotional support, but there is little regulation or assessment of their safety.
- Impact: Star ratings miss these risks, since dependence, attachment and isolation reviews averaged nearly 5 stars. Our model helps safety teams find risk signals in the review text, narrow thousands of reviews down to the ones worth reading, and track risks over time.

---

## 📊 **Data Exploration**

**You might consider describing the following (as applicable):**

Dataset:

- Source: MHARD (Mental Health App Reviews Dataset) from Sensify Lab: a CSV of 200,972 Google Play reviews from 73 mental health apps, dated March 2011 to July 2023.
- Fields used: app name, star rating, date, review text and likes.
- No labels: the dataset has no risk-theme labels, so we created our own.

Exploration and preprocessing:

- Data quality: there were no duplicate rows. We dropped the 21 reviews with missing text, plus the developer-response columns (74% empty) and the existing model prediction columns.
- Raw text: we used the original review text instead of the pre-cleaned version, because cleaning removed words that carry risk signals, like "always," "friend" and "instead of."
- Filtering to chatbot apps: we kept only the 8 apps with an AI chatbot (Wysa, Woebot, Youper, 7 Cups, Amaha, Healthily, Happify and Voidpet), and only reviews written after each chatbot launched. This left 23,610 reviews.

Labeling:

- Codebook: we wrote a codebook with inclusion and exclusion rules for each theme. One review could have several themes, and "Other" was used only when no risk applied.
- Process: we labeled a pilot sample, then 300 reviews, then 300 more chosen to target the rarer themes.
- Audit: we checked all 600 reviews against the codebook, which changed the labels on 54 of them.

Key insights:

- Imbalanced classes: 71% of labeled reviews have no risk theme. Each risk theme appears in only 6–9% of reviews, so our models use balanced class weights.
- Star ratings hide most risks: dependence, attachment and isolation reviews averaged 4.9–5.0 stars. Only crisis-response frustration reviews had low ratings (1.7 on average).
- Clear vs. vague language: attachment and crisis frustration use distinctive words ("friend," "he," "useless," "not help"). Dependence language is generic ("always," "calm"), which makes it the hardest theme to detect.

Challenges and assumptions:

- Small labeled set: with only 600 reviews, results shift a lot depending on which reviews land in the test set.
- Subjective labels: some themes are ambiguous, so we relied on the codebook and the audit to keep labels consistent.
- Approximate dates: some chatbot launch dates are estimates based on public announcements.
- Who writes reviews: reviews come only from users who chose to post them, so they don't represent all users.

---

## 🧠 **Model Development**

- **Models Evaluated:**
  - **Logistic Regression (Baseline):** Maps TF-IDF weights to 0–1 probabilities for interpretability
  - **SVM Blend:** Ensembles a **TF-IDF SVM** (exact keywords) with a **Sentence-Embedding SVM** (semantic context)
  - **Multinomial Naive Bayes:** Lightweight model suited for small datasets (~600 reviews) with log-ratio trigger words

    - Naive Bayes Variants: Compared MultinomialNB, ComplementNB, and BernoulliNB.
    - Feature Engineering**:** Tested TF-IDF word n-grams (1–3) and character n-grams (2–5).
    - Label-Specific Models: Trained five independent BernoulliNB classifiers, selecting features for each theme.
    - Threshold Tuning: Used stratified 5-fold cross-validation and out-of-fold predictions to optimize thresholds for each theme.
- **Features:** Compared sparse **TF-IDF** against dense **sentence embeddings** to balance interpretability, meaning, and scalability
- **Training & Evaluation:** 70/30 split (**419 train / 181 test**, yielding **724** binary theme predictions across 4 themes), evaluated via **Macro-F1**, **Precision**, **Recall**, and **Confusion Matrices**[cite: 37, 43, 47]

---

## 📈 **Results & Key Findings**

- **Performance Metrics (181 Unseen Test Reviews):**

  - **SVM Ensemble (Best Overall):** **0.484 Macro-F1** | **54.7% Risk Recall** | **40.3% Risk Precision** (29 TP, 24 FN, 43 FP, 628 TN)
  - **Naive Bayes:** **0.422 Macro-F1** | **45.3% Risk Recall** | **43.6% Risk Precision** (24 TP, 29 FN, 31 FP, 640 TN)

    - Theme-Level Performance: Best on Crisis-Response Frustration (0.71 F1); weakest on Dependence (0.17 F1), risk themes with more distinct language trained better
    - Model Behavior: More conservative than the SVM ensemble, producing fewer false positives (31 vs. 43) but missing more risk cases (29 vs. 24).
- **Model Behavior & Theme Breakdown:**

  - Combining TF-IDF and sentence embeddings outperformed our Logistic Regression baseline (0.472 Macro-F1, 45.3% recall), pushing *Attachment* detection to **~0.70 F1** by capturing varied relational phrasings
  - *Dependence* remained the weakest theme (~0.20 F1) due to generic vocabulary (*"down," "always," "calm"*) overlapping with normal app usage
- **Deployment Takeaway:** With **40.3% precision**, the ensemble works best as a **human-in-the-loop screening tool** to surface high-priority reviews for Trust & Safety moderators rather than making automated decisions[cite: 38, 44, 47]

**Potential visualizations to include:**

* Confusion matrix, precision-recall curve, feature importance plot, prediction distribution, outputs from fairness or explainability tools

---

## 🚀 **Next Steps**

- **Model Limitations:**
  - Small sample size (600 labeled reviews; 181 test reviews) limits statistical confidence across small performance margins and restricts signal detection for subtle themes like *Dependence*
  - Generic vocabulary in *Dependence* and lexical overlap in *Crisis-Response Frustration* contribute to false positives and missed cases
- **What We Would Do With More Time/Resources:**
  - Expand the annotated dataset with additional labeled examples, specifically targeting subtle risk themes like *Dependence* using active learning or targeted keyword sampling
  - Perform *k*-fold cross-validation and validate the ensemble on larger, more diverse, and newer batches of app reviews to reduce false alarms and confirm cross-app generalizability

---

## 📝 **License**

- This project is licensed under the MIT License.
- The data comes from MHARD (Sensify Lab), which is also MIT-licensed. If you reuse the data, please cite the original paper (see References).

---

## 📄 **References**

1. American Psychological Association. (2026). *Stress in America™ 2026*.
2. Common Sense Media. (2025, July 16). *Nearly 3 in 4 teens have used AI companions, new national survey finds*. https://about.commonsensemedia.org/press-room/press-releases/nearly-3-in-4-teens-have-used-ai-companions-new-national-survey-finds
3. Cooley. (2025, October 21). *AI chatbots at the crossroads: Navigating new laws and compliance risks*. https://cooley.com/news/insight/2025/2025-10-21-ai-chatbots-at-the-crossroads-navigating-new-laws-and-compliance-risks
4. Griffin, K. (2026, August 3). *States weigh guardrails as teens turn to chatbots for mental health advice*. National Conference of State Legislatures. https://www.ncsl.org/resources/details/states-weigh-guardrails-as-teens-turn-to-chatbots-for-mental-health-advice
5. Lopopolo, A. (2026, July 30). *U.S. states are all over the map on how to regulate AI therapy chatbots*. Quartz. https://qz.com/state-laws-restricting-ai-mental-health-care-guide-072826
6. Morrison Foerster. (2025, November 20). *New York and California enact landmark AI companion laws: What operators need to know*. https://www.mofo.com/resources/insights/251120-new-york-and-california-enact-landmark-ai
7. Salvino, M. A. (2026, July 27). *AI chatbot laws are emerging as a hot-ticket item for states*. Bloomberg Law. https://news.bloomberglaw.com/texas-brief/ai-chatbot-laws-are-emerging-as-a-hot-ticket-item-for-states
8. Taylor, B., Fox, M., & Domenichini, L. (2025, November 19). *Firms navigating AI chatbot risks must consider regulatory bumps*. Bloomberg Law. https://news.bloomberglaw.com/crypto/firms-navigating-ai-chatbot-risks-must-consider-regulatory-bumps

---

## 🙏 **Acknowledgements**

Many thanks to those who made this project possible!

- **Challenge Advisor:** Ibrahim Emara
- **AI Studio Coach:** Shaun Figueiro
- **Program Support:** Break Through Tech Team
