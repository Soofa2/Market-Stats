---
tags:
  - ai
  - rag
  - llm
  - architecture
created: 2026-05-20
---

# RAG Systems — Retrieval-Augmented Generation

> **The most practical AI pattern for backend engineers. Used in production by every AI company.**

---

## What is RAG?

RAG = Retrieval-Augmented Generation. Instead of asking the LLM to know everything, you:
1. **Retrieve** relevant information from your database
2. **Augment** the prompt with that context
3. **Generate** a response using the LLM

---

## Architecture

```
User Query
    ↓
[1] Embedding Model → Convert query to vector
    ↓
[2] Vector Database → Search for similar documents
    ↓
[3] Retrieved Context → Chunks of relevant information
    ↓
[4] LLM Prompt → "Answer based on this context: {context}"
    ↓
[5] Response → Answer with citations
```

---

## Key Components

| Component | Role | Options |
|-----------|------|---------|
| **Embedding Model** | Text → vector | OpenAI Ada, Cohere, sentence-transformers |
| **Vector Database** | Store + search vectors | pgvector, Pinecone, Qdrant, Weaviate |
| **Chunking Strategy** | Split documents intelligently | RecursiveCharacterTextSplitter |
| **LLM** | Generate final answer | GPT-4, Claude, Llama |
| **Orchestration** | Connect everything | LangChain, LlamaIndex |

---

## Implementation (Python + LangChain)

```python
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import PGVector
from langchain.chains import RetrievalQA
from langchain.chat_models import ChatOpenAI

# 1. Create embeddings + store
embeddings = OpenAIEmbeddings()
vectorstore = PGVector.from_documents(
    documents=chunks,
    embedding=embeddings,
    connection_string=CONNECTION_STRING
)

# 2. Create RAG chain
qa_chain = RetrievalQA.from_chain_type(
    llm=ChatOpenAI(model="gpt-4"),
    retriever=vectorstore.as_retriever(),
    return_source_documents=True
)

# 3. Query
result = qa_chain("What is the return policy?")
```

---

## Why Backend Engineers Love RAG

- It's a **backend pattern** — APIs + databases + orchestration
- No model training required
- Directly applicable to real products
- You can build a production RAG system with Node.js + pgvector + OpenAI API
- Python is needed only for LangChain/advanced patterns

---

## Your Project

→ [[Project 3 - LLM-Powered API]] — Build your own RAG system

---

## Related

- [[Vector Databases]]
- [[Embeddings]]
- [[LangChain]]
- [[pgvector]]
