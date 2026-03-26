# 📊 Sentiment Reliability in E-Commerce: From Lexicons to LLMs

This repository contains the experimental pipeline and results for a **four-tier comparative analysis of sentiment classification technologies**.

The study moves beyond aggregate metrics (Accuracy/F1) and introduces a **multi-level error-based evaluation framework**, mapping **technical failures to real-world commercial risks** in business intelligence systems.

---

## 📂 Repository Structure

### `notebooks/`
End-to-end unified pipeline for all model tiers.

- **`Tier 1,2,3,4.ipynb`**  
  Implementation of:
  - **Tier 1 (Lexicon):** VADER  
  - **Tier 2 (Statistical ML):** Logistic Regression, Naive Bayes, Random Forest  
  - **Tier 3 (Transformer):** BERT  
  - **Tier 4 (Generative):** Mistral, Gemini, Phi-3, TinyLlama  

---

### `results/`

  
  Master dataset containing:
  - Performance metrics  
  - Confusion matrices  
  - Cross-model comparisons  
  - 7-point diagnostic error taxonomy  
  

---

## 📊 Dataset

The research utilizes the **Amazon Customer Reviews Polarity dataset**, a benchmark dataset for large-scale sentiment analysis.

- **Source:** Kaggle — *[Amazon Customer Reviews Polarity](https://www.kaggle.com/datasets/bhavikardeshna/amazon-customerreviews-polarity)*  
- **Total Samples:** 4 M reviews  
  - Training: ~3.6M  
  - Testing: ~400K  
- **Format:** Raw review text with binary labels  
- **Task:** Binary sentiment classification *(Positive / Negative)*  

---

## 🔬 Methodology: The 4-Tier Framework

The study evaluates sentiment models across four generations of NLP:

- **Tier 1 (Lexicon):** VADER  
- **Tier 2 (Statistical ML):** Logistic Regression, Naive Bayes, Random Forest (TF-IDF)  
- **Tier 3 (Transformer):** BERT-base-uncased (fine-tuned)  
- **Tier 4 (Generative):** Mistral, Gemini, Phi-3, TinyLlama (zero-shot reasoning)  

---

### 💡 Key Innovation: The Ambiguity Frontier

Tier 4 models are evaluated on a **focused subset of 2,000 residual errors from BERT**, representing the most challenging classification cases.

These include:
- Negation sensitivity  
- Mixed sentiment  
- Implicit sentiment  
- Contextual ambiguity  

> ⚠️ *Ambiguity Frontier — the boundary of irreducible linguistic uncertainty in sentiment classification*

---

## 📈 Key Findings

- **The Accuracy Paradox:**  
  BERT achieved a high **0.927 F1-score**, yet **67.87% of its errors** were caused by **negation sensitivity**.

- **Operational Risk Reduction:**  
  BERT reduced business risk by **46.8%** compared to Logistic Regression, despite only a modest improvement in accuracy.

- **The Ambiguity Frontier:**  
  Tier 4 models disagreed on **98.25% of BERT’s residual errors**, highlighting inherent uncertainty in sentiment interpretation.

- **Recovery Leaders:**  
  - **Mistral:** 69.94% recovery rate  
  - **Gemini:** 63.46% recovery rate  

- **Semantic Collapse in Small Models:**  
  **TinyLlama** showed a **97.58% positive prediction bias**, making it unsuitable for risk-sensitive applications.

---

## 🧪 Evaluation Framework

The research introduces a **decision-impact evaluation approach**, including:

- Standard classification metrics (Accuracy, Precision, Recall, F1)  
- Residual error recovery analysis  
- Cross-model disagreement  
- Error taxonomy classification  
- Cost-sensitive decision framework  

---

## 🔄 Recommended Architecture

The study proposes a **cascading pipeline**:

- **BERT** → High-speed primary classification  
- **Mistral (or Gemini)** → Secondary evaluation for ambiguous cases  

This hybrid approach balances **accuracy, interpretability, and business risk**.

---

## 👤 Author

**Kavita Choudhary**  
MSc. Data Science, AI and Digital Business  
GISMA University of Applied Sciences  

---

## 📜 License

This project is intended for academic and research purposes.  
