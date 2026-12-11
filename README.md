
<div align="center">

<img src="frontend/assets/hulex-mark.svg" width="100" alt="HuLex AI Logo" />

# HULEX AI

### Human + Lexical Intelligence

<img src="https://readme-typing-svg.demolab.com?font=Manrope&weight=600&size=23&pause=1000&color=2563EB&center=true&vCenter=true&width=650&lines=Your+thoughts.+Beautifully+expressed.;Intelligent+Writing.+Authentic+Voice.;Powered+by+AI+and+Machine+Learning.;Write+Better.+Think+Clearer." alt="HuLex AI animated introduction" />

<br/>

![Python](https://img.shields.io/badge/Python-3.13-2563EB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-111827?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-2563EB?style=for-the-badge&logo=postgresql&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Powered-DC2626?style=for-the-badge)

![Ollama](https://img.shields.io/badge/Ollama-Local_AI-111827?style=for-the-badge&logo=ollama&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-ML-2563EB?style=for-the-badge&logo=scikitlearn&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-DC2626?style=for-the-badge&logo=javascript&logoColor=white)

<br/>

[![GitHub Stars](https://img.shields.io/github/stars/LithiraLiyanage/HuLex-AI?style=flat-square&color=2563EB)](https://github.com/LithiraLiyanage/HuLex-AI/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/LithiraLiyanage/HuLex-AI?style=flat-square&color=DC2626)](https://github.com/LithiraLiyanage/HuLex-AI/forks)
[![Last Commit](https://img.shields.io/github/last-commit/LithiraLiyanage/HuLex-AI?style=flat-square&color=2563EB)](https://github.com/LithiraLiyanage/HuLex-AI/commits/main)
[![Repository Size](https://img.shields.io/github/repo-size/LithiraLiyanage/HuLex-AI?style=flat-square&color=111827)](https://github.com/LithiraLiyanage/HuLex-AI)
![Status](https://img.shields.io/badge/Status-Active_Development-2563EB?style=flat-square)

<br/>

**An intelligent writing ecosystem designed to refine language, explore writing patterns, and preserve the individuality of human expression.**

[Overview](#-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Installation](#-getting-started) •
[ML Evaluation](#-machine-learning-engine) •
[Roadmap](#-development-roadmap)

</div>

---

## 🌐 Overview

**HuLex AI** stands for **Human + Lexical Intelligence**.

It is an AI-powered writing refinement and text analysis platform that brings together Natural Language Processing, Machine Learning, Large Language Models, and modern web engineering within a unified writing workspace.

Unlike conventional writing tools that focus exclusively on grammar correction, HuLex explores a broader approach to intelligent writing assistance.

The platform is designed to help users improve clarity, sentence structure, tone, readability, and natural expression while retaining control over their original ideas.

> **Our philosophy:** Artificial intelligence should enhance human expression, not replace it.

HuLex is being developed as an AI Engineering project with an emphasis on practical machine learning, responsible AI, backend engineering, and high-quality user experience.

---

## 🎯 Project Objectives

- Develop an intelligent and accessible writing refinement platform.
- Explore human-like and machine-generated writing patterns using supervised machine learning.
- Integrate local and cloud-based language models for meaningful text rewriting.
- Support tone-aware and length-aware writing refinement.
- Build a secure, database-driven document management ecosystem.
- Investigate semantic preservation and personalized writing adaptation.
- Deliver a modern, responsive, and intuitive writing experience.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### ✍️ Intelligent Writing Studio

A dedicated workspace for creating, editing, refining, and comparing written content.

- Side-by-side text editors
- Real-time word and character counts
- Original and refined text comparison
- Revision adoption
- Copy and text export
- Keyboard shortcuts
- Unsaved draft protection

</td>
<td width="50%">

### 🧠 AI Writing Refinement

Language-model-powered writing assistance designed to improve expression.

- Natural sentence restructuring
- Professional writing refinement
- Friendly conversational tone
- Concise expression
- Configurable output length
- Unchanged revision detection
- Numeric token consistency checks

</td>
</tr>

<tr>
<td width="50%">

### 📊 Machine Learning Analysis

A trained text classifier that explores linguistic patterns in human and machine-generated writing.

- AI-like classification
- Human-like classification
- TF-IDF feature extraction
- Logistic Regression
- Writing pattern indicators
- Experimental confidence scores

</td>
<td width="50%">

### 📁 Document Management

A centralized personal library powered by PostgreSQL.

- Create and save documents
- Edit existing drafts
- Search and sort documents
- Delete documents
- Import TXT files
- Export refined writing
- Account-specific document access

</td>
</tr>

<tr>
<td width="50%">

### 🔐 Secure Authentication

Account-based access through a protected FastAPI backend.

- User registration
- Secure sign-in
- Password hashing
- JWT authentication
- Password visibility controls
- Password strength hints
- Protected API endpoints

</td>
<td width="50%">

### 🎨 Premium User Experience

A modern interface built around the HuLex Signal Design System.

- Cobalt blue accents
- Signal red highlights
- Ink black navigation
- Clean writing surfaces
- Responsive layouts
- Smooth micro-interactions
- Accessible focus states

</td>
</tr>
</table>

---

## 🚀 AI Writing Refinement

HuLex supports multiple rewriting configurations for different writing requirements.

### Writing Tones

| Tone | Description |
|:---|:---|
| 🌿 **Natural** | Clear, fluent, and conversational expression |
| 💼 **Professional** | Structured and polished professional writing |
| 💬 **Friendly** | Approachable and engaging communication |
| ⚡ **Concise** | Direct writing with reduced redundancy |

### Output Length

| Mode | Description |
|:---|:---|
| Balanced | Improves expression while retaining approximately the original length |
| Shorter | Reduces unnecessary wording and repetition |
| Expanded | Develops existing ideas without intentionally introducing new facts |

### Supported Rewrite Engines

| Engine | Execution | Purpose |
|:---|:---|:---|
| Ollama + Qwen 2.5 | Local | AI-powered text refinement without a paid API key |
| Configured cloud model | Remote | Optional provider-based language model rewriting |
| Local Polish | Offline | Explicit rule-based phrasing cleanup |

> Local Polish is a lightweight deterministic feature, not a full language-model rewriting system.

### Intelligent Revision Workflow

```mermaid
flowchart TD
    A["Original Text"] --> B["Input Validation"]
    B --> C["Tone and Length Configuration"]
    C --> D["Selected Language Model"]
    D --> E["Generated Revision"]
    E --> F{"Revision Checks"}
    F -->|Passed| G["Refined Output"]
    F -->|Failed| H["Automatic Retry"]
    H --> I{"Validation Result"}
    I -->|Passed| G
    I -->|Failed| J["Clear Error Feedback"]
    G --> K["User Review"]
    K --> L["Apply, Save or Export"]

    classDef blue fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF
    classDef dark fill:#111827,stroke:#374151,color:#FFFFFF
    classDef red fill:#DC2626,stroke:#991B1B,color:#FFFFFF

    class A,D,G,L blue
    class B,C,E,F,H,I,K dark
    class J red
```

The rewrite pipeline includes basic consistency checks and rejects unsuccessful model revisions instead of silently presenting unchanged output as a successful transformation.

These checks do not guarantee complete semantic equivalence. Human review remains essential.

---

## 🏗️ System Architecture

HuLex uses a layered architecture that separates the presentation layer, application logic, AI services, and persistent data storage.

```mermaid
flowchart TB

    USER["👤 User"]

    subgraph CLIENT["Presentation Layer"]
        WEB["HuLex Web Application"]
        UI["HTML / CSS / JavaScript"]
        WEB --- UI
    end

    subgraph API["Application Layer"]
        FAST["FastAPI Backend"]
        AUTH["JWT Authentication"]
        DOCS["Document Service"]
        ANALYSIS["Analysis Service"]
        REWRITE["Rewrite Service"]

        FAST --> AUTH
        FAST --> DOCS
        FAST --> ANALYSIS
        FAST --> REWRITE
    end

    subgraph AI["Intelligence Layer"]
        TFIDF["TF-IDF Feature Extraction"]
        ML["Logistic Regression Classifier"]
        LLM["Language Model Integration"]
        OLLAMA["Ollama / Qwen 2.5"]
        CLOUD["Optional Cloud Model"]

        TFIDF --> ML
        LLM --> OLLAMA
        LLM --> CLOUD
    end

    subgraph DATA["Persistence Layer"]
        DB[("PostgreSQL")]
        ORM["SQLAlchemy ORM"]
        MIG["Alembic Migrations"]
        ORM --> DB
        MIG --> DB
    end

    USER --> WEB
    WEB <-->|HTTP / JSON| FAST
    AUTH --> ORM
    DOCS --> ORM
    ANALYSIS --> ORM
    ANALYSIS --> TFIDF
    REWRITE --> LLM

    classDef blue fill:#2563EB,stroke:#1D4ED8,color:white
    classDef dark fill:#111827,stroke:#475569,color:white
    classDef red fill:#DC2626,stroke:#991B1B,color:white

    class WEB,FAST,ML blue
    class AUTH,DOCS,ANALYSIS,REWRITE,TFIDF,ORM,MIG,UI dark
    class LLM,OLLAMA,CLOUD red
```

---

## 🧰 Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,fastapi,postgres,sklearn,html,css,js,git,github,vscode&perline=5" alt="HuLex technology stack" />

</div>

<br/>

| Layer | Technology |
|:---|:---|
| 💻 Programming Language | Python |
| 🌐 Frontend | HTML5, CSS3, JavaScript |
| ⚙️ Backend Framework | FastAPI |
| 🗄️ Database | PostgreSQL |
| 🔗 ORM | SQLAlchemy |
| 🔄 Database Migrations | Alembic |
| 🧠 Machine Learning | Scikit-learn |
| 📚 Feature Engineering | TF-IDF |
| 📈 Classification | Logistic Regression |
| 🤖 Local Language Model | Ollama + Qwen 2.5 |
| 🔐 Authentication | JSON Web Tokens |
| 📦 Model Serialization | Joblib |
| 🧪 Testing | Python unittest |
| 🔁 Continuous Integration | GitHub Actions |
| 🛠️ Version Control | Git & GitHub |
| 🚀 Application Server | Uvicorn |

---

## 🧠 Machine Learning Engine

HuLex includes a supervised machine learning classifier trained to identify statistical patterns associated with human-written and AI-generated text.

### Training Dataset

The initial classifier uses the **HC3 — Human ChatGPT Comparison Corpus**.

The dataset contains human-written answers and AI-generated answers, providing a foundation for binary text classification experiments.

| Dataset Property | Value |
|:---|---:|
| Total selected samples | 10,000 |
| Human-written samples | 5,000 |
| AI-generated samples | 5,000 |
| Training samples | 8,000 |
| Testing samples | 2,000 |
| Classification type | Binary |
| Training strategy | Group-aware split |

### Machine Learning Pipeline

```mermaid
flowchart LR
    A["HC3 Dataset"] --> B["Dataset Preparation"]
    B --> C["Group-aware Split"]
    C --> D["Word TF-IDF"]
    C --> E["Character TF-IDF"]
    D --> F["Feature Combination"]
    E --> F
    F --> G["Logistic Regression"]
    G --> H["Model Evaluation"]
    H --> I["Joblib Artifact"]
    I --> J["FastAPI Inference"]

    classDef primary fill:#2563EB,stroke:#1D4ED8,color:white
    classDef secondary fill:#111827,stroke:#475569,color:white

    class A,G,H,J primary
    class B,C,D,E,F,I secondary
```

### Feature Engineering

The classifier combines two complementary linguistic feature representations:

- **Word-level TF-IDF:** Unigrams and bigrams.
- **Character-level TF-IDF:** Character sequences of lengths three to five.

The combined representation allows the classifier to learn lexical and structural patterns from the training examples.

### 📈 Initial Model Evaluation

<div align="center">

![Accuracy](https://img.shields.io/badge/Accuracy-97.65%25-2563EB?style=for-the-badge)
![Precision](https://img.shields.io/badge/Precision-96.76%25-111827?style=for-the-badge)
![Recall](https://img.shields.io/badge/Recall-98.60%25-DC2626?style=for-the-badge)
![F1 Score](https://img.shields.io/badge/F1_Score-97.67%25-2563EB?style=for-the-badge)

</div>

| Evaluation Metric | HC3 Test Result |
|:---|---:|
| Accuracy | 97.65% |
| Precision | 96.76% |
| Recall | 98.60% |
| F1-score | 97.67% |
| ROC-AUC | 0.9981 |

These results describe the initial classifier's performance on its selected HC3 held-out test set.

> [!IMPORTANT]
> Dataset-specific performance must not be interpreted as universal AI detection accuracy. The classifier provides experimental writing-pattern signals, not verified evidence of authorship, plagiarism, academic misconduct, or writing quality.

Further evaluation across unseen models, authors, writing styles, domains, and languages is required.

---

## 🗂️ Project Structure

```text
HuLex-AI/
│
├── ai-models/
│   └── human-ai-detector/
│       ├── data/
│       ├── artifacts/
│       ├── evaluation/
│       │   ├── metrics.json
│       │   ├── classification_report.txt
│       │   └── confusion_matrix.csv
│       └── training/
│           ├── prepare_dataset.py
│           └── train.py
│
├── backend/
│   ├── app/
│   │   ├── ai/
│   │   ├── api/
│   │   │   └── routes/
│   │   │       ├── auth.py
│   │   │       ├── documents.py
│   │   │       ├── analysis.py
│   │   │       ├── ml_detector.py
│   │   │       └── rewrite_studio.py
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── main.py
│   │   └── ui.py
│   ├── migrations/
│   ├── .env.example
│   ├── alembic.ini
│   └── requirements.txt
│
├── frontend/
│   ├── assets/
│   │   ├── hulex-mark.svg
│   │   ├── site.css
│   │   └── site.js
│   └── index.html
│
├── tests/
│   ├── test_rewrite_studio.py
│   └── test_model_rewrite.py
│
├── .github/
│   └── workflows/
│       └── checks.yml
│
├── .gitignore
└── README.md
```

Dataset files, trained model artifacts, private environment variables, and virtual environments are intentionally excluded from version control.

The exact project structure may vary between development branches.

---

## 🎨 User Interface

### HuLex Signal Design System

The HuLex interface is designed around a modern, focused, and professional visual identity.

| Color | Hex | Purpose |
|:---|:---|:---|
| ![Ink](https://img.shields.io/badge/Ink-101318-101318) | `#101318` | Brand foundation |
| ![Cobalt](https://img.shields.io/badge/Cobalt-2457D6-2457D6) | `#2457D6` | Primary actions |
| ![Signal](https://img.shields.io/badge/Signal-DF3C4F-DF3C4F) | `#DF3C4F` | Highlights and alerts |
| ![Midnight](https://img.shields.io/badge/Midnight-172235-172235) | `#172235` | Dark navigation |
| ![Soft White](https://img.shields.io/badge/Soft_White-F4F6F9-F4F6F9) | `#F4F6F9` | Workspace surfaces |

### Application Modules

- 🌐 Landing Page
- 🔐 Authentication
- 🏠 Workspace Dashboard
- ✍️ Writing Studio
- 📁 Document Library
- 📊 Writing Insights
- ⚙️ User Preferences

### UX Principles

HuLex emphasizes visual consistency, readable typography, intuitive navigation, accessible interaction states, responsive layouts, and meaningful animations rather than unnecessary visual complexity.

---

## ⚙️ Getting Started

### Prerequisites

Before running HuLex locally, ensure that the following software is available:

| Requirement | Purpose |
|:---|:---|
| Python 3.13 | Backend and machine learning runtime |
| PostgreSQL | Persistent database storage |
| Git | Repository management |
| Ollama | Optional local language model rewriting |
| VS Code | Recommended development environment |
| Node.js | Optional frontend syntax checking |

The current frontend is served directly by FastAPI. A separate frontend development server or npm installation is not required.

### 1. Clone the Repository

```bash
git clone https://github.com/LithiraLiyanage/HuLex-AI.git
cd HuLex-AI
```

To access the Signal redesign while it remains in a development branch:

```bash
git fetch origin
git switch feature/ink-blue-red
```

### 2. Create a Virtual Environment

Using Windows PowerShell:

```powershell
cd backend

python -m venv .venv

.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a private `.env` file inside the `backend` directory using the example configuration.

```powershell
Copy-Item .env.example .env
```

Configure your local PostgreSQL credentials and a secure JWT secret.

```env
APP_NAME=HuLex AI
ENVIRONMENT=development

DB_HOST=localhost
DB_PORT=5432
DB_NAME=hulex_ai
DB_USER=hulex_app
DB_PASSWORD=your_database_password

JWT_SECRET=your_secure_random_secret
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

HULEX_REWRITE_PROVIDER=ollama
HULEX_OLLAMA_MODEL=qwen2.5:7b
```

> [!CAUTION]
> Replace all example credentials with your actual local configuration. Never commit your `.env` file, API keys, database passwords, or JWT secrets to GitHub.

### 5. Initialize the Database

Create the PostgreSQL database and authorized database user according to your environment configuration.

Ensure PostgreSQL is running, then apply migrations:

```powershell
alembic upgrade head
```

### 6. Start the Application

From the `backend` directory:

```powershell
python -m uvicorn app.main:app --reload
```

Once the application has started, access the following services:

| Service | Local URL |
|:---|:---|
| 🌐 HuLex Web Application | http://127.0.0.1:8000/app |
| ⚙️ Backend API | http://127.0.0.1:8000/ |
| 📖 Swagger Documentation | http://127.0.0.1:8000/docs |
| 📚 ReDoc Documentation | http://127.0.0.1:8000/redoc |
| 🗄️ Database Health | http://127.0.0.1:8000/health/database |

---

## 🤖 Local Language Model Setup

HuLex supports local AI-powered writing refinement using **Ollama**.

### Install Ollama

Download Ollama from its official website:

[![Download Ollama](https://img.shields.io/badge/Download-Ollama-111827?style=for-the-badge&logo=ollama&logoColor=white)](https://ollama.com/download/windows)

Verify the installation:

```powershell
ollama --version
```

### Download the Language Model

```powershell
ollama pull qwen2.5:7b
```

For devices with limited memory:

```powershell
ollama pull qwen2.5:3b
```

### Configure the Local Provider

Add the following settings to `backend/.env`:

```env
HULEX_REWRITE_PROVIDER=ollama
HULEX_OLLAMA_MODEL=qwen2.5:7b
```

If using the smaller model, change the model name accordingly.

Ensure Ollama is running and restart the FastAPI server.

### Optional Cloud Model

HuLex can also use a configured cloud-based language model:

```env
HULEX_REWRITE_PROVIDER=openai
HULEX_REWRITE_API_KEY=your_private_api_key
HULEX_REWRITE_MODEL=gpt-4o-mini
```

Cloud-based rewriting may involve API charges and sends the submitted text to the configured model provider.

### Offline Basic Polish

For lightweight deterministic cleanup without a language model:

```env
HULEX_REWRITE_PROVIDER=polish
```

> [!NOTE]
> Local model quality and inference speed depend on available hardware. The full AI rewriting workflow requires a functioning language model. Rule-based polish does not provide equivalent rewriting capabilities.

---

## 🔬 Train the ML Classifier

Prepare the HC3 dataset according to the training script's expected input format and directory structure.

From the repository root, with the Python dependencies installed:

```powershell
python ai-models/human-ai-detector/training/prepare_dataset.py
```

Train and evaluate the classifier:

```powershell
python ai-models/human-ai-detector/training/train.py
```

The trained model should be available at:

```text
ai-models/human-ai-detector/artifacts/human_ai_classifier.joblib
```

Evaluation outputs are stored in the `evaluation` directory.

The trained `.joblib` file must exist locally before using the ML detection endpoint.

Only load trusted model artifacts, since serialized Python models may execute code when loaded.

---

## 🔌 API Reference

HuLex exposes a RESTful API through FastAPI.

### Authentication

| Method | Endpoint | Description |
|:---:|:---|:---|
| `POST` | `/api/auth/register` | Register a new account |
| `POST` | `/api/auth/login` | Authenticate and obtain an access token |
| `GET` | `/api/auth/me` | Retrieve authenticated user information |

### Document Management

| Method | Endpoint | Description |
|:---:|:---|:---|
| `POST` | `/api/documents` | Create a document |
| `GET` | `/api/documents` | Retrieve user documents |
| `GET` | `/api/documents/{id}` | Retrieve a specific document |
| `PATCH` | `/api/documents/{id}` | Update a document |
| `DELETE` | `/api/documents/{id}` | Delete a document |

### Artificial Intelligence & Analysis

| Method | Endpoint | Description |
|:---:|:---|:---|
| `POST` | `/api/ml/detect` | ML writing-pattern classification |
| `POST` | `/api/rewrite` | AI-powered text refinement |
| `POST` | `/api/analysis/{id}` | Analyze a saved document |
| `GET` | `/api/analysis/{id}` | Retrieve document analysis history |

### System Health

| Method | Endpoint | Description |
|:---:|:---|:---|
| `GET` | `/` | Application status |
| `GET` | `/health/database` | Database connection status |

Interactive API documentation is available through `/docs`.

---

## 📝 Example Rewrite Request

**Endpoint**

```http
POST /api/rewrite
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request Body**

```json
{
  "text": "It is important to note that effective communication plays a significant role in improving collaboration between individuals.",
  "tone": "Natural",
  "length": "Shorter"
}
```

**Illustrative Response**

```json
{
  "rewritten_text": "Clear communication helps people collaborate more effectively.",
  "mode": "model_rewrite",
  "notes": "Review the revised text before use."
}
```

Actual responses depend on the configured language model and validation results.

---

## 🔐 Security & Privacy

Security and responsible handling of user data are important aspects of HuLex development.

Implemented foundations include:

- Password hashing.
- JWT-based authentication.
- Protected application endpoints.
- Account-specific document access.
- Environment-based secret configuration.
- Input validation.
- Server-side model provider credentials.
- Explicit revision failure feedback.

Additional production security measures, including rate limiting, deployment hardening, HTTPS, comprehensive security auditing, and stronger session management, remain part of the development roadmap.

---

## 🧪 Testing & Quality Assurance

HuLex includes automated checks and unit tests for core rewriting behavior.

### Run Unit Tests

From the backend directory:

```powershell
python -m unittest discover -s ../tests -v
```

### Check Python Syntax

From the repository root:

```powershell
python -m compileall -q backend/app tests
```

### Check Frontend JavaScript

With Node.js installed:

```bash
node --check frontend/assets/site.js
```

### Integration Testing Checklist

- [ ] Register and authenticate a new user.
- [ ] Verify protected API endpoints.
- [ ] Create, save, update, and delete documents.
- [ ] Verify account-specific document isolation.
- [ ] Test ML classification with sufficient input.
- [ ] Verify local language model inference.
- [ ] Test tone and length configurations.
- [ ] Confirm revision consistency validation.
- [ ] Verify copy, import, and export operations.
- [ ] Test responsive layouts.
- [ ] Check keyboard accessibility.
- [ ] Test invalid input and unavailable services.

A complete integration test requires PostgreSQL, a trained detector artifact, and a working language model for model-based rewriting.

---

## 🛣️ Development Roadmap

### Phase 01 — Core Engineering

- [x] FastAPI backend architecture
- [x] PostgreSQL database integration
- [x] SQLAlchemy database models
- [x] Alembic migrations
- [x] JWT authentication
- [x] Document management APIs

### Phase 02 — Machine Learning

- [x] HC3 dataset preparation
- [x] TF-IDF feature engineering
- [x] Logistic Regression classifier
- [x] Initial model evaluation
- [x] ML inference API
- [ ] Cross-domain evaluation
- [ ] Classifier calibration and bias analysis

### Phase 03 — Intelligent Writing

- [x] Writing studio integration
- [x] Local text polish
- [x] Local language model integration
- [x] Optional cloud model integration
- [x] Tone and length configuration
- [x] Revision validation and retry logic
- [ ] Comprehensive real-model benchmarking
- [ ] Semantic similarity evaluation
- [ ] Advanced meaning preservation

### Phase 04 — Premium User Experience

- [x] Responsive frontend
- [x] Signal Design System
- [x] Authentication interface
- [x] Workspace dashboard
- [x] Interactive writing studio
- [x] Document library
- [x] Keyboard shortcuts and draft protection
- [ ] Comprehensive browser and accessibility testing
- [ ] Advanced revision comparison

### Phase 05 — Advanced Intelligence

- [ ] Personalized writing style profiles
- [ ] Adaptive lexical intelligence
- [ ] Context-aware writing recommendations
- [ ] User feedback learning
- [ ] Persistent revision history
- [ ] Multilingual model evaluation

### Phase 06 — Production Engineering

- [ ] Docker-based deployment
- [ ] Production security review
- [ ] API rate limiting
- [ ] Automated integration testing
- [ ] Performance optimization
- [ ] Monitoring and observability
- [ ] Public production deployment

---

## ⚖️ Responsible AI

HuLex is designed to support better writing while respecting user authorship and intellectual integrity.

Its machine learning predictions are experimental statistical indicators and should not be used as definitive judgments about an individual's work.

Language-model rewriting may introduce errors or alter important details. Users should review all generated revisions before using them.

HuLex does not guarantee detector evasion, perfect humanization, or complete semantic preservation.

---

## 🤝 Contributing

Contributions, suggestions, and constructive feedback are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Commit using meaningful commit messages.
5. Submit a pull request for review.

```bash
git switch -c feature/your-feature

git add .

git commit -m "feat: implement your feature"

git push origin feature/your-feature
```

Please avoid committing sensitive credentials, private datasets, generated environments, or untrusted model artifacts.

---

## 💙 Acknowledgements

HuLex is built using technologies and research resources from the open-source AI and software engineering communities.

Special acknowledgement to:

- FastAPI
- PostgreSQL
- Scikit-learn
- SQLAlchemy
- Ollama
- Qwen
- HC3 Dataset Contributors
- Hugging Face
- The Python and open-source communities

---

## 👨‍💻 Developer

<div align="center">

<a href="https://github.com/LithiraLiyanage">
  <img src="https://github.com/LithiraLiyanage.png" width="110" alt="Developer GitHub Avatar" />
</a>

### Lithira Liyanage

**AI Engineering Project | Machine Learning | Software Engineering**

Building intelligent systems that connect artificial intelligence with practical human-centered applications.

[![GitHub](https://img.shields.io/badge/GitHub-LithiraLiyanage-111827?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LithiraLiyanage)
[![Project Repository](https://img.shields.io/badge/Repository-HuLex_AI-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LithiraLiyanage/HuLex-AI)

</div>

---

<div align="center">

### ⭐ Support the Project

If you find HuLex interesting or useful, consider giving the repository a star.

<img src="https://readme-typing-svg.demolab.com?font=Manrope&weight=600&size=19&pause=1500&color=2563EB&center=true&vCenter=true&width=650&lines=Human+Expression.+Artificial+Intelligence.;Engineered+for+Better+Writing.;The+Future+of+Writing+Starts+Here." alt="HuLex animated footer" />

**HULEX AI — Where Intelligence Meets Expression.**

<br/>

![Made with Python](https://img.shields.io/badge/Made_with-Python-2563EB?style=flat-square&logo=python&logoColor=white)
![Built with Passion](https://img.shields.io/badge/Built_with-Passion-DC2626?style=flat-square)
![AI Engineering](https://img.shields.io/badge/AI-Engineering-111827?style=flat-square)

Copyright © 2026 HuLex AI Contributors

</div>
