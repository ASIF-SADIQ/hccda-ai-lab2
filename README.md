# Campus Mart Customer Assistant (HCCDA-AI Lab 2)

| | |
|---|---|
| **Name** | ASIF SADIQ |
| **Roll number** | YOUR ROLL NUMBER |
| **Class** | HCCDA-AI, Batch 02 |

## What it does
An AI customer assistant for Campus Mart supermarket built with LangChain, combining local RAG and an MCP tool.

- **`search_policy`** (RAG tool): chunks `data/store_policy.txt` (300 characters, 50-character overlap), stores embeddings in `InMemoryVectorStore`, and retrieves the top 3 matching sections.
- **`check_stock`** (MCP tool): hosted by `stock_server.py` via FastMCP to look up item availability, pack size, shelf quantity, and price in Rs.
- **Agent** (`agent.py`): routes each query to `search_policy`, `check_stock`, both tools for multi-part questions, or refuses with *"I don't know. Please ask at the customer counter."* when no tool can answer.

## Files
```
data/store_policy.txt   Store policy text (RAG source)
stock_server.py         FastMCP server exposing check_stock
agent.py                RAG setup, MCP client, and 5 test queries
screenshots/            Captured output of the test questions
```

## How to run
Default models in `agent.py`: Ollama (`qwen3.5:4b` for chat, `nomic-embed-text` for embeddings).

```powershell
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama langchain-google-genai
ollama pull nomic-embed-text
ollama pull qwen3.5:4b
python agent.py
```

To use Gemini instead, switch `CHAT_PROVIDER` / `CHAT_MODEL` (and embeddings if needed) in `agent.py` and set `GOOGLE_API_KEY`.

## Expected behaviour
| # | Question | Tools used |
|---|---|---|
| 1 | Can I return an opened packet of biscuits? | `search_policy` |
| 2 | Is rice in stock, and what is its price? | `check_stock` |
| 3 | My order is Rs. 2,500. Is home delivery free? | `search_policy` |
| 4 | Is milk available, and can I pay with JazzCash? | `check_stock` + `search_policy` |
| 5 | Who is the owner of Campus Mart? | none: "I don't know. Please ask at the customer counter." |
