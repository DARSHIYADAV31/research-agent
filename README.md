# 🔬 ResearchCrew — Multi-Agent Research Report Generator

Give it a topic. Watch three AI agents collaborate to research, fact-check,
and write a structured report — live, in your browser.

## ✨ How it works
```
User Topic
    │
    ▼
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│  Researcher  │ ───▶ │ Fact-Checker │ ───▶ │    Writer   │ ───▶ Report
│ (web search) │      │ (verifies    │      │ (synthesis) │
│              │      │  claims)     │      │             │
└─────────────┘      └──────────────┘      └─────────────┘
```
- **Researcher agent** — searches the web (Tavily API) for information on the topic, gathers raw findings with sources.
- **Fact-checker agent** — reviews the researcher's findings, flags unsupported or dubious claims, cross-checks against sources.
- **Writer agent** — synthesizes verified findings into a clean, structured report with citations.

Each step is a **node in a LangGraph state machine** — state (topic, findings, verified claims, report) flows through the graph, and you can watch each agent's output stream live in the UI.

## 🛠️ Stack
- **LangGraph** — multi-agent orchestration / state machine
- **Mistral API** — powers each agent's reasoning (function/tool calling)
- **Tavily API** — real-time web search tool (free tier, agent-friendly)
- **FastAPI** — backend, streams agent progress via Server-Sent Events
- **Streamlit** — frontend with a live "agent trace" view
- **Pydantic** — typed state schema shared across the graph

## 🚀 Quickstart

### 1. Install
```bash
git clone https://github.com/<your-username>/research-agent.git
cd research-agent
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Set API keys
```bash
cp .env.example .env
```
Edit `.env` and add:
- `MISTRAL_API_KEY` — free at https://console.mistral.ai
- `TAVILY_API_KEY` — free at https://tavily.com (1000 searches/month free tier)

### 3. Run backend
```bash
uvicorn app.main:app --reload --port 8000
```

### 4. Run frontend (new terminal)
```bash
streamlit run frontend/streamlit_app.py
```

### 5. Or Docker
```bash
docker-compose up --build
```

## 🧪 Tests
```bash
pytest tests/
```

## 📁 Structure
- `app/agent/graph.py` — LangGraph state machine wiring the 3 agents together
- `app/agent/state.py` — shared state schema passed between nodes
- `app/agent/nodes/` — one file per agent (researcher, fact_checker, writer)
- `app/tools/web_search.py` — Tavily search tool wrapper
- `app/llm/mistral_client.py` — Mistral API wrapper used by all agents
- `frontend/streamlit_app.py` — UI with live agent trace + final report view

## 📌 Resume Bullet Ideas
- Designed a multi-agent LangGraph pipeline where specialized agents
  (researcher, fact-checker, writer) collaborate via shared state to
  produce verified, cited research reports from a single topic prompt.
- Integrated real-time web search as an agent tool, enabling autonomous
  information gathering beyond the LLM's training cutoff.
- Implemented a fact-checking node that cross-validates claims before
  synthesis, reducing hallucination in the final report.
- Built a streaming FastAPI backend that surfaces each agent's
  intermediate output live to the frontend for full pipeline visibility.

## 📄 License
MIT
