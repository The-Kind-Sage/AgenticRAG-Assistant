# AgenticRAG-Assistant

> An agentic Retrieval-Augmented Generation (RAG) assistant that answers questions from your documents, decides when to search the web instead, cites its sources, and is measured with an evaluation suite.

![Python](https://img.shields.io/badge/python-3.11-blue)
![LangGraph](https://img.shields.io/badge/agent-LangGraph-green)
![Qdrant](https://img.shields.io/badge/vector%20DB-Qdrant-red)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

> 🚧 **Status: design stage.** The features below are the plan, and the code isn't published yet. See the [Roadmap](#️-roadmap) for what's done and what's next.

<!-- Demo GIF: record one once the app runs, save it as docs/demo.gif, then remove this comment's arrows:
![Demo](docs/demo.gif)
-->

---

## ✨ Features

- **Chat with your documents:** upload PDFs or text files and ask questions about them.
- **Agentic routing:** the agent decides whether to search your documents, search the web, or answer directly.
- **Self-correction:** if retrieval returns weak results, the agent rewrites the query and tries again.
- **Hybrid search + reranking:** combines keyword (BM25) and vector search, then reranks results for better accuracy.
- **Source citations:** every answer shows the document and page it came from.
- **Says "I don't know":** it refuses to make up answers when the information isn't in the sources.
- **Evaluation suite:** measures retrieval recall, faithfulness and answer relevancy on a golden test set.
- **Production-ready layout:** modular code, FastAPI backend, Docker Compose, and config-based model switching.

---

## 🏗️ Architecture

```
                 ┌──────────────────┐
  User ────────▶ │ Streamlit UI     │
                 └────────┬─────────┘
                          ▼
                 ┌──────────────────┐
                 │ FastAPI backend  │
                 └────────┬─────────┘
                          ▼
                 ┌──────────────────┐        ┌────────────────────┐
                 │ LangGraph agent  │──────▶ │ Tavily web search   │
                 │ (router + retry) │        └────────────────────┘
                 └────────┬─────────┘
                          ▼
                 ┌──────────────────┐        ┌────────────────────┐
                 │ Hybrid retriever │──────▶ │ Qdrant              │
                 │ + bge reranker   │        │ (dense + BM25)      │
                 └────────┬─────────┘        └────────────────────┘
                          ▼
                 ┌──────────────────┐
                 │ LLM via Groq     │──▶ Answer + citations
                 └──────────────────┘

   Every step is traced in Langfuse.
```

**Ingestion pipeline:** load documents → split into chunks with metadata → create embeddings → store in Qdrant.

**Agent flow:**
1. **Route:** classify the question as `docs`, `web` or `direct`.
2. **Retrieve:** fetch candidate chunks with hybrid search, then rerank them.
3. **Grade:** check whether the retrieved chunks are relevant.
4. **Retry:** if they aren't, rewrite the query and search again (max 2 retries), or fall back to web search.
5. **Generate:** answer only from the context, with citations, or say "I don't know."

---

## 🧰 Tech Stack

Every tool here has a free tier or runs locally, so the whole project can be built at no cost.

| Layer          | Tool                                                        | Why                                                        |
|----------------|-------------------------------------------------------------|------------------------------------------------------------|
| Agent          | **LangGraph**                                               | Explicit state graph for routing, grading and retries      |
| RAG framework  | **LangChain**                                               | Loaders, splitters, retrievers                             |
| LLM            | **Groq** (default model set in `.env`, e.g. `llama-3.3-70b-versatile`) | Very fast inference, free tier, swappable via config |
| Embeddings     | **BAAI/bge-small-en-v1.5** (Hugging Face, runs locally)     | Free, small, strong retrieval quality                      |
| Reranker       | **BAAI/bge-reranker-base** (runs locally)                   | Noticeably improves top-k precision                        |
| Vector store   | **Qdrant** (Docker locally, Qdrant Cloud free tier later)   | Production-grade, supports hybrid dense + sparse search    |
| Web search     | **Tavily**                                                  | Search API built for LLM agents, free tier                 |
| Backend        | **FastAPI**                                                 | Async, auto-generated API docs                             |
| Frontend       | **Streamlit**                                               | Quick chat UI with file upload                             |
| Evaluation     | **RAGAS** + **pytest**                                      | Standard RAG metrics + unit tests                          |
| Tracing        | **Langfuse** (open source, free cloud tier)                 | Full traces, token usage, latency, cost                    |
| Deployment     | **Docker Compose**                                          | One command runs app + Qdrant                              |
| CI             | **GitHub Actions**                                          | Runs tests and evaluation on every push                    |

> 💡 Groq's model list changes often. Check [Groq's supported models](https://console.groq.com/docs/models) and set `LLM_MODEL` in `.env` to a current production model.

---

## 📁 Project Structure

```
AgenticRAG-Assistant/
├── src/
│   ├── config.py              # settings loaded from .env (pydantic-settings)
│   ├── ingestion/
│   │   ├── loaders.py         # PDF and text loaders
│   │   ├── chunking.py        # text splitting + metadata
│   │   └── ingest.py          # CLI: python -m src.ingestion.ingest
│   ├── retrieval/
│   │   ├── embeddings.py      # bge embedding model
│   │   ├── vectorstore.py     # Qdrant client and collection setup
│   │   ├── retriever.py       # hybrid search
│   │   └── reranker.py        # bge reranker
│   ├── agent/
│   │   ├── state.py           # LangGraph state definition
│   │   ├── nodes.py           # route, retrieve, grade, rewrite, generate
│   │   ├── tools.py           # Tavily web search tool
│   │   ├── prompts.py         # all prompt templates
│   │   └── graph.py           # builds and compiles the agent graph
│   └── api/
│       ├── main.py            # FastAPI app
│       ├── routes.py          # /chat, /ingest, /health
│       └── schemas.py         # request/response models
├── frontend/
│   └── app.py                 # Streamlit chat UI
├── eval/
│   ├── golden_set.json        # test questions with expected answers & sources
│   ├── evaluate.py            # retrieval + RAGAS evaluation
│   └── results/               # saved evaluation runs
├── tests/                     # pytest unit tests
├── data/sample/               # public sample documents only
├── notebooks/                 # experiments
├── docs/                      # demo GIF, diagrams
├── .github/workflows/ci.yml   # tests + eval in CI
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── .env.example
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11
- Docker and Docker Compose
- Free API keys: [Groq](https://console.groq.com/), [Tavily](https://tavily.com/), [Langfuse](https://langfuse.com/) (optional)

### 1. Clone the repository

```bash
git clone https://github.com/The-Kind-Sage/AgenticRAG-Assistant.git
cd AgenticRAG-Assistant
```

### 2. Create a virtual environment and install dependencies

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Set up environment variables

```bash
cp .env.example .env
```

Open `.env` and fill in your keys:

```env
# LLM
GROQ_API_KEY=your_groq_api_key
LLM_MODEL=llama-3.3-70b-versatile

# Embeddings & reranker (run locally, no key needed)
EMBEDDING_MODEL=BAAI/bge-small-en-v1.5
RERANKER_MODEL=BAAI/bge-reranker-base

# Vector store
QDRANT_URL=http://localhost:6333
QDRANT_COLLECTION=documents

# Web search
TAVILY_API_KEY=your_tavily_api_key

# Tracing (optional)
LANGFUSE_PUBLIC_KEY=your_public_key
LANGFUSE_SECRET_KEY=your_secret_key
LANGFUSE_HOST=https://cloud.langfuse.com
```

> ⚠️ Never commit your `.env` file. It is listed in `.gitignore`.

### 4. Start Qdrant

```bash
docker compose up -d qdrant
```

Qdrant dashboard: http://localhost:6333/dashboard

### 5. Ingest documents

Put PDFs or text files in `data/sample/`, then run:

```bash
python -m src.ingestion.ingest --path data/sample/
```

### 6. Run the app

```bash
# Terminal 1: backend
uvicorn src.api.main:app --reload --port 8000

# Terminal 2: frontend
streamlit run frontend/app.py
```

- Chat UI: http://localhost:8501
- API docs: http://localhost:8000/docs

### Or run everything with Docker Compose

```bash
docker compose up --build
```

---

## 🔌 API

| Method | Endpoint   | Description                        |
|--------|------------|------------------------------------|
| POST   | `/chat`    | Ask a question, get answer + sources |
| POST   | `/ingest`  | Upload and index a document        |
| GET    | `/health`  | Health check                       |

Example:

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "What are the main limitations of LLMs?"}'
```

Response shape:

```json
{
  "answer": "…",
  "route": "docs",
  "sources": [{"file": "rag_intro.pdf", "page": 3}],
  "latency_ms": 0
}
```

---

## 📊 Evaluation

The system is tested against a golden set of questions in `eval/golden_set.json`. Each entry has the question, expected answer, expected source and expected route. The set includes unanswerable questions, multi-chunk questions and typos.

```bash
python eval/evaluate.py
```

Results are saved to `eval/results/`.

| Setup                          | Recall@5 | MRR | Faithfulness | Answer Relevancy | Routing Accuracy | Avg Latency |
|--------------------------------|----------|-----|--------------|------------------|------------------|-------------|
| Baseline (dense vector search) | TBD      | TBD | TBD          | TBD              | n/a              | TBD         |
| + Hybrid search (dense + BM25) | TBD      | TBD | TBD          | TBD              | n/a              | TBD         |
| + bge reranker                 | TBD      | TBD | TBD          | TBD              | n/a              | TBD         |
| + Agentic routing & retries    | TBD      | TBD | TBD          | TBD              | TBD              | TBD         |

> Scores will be filled in from real evaluation runs.

**Metrics**
- **Recall@5:** how often the correct chunk appears in the top 5 results.
- **MRR:** how high the correct chunk ranks on average.
- **Faithfulness:** whether the answer sticks to the retrieved sources (RAGAS).
- **Answer relevancy:** whether the answer addresses the question (RAGAS).
- **Routing accuracy:** how often the agent picks the expected route.

### Unit tests

```bash
pytest tests/ -v
```

---

## 🗺️ Roadmap

**Phase 1: Core RAG**
- [ ] Document ingestion (PDF + text) and chunking with metadata
- [ ] bge embeddings + Qdrant vector store
- [ ] Basic retrieval + answer generation with citations
- [ ] Streamlit chat UI with file upload

**Phase 2: Measure it**
- [ ] Golden test set (50+ questions)
- [ ] Retrieval metrics (Recall@5, MRR)
- [ ] RAGAS faithfulness and answer relevancy
- [ ] pytest unit tests

**Phase 3: Improve retrieval**
- [ ] Hybrid search (dense + BM25)
- [ ] bge reranker
- [ ] Chunk size experiments

**Phase 4: Make it agentic**
- [ ] LangGraph router (docs / web / direct)
- [ ] Relevance grading + query rewriting
- [ ] Tavily web search fallback
- [ ] Conversation memory

**Phase 5: Ship it**
- [ ] FastAPI backend
- [ ] Langfuse tracing
- [ ] Docker Compose
- [ ] GitHub Actions (tests + eval threshold)
- [ ] Deploy demo to Hugging Face Spaces

---

## 🙏 Acknowledgements

- Built after following Krish Naik's [Complete RAG Crash Course With LangChain](https://www.youtube.com/watch?v=o126p1QN_RI).
- [LangChain](https://python.langchain.com/) · [LangGraph](https://langchain-ai.github.io/langgraph/) · [Qdrant](https://qdrant.tech/documentation/) · [RAGAS](https://docs.ragas.io/) · [Langfuse](https://langfuse.com/docs)

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## 👤 Author

**Rohit Chand**, AI researcher and computer science student in Kathmandu, Nepal
- Portfolio: [rohitchand.me](https://rohitchand.me)
- GitHub: [@The-Kind-Sage](https://github.com/The-Kind-Sage)
- LinkedIn: [royal-rohit-chand](https://www.linkedin.com/in/royal-rohit-chand/)
- Design notes: [What is agentic RAG?](https://rohitchand.me/writing/what-is-agentic-rag/)
