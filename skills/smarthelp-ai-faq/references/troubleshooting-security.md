# Troubleshooting and security

## Troubleshooting

1. **Connection refused or timeout:** Check that Uvicorn is running, confirm its host and port, and use the correct base URL.
2. **API startup or FAQ requests fail:** Verify `MONGO_URL` and `DB_NAME`, and confirm the MongoDB server is reachable. The application opens its MongoDB client during import.
3. **Slow first FAQ request or model loading failure:** `app/utils/embeddings.py` loads the `all-MiniLM-L6-v2` model at import time. Check installed dependencies and model availability; the first download may need network access.
4. **Questions use `ollama_ai`:** The top FAQ match may be below the fixed `0.75` threshold. Check that the FAQ exists and has an embedding; adding semantically relevant FAQ wording may help. Do not promise that a match will be selected.
5. **Fallback returns an `AI Error: ...` string:** The Ollama client catches exceptions and returns this text; the route may still return it inside a normal answer response. Check `OLLAMA_URL`, `OLLAMA_MODEL`, and Ollama availability, then report the failure clearly.
6. **Question request errors:** Send JSON containing a string `question`. The ask route does not currently validate the payload with a schema.

Do not silently treat an empty response, an error body, or an `"AI Error: ..."` value as a valid generated answer.

## Security and privacy

- The API has no authentication or authorization in the inspected code. Do not expose it to untrusted networks; use only the endpoint the user intended.
- Do not add credentials to curl commands, shell history, chat, logs, skill files, or examples. Configuration secrets belong in the application's private environment.
- Do not submit personal, customer, or confidential FAQ content without user authorization and confirmation that the selected service is approved for that data.
- `GET /faq/` exposes stored FAQ fields and embedding vectors and returns at most 100 records. Request only what is needed and avoid reproducing vectors in summaries.
- Ollama is configured as a local HTTP client target by the application, but actual endpoint location and network exposure depend on environment configuration. Never assume a configured endpoint is private or trusted without checking.
- This skill does not perform API authentication, redact stored data, or validate the service's deployment security.
