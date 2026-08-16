# ✈️ AI Travel Planning System

A multi-agent AI travel planner built with **LangGraph**, featuring persistent long-term memory via **PostgreSQL** and a polished **Streamlit** dashboard. Four specialized agents collaborate in sequence — searching flights, researching hotels, drafting an itinerary, and compiling a final travel plan — all orchestrated as a single stateful graph.

![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![LangGraph](https://img.shields.io/badge/LangGraph-multi--agent-orange)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-red)
![PostgreSQL](https://img.shields.io/badge/memory-PostgreSQL-336791)

---

## 🧠 How It Works

The system is modeled as a `StateGraph` in LangGraph, where each agent is a node that reads and updates a shared `TravelState`:

```
START
  │
  ▼
① Flight Agent      → fetches live flight data (AviationStack)
  │
  ▼
② Hotel Agent        → searches hotel recommendations (Tavily)
  │
  ▼
③ Itinerary Agent     → drafts a day-by-day itinerary (Groq LLM)
  │
  ▼
④ Final Agent          → compiles the final travel response (Groq LLM)
  │
  ▼
 END
```

Conversation and state are checkpointed to PostgreSQL via `PostgresSaver`, so every user (`thread_id`) has persistent, resumable travel-planning history across sessions.

---

## 🚀 Features

- **Multi-agent orchestration** with LangGraph — each agent has a single, focused responsibility
- **Long-term memory** — conversation state persists per user in PostgreSQL
- **Live flight search** via the AviationStack API
- **Hotel & destination research** via Tavily web search
- **LLM-powered itinerary and final plan generation** using Groq's LLaMA 3.3 70B
- **Interactive Streamlit UI** with:
  - Live agent-by-agent streaming status updates
  - Quick-fill destination prompts
  - Auto-saved and downloadable Markdown travel plans
  - Custom dark-themed dashboard styling

---

## 🗂️ Project Structure

```
.
├── main.py                # LangGraph graph definition, agents, and CLI entry point
├── frontend.py             # Streamlit UI for the travel planner
├── tools/
│   ├── flight_tool.py      # AviationStack flight search integration
│   └── tavily_tool.py      # Tavily web search integration (hotels/destinations)
├── requirements.txt
└── .env                    # API keys & database URL (not committed)
```

> **Note:** `flight_tool.py` and `tavily_tool.py` are imported from a `tools/` package (`from tools.flight_tool import search_flights`) — make sure they live in a `tools/` directory alongside an `__init__.py`.

---

## 🛠️ Tech Stack

| Layer            | Technology                          |
|-------------------|--------------------------------------|
| Agent orchestration | LangGraph, LangChain                |
| LLM                | Groq (LLaMA 3.3 70B Versatile)      |
| Web search          | Tavily                             |
| Flight data          | AviationStack API                 |
| Memory / persistence  | PostgreSQL (via `psycopg`)       |
| Frontend             | Streamlit                          |
| Config                | python-dotenv                     |

---

## ⚙️ Setup

### 1. Clone & install dependencies

```bash
git clone <your-repo-url>
cd <your-repo-name>
pip install -r requirements.txt
```

### 2. Set up PostgreSQL

Create a local (or hosted) database:

```sql
CREATE DATABASE langgraph_memory;
```

You can use `psql`, or a GUI tool like pgAdmin4.

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://<user>:<password>@localhost:5432/langgraph_memory
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
```

- **Groq API key** → [console.groq.com](https://console.groq.com)
- **Tavily API key** → [tavily.com](https://www.tavily.com/) (Dashboard → API Keys)
- **AviationStack API key** → [aviationstack.com](https://aviationstack.com/)

### 4. Run the app

**CLI mode:**

```bash
python main.py
```

**Streamlit dashboard:**

```bash
streamlit run frontend.py
```

---

## 💬 Example Query

```
Plan a complete 7-day Japan trip including flights, hotels and sightseeing under ₹2 lakhs
```

The system will stream live updates as each agent runs, then produce:
- Flight options
- Hotel recommendations
- A drafted itinerary
- A final, consolidated travel plan (auto-saved as Markdown and downloadable)

---

## 📌 Roadmap Ideas

- [ ] Add a budget-optimization agent
- [ ] Support multi-city itineraries
- [ ] Add caching for repeated flight/hotel queries
- [ ] Deploy Streamlit app (e.g. Streamlit Community Cloud / Docker)
- [ ] Add automated tests for each agent node

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
