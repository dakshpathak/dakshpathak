## Hi, I'm Daksh 👋

**AI Engineer.** I build LLM systems that hold up in production: agents that take real actions, voice interfaces that respond in real time, and the evaluation that proves they're reliable before users ever see them.

### What I'm building

| Project | What it is |
|---|---|
| **[Vesper](https://github.com/dakshpathak/vesper)** | A real-time AI voice receptionist for clinics. Streaming speech-to-text, a tool-calling LLM agent that books real appointments, answers from the clinic's documents with **hybrid-search RAG** (BGE embeddings + ChromaDB + BM25, RRF fusion, cross-encoder rerank), interruptible replies, multi-provider fallback with circuit breakers, live human takeover, and an **MCP server** for its tools. Runs on free, open models. **[Live demo](https://dakshpathak07-vesper.hf.space)** |
| **[Arbiter](https://github.com/dakshpathak/arbiter)** | Regression tests for LLM agents. Scripted and LLM-simulated users, 16 rule checks, LLM-as-judge, a red-team attack pack, RAG grounding checks, and a CI gate that fails the build when agent quality drops. **[Live report](https://dakshpathak.github.io/arbiter)** |
| **[intent-lab](https://github.com/dakshpathak/intent-lab)** | Intent routing for a voice agent: the same classifier in **TensorFlow/Keras** and **PyTorch** against a TF-IDF baseline, tracked in **MLflow** and served with FastAPI. Found and fixed template overfitting, which took test accuracy from 0.66 to 0.93. |
| **[docstream](https://github.com/dakshpathak/docstream)** | Streaming document pipeline for RAG: **Spark Structured Streaming** ingestion with checkpointed de-duplication into a Parquet lake, a **Spark MLlib** search index, and an **Airflow** DAG that publishes a new index only if it passes a retrieval quality gate. |
| **[llm-gateway](https://github.com/dakshpathak/llm-gateway)** | An OpenAI-compatible LLM gateway in **Go**: provider fallback, circuit breakers, per-client rate limits, caching and **Prometheus** metrics. Adds about 0.2 ms at p50, with zero client errors while the primary provider failed every third request. |

### How I work
- **Evals before vibes.** Every agent change runs against a test suite: tool-call checks, grounding checks, an LLM judge and red-team attacks.
- **Grounded or silent.** Agents answer from tools and retrieved passages, and say "I don't know" when nothing relevant is found.
- **Built for failure.** Rate limits, outages and interruptions are the normal case, so routing, fallbacks and timeouts are designed in from the start.

### Stack
`Python` `FastAPI` `WebSockets` `Pydantic` · `LangChain` `LangGraph` `LLM tool calling` `RAG` `ChromaDB` `BM25` `embeddings` `rerankers` `MCP` · `Whisper` `Llama` `GPT-OSS` `Groq` `Ollama` `Hugging Face` · `PyTorch` `TensorFlow/Keras` `scikit-learn` `MLflow` · `PySpark` `Structured Streaming` `Airflow` · `Go` `Prometheus` · `pytest` `LLM-as-judge` `red-teaming` · `Docker` `GitHub Actions`

### Reach me
[LinkedIn](https://www.linkedin.com/in/dakshpathak07/) · [dp.dakshpathak@gmail.com](mailto:dp.dakshpathak@gmail.com) · open to AI Engineer and GenAI Engineer roles.
