# Detailed guide

Setup options, configuration, API and troubleshooting. For an overview, see the [README](../README.md).

## Quick Start

### Prerequisites

- **Python**: 3.11 or 3.12 (Python 3.13 has SQLite compatibility issues)
- **Node.js**: 18+ (for agent-chat-ui frontend)
- **Redis**: Optional, for caching (recommended for production)
- **Ollama**: Optional, for local LLM (no API key needed)

### Installation

1. **Clone the repository**:

```bash
git clone --recurse-submodules https://github.com/oelbourki/Real-Estate-AI-Deep-Agents.git
cd Real-Estate-AI-Deep-Agents
```

2. **Set up backend** (from project root):

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
pip install -U "langgraph-cli[inmem]"
```

3. **Configure environment variables**:

```bash
# From backend/
cp .env.example .env
# Edit .env with your API keys (see Configuration section)
```

4. **Initialize memory files** (from backend with venv active):

```bash
# From backend/
python -c "from backends.memory import initialize_memory_files; initialize_memory_files()"
```

5. **Set up frontend** (if using agent-chat-ui):

```bash
cd ../agent-chat-ui
pnpm install
```

### Running the Application

#### Option 1: LangGraph Dev Server (Recommended)

```bash
# From project root
langgraph dev
```

Server starts on `http://localhost:2024` with LangGraph Platform API endpoints.

#### Option 2: FastAPI Backend (run from project root)

The backend uses root-based imports; run from the **repository root**:

```bash
# From project root (Real-Estate-AI-Deep-Agents/)
python backend/run.py
```

Or with uvicorn directly:

```bash
PYTHONPATH=. uvicorn backend.api.main:app --host 0.0.0.0 --port 8000 --reload
```

Server starts on `http://localhost:8000` with FastAPI endpoints.

#### Option 3: Frontend (agent-chat-ui)

```bash
cd agent-chat-ui
pnpm dev
```

Frontend starts on `http://localhost:3000`.

#### Option 4: Docker (root-based build)

The image is built from the **repository root** so `backend` is a package and `PYTHONPATH` is set in the Dockerfile.

```bash
# From project root
docker compose -f docker/docker-compose.yml up --build
```

Backend runs on `http://localhost:8000`. For dev with reload, use `docker/docker-compose.dev.yml` (mounts repo at `/app` and runs `uvicorn backend.api.main:app --reload`).

---

## Configuration

### Required Environment Variables

Create `backend/.env` from `backend/.env.example`:

#### 1. LLM Provider (choose at least one)

**OpenRouter (Recommended - Default)**:
```bash
OPENROUTER_API_KEY=sk-or-v1-...
OPENROUTER_MODEL=openai/gpt-4o-mini
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
```

Get your API key from [OpenRouter](https://openrouter.ai/keys).

**Ollama (Local, No API Key)**:
```bash
# Install: curl -fsSL https://ollama.com/install.sh | sh
# Pull model: ollama pull llama3.2
# Start: ollama serve
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2
```

**Other Providers**:
```bash
OPENAI_API_KEY=sk-...
GROQ_API_KEY=gsk_...
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_API_KEY=...
```

#### 2. Real Estate API

```bash
RAPIDAPI_KEY=your_rapidapi_key_here
```

Get your RapidAPI key from [RapidAPI Hub](https://rapidapi.com/hub) and subscribe to the **Realty-US API**.

### Optional Configuration

- **Redis**: `REDIS_URL=redis://localhost:6379/0` (for caching)
- **LangSmith**: For monitoring and debugging
- **Token Limits**: `ENABLE_TOKEN_LIMITS=true`, `MAX_TOKENS_PER_REQUEST=100000`

See `backend/.env.example` for all available options.

#### Quick LangSmith Setup

1. Sign up at [https://smith.langchain.com/](https://smith.langchain.com/)
2. Get your API key from Settings → API Keys
3. Add to `backend/.env`:
   ```bash
   LANGSMITH_TRACING=true
   LANGSMITH_API_KEY=your-api-key-here
   LANGSMITH_PROJECT=real-estate-ai-deep-agents
   LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com
   ```

---

## Usage Examples

### Quick Demo

Try these example queries to see the agent in action:

### Example 1: Simple Property Search

```bash
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Find houses in San Francisco, CA under $2M",
    "user_name": "John"
  }'
```

**Response**: List of properties with addresses, prices, beds, baths, photos, and listing URLs.

### Example 2: Complex Analysis

```bash
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Find 3 bedroom houses in Austin, TX, analyze their locations, and calculate ROI assuming $3000/month rent",
    "user_name": "Jane"
  }'
```

**Response**: Properties found → Location analysis → ROI calculations → Comprehensive report.

### Example 3: Financial Analysis

```bash
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Calculate ROI for a $500k property with $3000/month rent, 20% down, 6.5% interest",
    "user_name": "Bob"
  }'
```

**Response**: Detailed ROI breakdown with cash flow, cap rate, and expense breakdown.

### Example 4: Location Analysis

```bash
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What amenities are near 123 Main St, San Francisco, CA?",
    "user_name": "Alice"
  }'
```

**Response**: Nearby schools, restaurants, parks, hospitals, shopping centers, etc.

### Example 5: Comprehensive Property Report

```bash
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Generate a comprehensive report for properties in Seattle, WA including market analysis and ROI calculations",
    "user_name": "Sarah"
  }'
```

**Response**: Complete property report with market trends, location analysis, financial projections, and recommendations.

### Using the Frontend (agent-chat-ui or deep-agents-ui)

**agent-chat-ui** (or **deep-agents-ui**, if using that submodule):

1. Open `http://localhost:3000` (or the port your frontend uses)
2. Enter:
   - **Deployment URL**: `http://localhost:2024`
   - **Assistant ID**: `real-estate-agent`
3. Start chatting with the AI agent!

---

## API Reference

### Main Endpoints

#### Chat Endpoint

```http
POST /api/v1/chat
Content-Type: application/json

{
  "message": "Find houses in San Francisco",
  "user_name": "John",
  "conversation_id": "thread_123"  // Optional
}
```

**Response** (LangGraph format):
```json
{
  "messages": [
    {
      "type": "human",
      "content": "Find houses in San Francisco"
    },
    {
      "type": "ai",
      "content": "I found 8 properties..."
    }
  ],
  "thread_id": "thread_123"
}
```

#### Health Check

```http
GET /health
```

**Response**:
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "environment": "development",
  "redis": "connected",
  "timestamp": 1234567890
}
```

#### Metrics

```http
GET /metrics
```

**Response**: Request counts, error rates, response times, cache performance.

### LangGraph Platform API

When using `langgraph dev`, these endpoints are automatically available:

- `GET /info` - Server information
- `GET /threads/search` - Search threads
- `POST /threads` - Create thread
- `GET /assistants/{assistant_id}/threads/{thread_id}/runs` - Get run history
- `POST /assistants/{assistant_id}/threads/{thread_id}/runs` - Create run
- `POST /assistants/{assistant_id}/threads/{thread_id}/runs/stream` - Stream run

---

## Development

### Project Structure

```
Real-Estate-AI-Deep-Agents/
├── backend/                  # Backend Python code
│   ├── agents/              # Agent implementations (main_agent, subagents)
│   ├── api/                 # FastAPI endpoints (main, middleware, schemas)
│   ├── backends/            # Storage backends (storage, memory)
│   ├── config/              # Configuration (settings, prompts, hitl_config)
│   ├── tools/               # Tool implementations (realty_us, location, financial, market_research, web_scraping, etc.)
│   ├── utils/               # Utilities (cache, logging, monitoring, retry, etc.)
│   ├── scripts/             # Scripts (mermaid_to_png, visualize_architecture, backup, load_test)
│   ├── security/            # Security utilities
│   ├── examples/            # Usage examples
│   └── tests/               # Test suite (unit/, integration/, e2e/)
├── docker/                  # Docker (Dockerfile.backend, docker-compose.yml, docker-compose.dev.yml)
├── docs/                    # Architecture diagrams (Mermaid .mmd) and reports
├── agent-chat-ui/           # Frontend (Git submodule)
├── deep-agents-ui/          # Alternative frontend (Git submodule)
├── assets/                  # Screenshots and generated architecture PNGs
├── memories/                # Root-level memory files (optional)
├── langgraph.json           # LangGraph configuration
├── LICENSE                  # MIT License
└── README.md                # This file
```

### Running Tests

```bash
cd backend
python -m pytest tests/ -v --tb=short
```

### Code Quality (from backend/)

```bash
cd backend
# Format code
ruff format .

# Lint code
ruff check .

# Type checking
mypy .
```

### Adding New Tools

1. Create tool in `backend/tools/`
2. Add to appropriate subagent in `backend/agents/subagents.py`
3. Update documentation

### Adding New Subagents

1. Define subagent in `backend/agents/subagents.py`
2. Create system prompt in `backend/config/subagent_prompts.py`
3. Add tools to subagent definition

---

### API Documentation

- FastAPI docs: `http://localhost:8000/docs` (when running FastAPI backend)
- LangGraph Platform API: See [LangGraph documentation](https://langchain-ai.github.io/langgraph/)


---

## Troubleshooting

### Common Issues

#### 1. "No LLM provider available"

**Solution**: Configure at least one LLM provider in `backend/.env`:
- Set `OPENROUTER_API_KEY` (recommended)
- Or install and run Ollama locally
- Or set another provider's API key

#### 2. "ModuleNotFoundError: No module named 'backend'" or "No module named 'config'"

**Solution**: The backend uses root-based imports. Always run from the **project root**: `python backend/run.py` or `PYTHONPATH=. uvicorn backend.api.main:app`. Do not run `python run.py` from inside `backend/`.

#### 3. "BlockingError: Blocking call to os.getcwd"

**Solution**: The backend uses `PROJECT_ROOT` (derived from `__file__`) instead of `os.getcwd()` for reports, memories, and working directories, so this error should no longer appear when using `langgraph dev`. If you still see blocking errors from other code:
- For development: use `langgraph dev --allow-blocking`
- For deployment: set `BG_JOB_ISOLATED_LOOPS=true`

#### 4. "Request too large" error (Groq)

**Solution**: 
- Use OpenRouter instead (higher limits)
- Or upgrade Groq tier
- Or set `MAX_TOKENS_PER_REQUEST=5500` for Groq free tier

#### 5. Frontend can't connect to backend

**Solution**: 
- Make sure `langgraph dev` is running on `http://localhost:2024`
- Check `agent-chat-ui/.env.local` has correct `NEXT_PUBLIC_API_URL`
- Verify CORS settings in `backend/config/settings.py`
