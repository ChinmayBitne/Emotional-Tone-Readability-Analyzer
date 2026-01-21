# 🧠 Emotional Tone & Readability Analyzer  
**Does linguistic complexity obscure emotional clarity?**

![Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![Backend](https://img.shields.io/badge/Backend-FastAPI-teal)
![Model](https://img.shields.io/badge/Model-RoBERTa-purple)

---

## 🚀 Overview

Modern sentiment analysis often struggles when emotion is expressed indirectly or embedded in complex language.  
This project investigates the relationship between **linguistic complexity (readability)** and **emotional clarity**.

The system combines:
- **Multi-label emotion detection** using a fine-tuned **RoBERTa** model
- **Readability metrics** (Flesch Reading Ease and Flesch-Kincaid Grade Level)
- A dynamically computed **Emotional Clarity Score**

All components are exposed through a **FastAPI** backend and visualized via a modern frontend built with **Tailwind CSS**.

---

## ✨ Key Features

### 🔍 Multi-Label Emotion Detection
- Fine-tuned `roberta-base` on the **GoEmotions** dataset
- Supports **27 distinct emotions**
- Uses `BCEWithLogitsLoss` to allow overlapping emotional states
- Achieves **~96% Micro-F1** on validation data

### 📖 Readability Analysis
- Flesch Reading Ease
- Flesch-Kincaid Grade Level
- Computed in real time alongside emotion inference

### 🧠 Emotional Clarity Score
- Measures confidence concentration across predicted emotions
- Penalizes syntactic and lexical complexity
- Estimates how easily an emotion can be interpreted by a reader

### ⚙️ Architecture

| Layer | Technology |
|------|-----------|
| Model | RoBERTa (Transformers, PyTorch) |
| API | FastAPI |
| Frontend | Tailwind CSS + Vanilla JavaScript |
| Inference | GPU-aware with CPU fallback |

### 🧪 Simulation Mode
- Frontend includes a fallback simulation mode if the ML backend is unavailable

---

## 🧬 Methodology

### Hypothesis
> Increased linguistic complexity reduces emotional clarity.

### Pipeline
1. Text input
2. Emotion inference using a multi-label RoBERTa classifier
3. Readability computation using sentence length and syllable density
4. Emotional clarity scoring based on confidence entropy and syntactic density

---

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Git

---

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/ChinmayBitne/emotional-tone-analyzer.git
cd emotional-tone-analyzer
```

---

### 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

---

### 3️⃣ Model Setup
> ⚠️ The fine-tuned model files are not included due to size constraints.

- Option A: Train Locally

    Run the training notebook:
    ```bash
    notebooks/training.ipynb
    ```

    This will:

    - Download the GoEmotions dataset

    - Fine-tune the model

    - Save model artifacts to roberta-goemotions-final/

- Option B: Use Pre-trained Files

    Place the following files inside roberta-goemotions-final/:
    ```bash
    config.json
    pytorch_model.bin
    vocab.json
    merges.txt
    labels.json
    ```

---

### 4️⃣ Run the Application
```bash
uvicorn app:app --reload
```
📍 Application available at: 
http://127.0.0.1:8000

---

### 📁 Project Structure


```text
emotional-tone-analyzer/
├── notebooks/
│   └── training.ipynb        # Model training and evaluation 
│
├── static/
│   └── index.html            # Frontend UI (Tailwind CSS + JavaScript)
│
├── roberta-goemotions-final/ # Fine-tuned RoBERTa model artifacts
│   ├── config.json
│   ├── pytorch_model.bin
│   ├── vocab.json
│   ├── merges.txt
│   └── labels.json
│
├── app.py                    # FastAPI backend application
├── requirements.txt          # Python dependencies
└── README.md                 # Project documentation
```

---

## 🧪 Usage Examples

### Example 1

**Input**
> The complexity of the situation renders the outcome somewhat ambiguous and difficult to discern.

**Output**
- **Emotions:** Confusion (60%), Curiosity (50%)
- **Readability:** Flesch Score — 35 (*Difficult*)
- **Interpretation:** *Emotional intent requires effort to decode*

---

### Example 2

**Input**
> I am so proud of you! This is amazing!

**Output**
- **Emotions:** Joy (92%), Admiration (85%)
- **Readability:** Flesch Score — 90 (*Very Easy*)
- **Interpretation:** *Emotion is immediately clear*

---

## 🔮 Future Improvements

- Real-time emotion analysis via **WebSockets**
- **Dockerized** deployment for easier scalability
- Benchmarking **DistilBERT** and **BERT-Large**
- Visualization of **emotion–readability correlations**
- **Multilingual** emotion detection support

---

## 🙌 Acknowledgements

- **Google Research** — GoEmotions Dataset  
- **Hugging Face** — Transformers  
- **FastAPI Community**
