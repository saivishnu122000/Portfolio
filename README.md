# Trip Buddy (Groq edition)

One local app combining lessons 01-15: SQLite + RAG (ChromaDB) + tool calling + local guide + short/long-term memory + Gradio UI, with Groq as the LLM.

## Setup
```bash
cd trip_buddy_groq
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # Windows: copy .env.example .env
# open .env and paste your GROQ_API_KEY
python app.py
```
Open http://127.0.0.1:7860 (first run downloads a ~90 MB embedding model).
With uv instead: `uv run --with-requirements requirements.txt app.py`

## Try
1. `Hi! We're 4 friends from Bengaluru, budget ₹12,000 each. Aman is vegetarian.`
2. `Last March we loved Gokarna, but the overnight bus made Neha sick.`
3. `Always add a 10% buffer for us, we overspend.`
4. `Can we do Goa for 3 nights? What should we do there?`
5. `And for 5 friends?`
6. Click **End chat & save to memory**, restart the app, ask `Plan a 2-night beach trip for us.`

## Files
- `app.py` – the whole app
- `trip_memory.py` – long-term memory + pipeline (unchanged from lesson 12/13)
- `memory_store/` – created on first run (delete to reset)

## Notes
- Default model `llama-3.3-70b-versatile`; change with `GROQ_MODEL`. If you hit rate limits, try `llama-3.1-8b-instant`.
- The MCP server and A2A guide agent were not in the uploaded files, so the tools and local guide run in-process here.
