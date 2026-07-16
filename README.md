# Vectorless RAG

A crash course in **PageIndex-based RAG** — retrieval-augmented generation without embeddings, vector databases, or cosine similarity search.

## The idea

Traditional RAG:

```
chunk -> embed -> cosine similarity -> retrieve
```

The problem: similarity is not the same as relevance. A chunk about "market conditions" can score higher than the actual answer section just because it shares more words with the query.

PageIndex RAG instead builds a hierarchical **tree index** of a document's sections and lets an LLM reason over the tree structure (titles, page numbers, summaries) to pick the exact node(s) that answer a query:

```
query + tree -> LLM reasons -> "node 0007 and 0008 contain the answer"
```

## Pipeline

1. **Upload & index** — the PDF is submitted to [PageIndex](https://pageindex.ai), which reads the document structure and builds a hierarchical tree (`doc_id` returned, index cached for reuse).
2. **Tree search** — `llm_tree_search()` sends the compressed tree (node id, title, page, summary) plus the query to an LLM, which returns the relevant `node_id`s.
3. **Retrieve** — `find_nodes_by_ids()` walks the tree and pulls the full content of the selected nodes.
4. **Generate** — `generate_answer()` uses the retrieved section content to produce a grounded answer with page citations.

All three retrieval/generation steps are wrapped in `vectorless_rag(query, tree)`.

## Setup

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
cp .env.example .env   # then fill in your API keys
```

Environment variables (see `.env.example`):

| Variable | Description |
|---|---|
| `GROQ_API_KEY` | Groq API key, used as the OpenAI-compatible LLM backend |
| `PAGEINDEX_API_KEY` | API key for the PageIndex document indexing service |

## Usage

Walk through the pipeline interactively in `pageindex_vectorless_rag.ipynb`, which uploads a sample PDF, builds the tree index, and runs example queries end-to-end.

```bash
uv run jupyter notebook pageindex_vectorless_rag.ipynb
```
