# DeepDefense 🛡️
### Real-time Voice Phishing Defense using Artificial Intelligence for Financial Fraud Prevention

<p align="center">
  <img src="Images/fig6_model_comparison.jpg" alt="Model Comparison" width="600"/>
</p>

---

## 📋 Project Information

| Field | Details |
|-------|---------|
| **Course** | AF3008 – Business Research & Data Mining |
| **Program** | BS Financial Technology (BSFT) – 6th Semester |
| **University** | FAST National University of Computer and Emerging Sciences, Islamabad |
| **Student** | Muskan Ahmed Shaikh |
| **Student ID** | 23I-4145 |
| **Instructor** | Dr. Usama Arshad |
| **Semester** | Spring 2026 |

---

## 📌 Overview

**DeepDefense** is an AI-powered real-time voice phishing (vishing) detection framework designed for financial fraud prevention in modern FinTech ecosystems. The system combines:

- 🎤 **Automatic Speech Recognition (ASR)**
- 🧠 **Natural Language Processing (NLP)**
- 🤖 **Machine Learning & Deep Learning**

The framework identifies fraudulent intent during live voice interactions, targeting banking scams, OTP fraud, fake verification calls, account blocking scams, and social engineering attacks.

---

## 🚨 Problem Statement

The rapid growth of mobile banking and digital financial services has significantly increased exposure to voice phishing (vishing) attacks. Existing fraud detection systems primarily focus on transactional or text-based phishing analysis and fail to provide protection during live phone conversations.

**Current Limitations:**
- ❌ No real-time voice call monitoring
- ❌ Poor multilingual support
- ❌ Limited contextual understanding of spoken intent
- ❌ Delayed post-incident detection
- ❌ Inability to adapt to evolving social engineering attacks

DeepDefense addresses these challenges through a lightweight hybrid AI framework for real-time conversational fraud detection.

---

## 🎯 Objectives

- ✅ Detect phishing intent during live voice conversations
- ✅ Convert speech to text transcripts using ASR
- ✅ Extract linguistic and behavioral fraud indicators
- ✅ Apply ML and DL models for classification
- ✅ Support multilingual and code-mixed communication
- ✅ Improve financial fraud prevention in Pakistan's FinTech ecosystem

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🔴 Real-time Detection | Live vishing detection during voice calls |
| 📝 NLP Analysis | Transcript-based linguistic feature extraction |
| 🔢 TF-IDF Vectorization | Term-frequency based fraud indicator extraction |
| 🤝 Ensemble Learning | Robust multi-model classification framework |
| 🧬 Bi-LSTM Architecture | Deep learning for sequential context understanding |
| 🌐 Multilingual Support | Handles code-mixed and multilingual inputs |
| ⚡ Lightweight Pipeline | Scalable and efficient for real-world deployment |

---

## 🗂️ Project Structure

```
Muskan_23I-4145_FT-B_DeepDefense/
│
├── Dataset/
│   └── sms_scam_detection_dataset_merged_with_lang.csv
│
├── Google Colab/
│   ├── DeepDefense_A4.html
│   └── DeepDefense_Assignment4_v3.ipynb
│
├── Images/
│   ├── fig1_missing_values.jpg
│   ├── fig2_class_distribution.jpg
│   ├── fig3_message_length.jpg
│   ├── fig4_structured_features.jpg
│   ├── fig5_lstm_history.jpg
│   ├── fig6_model_comparison.jpg
│   ├── fig7_confusion_matrices.jpg
│   ├── fig8_roc_curves.jpg
│   ├── fig9_pr_curves.jpg
│   └── fig10_feature_importance.jpg
│
├── Overleaf_Latex/
│   ├── DeepDefense_Architecture_Diagram.jpg
│   ├── DeepDefense_Workflow_Diagram.jpg
│   ├── main.tex
│   └── references.bib
│
├── DeepDefense_Experimentation.pdf
├── DeepDefense.pdf
├── links.txt
└── README.md
```

---

## 📊 Dataset

| Property | Value |
|----------|-------|
| **File** | `sms_scam_detection_dataset_merged_with_lang.csv` |
| **Total Records** | 138,812 multilingual phishing messages |
| **Task** | Binary Classification |
| **Classes** | `Scam` / `Legitimate` |
| **Languages** | Multiple (including code-mixed) |
| **Domain** | Financial & social engineering patterns |

---

## 🔁 Proposed Methodology

```
Voice Input Collection
        ↓
Automatic Speech Recognition (ASR)
        ↓
Text Preprocessing
        ↓
Feature Extraction (TF-IDF + Behavioral)
        ↓
NLP & Behavioral Analysis
        ↓
Machine Learning / Deep Learning Classification
        ↓
Fraud Risk Prediction
        ↓
Real-time Alert Generation
```

---

## 🤖 Models Evaluated

| Model | Type |
|-------|------|
| Logistic Regression | Classical ML |
| Support Vector Machine (SVM) | Classical ML |
| Random Forest | Ensemble ML |
| Naive Bayes | Probabilistic ML |
| Bi-LSTM Neural Network | Deep Learning |

---

## 📈 Experimental Results

### Best Classical Model — SVM

| Metric | Score |
|--------|-------|
| AUC-ROC | **0.8736** |
| F1-Score | **0.7542** |

### Deep Learning Model — Bi-LSTM

| Metric | Score |
|--------|-------|
| F1-Score | **0.7599** |

### Key Findings

- 📊 SVM and Logistic Regression showed the highest stability
- 🔍 Naive Bayes achieved the highest recall
- 🧠 Bi-LSTM improved sequential context understanding
- 🤝 Ensemble methods improved robustness against multilingual attacks

---

## 🖼️ Visualizations

| Figure | Description |
|--------|-------------|
| `fig1_missing_values.jpg` | Missing value analysis |
| `fig2_class_distribution.jpg` | Class distribution (Scam vs. Legitimate) |
| `fig3_message_length.jpg` | Message length distributions |
| `fig4_structured_features.jpg` | Structured feature analysis |
| `fig5_lstm_history.jpg` | LSTM training history |
| `fig6_model_comparison.jpg` | Model comparison charts |
| `fig7_confusion_matrices.jpg` | Confusion matrices for all models |
| `fig8_roc_curves.jpg` | ROC curves |
| `fig9_pr_curves.jpg` | Precision-Recall curves |
| `fig10_feature_importance.jpg` | Feature importance analysis |

---

## 🛠️ Technologies Used

### Programming & Frameworks
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

### Machine Learning & NLP
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)

- TF-IDF Vectorization
- Bi-LSTM (Bidirectional LSTM)
- Logistic Regression, SVM, Random Forest, Naive Bayes

### Visualization
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)

### Documentation
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)

---

## 🔬 Research Contributions

1. Proposed a real-time AI-based vishing defense framework
2. Integrated ASR and NLP for conversational fraud detection
3. Developed multimodal linguistic and behavioral analysis pipeline
4. Evaluated cross-domain transferability from SMS to voice phishing
5. Introduced Pakistan-centric multilingual fraud modeling

---

## 🚀 Future Work

- [ ] Urdu speech recognition integration
- [ ] Real-time live call deployment
- [ ] Audio behavioral signal analysis (prosody, stress, pitch)
- [ ] Transformer-based phishing detection (BERT, Whisper)
- [ ] Large Language Model (LLM) integration
- [ ] Explainable AI (XAI) modules
- [ ] FinTech mobile application deployment

---

## ⚠️ Limitations

- Dataset adapted from SMS phishing data (not native vishing calls)
- Limited availability of real vishing audio datasets
- No live telephony deployment in current version
- Audio acoustic features not fully utilized
- Computational constraints for large-scale deep learning

---

## 📄 Research Paper

The complete IEEE-format research paper is available at:

```
DeepDefense.pdf
```

LaTeX source files are in:

```
Overleaf_Latex/main.tex
```

---

## 🔗 Links

- 🐙 **GitHub Repository:** [https://github.com/your-username/DeepDefense](https://github.com/your-username/DeepDefense)
- 🌐 **Google Sites Showcase:** [https://sites.google.com/view/your-project](https://sites.google.com/view/your-project)

> ⚠️ *Replace the above placeholder links with your actual GitHub and Google Sites URLs.*

---

## 📚 References

Complete references are available in `Overleaf_Latex/references.bib`, including:

- IEEE research papers on voice phishing and fraud detection
- Financial fraud detection literature
- NLP and phishing detection studies
- Machine learning and cybersecurity research

---

## ⚖️ Academic Integrity Notice

This project was developed for academic and research purposes under the **AF3008 Business Research & Data Mining** course at **FAST NUCES, Islamabad**.

All diagrams, experiments, implementations, and documentation are original work prepared for educational research and project showcase purposes.

---

## 👩‍💻 Author

**Muskan Ahmed Shaikh**  
BS Financial Technology (BSFT) — 6th Semester  
FAST National University of Computer and Emerging Sciences  
Islamabad, Pakistan