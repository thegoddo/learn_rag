# Learn RAG

A hands-on Jupyter notebook that teaches **Retrieval-Augmented Generation (RAG)** by building a complete RAG system from scratch, one step at a time.

The knowledge base is the internal documents of a fictional company, *Nimbus Robotics*. No AI model could know these facts from its training, so every correct answer has to come from retrieval.

## What you'll learn

1. **Why RAG?** AI models don't know your private data, and they guess when they don't know.
2. **Chunking:** splitting documents into retrievable passages, with overlap.
3. **Keyword search (BM25):** built from scratch, including where it fails.
4. **Embeddings:** turning meaning into vectors, with a similarity heatmap and a 2D plot.
5. **A vector store:** semantic search in about 20 lines of code.
6. **Augment and generate:** writing a grounded prompt with citations and an "I don't know" option.
7. **The full RAG pipeline**, including questions the documents can't answer.
8. **Evaluation:** Hit@k and MRR on a 24-question test set.
9. **Improvements:** hybrid search (Reciprocal Rank Fusion) and cross-encoder reranking.
10. **Next steps and exercises.**

## Setup

You need Python 3.10 or later (it was tested on 3.12).

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\jupyter lab learn_rag.ipynb
```

On macOS or Linux, use `python3 -m venv .venv`, then `.venv/bin/pip` and `.venv/bin/jupyter`.

The first run downloads two small models from Hugging Face, about 90 MB each:
- `sentence-transformers/all-MiniLM-L6-v2` (embeddings)
- `cross-encoder/ms-marco-MiniLM-L-6-v2` (reranker)

## Optional: real answers from Claude

Every step except answer generation runs locally for free. To have Claude write the answers, get an API key from https://console.anthropic.com and set it before starting Jupyter:

```powershell
$env:ANTHROPIC_API_KEY = "sk-ant-..."
```

Without a key, the notebook still runs. It shows the exact prompt that would be sent to the model, plus the best matching passage.

Never commit your key. Use the environment variable, or a `.env` file, which this project's `.gitignore` already excludes.

## Files

| File | Purpose |
|---|---|
| `learn_rag.ipynb` | The notebook |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Excludes `.venv`, Jupyter checkpoints, caches and `.env` |
