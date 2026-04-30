# ClearConsult 🏥
### AI-Powered Clinical Documentation & Patient Triage Co-pilot


> ClearConsult listens to doctor–patient conversations, auto-generates structured SOAP clinical notes, triages patients by risk using a fine-tuned DL model, and answers clinical queries via RAG over medical literature — with full explainability and compliance.

---

## 🔍 Problem Statement

Physicians spend **35–40% of their time** on clinical documentation rather than patient care. Manual note-taking is error-prone, inconsistent, and delays critical triage decisions. ClearConsult eliminates this bottleneck by automating the entire documentation and triage pipeline — from audio to structured clinical output — in real time.

---

## ✨ Key Features

- 🎙️ **Conversation Transcription** — Live doctor–patient audio transcribed using OpenAI Whisper
- 📋 **Automated SOAP Notes** — Fine-tuned LLM generates structured Subjective, Objective, Assessment, Plan notes
- 🚨 **Patient Risk Triage** — BioBERT-based classifier stratifies patients into Low / Medium / High risk
- 🔍 **Clinical RAG Engine** — Answers clinical queries using RAG over 50,000+ PubMed & clinical guideline documents
- 🧠 **Explainability Layer** — SHAP-based explanations for every triage prediction
- 🛡️ **Compliance & Safety** — Hallucination detection, PII redaction, confidence scoring, and full audit logging
- ⚠️ **Anomaly Detection** — Flags abnormal vitals and lab values using statistical process control
- 📊 **Clinical Dashboard** — Real-time monitoring of patient status and model outputs

---

## 🏗️ System Architecture

```
Audio Input (Whisper)
        │
        ▼
Transcription Layer
        │
        ▼
LLM Note Generator ──────────► SOAP Note Output
        │
        ▼
BioBERT Triage Classifier
        │
        ├──► Risk Score (Low / Medium / High)
        │
        ├──► SHAP Explainability Report
        │
        └──► Anomaly Detection Alerts
                    │
                    ▼
           RAG Clinical Query Engine
           (PubMed + Clinical Guidelines)
                    │
                    ▼
           Evidence-based Answers + Citations
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Transcription | OpenAI Whisper |
| LLM | BioMistral 7B / LLaMA fine-tuned |
| Embeddings | PubMedBERT |
| Triage Model | BioBERT (fine-tuned) |
| RAG Framework | LangChain |
| Vector Database | pgvector (PostgreSQL) |
| Explainability | SHAP |
| Backend API | FastAPI |
| Containerization | Docker |
| Monitoring | Grafana |

---

## 📁 Project Structure

```
ClearConsult/
├── transcription/
│   ├── whisper_pipeline.py       # Audio transcription
│   └── preprocessing.py          # Audio cleaning & chunking
├── notes/
│   ├── soap_generator.py         # LLM-based SOAP note generation
│   └── templates/                # Clinical note templates
├── triage/
│   ├── classifier.py             # BioBERT triage model
│   ├── explainability.py         # SHAP explanations
│   └── anomaly_detection.py      # Vitals anomaly flagging
├── rag/
│   ├── ingestion.py              # PubMed + guideline ingestion
│   ├── retriever.py              # Vector retrieval pipeline
│   └── query_engine.py           # Clinical Q&A engine
├── compliance/
│   ├── pii_redaction.py          # Patient data anonymization
│   ├── hallucination_detector.py # Output validation
│   └── audit_logger.py           # Full audit trail
├── api/
│   └── main.py                   # FastAPI endpoints
├── dashboard/
│   └── app.py                    # Clinical monitoring UI
├── docker-compose.yml
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.10+
Docker & Docker Compose
PostgreSQL with pgvector extension
```

### Installation

```bash
# Clone the repository
git clone https://github.com/Samikshabatra/ClearConsult.git
cd ClearConsult

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys
```

### Environment Variables

```env
OPENAI_API_KEY=your_openai_key
HUGGINGFACE_TOKEN=your_hf_token
DATABASE_URL=postgresql://user:password@localhost:5432/clearconsult
PGVECTOR_CONNECTION=postgresql://user:password@localhost:5432/clearconsult
```

### Run with Docker

```bash
docker-compose up --build
```

### Run Locally

```bash
# Start the API server
uvicorn api.main:app --reload --port 8000

# Access the API docs
http://localhost:8000/docs
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/transcribe` | Upload audio, get transcript |
| `POST` | `/generate-notes` | Generate SOAP notes from transcript |
| `POST` | `/triage` | Get patient risk classification |
| `POST` | `/query` | Ask clinical RAG query |
| `GET` | `/audit-log` | Retrieve compliance audit trail |
| `GET` | `/dashboard` | Real-time clinical dashboard |

---

## 📊 Model Performance

| Model | Metric | Score |
|-------|--------|-------|
| Triage Classifier (BioBERT) | Accuracy | 89% |
| Triage Classifier (BioBERT) | F1 Score | 0.87 |
| SOAP Note Generation | ROUGE-L | 0.83 |
| RAG Query Engine | Retrieval Precision | 91% |
| Hallucination Detector | False Positive Rate | < 3% |

---

## 🔒 Compliance & Safety

ClearConsult is built with safety-first principles:

- **PII Redaction** — All patient identifiers are automatically detected and redacted before processing
- **Hallucination Detection** — Every LLM output is validated against source documents before delivery
- **Confidence Scoring** — Each prediction includes a calibrated confidence score
- **Audit Logging** — Every action is logged with timestamp, user, input, and output for full traceability
- **HIPAA Alignment** — Architecture designed to support HIPAA-compliant deployments

---

## 🗺️ Roadmap

- [ ] Real-time streaming transcription
- [ ] Multi-language support (Hindi, regional languages)
- [ ] EHR integration (Epic, Cerner)
- [ ] Mobile app for bedside use
- [ ] Fine-tuning on Indian clinical datasets

---

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss what you would like to change.

```bash
# Create a feature branch
git checkout -b feature/your-feature-name

# Commit your changes
git commit -m "Add: your feature description"

# Push and open a PR
git push origin feature/your-feature-name
```

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 👩‍💻 Author

**Samiksha Batra**
- GitHub: [@Samikshabatra](https://github.com/Samikshabatra)


---

<p align="center">Built with ❤️ for better healthcare</p>
