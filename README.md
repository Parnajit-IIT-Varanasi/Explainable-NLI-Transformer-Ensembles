# Natural Language Inference using Transformer Models

## Project Overview

This project investigates the performance of modern Transformer-based language models on the Natural Language Inference (NLI) task.

Natural Language Inference is a fundamental NLP problem where a model determines the logical relationship between two sentences:

- Entailment
- Neutral
- Contradiction

The objective of this project is to compare multiple transformer architectures, analyze their errors, and evaluate whether ensemble methods can improve predictive performance.

---

## Problem Statement

Given:

**Premise:**  
"A man is playing a guitar."

**Hypothesis:**  
"A person is performing music."

Determine whether the hypothesis is:

- Entailment
- Neutral
- Contradiction

This task requires semantic understanding, contextual reasoning, and language comprehension.

---

## Dataset

Dataset Used:

- Multi-Genre Natural Language Inference (MultiNLI)

Dataset Characteristics:

- 3-class classification problem
- Human-annotated sentence pairs
- Diverse genres and writing styles
- Large-scale benchmark for NLI systems

Classes:

| Label | Meaning |
|---------|---------|
| 0 | Entailment |
| 1 | Neutral |
| 2 | Contradiction |

---

## Models Evaluated

### 1. BERT

Model:

- bert-base-uncased

Characteristics:

- Bidirectional Transformer Encoder
- Strong NLP baseline
- Context-aware word representations

---

### 2. RoBERTa

Model:

- roberta-base

Characteristics:

- Improved BERT training strategy
- Larger training corpus
- Better optimization techniques

---

### 3. DeBERTa

Model:

- microsoft/deberta-v3-base

Characteristics:

- Disentangled Attention Mechanism
- Enhanced positional encoding
- State-of-the-art transformer architecture

---

## Methodology

### Data Processing

1. Load MultiNLI dataset
2. Remove invalid samples
3. Encode labels
4. Tokenize premise-hypothesis pairs
5. Create train and validation splits

---

### Model Training

Each model was fine-tuned independently using Hugging Face Transformers.

Training Configuration:

- Epochs: 2
- Optimizer: AdamW
- Evaluation Strategy: Epoch-wise
- Metric Tracking:
  - Accuracy
  - Precision
  - Recall
  - F1 Score

---

### Explainability

SHAP (SHapley Additive exPlanations) was used to interpret model predictions.

Goals:

- Identify influential tokens
- Analyze model reasoning
- Detect prediction failures

---

### Error Analysis

Performed:

- Confusion Matrix Analysis
- Misclassification Counting
- Cross-model Prediction Agreement
- Hard Example Identification

---

### Ensemble Learning

Implemented Majority Voting Ensemble:

Final prediction determined by:

BERT + RoBERTa + DeBERTa

Most frequent prediction among the three models was selected as the final output.

---

# Results

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|---------|---------|---------|---------|---------|
| BERT | 0.8100 | 0.8105 | 0.8100 | 0.8101 |
| RoBERTa | 0.8535 | 0.8534 | 0.8535 | 0.8531 |
| DeBERTa | 0.8950 | 0.8946 | 0.8950 | 0.8947 |

DeBERTa achieved the best overall performance on the NLI classification task.


## Confusion Matrices

### BERT

![BERT Confusion Matrix](figures/bert_confusion_matrix.png)

### RoBERTa

![RoBERTa Confusion Matrix](figures/roberta_confusion_matrix.png)

### DeBERTa

![DeBERTa Confusion Matrix](figures/deberta_confusion_matrix.png)
---





## Error Analysis

Total Misclassifications:

| Model | Errors |
|---------|---------|
| BERT | 380 |
| RoBERTa | 293 |
| DeBERTa | 210 |

Observations:

- DeBERTa significantly reduced classification errors.
- Most mistakes occurred between Neutral and Contradiction classes.
- Ensemble learning further improved robustness on difficult examples.

---

## Model Agreement Analysis

Samples Evaluated:

- 2000 Validation Samples

Results:

- All Three Models Agree: 1612
- Disagreement Cases: 388

These disagreement cases represent challenging NLI examples requiring deeper semantic reasoning.

---



## Project Structure

```text
NLI_Project/
│
├── notebooks/
│   ├── 01_Data_Preprocessing.ipynb
│   ├── 02_BERT_Training.ipynb
│   ├── 03_BERT_Interpretability_SHAP.ipynb
│   ├── 04_RoBERTa_Training.ipynb
│   ├── 05_DeBERTa_Training.ipynb
│   ├── 06_Model_Comparison_and_Error_Analysis.ipynb
│   └── 07_Ensemble_Model.ipynb
│
├── results/
│   ├── metrics/
│   ├── predictions/
│   ├── shap/
│   ├── model_comparison.xlsx
│   └── shap_analysis.md
│
├── figures/
│
├── requirements.txt
├── .gitignore
└── README.md
```




---

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Datasets Library
- Scikit-Learn
- SHAP
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Key Learnings

This project demonstrates:

- Transformer Fine-Tuning
- Natural Language Inference
- Explainable AI (XAI)
- Error Analysis
- Ensemble Learning
- Model Comparison
- Research-Oriented NLP Evaluation

---

## Future Improvements

Potential extensions:

- Weighted Ensemble Methods
- Model Stacking
- Cross-Validation
- Larger Transformer Models
- Parameter-Efficient Fine-Tuning (LoRA)
- Deployment using FastAPI
- Interactive Web Application

---

## Author

Parnajit Sarkar  
B.Tech Chemical Engineering, IIT BHU

Interested in:

- Machine Learning
- Deep Learning
- Natural Language Processing
- AI Research