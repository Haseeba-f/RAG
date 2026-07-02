# RAG Project

A polished, end-to-end Retrieval-Augmented Generation (RAG) starter project built with Python, LangChain, FAISS, and sentence-transformers. This repository showcases how to ingest documents, split them into meaningful chunks, generate embeddings, index them for semantic search, and answer questions with retrieved context.

## Why This Project?

This project is designed to make RAG concepts tangible and practical. It provides a clean starting point for building document-aware AI applications, whether for experimentation, learning, or prototyping production-style retrieval systems.

## Key Features

- Local document ingestion from PDF, TXT, and other supported formats
- Semantic chunking and embedding generation
- FAISS-powered vector search
- Retrieval-based summarization and question answering
- Interactive notebook-based exploration
- Simple, modular architecture for extension

## Project Structure

- [app.py](app.py): Example entry point for running the RAG workflow
- [main.py](main.py): Minimal starter script
- [data/](data/): Sample documents used for indexing and retrieval
- [notebook/](notebook/): Jupyter notebooks and reusable source modules
- [notebook/src/](notebook/src/): Core implementation for loading data, building embeddings, and searching the vector store

## Tech Stack

- Python 3.11+
- LangChain
- FAISS
- sentence-transformers
- Chroma-compatible vector tooling
- PyPDF and other document loaders

## Getting Started

### Prerequisites

Make sure you have Python 3.11 or newer installed.

### Installation

Using uv:

```bash
uv sync
```

Or with pip:

```bash
pip install -r requirements.txt
```

### Environment Configuration

Create a .env file in the project root if your workflow requires API credentials:

```env
GROQ_API_KEY=your_api_key_here
```

### Run the Example

```bash
python app.py
```

This loads documents from the data folder, initializes the vector store, and runs a sample search-and-summarize workflow.

## How It Works

1. Documents are loaded from the local data source.
2. Text is split into overlapping chunks.
3. Embeddings are generated for each chunk.
4. The embeddings are indexed in a FAISS vector store.
5. A user query is embedded and matched against the indexed chunks.
6. Relevant context is passed to a language model for summarization or answer generation.

## Notebook Workflow

The notebook directory includes exploratory notebooks and reusable modules for:

- document loading
- embedding generation
- vector store construction
- retrieval and summarization

## Notes

- The vector store is persisted locally and can be reused across runs.
- Model names and API settings may need adjustment depending on your environment.
- This repository is intentionally lightweight and is a strong foundation for expanding into a production-ready RAG application.

## Contributing

Contributions are welcome. If you improve the retrieval pipeline, add new document loaders, or refine the search experience, feel free to open a pull request.
