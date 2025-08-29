# 🚀 DoS/DDoS Attack Detection using Machine Learning

This repository contains the code and experiments for training machine learning models to detect **DoS/DDoS attacks** on network traffic data. The models are trained on the **CIC-IoMT2024 dataset** to classify network packets as **benign** or **malicious**.

We trained and tested both **XGBoost** and a **Neural Network**, and further combined them for ensemble testing, achieving strong results in detecting attacks.

---

## 📂 Repository Structure

```
.
├── training.ipynb          # Data processing, feature extraction & XGBoost training
├── nn_training.ipynb       # Neural Network training
├── model_testing.ipynb     # Combined ensemble testing of XGBoost + NN
├── backend_testing.ipynb   # Testing of the Flask application where models are deployed
├── results_images/         # Stored plots, confusion matrices & performance visualizations
│   ├── ensemble_test_report.txt  # Final report & accuracy metrics
│   └── *.png               # HeatMaps, confusion matrices, etc.
```

---

## ⚙️ Workflow

1. **Data Processing & Feature Extraction**

   * Performed in `training.ipynb` using the CIC-IoMT2024 dataset.
   * Cleaned dataset, selected important features, and prepared inputs for training.

2. **Model Training**

   * **XGBoost model** trained for **benign/DoS/DDoS classification**.
   * **Neural Network** trained separately on the same data (`nn_training.ipynb`).

3. **Model Testing & Ensemble**

   * Combined both models in `model_testing.ipynb`.
   * Evaluated performance and generated reports & visualizations.

---

## 📊 Results

* **Binary Detection (Benign vs Attack):**
  ✅ **99.8% accuracy**

* **Multiclass Detection (Benign vs DoS vs DDoS):**
  ✅ **82.93% accuracy**

All reports and plots are stored in the `results_images/` folder.
Final metrics are documented in:
📄 `results_images/ensemble_test_report.txt`

---

## 🔑 Key Features

* End-to-end pipeline: preprocessing → training → testing → evaluation
* Comparison between **XGBoost** and **Neural Network** models
* Ensemble testing for improved robustness
* High accuracy in distinguishing attacks from benign traffic

---

## 🛠️ Tech Stack

* **Python 3**
* **Jupyter Notebooks**
* **XGBoost**
* **PyTorch (Neural Network)**
* **Scikit-learn, Pandas, NumPy**
* **Matplotlib, Seaborn**

---

## 📌 Future Work

* Expand dataset with real-world Raspberry Pi traffic
* Optimize neural network architecture for higher multiclass accuracy
* Integrate trained models into Raspberry Pi for **real-time detection & mitigation**

---

Would you like me to also include a **“How to Run”** section with step-by-step commands so others can directly execute your notebooks and reproduce the results?
