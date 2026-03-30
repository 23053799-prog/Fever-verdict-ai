# FEVER Verdict — AI Claim Verification System

A full-stack AI system for real-time fact verification using deep learning, retrieval-augmented reasoning, and explainable AI.

---

## Overview

FEVER Verdict is an end-to-end claim verification system that classifies statements into:

*  **SUPPORTS**
*  **REFUTES**
*  **NOT ENOUGH INFO**

It combines **BM25-based document retrieval** with a **Hierarchical Cross-Attention BERT model (HCAP-BC)** to reason over multiple evidence sources and generate accurate, explainable predictions.

---

## Key Features

*  Deep Learning-based claim verification (HCAP-BERT)
*  Retrieval over **5.4M Wikipedia pages**
*  FastAPI backend for real-time inference
*  Next.js frontend with ChatGPT-style UI
*  Confidence scores + evidence highlighting
*  Dark/Light mode with smooth animations
*  Explainable AI (evidence-based reasoning)

---

##  Model Details

* **Dataset:** FEVER (185K claims)
* **Architecture:** Hierarchical Cross-Attention BERT (HCAP-BC)
* **Validation Accuracy:** **86.4%**
* **Techniques Used:**

  * Multi-head attention
  * Curriculum learning
  * Noise-robust training
  * Multi-evidence reasoning

---

##  Tech Stack

### Frontend

* Next.js
* Tailwind CSS
* TypeScript

### Backend

* FastAPI
* Python
* BM25 (rank_bm25)

### Machine Learning

* PyTorch
* Transformers (BERT)

---

##  Project Structure

```
fever-verdict-ai/
│
├── frontend/        # Next.js frontend
│   ├── layout.tsx
│   ├── page.tsx
├── backend/         # FastAPI + ML pipeline
│   ├── model.py
│   ├── retrieval.py
│   ├── main.py
│   
│
├── .gitignore
└── README.md
```
## 🎥 Live Demo

Watch how the system verifies claims in real-time:

![FEVER Demo](docs/demo.gif)
---

##  Setup Instructions


---

###  Run Frontend

```
cd frontend
npm install
npm run dev
```

---

###  Run Backend

```
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

---

##  API Example

### Request

```
POST /predict
```

```json
{
  "claim": "The capital of the country where Elon Musk was born is Pretoria."
}
```

---

### Response

```json
{
  "verdict": "SUPPORTS",
  "confidence": 0.864,
  "evidence": [
    "Pretoria is the administrative capital of South Africa.",
    "Elon Musk was born in South Africa."
  ]
}
```

---

##  Important Note

Due to size limitations, the following are not included in this repository:

*  Trained model weights (`.pt`)
*  Wikipedia dataset (5.4M pages)

 You can download them here: https://drive.google.com/drive/folders/1Kvt-TNTranlDnO5i3T6m7_WWtrAicvXX?usp=sharing


---

##  Future Improvements

*  Replace BM25 with Dense Retrieval (DPR / FAISS)
*  Optimize inference latency
*  Deploy full system (Vercel + Render)
*  Add claim history tracking
*  Improve multi-hop reasoning

---

##  Author

**AAKASH SHAH**
B.Tech Computer Science & Engineering

---

##  Acknowledgements

* FEVER Dataset (Fact Extraction and VERification)
* HuggingFace Transformers
* Open-source ML community
