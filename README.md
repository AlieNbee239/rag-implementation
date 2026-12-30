# RAG Implementation

A hands-on collection of Retrieval-Augmented Generation (RAG) and AI agent experiments—covering document ingestion, embeddings, vector databases, semantic chunking, hybrid search, updated LangChain APIs, and LangGraph workflows.

## Repository Structure

```text
.
├── 0-dataparsing/       # Document ingestion & parsing (TXT, PDF, DOCX, JSON, SQLite)
├── 1.embedding/         # Text embeddings & semantic search (Hugging Face, OpenAI)
├── 2.vector_db/         # Vector storage & RAG pipelines with ChromaDB
├── 3.faiss/             # Vector indexing & LCEL RAG chains with FAISS
├── 4.advance_chunk/     # Semantic chunking experiments
├── 5.Hybrid_search/     # Hybrid search (BM25 + dense) & reranking
├── 6.updated langchain/ # Streaming responses & custom tool calling (@tool, bind_tools)
├── 7.langGraph/         # LangGraph workflows, StateGraph, routers, and tool-calling agents
├── 8.AgentsArchitecture/# ReAct agent architecture with Wikipedia, web search, and LangSmith tracing
├── src/rag/             # Package entry point
├── pyproject.toml       # Project metadata & dependencies (uv)
└── requirement.txt      # Pip-compatible dependency list
```

## Modules & Notebooks

| Module | Notebook | Topics Covered |
| :--- | :--- | :--- |
| **0. Data Parsing** | `0-dataparsing/data/text_files/1-dataIngestion.ipynb` | Loading and splitting `.txt`, `.pdf` (PyMuPDF), `.docx`, `.json`, and SQLite data |
| **1. Embeddings** | `1.embedding/embeddings.ipynb`, `1.embedding/openAiEmbedding.ipynb` | Hugging Face & OpenAI embeddings, semantic similarity search |
| **2. Vector DB** | `2.vector_db/cromadb.ipynb` | ChromaDB persistence, similarity search, prompt templates, and RAG chains |
| **3. FAISS** | `3.faiss/faiss.ipynb` | FAISS index creation/loading and RAG chains using LangChain Expression Language (LCEL) |
| **4. Advanced Chunking** | `4.advance_chunk/semanticChunking.ipynb` | Semantic text chunking with `langchain-experimental` |
| **5. Hybrid Search** | `5.Hybrid_search/hybrid.ipynb`, `5.Hybrid_search/reranking.ipynb` | Combining sparse (BM25) and dense retrieval with LLM reranking |
| **6. Updated LangChain** | `6.updated langchain/langchaim.ipynb` | Streaming (`model.stream()`) and custom tool calling (`@tool`, `bind_tools`) |
| **7. LangGraph** | `7.langGraph/1.basics/simple_graph.ipynb`, `7.langGraph/1.basics/routerAndTools.ipynb` | `StateGraph`, `TypedDict` state, conditional edges, `ToolNode`, `tools_condition`, Wikipedia & DuckDuckGo search tools |
| **8. Agents Architecture** | `8.AgentsArchitecture/React.ipynb` | ReAct agent setup with Wikipedia + DuckDuckGo tools, `add_messages` state, and LangSmith tracing |

## Tech Stack

- **Frameworks:** LangChain, LangGraph, LangChain Community / Experimental
- **Vector Stores:** ChromaDB, FAISS (`faiss-cpu`)
- **Embeddings & Models:** Hugging Face (`sentence-transformers`), OpenAI, Groq
- **Document Loaders:** PyMuPDF, PyPDF, `python-docx`, `docx2txt`, `unstructured`, `jq`, `pandas`
- **Retrieval & Tools:** `rank-bm25`, `wikipedia`, `ddgs` (DuckDuckGo Search)

## Getting Started

### Prerequisites

- Python `>=3.12`
- [`uv`](https://docs.astral.sh/uv/) (recommended) or `pip`

### Installation

Using `uv`:

```bash
git clone https://github.com/AlieNbee239/rag-implementation.git
cd rag-implementation
uv sync
```

Or using `pip`:

```bash
pip install -r requirement.txt
```

### Environment Variables

Create a `.env` file in the project root with your API keys as needed by the notebooks (for example, `OPENAI_API_KEY`, `GROQ_API_KEY`, or `HF_TOKEN`). The `.env` file is ignored by Git.
