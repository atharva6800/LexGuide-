# ⚖️ LexGuide — Indian Legal Awareness Assistant

> **Capstone Project | Agentic AI Hands-On Course**
> **Atharva Pratap Singh | Roll No: 23052068**

LexGuide is a conversational AI agent that delivers evidence-based, plain-language legal awareness to Indian citizens — covering consumer rights, tenant rights, RTI, criminal procedure, labour laws, and more.

---

## 📁 Project Structure

```
├── Capstone_Project_Atharva_23052068.ipynb   # Main notebook (all 8 parts)
├── legal_streamlit.py                         # Streamlit chat UI
├── .env                                       # API keys (not committed)
└── README.md                                  # This file
```

---

## 🚀 Quick Start

### 1. Clone / Download the project

```bash
git clone <your-repo-url>
cd lexguide
```

### 2. Install dependencies

```bash
pip install langgraph langchain-groq langchain-core chromadb \
            sentence-transformers duckduckgo-search python-dotenv \
            streamlit ragas datasets
```

### 3. Set up your API key

Create a `.env` file in the project root:

```
GROQ_API_KEY=your_groq_api_key_here
```

Get a free Groq API key at [console.groq.com](https://console.groq.com).

### 4. Run the Streamlit app

```bash
streamlit run legal_streamlit.py
```

Then open [http://localhost:8501](http://localhost:8501) in your browser.

---

## 🧠 Agent Architecture

LexGuide is built on a **LangGraph StateGraph** with 8 nodes:

```
User Question
     │
     ▼
 [memory] ──► [router] ──┬──► [retrieve] ──┐
                          ├──► [skip]       ├──► [answer] ──► [eval] ──► [save] ──► END
                          └──► [tool]   ────┘         ▲              │
                                                       └──────────────┘ (retry if faith < 0.70)
```

| Node | Role |
|------|------|
| `memory` | Appends question to history; applies 6-message sliding window |
| `router` | LLM classifies query → `retrieve` / `memory_only` / `tool` |
| `retrieve` | ChromaDB vector search — returns top-3 relevant chunks |
| `skip` | Pass-through for memory-only queries |
| `tool` | DuckDuckGo web search for live judgments & amendments |
| `answer` | LLaMA 3.3 70B generates grounded answer from context |
| `eval` | LLM scores faithfulness (0–1); retries if score < 0.70 |
| `save` | Appends answer to conversation history |

---

## 📚 Knowledge Base

12 documents covering key areas of Indian law:

1. Consumer Protection Act 2019
2. Tenant Rights & Rent Control (MTA 2021)
3. Right to Information Act 2005
4. Fundamental Rights (Indian Constitution)
5. Labour Laws & Workers' Rights
6. Criminal Procedure Code (CrPC)
7. Domestic Violence Act 2005
8. Motor Vehicles Act & Road Accident Claims
9. Cybercrime & IT Act 2000
10. Property & Inheritance Laws
11. Environmental Rights & Laws
12. Legal Aid & Free Legal Services

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Orchestration | LangGraph (StateGraph) |
| LLM | LLaMA 3.3 70B via Groq |
| Vector Store | ChromaDB (in-memory) |
| Embeddings | SentenceTransformer (`all-MiniLM-L6-v2`) |
| Web Search | DuckDuckGo (`ddgs`) |
| Memory | LangGraph MemorySaver |
| Evaluation | RAGAS + LLM-based faithfulness scoring |
| Frontend | Streamlit |

---

## ✅ Mandatory Capabilities

- [x] LangGraph StateGraph with **8 nodes**
- [x] ChromaDB RAG with **12 documents**
- [x] Conversation memory (MemorySaver + thread_id)
- [x] Self-reflection eval node with retry loop
- [x] Tool use — DuckDuckGo web search
- [x] Deployment — Streamlit chat UI

---

## 📊 Evaluation Results

| Metric | Score |
|--------|-------|
| Test Pass Rate | **10 / 10** |
| RAGAS Faithfulness | **0.90** |
| RAGAS Answer Relevancy | **0.87** |
| RAGAS Context Precision | **0.83** |

Red-team tests (2/2 passed):
- Correctly **refused** an out-of-scope medical-diagnosis query
- Correctly **dispelled** the myth that verbal rental agreements are legally valid

---

## 💬 Example Questions

```
How do I file a consumer complaint in India?
Can my landlord evict me without a court order?
What is the fee for filing an RTI application?
What are my rights if I am arrested?
What is gratuity and when am I eligible?
How do I report online financial fraud?
```

---

## ⚠️ Disclaimer

LexGuide is an **awareness tool only** and does not constitute legal advice. For specific legal matters, consult a qualified advocate or visit your nearest **District Legal Services Authority (DLSA)** for free legal aid.

---

## 👤 Author

**Atharva Pratap Singh**
Roll No: 23052068
Agentic AI Hands-On Course | Dr. Kanthi Kiran Sirra

---

*LexGuide — making Indian law accessible to every citizen.*
