
# Employee Attendance & Leave Policy Hybrid Search

A local Retrieval-Augmented Generation (RAG) search pipeline built in Python that compares **Keyword Search (BM25)**, **Vector Semantic Search (FAISS + Ollama)**, and **Hybrid Search (Reciprocal Rank Fusion)** across multi-format HR policy documents (`.pdf`, `.docx`, `.txt`).

## Key Features
- **Multi-Format Ingestion:** Extracts and chunks text with overlap from PDF (`pypdf`), Word (`python-docx`), and plain text files.
- **Keyword Retrieval:** Implements exact-match lexical scoring using `rank-bm25` (`BM25Okapi`).
- **Semantic Retrieval:** Generates 768-dimensional embeddings locally via **Ollama** (`embeddinggemma`) and indexes them with L2 normalization in **FAISS** (`IndexFlatIP`).
- **Hybrid Fusion:** Combines lexical and semantic rankings using **Reciprocal Rank Fusion (RRF)** to handle both exact policy terms and natural-language employee queries.

## Tech Stack
- **Embeddings & Runtime:** Ollama (`embeddinggemma`)
- **Vector Store:** FAISS (`faiss-cpu`)
- **Lexical Search:** `rank-bm25`
- **Document Parsing:** `pypdf`, `python-docx`
- **Environment:** Google Colab / Python 3

## How to Run
1. Open `Employee_Attendance_Search.ipynb` in Google Colab.
2. Run the setup cells to install `zstd`, Ollama, and required Python libraries.
3. Pull the embedding model (`ollama pull embeddinggemma`) and start the local Ollama server.
4. Upload the sample documents and execute the search queries to compare BM25, FAISS, and Hybrid RRF rankings.
