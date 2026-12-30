# Credit Card Fraud and Spending Behaviour Drift Detection

## 📌 Project Overview

This project focuses on detecting fraudulent credit card transactions and identifying changes in customer spending behaviour using Machine Learning, Deep Reinforcement Learning (DQN), and Drift Detection.

The system monitors transaction patterns, detects behavioural changes and adapts its fraud detection strategy when new patterns emerge.

## 🎯 Objectives

- Detect fraudulent credit card transactions.
- Analyse customer spending behaviour.
- Identify changes in transaction patterns.
- Implement Deep Q-Network (DQN).
- Adapt the fraud detection model after drift.
- Compare adaptive and non-adaptive model performance.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- PyTorch
- Deep Reinforcement Learning

## ⚙️ Methodology

1. Dataset loading and preprocessing
2. Exploratory Data Analysis (EDA)
3. Fraud detection model development
4. DQN implementation
5. Spending behaviour drift injection
6. Drift detection
7. Model adaptation
8. Performance evaluation

## 📊 Key Results

| Metric | Result |
|---|---:|
| Drift detection delay | 38 customers |
| Adaptive DQN fraud recall | 86.4% |
| Adaptive DQN reward | -781.1 |
| False alarms after adaptation | 984 |

## 📷 Project Screenshots
## 📷 Project Screenshots

### Exploratory Data Analysis
![EDA Analysis](screenshots/eda_analysis.png)

### DQN Training
![DQN Training](screenshots/dqn_training.png)

### Drift Injection
![Drift Injection](screenshots/drift_injection.png)

### Drift Detection
![Drift Detection](screenshots/drift_detection.png)

### Model Comparison
![Model Comparison](screenshots/model_comparison.png)
## 📁 Project Structure

```text
Credit_Card_Fraud_Drift_Detection/
├── notebooks/
│   └── Credit_Card_Fraud_Drift_Detection.ipynb
├── screenshots/
├── dataset/
├── requirements.txt
├── .gitignore
└── README.md
```

## 🚀 How to Run

1. Download or obtain the dataset separately.
2. Open the notebook using Google Colab.
3. Upload the dataset as required.
4. Execute the notebook cells in sequence.

## 📂 Dataset

The dataset was obtained from Kaggle. The original source URL and licence are currently unavailable, so the dataset is not redistributed in this repository.

## 👩‍💻 Author

**Srashti R Poojary**

B.E. – Data Science Engineering