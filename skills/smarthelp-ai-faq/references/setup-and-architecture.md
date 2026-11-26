# Setup and architecture

## Application overview

SmartHelp AI is a FastAPI FAQ helpdesk. It stores FAQs in MongoDB, creates a Sentence Transformers embedding for each question, compares incoming question embeddings against stored entries, and falls back to a locally configured Ollama model when no stored FAQ meets the similarity threshold.

Relevant components:

- `app/main.py` creates the FastAPI application and mounts the FAQ and ask routers.
- `app/routes/faq.py` creates and lists FAQ entries.
- `app/routes/ask.py` delegates questions to semantic search, then to the AI fallback.
- `app/services/search_service.py` reads up to 100 FAQs and accepts the best cosine similarity at or above `0.75`.
- `app/services/ai_service.py` builds a prompt and calls the Ollama client.
- `app/services/ollama_client.py` sends a non-streaming HTTP request to Ollama.
- `app/utils/embeddings.py` loads `all-MiniLM-L6-v2` and creates question vectors.
- `app/database.py` creates the MongoDB client and selects the configured database and `faqs` collection.

## Install and run

The repository's documented dependency command is:

```sh
pip install -r requirements.txt
```

Start Ollama with the selected model if fallback answers are needed, then start the app:

```sh
ollama run llama3
uvicorn app.main:app --reload
```

The project does not include a `.env.example` or a setup script. Set the required configuration in the process environment or a local, untracked `.env` file before starting the API.

## Configuration

`app/config.py` loads dotenv values and reads:

| Variable | Purpose |
| --- | --- |
| `MONGO_URL` | MongoDB connection URI; required to use the FAQ database. |
| `DB_NAME` | MongoDB database name. |
| `OLLAMA_URL` | Ollama HTTP generation endpoint. |
| `OLLAMA_MODEL` | Model name sent in the Ollama request. |
| `DEBUG` | Boolean-like value; enabled only when exactly `True`. |

Do not put real credentials or production values in skill documentation, examples, or source control. The embedding model identifier is fixed in source as `all-MiniLM-L6-v2`; its initial model download may require network access unless the model is already cached.

The lockfile declares Python 3.14. Follow the Python version supported by the installed project dependencies in the target environment.
