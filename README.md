# Reqify 🚀 — AI-Powered SRS Analysis Platform

**Reqify** is an advanced AI platform designed to automate the analysis, refinement, and management of Software Requirement Specifications (SRS). It leverages state-of-the-art NLP models to detect quality issues like duplicates and ambiguities, helping software teams build better software, faster.

---

## 🖼️ Project Screenshots & Overview

### 🔐 Secure Authentication
![Login Page](screenshots/login.png)
*Reqify features a secure login system supporting traditional Email/Password as well as Google and GitHub OAuth, powered by Supabase Auth.*

### 📊 Project Dashboard
![Dashboard](screenshots/image%20copy%204.png)
*The centralized dashboard allows users to manage multiple SRS projects, track analysis history, and view high-level statistics at a glance.*

### 🔍 Analysis Overview
![Overview](screenshots/Overviwe.png)
*Get an instant breakdown of your SRS document. Reqify identifies the total number of requirements and flags those requiring immediate attention due to duplicates or ambiguity.*

### 📈 Advanced Analytics
![Analytics](screenshots/Analytics.png)
*Deep-dive into requirement quality with risk heatmaps, composition charts, and classification by type (Functional vs. Non-Functional).*

### ⚖️ Model Comparison
![Comparison](screenshots/comparision.png)
*For researchers and advanced users, Reqify provides a comparison between different AI models (SVM baseline vs. RoBERTa NLI) to evaluate detection accuracy and confidence.*

### 📄 Professional Export
![Export](screenshots/Export%20Reprt.png)
*Generate and download comprehensive DOCX reports or annotated SRS documents with all AI-powered rewrites and resolution details included.*

---

## 📂 Project Structure

```text
Reqify/
├── backend/                # FastAPI Python Backend
│   ├── app/
│   │   ├── models/         # Pydantic & Data Models
│   │   ├── routers/        # API Endpoints (Upload, Process, Rewrite, Export)
│   │   ├── services/       # Core Logic (ML Models, Extraction, Rewriting)
│   │   │   ├── ambiguity_roberta.py  # Proposed NLI-based Model
│   │   │   ├── ambiguity_ml.py       # SVM Baseline Model
│   │   │   ├── duplicates.py         # Semantic Similarity Engine
│   │   │   └── rewrite_engine.py      # LLM Integration (Groq/Llama)
│   │   └── utils/          # Helper Functions
│   └── requirements.txt    # Backend Dependencies
├── frontend/               # React + Vite Frontend
│   ├── src/
│   │   ├── components/     # Reusable UI Components (Framer Motion)
│   │   ├── context/        # Global State (Auth, Project)
│   │   ├── lib/            # Supabase & API Client Logic
│   │   └── pages/          # Dashboard, Analysis, Report Pages
│   └── package.json        # Frontend Dependencies
└── screenshots/            # Documentation Media
```

---

## 🧠 Technical Deep Dive

### 1. Requirement Extraction Pipeline
Reqify doesn't just read text; it understands document structure. Using `python-docx`, the backend:
- Scans paragraphs and tables for requirement identifiers (e.g., `FR-01`, `SR-05`).
- Sanitizes text by removing boilerplate and formatting artifacts.
- Classifies requirements based on keyword patterns into Functional (FR) and Non-Functional (NFR).

### 2. Semantic Duplicate Detection
To catch requirements that are semantically identical but worded differently, Reqify uses:
- **Model**: `sentence-transformers/all-mpnet-base-v2`.
- **Method**: Generates 768-dimensional dense vector embeddings.
- **Algorithm**: Performs a pairwise Cosine Similarity check.
- **Threshold**: Pairs with a similarity score > 0.85 are grouped for resolution.

### 3. Ambiguity Detection (Research Implementation)
Reqify implements a hybrid approach to detect vague language:
- **Baseline Model**: An SVM classifier trained on `all-MiniLM-L6-v2` embeddings combined with linguistic rule-based features.
- **Proposed Model**: A zero-shot NLI (Natural Language Inference) approach using `cross-encoder/nli-deberta-v3-small`. It evaluates requirements against "labels" of ambiguity (e.g., vague, underspecified).
- **Explainability**: The system flags specific "Ambiguity Triggers" (e.g., passive voice, weak modals, vague adjectives like "fast" or "efficient").

### 4. AI-Powered Rewriting Engine
Ambiguous requirements are automatically processed by a rewrite pipeline:
- **Engine**: Groq Cloud API.
- **Model**: `llama-3.3-70b-versatile`.
- **Goal**: Transform requirements into the "The system SHALL [action]" format while ensuring they are atomic, measurable, and preserve the original intent.

---

## 🚀 Installation & Setup

### Prerequisites
*   **Python 3.9+** & **Node.js 18+**
*   **Supabase Account** (Postgres + Auth + Storage)
*   **Groq API Key** (for AI Rewrites)

### 1. Clone & Prepare
```bash
git clone https://github.com/GaneshSKumbhar/SRS_Rewrite.git
cd SRS_Rewrite
```

### 2. Backend Setup
```bash
cd backend
python -m venv venv
# Activate: .\venv\Scripts\activate (Win) or source venv/bin/activate (Linux)
pip install -r requirements.txt
python -m spacy download en_core_web_sm
uvicorn app.main:app --reload
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
npm run dev
```

---

## 🔑 Environment Variables

| Variable | Description |
| :--- | :--- |
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anonymous client key |
| `SUPABASE_SERVICE_KEY` | Supabase service role key (Backend only) |
| `GROQ_API_KEY` | API key for Llama 3.3 rewriting |
| `VITE_API_URL` | Backend URL (Default: `http://localhost:8000`) |

---

## 📄 License
This project is developed for academic and research purposes. Please see individual files for licensing details.


