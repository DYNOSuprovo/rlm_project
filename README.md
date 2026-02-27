# 🛸 AntiGravity: Real Mode-Switching Extraction Pipeline

**AntiGravity** is an enterprise-grade AI data extraction pipeline designed to process massive document collections with surgical precision. Unlike standard RAG systems, AntiGravity employs **Real Mode-Switching**, dynamically reconfiguring its AI models (Gemini and Groq/Llama) based on the complexity and type of data being processed.

---

## 🏗️ Architectural Overview

AntiGravity operates as a deterministic, four-stage pipeline. It takes a high-level query, scans a corpus, and produces a verified, evidence-backed final answer.

### System Architecture Diagram
```mermaid
graph TD
    User([User Query]) --> P[Pipeline Runner]
    
    subgraph "S0: ROUTE Stage"
        P --> S0[run_route]
        S0 --> CT[CorpusTools]
        S0 --> CHC[classify_chunk]
        CT --> DB[(Document Corpus)]
    end
    
    subgraph "S1: EXTRACT Stage"
        S0 --> CP[Chunk Plan]
        CP --> S1[run_extract]
        S1 --> MR[Mode Registry]
        MR --> G[Gemini 2.0 Flash]
        MR --> L[Groq: Llama 3.1/3.3]
    end
    
    subgraph "S2: MERGE Stage"
        S1 --> EX[Extractions]
        EX --> S2[run_merge]
        S2 --> R[Reasoning Mode]
    end
    
    subgraph "S3: VERIFY Stage"
        S2 --> SM[Synthesis]
        SM --> S3[run_verify]
        S3 --> EV[Evidence Check]
    end
    
    S3 --> FO[Final Output]
    FO --> Dashboard[Web Dashboard]
```

---

## 🚀 Key Features

- **Real Mode-Switching**: Dynamically switches between `MODE_QUICK`, `MODE_REASONING`, and `MODE_VISION`.
- **Deterministic Pipeline**: Sequential stages (S0-S3) ensure consistency and auditability.
- **Evidence-First Extraction**: Every claim is mapped back to an exact quote (`quote`) and document reference (`doc_id`).
- **Confidence Scoring**: Automatic fact-checking cross-references merged findings against original source text.
- **Web Dashboard**: A real-time monitoring interface built with FastAPI and Vanilla JS.

---

## 🧪 Detailed Pipeline Stages

### **S0: ROUTE (The Architect)**
The Route stage discovers documents and builds an execution plan.
- **Discovery**: Uses `CorpusTools` to list and search documents.
- **Classification**: Analyzes text chunks to identify if they are `TEXT`, `MATH`, `TABLE`, `CODE`, or `NOISE`.
- **Planning**: Assigns a `ModeName` and `Priority` to each chunk.
- **Model Target**: Uses `MODE_QUICK` for metadata and indexing.

### **S1: EXTRACT (The Miner)**
The Extract stage processes each chunk in the plan.
- **Prompting**: Uses a structured schema-enforcement prompt to pull out atomic `claims`.
- **Parallel Dispatch**: (Conceptual) Sends chunks to different models based on their classification.
- **Model Target**: Switches between `Gemini-2.0-flash` (Vision/Fast) and `Llama-3.3-70b` (Deep Content).

### **S2: MERGE (The Stylist)**
The Merge stage combines fragmented extractions into a single coherent narrative.
- **Synthesis**: Eliminates duplicates and overlaps.
- **Outline Generation**: Creates a structured report with headers (`sections`) and list items (`SectionPoint`).
- **Gap Identification**: Flags if the query cannot be fully answered with the current data.

### **S3: VERIFY (The Judge)**
The final stage protects against hallucinations.
- **Cross-Checking**: Compares the `KeyClaims` from S2 against the raw `Claims` from S1.
- **Status Assignment**: Labels claims as `SUPPORTED`, `UNSUPPORTED`, or `UNCERTAIN`.
- **Confidence Calculation**: Returns a 0.0 to 1.0 score based on supported claim density.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Language** | Python 3.10+ |
| **Web Framework** | FastAPI |
| **AI Providers** | Google GenAI (Gemini), Groq (Llama) |
| **Data Validation** | Pydantic v2 |
| **Frontend** | Vanilla HTML5, CSS3, JavaScript (ES6) |
| **Styling** | Custom CSS (Inter & JetBrains Mono fonts) |

---

## 📂 Project Structure

```text
├── main.py              # CLI & Server entry point
├── requirements.txt     # Dependency list
├── .env                 # API Keys (GROQ_API_KEY, GOOGLE_API_KEY)
├── antigravity/
│   ├── pipeline.py       # Core Orchestrator
│   ├── modes.py          # Model configuration registry
│   ├── dispatcher.py     # LLM call manager
│   ├── stages/           # Logic for S0, S1, S2, S3
│   ├── models.py         # Pydantic schemas (Spec-compliant)
│   ├── server.py         # FastAPI routes for Dashboard
│   └── tools.py          # File system & Search utilities
├── corpus/               # Input Markdown/PDF/Docx files
├── frontend/             # Dashboard source code
└── output/               # JSON traces and final results
```

---

## 🔧 Installation & Usage

### 1. Setup
```bash
# Clone the repository
git clone <repo-url>
cd mp1

# Install dependencies
pip install -r requirements.txt

# Configure environment
# Add GOOGLE_API_KEY and/or GROQ_API_KEY to .env
```

### 2. Running via CLI
```bash
python main.py --query "What are the latest advances in cancer diagnosis?" --corpus ./corpus
```

### 3. Running the Dashboard
```bash
python main.py --serve
# Navigate to http://localhost:8000
```

---

## 📈 Mode Switching Logic

AntiGravity defines modes in `antigravity/modes.py`. If a `GROQ_API_KEY` is present, it uses high-performance Llama models; otherwise, it falls back to Gemini.

| Mode | Purpose | Model (Primary) | Model (Fallback) |
| :--- | :--- | :--- | :--- |
| `MODE_QUICK` | Indexing, Filtering | Llama-3.1-8b | Gemini-2.0-Flash |
| `MODE_REASONING` | Extraction, Merging | Llama-3.3-70b | Gemini-2.0-Flash |
| `MODE_VISION` | Figures, Diagrams | Llama-3.1-8b | Gemini-2.0-Flash |

---

## 📝 Final Output Schema
The pipeline returns a `FinalOutput` object containing:
- `final_answer`: The synthesized result.
- `evidence`: Detailed citations with doc IDs and quotes.
- `trace_summary`: Technical logs of the model switching process.
- `confidence`: Mathematical factuality score.
- `missing_info`: Areas where data was insufficient.

---
*Built with ❤️ by the AntiGravity Team.*
