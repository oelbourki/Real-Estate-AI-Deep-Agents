# Real Estate AI Deep Agents

[![CI](https://github.com/oelbourki/Real-Estate-AI-Deep-Agents/actions/workflows/ci.yml/badge.svg)](https://github.com/oelbourki/Real-Estate-AI-Deep-Agents/actions)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Ask for a property to invest in, and a team of AI agents searches the listings, studies the neighbourhood, calculates the return and writes the report.** One main agent plans the work and gives each part to one of six specialists, with 19 tools between them.

> *"Find 3-bedroom houses in Austin, analyse their locations, and calculate the ROI at $3,000 rent a month."*

![The financial agent answering a question in the chat interface](assets/msedge_zsXJOOPj6k.png)

## How it works

```mermaid
flowchart TB
    U([User]) --> M[Main agent<br/>plans and combines the answers]
    M --> P[Property research<br/>2 tools]
    M --> L[Location analysis<br/>4 tools]
    M --> F[Financial analysis<br/>4 tools]
    M --> D[Data extraction<br/>6 tools]
    M --> T[Market trends<br/>5 tools]
    M --> R[Report writer<br/>files]
    D -.-> H{{Your approval<br/>before scraping a page}}
```

Two price-history tools are shared by data extraction and market trends. A simple search skips the specialists: the main agent calls the listing tools itself.

| Agent | What it does | Sources |
|---|---|---|
| Property research | Finds homes for sale or rent in the US | Realty-US API |
| Location analysis | Schools, shops, routes, coordinates | OpenStreetMap |
| Financial analysis | ROI, mortgage, property tax, comparisons | Plain Python, not the model |
| Data extraction | Details from property pages | Zillow, Redfin, Realtor.com |
| Market trends | Price history and comparison of cities | Web search, Zillow, Redfin |
| Report writer | Turns the findings into a document | |

## Design choices

- **The model never does the arithmetic.** ROI and mortgage figures come from tested Python functions.
- **Costly actions need approval.** The agent pauses before it scrapes a page, and you can approve, edit or reject.
- **No single model provider.** It works with OpenRouter, OpenAI, Anthropic, Google, Groq or a local Ollama model. At startup it uses the first one that is configured and working.
- **It remembers.** Your preferences and past properties are saved between conversations.
- **Every step can be traced** in LangSmith.

Built with [Deep Agents](https://github.com/langchain-ai/deepagents), LangGraph, LangChain and FastAPI. The chat interface is LangChain's [agent-chat-ui](https://github.com/langchain-ai/agent-chat-ui).

## Try it

You need Python 3.11 or 3.12, a key for one model provider, and a [RapidAPI key](https://rapidapi.com/hub) with the Realty-US API.

```bash
git clone --recurse-submodules https://github.com/oelbourki/Real-Estate-AI-Deep-Agents.git
cd Real-Estate-AI-Deep-Agents
python -m venv venv && source venv/bin/activate
pip install -r backend/requirements.txt

cp backend/.env.example backend/.env    # add your keys here
python backend/run.py
```

```bash
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Calculate ROI for a $500k property with $3000/month rent, 20% down, 6.5% interest", "user_name": "Sam"}'
```

Docker, the chat interface, all settings and troubleshooting are in [docs/GUIDE.md](docs/GUIDE.md).

## Tests

```bash
cd backend
python -m pytest
```

They run on every push, together with formatting and lint checks.

## Limits

- US properties only.
- There is no login. Do not put it on the public internet as it is.
- Tests cover the tools and the API, but not the quality of the agents' answers.
- Memory is stored in files, so it runs as a single instance.

## License

MIT. Made by [Otmane El Bourki](https://oelbourki.com).
