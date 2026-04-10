# 🫁 Tuberculosis Diagnostic Pipeline & Analytics Dashboard 

![Status: Work in Progress](https://img.shields.io/badge/Status-Work%20in%20Progress-orange)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)

An end-to-end, AI-powered diagnostic triage tool designed to detect Tuberculosis (TB) from Chest X-Rays (CXRs) with zero false negatives. 

**🚧 Project Status: Active Development**
*The core Machine Learning architecture and benchmarking phase is complete. The project is currently transitioning from a Jupyter Notebook research environment into a deployable full-stack Radiology Analytics Dashboard.*

---

## 📖 About The Project

Tuberculosis remains a critical global health challenge. Manual screening of chest X-rays is time-consuming and prone to inter-observer variability. This project aims to automate the triage process by deploying highly accurate deep learning models capable of identifying pulmonary anomalies. 

The ultimate goal of this repository is to build a **Full-Stack Radiology Dashboard** where medical professionals can batch-upload CXRs, view AI-generated predictions, analyze visual attention heatmaps, and seamlessly manage patient triage queues.

### 🧠 Phase 1: Machine Learning Core (Completed)
The algorithmic foundation has been established and rigorously tested. Four distinct architectures were benchmarked against a standard CXR dataset:
1. **Standard Baseline CNN:** Traditional hierarchical feature extraction.
2. **GAN Discriminator:** Repurposed adversarial network for hyper-sensitive texture and anomaly classification.
3. **Hybrid CNN-XGBoost:** Utilizes a CNN backbone for spatial feature extraction, fed into an eXtreme Gradient Boosting ensemble for robust, non-linear classification.
4. **Attention UW-Net:** Employs Dual-Attention (Spatial & Channel) to mathematically suppress anatomical background noise (ribs, clavicles) and focus strictly on pulmonary opacities.

**🏆 Key Result:** Both the **Hybrid CNN-XGBoost** and **Attention UW-Net** achieved a perfect 1.0 F1-Score on the test cohort, successfully eliminating False Negatives—a critical requirement for safe clinical triage.

---

## 🚀 Features (Planned & In Development)

As the project evolves into a web application, the following features are actively being built:
- [ ] **Secure Physician Portal:** Authentication and role-based access for medical staff.
- [ ] **Batch Processing API:** An inference engine capable of scoring multiple X-rays simultaneously.
- [ ] **Smart Triage Queue:** An interactive dashboard that automatically pushes high-risk (TB Positive) patients to the top of the review list.
- [ ] **Explainable AI (XAI) Overlays:** Visual integration of the UW-Net's spatial attention maps, providing doctors with heatmaps of suspected lesions.
- [ ] **Human-in-the-Loop Feedback:** UI controls allowing doctors to confirm or override AI predictions, saving final verdicts to the database.

---

## 🛠️ Tech Stack

**Current (Machine Learning / Research):**
* Python 3
* TensorFlow / Keras
* XGBoost
* Scikit-Learn
* Pandas & NumPy

**Planned (Full-Stack Architecture):**
* **Frontend:** React.js / Next.js, Tailwind CSS
* **Backend Inference / API:** FastAPI or Node.js (Express)
* **Database:** PostgreSQL (for patient metadata and triage tracking)

---

## 📂 Repository Structure

```text
├── ML_Research/
│   ├── TUBERCULOSIS.ipynb       # Core modeling, training, and evaluation notebook
│   └── (Planned: Saved model weights .h5 / .pkl)
├── Backend/                     # (Under Construction: API and Inference Scripts)
├── Frontend/                    # (Under Construction: React Dashboard UI)
└── README.md
##🗺️ Roadmap
[x] Data Preprocessing Pipeline (Min-Max Scaling, Augmentation)

[x] Model Architecture Design & Benchmarking

[x] Performance Evaluation & Metric Extraction (Classification Reports, Confusion Matrices)

[ ] Export optimized model weights (e.g., model.save())

[ ] Develop Python Inference Script (predict.py)

[ ] Build Backend REST API

[ ] Design and Integrate Frontend Dashboard

[ ] Connect Database for CRUD operations

🤝 Contributing
As this project is in active development, suggestions, optimizations, and pull requests regarding both the machine learning architecture and the upcoming web implementation are highly welcome!
