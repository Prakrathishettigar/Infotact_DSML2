# 📄 LexiScan Auto: Intelligent Document Parsing (NER)

A deep learning project that automates the extraction of **legal entities** (Effective Dates, Party Names, Jurisdiction) from unstructured PDF contracts using **Named Entity Recognition (NER)** and **OCR**.

---

## 🚀 Project Overview

**LexiScan Auto** is designed for high-volume legal environments. It transforms raw, scanned PDF documents into structured JSON data using a hybrid approach of **Custom Deep Learning Models** and **Rule-Based Heuristics**, all packaged in a deployable **Docker container**.

---

## 🧠 Key Features

* 📷 **Robust OCR Pipeline**
  * Integrated **Tesseract OCR** and `pdfplumber` to process both digital and scanned PDFs.
  * Includes a **Text Quality Check** score to evaluate extraction accuracy.

* 🧠 **Custom NER Modeling**
  * Training a custom **Spacy NER model** tailored to legal vocabulary.
  * Optimized for contextual understanding of complex contract clauses.

* 📋 **Rule-Based Layer**
  * Implementation of heuristic and constraint-based rules for maximum precision.
  * Standardizes outputs (e.g., ISO 8601 dates) and handles edge cases.

* 🐳 **Containerized Service**
  * Fully **Dockerized** application for environment consistency.
  * Flask API accepting PDF uploads and returning structured JSON.

---

## 🧰 Tech Stack

| Component    | Technology                                       |
| ------------ | ------------------------------------------------ |
| Language     | Python 3.x                                       |
| NLP Framework| Spacy (Deep Learning NER)                        |
| OCR Engine   | Tesseract OCR, pdfplumber                        |
| API Framework| Flask                                            |
| Deployment   | Docker                                           |

---

## 📂 Project Structure

```
Week-1/          # OCR Pipeline & Text Quality Check
Week-2/          # Custom NER Model Training
Week-3/          # Rule-Based Cleaning & Validation
Week-4/          # Flask API & Dockerfile
README.md        # This file
```

---

## ⚙️ How to Run

### 🐳 Using Docker (Recommended)
```bash
docker build -t lexiscan-auto .
docker run -p 5000:5000 lexiscan-auto
```
Access the UI at `http://localhost:5000/form`.

### 🐍 Manual Setup
1. Install Tesseract OCR on your system.
2. `pip install -r Week-4/requirements.txt`
3. `python Week-4/app.py`

---

## 📈 Model Performance

* **Model Type:** Custom Spacy NER (Transitioning to Bi-LSTM/BERT patterns).
* **Critical Entities:** Optimized for **Date** and **Money** extraction.
* **Validation:** Post-processing rules ensure logical consistency (e.g., Termination > Effective Date).

---

## 📊 Visualizations

* Text Quality Score metrics.
* Entity extraction results displayed via the Flask web interface.

---

## 🧪 Sample Predictions

```json
{
  "effective_date": "2023-12-10",
  "parties": ["SANTA CRUZ COUNTY COMMISSION", "ABC Finance Ltd"],
  "amount": "5,00,000",
  "currency": "INR",
  "jurisdiction": "Chennai"
}
```

---

## 💡 Future Enhancements

* Fine-tune a Transformer-based model (RoBERTa-Legal).
* Implement multi-page batch processing.
* Add hierarchical entity support (e.g., Clause classification).

---

## 📜 License
This project is available under the **MIT License**.
