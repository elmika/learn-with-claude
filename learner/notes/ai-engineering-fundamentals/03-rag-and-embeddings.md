# Module 3: RAG & Embeddings — Key Models

## 1. The RAG flow (what happens at runtime)

1. **Ingest** — chunk your text, convert each chunk to an embedding, store in vector DB
2. **Query** — convert the user's question to an embedding
3. **Retrieve** — find the chunks with closest vectors (semantic similarity)
4. **Augment** — inject those chunks into the prompt as context
5. **Generate** — model answers using that context

## 2. The full pipeline (zoom out — what the system is made of)

**Embeddings → Chunking → Retrieval → Reranking → Augmentation → Generation**

- **Embeddings** — text converted to vectors that capture meaning, not just words
- **Chunking** — how you split source text before ingesting; size matters (too small = loses context, too large = noisy)
- **Retrieval** — vector similarity search returns top-k closest chunks
- **Reranking** — a second model re-scores top-k results by actual relevance (catches cases where similar ≠ useful)
- **Augmentation** — relevant chunks injected into the prompt as context
- **Generation** — model answers using that context
