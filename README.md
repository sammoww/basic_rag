# RAG Chatbot

A Retrieval-Augmented Generation (RAG) chatbot that answers questions from your own documents. It chunks and embeds them into a FAISS vector index, retrieves the most relevant passages for each question, and has an LLM answer from that context. If the primary model fails, it falls back to a second provider automatically.

## How it works

```
Ingestion (vector_store.py)
  data/sample.txt ─▶ RecursiveCharacterTextSplitter (500 chars, 50 overlap)
                  ─▶ Gemini embeddings ─▶ FAISS index (./faiss_db)

Question answering (app.py / cli_app.py)
  question ─▶ FAISS retriever (top-k = 2) ─▶ prompt with context
           ─▶ Gemini (primary) ──fallback──▶ Groq Llama 3 ─▶ answer
```

The chain is built with **LangChain LCEL**: `retriever | format_docs → prompt → llm.with_fallbacks([...]) → StrOutputParser`.

## Features

- **Grounded answers:** in **Strict RAG mode** (the default), the model answers only from retrieved context and says "I don't know" otherwise, which reduces hallucination.
- **Relaxed mode:** a sidebar toggle lets the model fall back on general knowledge when the documents don't cover the question.
- **Provider failover:** Gemini is the primary model, and Groq takes over automatically through LangChain's `with_fallbacks`.
- **Two interfaces:** a Streamlit chat UI with message history, and a terminal CLI.
- **Cached resources:** the retriever and LLM clients are built once per session with `st.cache_resource`.

## Tech stack

Python · LangChain (LCEL) · FAISS · Google Gemini (LLM + embeddings) · Groq · Streamlit

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # add GOOGLE_API_KEY and GROQ_API_KEY

mkdir -p data && cp your_notes.txt data/sample.txt
python vector_store.py          # build the FAISS index
streamlit run app.py            # web UI on http://localhost:8501
# or
python cli_app.py               # terminal chat
```

## Project files

| File | Purpose |
|---|---|
| `vector_store.py` | Load, chunk, embed and save the FAISS index |
| `app.py` | Streamlit chat UI with the strict/relaxed toggle |
| `cli_app.py` | Command-line chat |
| `main.py` | Minimal single-question example of the chain |
| `ARCHITECTURE.md` | Data-flow walkthrough |

## Related

- [llm-gateway](https://github.com/sammoww/llm-gateway): moves the provider failover into a separate, OpenAI-compatible gateway service with caching.
- [ops_copilot](https://github.com/sammoww/ops_copilot): a production-style RAG agent for incident response, built on these ideas.
