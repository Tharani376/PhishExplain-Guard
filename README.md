# 🛡️ PHISHEXPLAIN GUARD
### An Intelligent, Adaptive & Explainable AI-Based Phishing Detection System

<p align="center">
  <img src="https://img.shields.io/badge/Project-Final%20Year-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-Cybersecurity-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AI-Machine%20Learning-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" />
</p>

## 🌐 About The Project

**PhishExplain Guard** is an AI-powered cybersecurity application designed to detect potentially malicious and phishing websites through intelligent URL analysis and Machine Learning.

The system analyzes suspicious URL patterns, identifies potential phishing indicators, predicts risk levels, and provides understandable explanations to help users make safer online decisions.

Unlike basic URL checking tools, PhishExplain Guard aims to combine **Machine Learning, Explainable AI, Threat Intelligence, and Automated Security Analysis** into one integrated platform.

## 🎯 Project Objectives

- 🔍 Detect potentially malicious and phishing URLs.
- 🤖 Predict phishing risk using Machine Learning.
- 🧠 Explain why a URL is classified as suspicious.
- 📊 Visualize cybersecurity threats through an interactive dashboard.
- 📧 Analyze suspicious email and message content.
- 📄 Extract and analyze URLs from uploaded documents.
- 🚨 Generate alerts for high-risk findings.
- 🛡️ Provide actionable cybersecurity recommendations.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔎 Smart URL Scanner | Analyze URLs and detect suspicious patterns |
| 🤖 AI Prediction Engine | Estimate phishing risk using ML models |
| 🧠 Explainable AI | Understand the factors influencing predictions |
| 📊 Security Dashboard | Visualize scans, risk levels and threat trends |
| 📧 Email Analyzer | Screen suspicious email content |
| 📱 SMS Scam Detector | Identify suspicious message patterns |
| 📄 Document Analyzer | Extract and analyze URLs from PDF and TXT files |
| 📦 Batch URL Scanner | Analyze multiple URLs using CSV uploads |
| 🚨 Alert Center | Track high-risk security findings |
| 📈 Analytics & Reports | Generate visual analytics and downloadable reports |
| 🔐 Admin & Audit | Manage users, permissions and activity logs |
| 📚 Scan History | Review and compare previous scan results |

## 🧠 AI & Machine Learning

The proposed detection engine uses URL-based features such as:

- URL length and domain length
- Number of subdomains
- Suspicious keywords
- Special character patterns
- IP address usage
- HTTPS indicator
- Domain structure
- URL shortening indicators

**Machine Learning Algorithms:**
- Random Forest
- Gradient Boosting

**Explainable AI:**
- SHAP (when compatible)
- Feature contribution analysis as a fallback

The system aims to make predictions understandable by displaying the indicators contributing to the estimated risk.

> ⚠️ Model performance must be evaluated using the actual training and testing dataset. Synthetic demonstration results are not real-world accuracy.

## ⚙️ Technology Stack

### Frontend
- React.js
- TypeScript
- Vite
- Tailwind CSS
- Recharts
- Lucide React

### Backend
- Python
- FastAPI
- REST APIs

### AI / ML
- Scikit-learn
- Pandas
- NumPy
- SHAP

### Database
- SQLite
- PostgreSQL-ready architecture

### Security & Analysis
- URL feature extraction
- Phishing pattern analysis
- Document text extraction
- Secure authentication
- Role-based access control

## 🏗️ System Architecture

```text
             USER
               |
               v
       PHISHEXPLAIN GUARD
               |
       +-------+--------+
       |                |
       v                v
   URL Scanner     Email / SMS
       |             Analyzer
       v                |
  Feature Extraction   |
       |                |
       +-------+--------+
               |
               v
       AI / ML ENGINE
               |
               v
       RISK PREDICTION
               |
               v
       EXPLAINABLE AI
               |
       +-------+--------+
       |       |        |
       v       v        v
     Alerts  Reports  Recommendations
               |
               v
           DATABASE
```

## 🔄 Application Workflow

1. 👤 User enters a URL or uploads supported content.
2. 🔍 The system validates and extracts relevant features.
3. 🤖 The ML engine estimates phishing risk.
4. 🧠 Explainable AI identifies contributing indicators.
5. 📊 Results are displayed through an interactive dashboard.
6. 🚨 High-risk findings can generate alerts.
7. 🛡️ The system provides safety recommendations.
8. 📄 Users can review history and export reports.

## 🖥️ Application Screenshots

Add your actual project screenshots here after implementation.

| Module | Screenshot |
|---|---|
| Executive Dashboard | Add dashboard screenshot |
| Smart URL Scanner | Add scanner screenshot |
| AI Prediction | Add prediction screenshot |
| Explainable AI | Add XAI screenshot |
| Threat Analytics | Add analytics screenshot |

## 🚀 Installation & Setup

### Prerequisites

- Python 3.10 or above
- Node.js and npm
- Git

### Step 1: Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/PhishExplain-Guard.git
```

### Step 2: Open Project Folder

```bash
cd PhishExplain-Guard
```

### Step 3: Install Dependencies

Run the setup script:

```bash
setup.bat
```

### Step 4: Start Application

```bash
run.bat
```

### Step 5: Open Application

Frontend:
http://localhost:5173

Backend:
http://127.0.0.1:8000

API Documentation:
http://127.0.0.1:8000/docs

> Follow the actual folder structure and setup instructions supplied with the project.

## 📁 Project Structure

```text
PhishExplain-Guard/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── services/
│   │   └── assets/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── services/
│   │   ├── ml/
│   │   ├── database/
│   │   └── main.py
│   ├── datasets/
│   ├── uploads/
│   └── requirements.txt
│
├── docs/
├── tests/
├── setup.bat
├── run.bat
├── .env.example
├── .gitignore
└── README.md
```

*Folder structure is illustrative; update it to match the delivered source code.*

## 🔮 Future Enhancements

- 🌍 Browser extension for phishing warnings.
- 📷 QR-code phishing detection.
- 📩 Advanced email phishing analysis.
- 🌐 Multilingual security recommendations.
- 🔄 Authorized threat-intelligence feed integration.
- 📱 Mobile-friendly security application.
- 🧠 Continuous model evaluation and improvement.
- 🔐 Advanced threat investigation capabilities.

## 🔒 Security & Responsible Use

PhishExplain Guard is designed as a defensive cybersecurity decision-support application.

- Automated predictions are indicators, not proof of malicious activity.
- A low-risk prediction does not guarantee a website is safe.
- Suspicious websites and uploaded files must not be executed.
- Users should verify important security decisions through trusted sources.
- User data should be handled securely and responsibly.

## 🎓 Academic Information

**Project Name:** PhishExplain Guard

**Department:** Information Technology

**Project Domain:** Cybersecurity | Artificial Intelligence | Machine Learning

**Project Type:** Third Year Engineering Project

## 👩‍💻 Developed By

**Tharani T.**

B.Tech – Information Technology

## ⭐ Support

If you find this project interesting, consider giving this repository a ⭐ on GitHub!

---

<p align="center">
  <b>🛡️ PHISHEXPLAIN GUARD</b><br/>
  Making the Digital World Safer Through Explainable AI.
</p>
