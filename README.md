# 🛡️ VeriFlow AI — Intelligent KYC / AML Document Verification Agent

<p align="center">
 <img src="https://img.shields.io/badge/AI-Powered-6366F1?style=for-the-badge&logo=google-gemini&logoColor=white" />
 <img src="https://img.shields.io/badge/Domain-FinTech-0EA5E9?style=for-the-badge" />
 <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
 <img src="https://img.shields.io/badge/Status-Prototype-22C55E?style=for-the-badge" />
</p>

<p align="center">
 <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6366F1&center=true&vCenter=true&width=750&lines=Intelligent+KYC+Verification;AI-Powered+Document+Intelligence;AML+%26+Sanctions+Screening;Human-in-the-Loop+Compliance" />
</p>

<p align="center">
 An AI-powered document verification and compliance workflow designed to automate Know Your Customer (KYC) and Anti-Money Laundering (AML) checks through intelligent document processing, risk assessment, and human review.
</p>

---

## 🚀 Project Overview

**VeriFlow AI** is an intelligent KYC/AML document verification agent designed to streamline customer onboarding and compliance verification.

Traditional KYC processes often involve manual document inspection, identity validation, address verification, and sanctions screening. These processes can be time-consuming and prone to human errors.

VeriFlow AI introduces a multi-step verification workflow that combines Gemini Vision OCR, field-level cross-validation, fuzzy matching, AML watchlist screening, risk scoring, and human-in-the-loop decision-making.

The system analyzes applicant information and uploaded identity documents, identifies inconsistencies, evaluates potential compliance risks, and routes cases for automatic approval, rejection, or manual review.

## ✨ Key Features

- 🤖 **AI-Powered Document Intelligence** – Uses Gemini Vision API to extract structured information from uploaded identity documents.
- 🪪 **Government ID Verification** – Processes passports, national IDs, and driving licenses.
- 🏠 **Proof of Address Validation** – Extracts and validates information from utility bills and bank statements.
- 🔍 **Cross-Document Validation** – Compares applicant details against extracted document information.
- 📅 **Document Expiry & Recency Checks** – Identifies expired identification documents and outdated proof of address.
- 🛡️ **AML & PEP Screening** – Performs fuzzy name matching against the project's simulated sanctions and PEP watchlist.
- 📊 **Risk Scoring Engine** – Evaluates verification results and generates a composite risk score.
- 👨‍💼 **Human-in-the-Loop (HITL)** – Escalates suspicious or uncertain cases for compliance officer review.
- 📋 **Audit Trail** – Maintains chronological records of agent actions and human decisions.
- 📈 **Compliance Dashboard** – Displays verification statistics, case history, and risk information.
- 📥 **Data Export** – Supports CSV exports for case history and JSON exports for individual cases.

## 🧠 Multi-Step AI Agent Architecture

VeriFlow AI follows a five-step verification pipeline.

| Step | Component                 | Responsibility                                                  |
| ---- | ------------------------- | --------------------------------------------------------------- |
| 01   | Document Quality Analysis | Evaluates image quality, blur, glare, and possible tampering    |
| 02   | Vision OCR Extraction     | Extracts structured information using Gemini Vision             |
| 03   | Cross-Validation Engine   | Compares names, DOB, ID numbers, addresses, expiry, and recency |
| 04   | AML / PEP Screening       | Performs fuzzy matching against the simulated watchlist         |
| 05   | Risk Assessment & Routing | Calculates risk and determines the next workflow action         |

### 🔄 Workflow

```mermaid
flowchart TD
    A[Applicant Information] --> B[Upload Government ID]
    B --> C[Upload Proof of Address]
    C --> D[Document Quality Analysis]
    D --> E[Gemini Vision OCR]
    E --> F[Cross-Document Validation]
    F --> G[AML / PEP Screening]
    G --> H[Risk Scoring Engine]
    H --> I{Risk Assessment}
    I -->|Low Risk| J[Automatic Approval]
    I -->|Medium / Uncertain Risk| K[Human Review Queue]
    I -->|Critical Risk| L[High-Risk Escalation]
    K --> M[Compliance Officer Decision]
    L --> M
    J --> N[Audit Log & Dashboard]
    M --> N
```

## 🧪 Demo Scenarios

The application includes four predefined compliance test scenarios:

| Scenario                 | Description                                    | Expected Workflow |
| ------------------------ | ---------------------------------------------- | ----------------- |
| Clean Onboarding         | Valid identity and recent address proof        | Auto-Approval     |
| Name & Address Mismatch  | Minor identity and address inconsistencies     | Human Review      |
| Expired ID & Low Quality | Expired identification with poor image quality | Human Review      |
| High-Risk AML / PEP Hit  | Potential sanctions or PEP match               | AML Escalation    |

These scenarios help demonstrate different verification outcomes without requiring external test datasets.

## 🛠️ Technology Stack

### Frontend

- HTML5
- CSS3
- JavaScript (ES6+)
- Tailwind CSS
- Responsive UI Design

### AI & Document Intelligence

- Google Gemini Vision API
- Gemini Generative AI
- Structured JSON Extraction
- AI-Generated Compliance Rationale

### Verification & Risk Analysis

- Levenshtein Distance
- Fuzzy String Matching
- Cross-Document Validation
- Rule-Based Risk Assessment
- AML / PEP Watchlist Screening

### Data & Reporting

- JavaScript Data Structures
- JSON
- CSV Export
- Audit Logging

## ⚙️ How It Works

**1. Applicant Registration**

The user enters:

- Full legal name
- Date of birth
- Nationality
- Government ID number
- Residential address

**2. Document Upload**

Upload two types of documents:

- Government-issued identification.
- Proof of residential address.

**3. AI Document Extraction**

Gemini Vision analyzes uploaded document images and extracts structured information, including identity details, expiry dates, document quality, and address information.

**4. Cross-Validation**

The system compares submitted information with extracted document data using similarity calculations and validation rules.

**5. AML Screening**

The system checks applicant names against its simulated watchlist using fuzzy matching and evaluates potential PEP or sanctions matches.

**6. Risk Assessment**

The verification engine evaluates document quality, data inconsistencies, expiry, address recency, and AML screening results.

**7. Final Decision**

Cases are routed into different outcomes:

- Auto-Approved
- Pending Human Review
- Approved by Human
- Resubmission Requested
- Rejected

## 📸 Application Modules

### 1. New Verification

Applicant registration, document uploads, demo scenarios, and live pipeline visualization.

### 2. Human Review Queue

A dedicated workbench for compliance officers to investigate flagged cases and record decisions.

### 3. Dashboard & Audit Log

Verification statistics, searchable case history, status filters, and export functionality.

## 🚀 Getting Started

### Prerequisites

- Modern web browser
- Code editor (VS Code recommended)
- Google Gemini API key for live AI-powered document extraction

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/nameisnarayana7/VeriFlow-AI.git
```

**2. Navigate to the project directory**

```bash
cd VeriFlow-AI
```

**3. Configure Gemini API**

Open the HTML file and locate:

```javascript
const GEMINI_API_KEY = "";
```

Configure your Gemini API key for testing.

**Important:** The current prototype uses a client-side API integration. Do not expose a real API key in a publicly deployed frontend. For production, move API requests to a secure backend.

**4. Run the application**

Open the HTML file in your browser, or use the VS Code Live Server extension.

```text
veriflow_ai_kyc_aml_document_verification_agent.html
```

## 📂 Project Structure

```text
VeriFlow-AI/
│
├── veriflow_ai_kyc_aml_document_verification_agent.html
│
└── README.md
```

The current implementation is a single-file frontend prototype containing the interface, application logic, verification workflow, and Gemini API integration.

## 🔐 Security & Compliance Considerations

- The interface describes an encrypted PII pipeline, but production-grade encryption and secure backend storage must be implemented and independently verified.
- API credentials should be stored securely on a backend.
- Real sanctions and PEP data sources must replace the simulated watchlist.
- AI-generated extraction results should be validated before compliance decisions.
- Human review should remain available for uncertain and high-risk cases.
- Production deployments require appropriate data protection, access control, audit retention, and regulatory review.

**Disclaimer:** VeriFlow AI is a demonstration prototype, not a certified KYC/AML compliance platform. Its sample watchlist and demo scenarios are simulated and must not be used for real-world sanctions decisions.

## 🎯 Project Objectives

- Explore practical applications of Generative AI in financial compliance.
- Automate document information extraction.
- Implement intelligent identity and address validation.
- Understand fuzzy matching and risk-based screening.
- Build a human-in-the-loop AI workflow.
- Demonstrate explainable verification decisions and auditability.

## 🔮 Future Enhancements

- [ ] FastAPI backend integration.
- [ ] Secure user authentication and role-based access control.
- [ ] Real-time sanctions and PEP database integration.
- [ ] Advanced document fraud and tampering detection.
- [ ] Database integration using PostgreSQL or MongoDB.
- [ ] Advanced risk analytics and reporting.
- [ ] Production-grade encryption and secure document storage.
- [ ] Deployment with cloud infrastructure.

## 👨‍💻 Author

**Kondeti Lakshmi Narayana**

Computer Science Graduate | AI/ML Developer | GenAI Enthusiast

<p align="left">
  <a href="https://github.com/nameisnarayana7">
    <img src="https://img.shields.io/badge/GitHub-nameisnarayana7-181717?style=for-the-badge&logo=github" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn" />
  </a>
  <a href="https://nameisnarayana7.github.io/portfolio_CV/">
    <img src="https://img.shields.io/badge/Portfolio-Visit-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
</p>

---

<p align="center">⭐ If you find this project interesting, consider giving it a star!</p>

<p align="center"><strong>Building intelligent AI systems for real-world challenges.</strong></p>
