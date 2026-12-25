# 📄 Financial Document Intelligence Assistant

> Upload invoices and receipts, extract the key fields with OCR and rules, and flag duplicates, unusual amounts and policy violations.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python">
  <img src="https://img.shields.io/badge/FastAPI-0.111-green?logo=fastapi">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react">
  <img src="https://img.shields.io/badge/Vite-Build-purple?logo=vite">
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker">
  <img src="https://img.shields.io/badge/License-MIT-yellow">
</p>

---

## 📌 Overview

Financial Document Intelligence Assistant is a full-stack web application that automates financial document processing.

The application reads the text of an invoice or receipt (Tesseract OCR for images and PDFs), pulls out vendor, invoice number, amount, date and category with regular expressions, stores the record, and runs three checks over all transactions:

- **Duplicates:** same vendor and amount within 7 days
- **Statistical outliers:** an Isolation Forest (scikit-learn) over the amounts, once there are at least 5 records
- **Policy violations:** a spending limit for each category

Every flagged transaction comes with a reason in plain words. The results are shown on a dashboard.

This project demonstrates backend API development, OCR integration, anomaly detection, database management, and frontend dashboard development.

---

# ✨ Features

- 📄 Upload financial documents (PDF, PNG, JPG, BMP, TIFF, TXT, CSV)
- 🔍 OCR-based text extraction
- 🧾 Rule-based extraction of vendor, invoice number, amount, date and category
- 🚩 Duplicate invoice detection
- 📈 Outlier transaction detection
- 📊 Interactive analytics dashboard
- 📉 Spend by category visualization
- 📋 Transaction history table
- 🐳 Docker support
- ⚡ FastAPI REST APIs
- 🎨 Responsive React UI

---

# 🛠 Tech Stack

## Frontend

- React
- Vite
- JavaScript
- CSS

## Backend

- FastAPI
- SQLAlchemy
- Pydantic
- Uvicorn

## OCR & Processing

- Tesseract OCR
- Pillow
- pdf2image
- Pandas

## Database

- SQLite

## DevOps

- Docker
- Docker Compose

---

# 📂 Project Structure

```text
Financial-Document-Intelligence-Assistant/
│
├── backend/
│   ├── app/
│   │   ├── anomaly_detection.py
│   │   ├── database.py
│   │   ├── main.py
│   │   ├── models.py
│   │   └── ocr_extract.py
│   │
│   ├── sample_data/
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   ├── package.json
│   ├── vite.config.js
│   └── Dockerfile
│
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

# 🚀 Getting Started

```bash
git clone https://github.com/khushiYadav-01/Financial-Document-Intelligence-Assistant.git
cd Financial-Document-Intelligence-Assistant
```

## Option A: Docker

Tesseract and Poppler are installed inside the backend image.

```bash
docker compose up --build
```

Dashboard: http://localhost:3000 · API docs: http://localhost:8000/docs

## Option B: Run it locally

You need Python 3.11 or 3.12, Node.js, and two system tools. Without them, `.txt` and `.csv` uploads still work, but images and PDFs fail.

| OS | Install Tesseract and Poppler |
| --- | --- |
| Windows | `winget install UB-Mannheim.TesseractOCR` and `winget install oschwartz10612.Poppler` |
| macOS | `brew install tesseract poppler` |
| Ubuntu | `sudo apt install tesseract-ocr poppler-utils` |

Both must be on your `PATH`: check with `tesseract --version` and `pdftoppm -v`.

**Backend** (http://127.0.0.1:8000, API docs at `/docs`):

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Frontend** (http://localhost:5173), in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

---

# 📊 Dashboard

The application provides:

- Total Documents
- Total Value Processed
- Flagged Transactions
- Value at Risk
- Spend by Category
- Anomaly Breakdown
- Transactions Table

---

# 📄 Supported Document Types

- PDF
- PNG
- JPG / JPEG
- TXT

---

# 🔍 OCR Workflow

```
Financial Document
        │
        ▼
OCR Extraction
        │
        ▼
Structured Data
        │
        ▼
Database Storage
        │
        ▼
Anomaly Detection
        │
        ▼
Dashboard Visualization
```

---

# 📸 Screenshots

## Dashboard



<img width="821" height="435" alt="image" src="https://github.com/user-attachments/assets/61a69858-4137-4408-89bc-32c957fe39bb" />






## Analytics



<img width="820" height="415" alt="image" src="https://github.com/user-attachments/assets/35a89a00-8229-4eb7-8006-5eb3f7529ea5" />


---

# 📈 Future Improvements

- AI-powered invoice classification
- Vendor prediction
- Export reports to PDF
- Authentication & Authorization
- Cloud database support
- Email notifications
- Multi-user support
- Machine Learning fraud detection

---

# 🧪 Sample Data

Sample financial documents are available in

```
backend/sample_data/generated
```

Upload all eight to try the application: three of them get flagged (a duplicate, a statistical outlier and policy limit breaches).

---

# 📦 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |
| POST | `/api/upload` | Upload a document and run the checks |
| GET | `/api/transactions` | List transactions (`?flagged_only=true` for flagged ones) |
| GET | `/api/transactions/{id}` | One transaction |
| DELETE | `/api/transactions/{id}` | Delete a transaction and rerun the checks |
| GET | `/api/summary` | Dashboard totals |

---

# 💡 Skills Demonstrated

- FastAPI
- React
- REST APIs
- OCR
- SQLAlchemy
- Docker
- SQLite
- Data Processing
- Data Visualization
- Full Stack Development

---

# 👩‍💻 Author

**Khushi Yadav**

AI & Machine Learning Enthusiast • Full Stack Developer

GitHub:
https://github.com/khushiYadav-01

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!

---
