# Sentiment Analysis of British Airline Customer Reviews

## Project Overview
This project presents an end-to-end **sentiment analysis pipeline** applied to real-world airline customer reviews for **British Airways**.

The objective is to classify customer reviews as **positive or negative** and extract actionable insights that can inform **operational improvements and customer experience strategy**.

Two classical NLP models — **Logistic Regression** and **Linear Support Vector Machine (SVM)** — are trained and compared using TF-IDF text representations, with particular attention to **class imbalance**, **interpretability**, and **business relevance**.

This work was completed as part of an MSc Data Science assessment.

---

## Objectives
- Build a complete NLP workflow from raw text to model evaluation
- Address inconsistent and noisy sentiment labels
- Compare baseline linear models for sentiment classification
- Evaluate models using metrics appropriate for imbalanced data
- Translate model outputs into **business and operational recommendations**

---

## Dataset
- **Source:** Public airline customer review dataset (British Airways)
- **Size:** 2,330 raw reviews  
- **Final working dataset:** 1,758 reviews after cleaning and label mapping

### Key Columns
- `reviews` – Free-text customer review (primary feature)
- `title` – Review headline
- `date` – Review date
- `place` – Reviewer location
- `rating / label` – Inconsistent numeric and categorical sentiment labels

### Target Definition
Due to inconsistent original labels, sentiment was mapped to a **binary classification task**:
- **Negative**
- **Positive**

Final class distribution shows a strong imbalance:
- ~1,172 negative reviews
- ~586 positive reviews

---

## Methodology

### 1. Text Preprocessing
- Lower-casing
- Whitespace tokenisation
- Removal of stopwords
- Retention of domain-specific tokens (e.g. “delay”, “refund”, “seat”)
- No stemming or lemmatisation to preserve phrase semantics

### 2. Feature Extraction
- **TF-IDF Vectorisation**
  - Unigrams and bigrams
  - Rare token filtering
  - Upper document-frequency thresholding

### 3. Train–Test Split
- Stratified 80/20 split
- Class proportions preserved

---

## Models Implemented

### Logistic Regression
- Class-weighted to handle imbalance
- Optimised for macro-averaged F1
- Strong interpretability via coefficient inspection

### Linear SVM
- Margin-based classifier
- Higher raw accuracy
- Lower recall for minority (positive) class

---

## Evaluation & Results

### Model Performance Summary

| Model | Accuracy | Macro F1 |
|------|----------|----------|
| Logistic Regression | ~0.54 | **~0.47** |
| Linear SVM | ~0.62 | ~0.45 |

- Logistic Regression achieved **better balance across classes**
- Linear SVM favoured the majority (negative) class
- **Macro F1** was prioritised over accuracy due to class imbalance

---

## Error Analysis
Key misclassification patterns:
- **False positives** caused by hedged language (e.g. “pleasant apart from…”)
- **Mixed reviews** combining praise with serious complaints
- **Template phrases** (e.g. “Trip Verified”) acting as dataset artefacts
- Long narrative reviews diluting sentiment cues

These findings highlight limitations of bag-of-words models in nuanced customer feedback.

---

## Feature Interpretation
Positive sentiment strongly associated with:
- “legroom”, “crew”, “lounge”, “seat”, “friendly”

Negative sentiment strongly associated with:
- “delay”, “cancellation”, “refund”, “queue”, “baggage”

Airport-specific tokens (e.g. Heathrow, JFK) appeared as **correlated signals**, not causal drivers.

---

## Business Insights & Recommendations
- **Disruption monitoring:** delays, cancellations, baggage issues dominate negative sentiment
- **Airport-level diagnostics:** sentiment clustering by location highlights persistent pain points
- **Cabin experience optimisation:** legroom and seat comfort are key positive drivers
- **Early-warning system:** flag high-risk reviews for rapid response within 24 hours
- **Data hygiene:** remove formatting artefacts to improve future model performance

---

## Ethical Considerations
- Analysis conducted on publicly available data
- No attempt to re-identify individuals
- Findings reported only in aggregate form
- Bias awareness due to self-selected reviewers

---

## Limitations
- Binary sentiment oversimplifies nuanced feedback
- Severe class imbalance limits recall for positive class
- TF-IDF ignores word order and context
- No temporal or event-based modelling

---

## Future Work
- Multi-class sentiment (positive / neutral / negative)
- Domain-specific sentiment lexicons
- Transformer-based models (BERT) with class-aware loss
- Time-series sentiment tracking around disruptions
- Integration with operational KPIs

---

## Repository Structure
├── Task3.ipynb # Data processing, modelling, and evaluation
├── Sentiment Analysis.pdf # Formal academic report
└── README.md # Project overview

---

## Tools & Technologies
- Python
- pandas, NumPy
- scikit-learn
- matplotlib, seaborn
- Jupyter Notebook

---

## Acknowledgements
- University of Salford
- Public airline review data sources

---

## Note
This repository documentation was structured and refined with the assistance of **ChatGPT**, based strictly on the author’s original analysis and academic report.
