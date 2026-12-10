# ai-compliance-auditor
# 🛡️ Enterprise AI Compliance Auditor

[![Live App](https://shields.io)](https://streamlit.app)
[![Python](https://shields.io)](https://python.org)
[![SQLite](https://shields.io)](https://sqlite.org)

An enterprise-grade contract auditing and risk intelligence web application built with **Python** and **Streamlit**. Designed to eliminate legal hallucinations, the engine extracts **100% verbatim, grounded risk clauses** from corporate agreements and PDF contracts in real time.

🔗 **Live Deployment:** [ai-compliance-auditor-live.streamlit.app]([https://streamlit.app](https://ai-compliance-auditor-live.streamlit.app
)

---

## ✨ Key Features

- **🔐 Secure Role-Based Authentication:** Built-in user registration and login system backed by SQLite and **SHA-256 cryptographic password hashing**.
- **📄 Dual Ingestion Matrix:** Supports both multi-page **PDF document parsing** (`pdfplumber`) and direct **raw contract text** analysis.
- **🎯 100% Grounded Clause Extraction (Zero Hallucination):** Automatically scans and isolates critical legal clauses verbatim:
  - **Liability Cap Analysis:** Detects restrictive data breach caps and indemnity limits.
  - **SLA & Penalty Risk:** Flags uptime downtime penalties and liquidated damage triggers.
  - **Legal & Jurisdiction:** Identifies binding foreign arbitration and governing law clauses.
- **🚨 Executive CEO Warning Report:** Computes a dynamic **Contract Risk Index (0–100)** with actionable sign-off recommendations.

---

## 🛠️ Tech Stack

- **Frontend & UI:** Streamlit, Custom CSS3 (`style.css`)
- **Backend & Parsing:** Python, `pdfplumber`, Regular Expressions (`re`)
- **Database & Security:** SQLite3, `hashlib` (SHA-256)
- **Cloud Hosting:** Streamlit Community Cloud (24/7 CI/CD via GitHub)

---

## 🚀 Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd ai-compliance-auditor
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch the application:**
   ```bash
   streamlit run auditor.py
   ```

---

## 📂 Project Structure

```text
ai-compliance-auditor/
├── auditor.py          # Main Streamlit application, auth & risk extraction engine
├── style.css           # Lightweight dark-mode enterprise UI styling
├── requirements.txt    # Python dependencies (streamlit, pdfplumber)
└── README.md           # Project documentation
```
