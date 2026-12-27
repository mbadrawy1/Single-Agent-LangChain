# Single-Agent LangChain

A minimal ReAct agent: one model, two tools, a Streamlit front end. Built while learning the LangChain agent loop, so the pieces stay visible instead of being hidden behind a framework wrapper.

## What it does

- `create_react_agent` + `AgentExecutor` with the `hwchase17/react` prompt pulled from LangSmith.
- - **Tools**: Tavily web search (2 results) and a WeatherStack current-conditions tool.
  - - **Model**: OpenAI `gpt-3.5-turbo`, temperature 0.
    - - **Tracing**: a LangSmith client is wired in, so every run is inspectable step by step.
      - - `main.py` runs a scripted two-hop query ("find the capital of India, then its weather"); `app.py` is the Streamlit UI; `research/agent_demo.ipynb` is the exploratory notebook.
       
        - ## Run
       
      - ```bash
      pip install -r requirements.txt
      ```

      `.env` needs `OPENAI_API_KEY`, `TAVILY_API_KEY`, `WEATHERSTACK_API_KEY` and `LANGCHAIN_API_KEY`, then:

      ```bash
      python main.py        # scripted run
      streamlit run app.py  # UI
      ```

      ## Where this sits

      Part of a learning series: `LangChain-Learning` (fundamentals and RAG) → this repo (one agent with tools) → `LangGraph-Projects` and `Multi-agent-research-system` (stateful and multi-agent systems).
