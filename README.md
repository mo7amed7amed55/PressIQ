# PressIQ: Medical RAG Assistant for the WHO Hypertension Guideline 🩺

**🥉 3rd place, Ismailia Governorate: AI Hackathon (CREATIVA, ITIDA × Orange Digital Center)**

PressIQ answers clinical questions about the
[WHO *Guideline for the pharmacological treatment of hypertension in adults* (2021)](https://iris.who.int/server/api/core/bitstreams/f062769d-f075-4a00-87af-0a2106e0bd04/content).
Every answer is grounded in the guideline text and cites the page and section it came from.
When the evidence is weak or the question is out of scope, it says so instead of guessing.

Everything runs locally with open-source models. No paid API and no data leaves the machine.

🌐 **Frontend preview:** [pressiq-project.vercel.app](https://pressiq-project.vercel.app/)
(the hosted page is the UI only, so the chat answers when the backend below is running locally)

---

## ✨ Features

- **Hybrid retrieval:** dense embeddings (65%) plus IDF-weighted lexical matching (35%), with MMR re-ranking to avoid duplicate evidence.
- **Section-aware chunking:** the guideline is OCR'd with PaddleOCR-VL, cleaned, split by section, and enriched with page-level metadata (111 chunks over 52 pages).
- **Safety / refusal layer:** a multi-signal confidence score classifies every answer as **Allowed**, **Needs Caution** or **Refused**. Methodology tables (PICO/annex) are penalised so they don't masquerade as recommendations.
- **Grounded generation:** `Qwen2.5-1.5B-Instruct` writes a structured clinical answer from the retrieved context only. A strict prompt forbids copying raw chunks or answering without evidence.
- **Full traceability:** each answer lists its source pages, sections and chunk IDs.
- **Web app:** a Flask REST API and a lightweight HTML/CSS/JS frontend with chat, question history (search and status filters) and a dark mode.
- **Runs anywhere:** if the heavy ML libraries aren't installed, the backend falls back to a hashing embedder, a NumPy index and extractive answers, so the demo always starts.

## 🏗️ Architecture

```
WHO guideline PDF
      │  PaddleOCR-VL
      ▼
OCR JSON ──► cleaning ──► section detection ──► noise removal ──► section-aware chunking
                                                                        │
                                                                        ▼
                                                     chunks + metadata (JSON)
                                                                        │
                       embeddinggemma-300m-medical ─────────────────────┤
                                                                        ▼
  question ──► hybrid retrieval (FAISS dense + lexical) ──► MMR ──► confidence score
                                                                        │
                                       Refused ◄── low ─────────────────┤
                                                                        ▼
                                              Qwen2.5-1.5B-Instruct answer + citations
```

## 🧰 Tech stack

| Layer | Tools |
|---|---|
| OCR | PaddleOCR-VL |
| Embeddings | `sentence-transformers/embeddinggemma-300m-medical` (fallback: `all-MiniLM-L6-v2`) |
| Vector search | FAISS (`IndexFlatIP`, cosine similarity) |
| LLM | `Qwen/Qwen2.5-1.5B-Instruct` via Hugging Face `transformers` |
| Backend | Python, Flask, NumPy |
| Frontend | HTML, CSS, vanilla JavaScript |

## 📁 Project structure

```
PressIQ/
├── notebooks/HyperTension_RAG.ipynb   # full pipeline: OCR JSON → chunks → retrieval → evaluation
├── data/raw/                          # PaddleOCR-VL output of the WHO guideline (JSON + Markdown)
├── backend/
│   ├── app.py                         # Flask REST API
│   ├── rag_pipeline.py                # retrieval, safety layer and generation
│   ├── data/hypertension_chunks_metadata.json
│   └── requirements.txt
└── frontend/                          # Home, Chat, History and About pages
```

## 🚀 Getting started

**1. Backend**

```bash
cd backend
python -m venv venv
venv\Scripts\activate            # Windows  (macOS/Linux: source venv/bin/activate)
pip install -r requirements.txt
python app.py                     # http://localhost:5000
```

This starts the lightweight mode. For the full pipeline (medical embeddings, FAISS and the local LLM), also install the optional packages listed at the bottom of `backend/requirements.txt`. A GPU is recommended for the LLM.

**2. Frontend**

```bash
cd frontend
python -m http.server 8000        # open http://localhost:8000
```

To point the frontend at another API, set `window.PRESSIQ_API_BASE` before `assets/js/api.js` loads.

**3. Notebook**

Open `notebooks/HyperTension_RAG.ipynb` in Jupyter, Colab or Kaggle. It reads the OCR files from `data/raw/` and rebuilds the chunks, the index and the evaluation.

## 🔌 API

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/chat` | `{"question": "...", "top_k": 5}` returns an answer, status, confidence and sources |
| `GET` | `/api/history?status=allowed&q=...` | past questions, filterable |
| `GET` | `/api/history/<id>` | one past answer in full |
| `GET` | `/api/stats` | pages and chunks indexed, questions asked |
| `GET` | `/api/health` | readiness probe |

## 📊 Evaluation

The notebook evaluates retrieval with a small human-labelled set of guideline questions (Precision@5 and Hit Rate@5) and a heuristic check on the demo questions. The refusal layer is tested with out-of-scope questions, such as diet plans, which are correctly refused.

## 👥 Team

Built by a four-person team for the CREATIVA AI Hackathon:

- **Mohamed Hamed**: document chunking and embeddings
- **Hagar**
- **Mostafa**
- **Amr**

## ⚠️ Disclaimer

PressIQ is a research and educational prototype. It is **not** a medical device and must not replace professional clinical judgement.

Guideline content © World Health Organization 2021, used under the
[CC BY-NC-SA 3.0 IGO](https://creativecommons.org/licenses/by-nc-sa/3.0/igo/) licence.
