# Network Intrusion Detection System
A ML based cybersecurity system designed to detect and classify web attacks. This project utilizes a Multi-Output Classifier to simultaneously identify the specific attack type (7 classes) and the binary status (Safe vs. Malicious).


Features implementations of Decision Trees, Random Forests, and Naive Bayes, with extensive hyperparameter tuning and evaluation metrics.

High Accuracy: Decision Tree and Random Forest models both achieved over 99% accuracy on the test set for both Attack Type and Binary Status.

Effective Tuning: I performed a deep hyperparameter grid search (taking over 2 hours) which optimized the Decision Tree to a very high level of precision.

Robust Evaluation: I generated Classification Reports and Confusion Matrices for both targets. This proves that model handles different types of attacks (like SQL Injection or Cross-Site Scripting) effectively, not just the "Safe" class.

Advanced Technique: Using a MultiOutputClassifier is a sophisticated choice. It allows one model training session to solve two different problems at once, which is a very efficient and professional approach to machine learning.

## 📊 Results (from the notebook)

Test-set accuracy (multi-output: attack type + safe/malicious status):

| Model | Attack type | Status | Average |
|---|---|---|---|
| **Random Forest** | **99.13%** | **99.42%** | **99.28%** |
| Decision Tree | 99.06% | 99.36% | 99.21% |
| Gaussian Naive Bayes (baseline) | 59.25% | 69.00% | 64.13% |

Tree ensembles clearly beat the Naive Bayes baseline, which cannot model the feature interactions in network traffic.


## ▶️ Run it yourself

```bash
git clone https://github.com/Ga-lib/web-attack-detection-ml.git
cd web-attack-detection-ml
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scriptsctivate
pip install -r requirements.txt
jupyter notebook web-attack-detection-ml.ipynb
```

The notebook was written in Google Colab: cells that mount Google Drive (`from google.colab import drive`) can be skipped locally, and the dataset path in the loading cell should point to your local copy.
