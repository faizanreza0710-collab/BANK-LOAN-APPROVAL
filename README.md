# 🏦 Zenith | Bank Loan Approval System

A production-grade AI-powered loan underwriting engine built with Python, Flask, and a Random Forest Hybrid ML model.

---

## 🚀 Live Demo

> Run locally on `http://127.0.0.1:5000`

---

## 🧠 How It Works

The system uses a **4-Stage Decision Pipeline**:

| Stage | Name | Description |
|-------|------|-------------|
| 🛡️ Stage 1 | Knockout Rules | Instantly rejects applications below institutional minimums |
| 🧠 Stage 2 | Feature Engineering | Translates raw inputs into financial ratio vectors |
| 🤖 Stage 3 | Random Forest AI | Hybrid ML model makes the core approval decision |
| 💬 Stage 4 | Intelligent Messaging | Explains exactly why the decision was made |

---

## 📊 Input Parameters

| Field | Description |
|-------|-------------|
| CIBIL Score | Credit score between 300–900 |
| Annual Income | Applicant's yearly income (₹) |
| Loan Amount | Requested loan amount (₹) |
| Total Assets | Declared collateral/assets (₹) |
| Loan Term | Repayment period in years |

---

## ⚙️ Tech Stack

- **Backend:** Python, Flask
- **ML Model:** Scikit-learn Random Forest (Hybrid Engine)
- **Frontend:** HTML5, CSS3, JavaScript, Chart.js
- **Data Processing:** Pandas, NumPy
- **Model Persistence:** Joblib

---

## 📁 Project Structure

```
BANK-LOAN-APPROVAL/
│
├── app.py                  # Flask backend + prediction API
├── train.py                # Model training script
├── requirements.txt        # Python dependencies
│
├── models/
│   ├── hybrid_loan_model.pkl   # Trained Random Forest model
│   └── hybrid_columns.pkl      # Feature columns
│
├── data/                   # Training dataset
│
└── templates/
    └── index.html          # Frontend UI
```

---

## 🛠️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/faizanreza0710-collab/BANK-LOAN-APPROVAL.git
cd BANK-LOAN-APPROVAL
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the application
```bash
python app.py
```

### 4. Open in browser
```
http://127.0.0.1:5000
```

---

## 🔍 Sample Test Case

| Field | Value |
|-------|-------|
| CIBIL Score | 750 |
| Annual Income | ₹12,00,000 |
| Total Assets | ₹40,00,000 |
| Loan Amount | ₹5,00,000 |
| Term | 5 Years |
| **Result** | ✅ **APPROVED** |

---

## 👨‍💻 Developer

**Faizan Reza**  
GitHub: [@faizanreza0710-collab](https://github.com/faizanreza0710-collab)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
