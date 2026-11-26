# SmartHelp API reference

The application mounts its routers at `/faq` and `/ask`. With the usual local Uvicorn port, the base URL is `http://127.0.0.1:8000`. The trailing slash shown below matches the registered route paths.

## `GET /faq/`

Returns up to 100 FAQ documents. Each returned entry has an `id` derived from MongoDB's `_id`; the current implementation also returns all other stored fields, including `embedding`.

Example:

```sh
curl -sS "http://127.0.0.1:8000/faq/"
```

## `POST /faq/`

Creates an FAQ and computes an embedding from its `question`.

Request JSON:

```json
{
  "question": "How do I reset my password?",
  "answer": "Use the password reset link on the sign-in page.",
  "category": "account",
  "tags": ["password", "account"]
}
```

`question` and `answer` are required strings. `category` defaults to `"general"` and `tags` defaults to an empty list. A successful response contains the inserted `id` and `"FAQ created with embedding"` message.

Example:

```sh
curl -sS -X POST "http://127.0.0.1:8000/faq/" \
  -H "Content-Type: application/json" \
  -d '{"question":"How do I reset my password?","answer":"Use the password reset link on the sign-in page.","category":"account","tags":["password","account"]}'
```

Creating an entry changes the database. Only do so when explicitly requested and when the question and answer have been supplied or confirmed by the user.

## `POST /ask/`

Accepts a JSON object with a `question` string. The API searches FAQ question embeddings first. If the best similarity is at least `0.75`, it returns that FAQ's answer, `source: "embedding_db"`, and its category (or `"general"`). Otherwise it asks the configured Ollama model and returns `source: "ollama_ai"` and `category: "unknown"`.

Example request and possible response:

```sh
curl -sS -X POST "http://127.0.0.1:8000/ask/" \
  -H "Content-Type: application/json" \
  -d '{"question":"How do I reset my password?"}'
```

```json
{
  "answer": "Use the password reset link on the sign-in page.",
  "source": "embedding_db",
  "category": "account"
}
```

The route currently accepts an untyped dictionary rather than a validated request schema. Always provide a non-empty `question`; missing or invalid input may cause a server error.

The current fallback call passes an empty FAQ context to the prompt builder. The instruction to answer only from context therefore does not provide retrieved FAQ context in this path; do not describe fallback answers as verified against the FAQ collection.

## Not implemented

There are no routes for editing or deleting FAQs, listing one FAQ by ID, authentication, or authorization. Do not imply those operations exist.
