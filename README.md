# RAG Implementation

A hands-on collection of Retrieval-Augmented Generation (RAG) experiments and notebooks covering the end-to-end RAG pipeline—from document ingestion and embeddings to vector databases, semantic chunking, and hybrid search.

## Repository Structure

```text
.
├── 0-dataparsing/       # Document ingestion & parsing (TXT, PDF, DOCX, JSON, SQLite)
├── 1.embedding/         # Text embeddings & semantic search (Hugging Face, OpenAI)
├── 2.vector_db/         # Vector storage & RAG pipelines with ChromaDB
├── 3.faiss/             # Vector indexing & LCEL RAG chains with FAISS
├── 4.advance_chunk/     # Semantic chunking experiments
├── 5.Hybrid_search/     # Hybrid search (BM25 + dense) & reranking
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
| **5. Hybrid Search** | `5.Hybrid_search/hybrid.ipynb`, `5.Hybrid_search/reranking.ipynb` | Combining sparse (BM25) and dense retrieval with reranking |

## Tech Stack

- **Frameworks:** LangChain, LangGraph, LangChain Community / Experimental
- **Vector Stores:** ChromaDB, FAISS (`faiss-cpu`)
- **Embeddings & Models:** Hugging Face (`sentence-transformers`), OpenAI, Groq
- **Document Loaders:** PyMuPDF, PyPDF, `python-docx`, `docx2txt`, `unstructured`, `jq`, `pandas`
- **Retrieval:** `rank-bm25`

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
