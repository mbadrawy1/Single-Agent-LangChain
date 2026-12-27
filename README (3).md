# Agentic Chatbot, LangGraph + RAG, deployed to AWS

An agentic chatbot that answers from your own PDFs, searches the web, runs calculations, and checks stock prices and weather, and stops to ask a human before it places a (simulated) stock order. It is built on a LangGraph state graph, served with Streamlit, and deployed by a GitHub Actions pipeline to AWS EC2.

## What it does

- **Tool-calling agent** (`backend.py`): a LangGraph `StateGraph` with `ToolNode` and `tools_condition` routing, backed by Groq `qwen/qwen3.8-27b`.
- **RAG over PDFs**: `PyPDFLoader` → `RecursiveCharacterTextSplitter` (chunk 1000, overlap 200) → Gemini `gemini-embedding-001` embeddings → FAISS index. The retriever returns the top 4 chunks with source file and page number, so an answer can be traced back to the document.
- **Tools**: Tavily web search (5 results, advanced depth), a calculator restricted to an allow-list of math functions, Alpha Vantage stock quotes, and WeatherAPI current conditions.
- **Human-in-the-loop**: `purchase_stock` calls LangGraph's `interrupt()` and waits for a yes/no from the UI before it reports the order. The graph resumes with `Command(resume=...)`.
- **Persistent threads**: `SqliteSaver` checkpoints, one thread per conversation, listed in the sidebar so earlier chats can be reopened.

## Stack

| Layer | Choice |
|---|---|
| Orchestration | LangGraph (`StateGraph`, `ToolNode`, `interrupt`) |
| LLM | Groq, `qwen/qwen3.8-27b` |
| Embeddings / vector store | Gemini `gemini-embedding-001`, FAISS |
| Tools | Tavily, Alpha Vantage, WeatherAPI, Python `math` |
| UI | Streamlit |
| Persistence | SQLite (`SqliteSaver`, `chatbot.db`) |
| Packaging / CI-CD | Docker, GitHub Actions → Docker Hub → self-hosted runner on AWS EC2 |

## Run locally

```bash
pip install -r requirements.txt
```

Create a `.env` with `GROQ_API_KEY`, `GOOGLE_API_KEY`, `TAVILY_API_KEY` and `WEATHERAPI_KEY`, then:

```bash
streamlit run app.py
```

Upload a PDF in the sidebar to build the FAISS index, then ask questions about it.

## Deployment

`.github/workflows/cicd.yaml` runs on every push to `main`:

1. **integration**, lint and test gate.
2. **push_to_registry**, Buildx build, then push `main` and `sha-<commit>` tags to Docker Hub, with the GitHub Actions cache.
3. **continuous_deployment**, pull the new image on a self-hosted EC2 runner and restart the container.

Secrets used: `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `IMAGE_NAME`, `GROQ_API_KEY`, `GOOGLE_API_KEY`, `TAVILY_API_KEY`, `WEATHERAPI_KEY` and the LangSmith keys.

## What I would change next

- Move the LangSmith tracing and evaluation into the CI job so a prompt change fails loudly.
- Replace the FAISS-on-disk index with a persisted store so an upload survives a container restart.
