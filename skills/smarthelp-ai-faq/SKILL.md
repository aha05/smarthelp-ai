---
name: smarthelp-ai-faq
description: Operate and troubleshoot the SmartHelp AI offline FAQ helpdesk through its FastAPI endpoints. Use when listing or adding FAQs, asking a support question, or checking this project's FAQ, MongoDB, embeddings, or Ollama integration.
compatibility: Works with coding agents that support Agent Skills and HTTP requests (for example Claude Code, Codex, and Cursor). For API calls, the SmartHelp service and its configured MongoDB must be running; Ollama is needed only for fallback answers.
---

# SmartHelp AI FAQ

Use this skill to work with the existing SmartHelp AI service. It sends HTTP requests to the project's FastAPI API; it does not run the application, manage MongoDB, or call Ollama directly.

## Capabilities

- List the service's stored FAQs.
- Add an FAQ when the user explicitly asks you to.
- Ask the service a question and report the returned answer and source.
- Help diagnose service startup, configuration, FAQ search, and Ollama fallback issues.

Do not claim the service supports FAQ updates/deletion, authentication, or an agent-facing management CLI. Do not edit application code unless the user separately requests code changes.

## Prerequisites

- The API is running, typically at `http://127.0.0.1:8000`.
- MongoDB is reachable using the application's `MONGO_URL` and `DB_NAME`.
- `OLLAMA_URL` and `OLLAMA_MODEL` are configured and the Ollama server is reachable for AI fallback. A matched FAQ does not require Ollama.
- The application dependencies are installed. See [setup and architecture](references/setup-and-architecture.md).

## Workflow

1. Determine the user's requested operation and the API base URL. Use `http://127.0.0.1:8000` only when no other address was provided.
2. Read [the API reference](references/api.md) for request fields and response behavior.
3. Use `GET /faq/` to inspect existing entries, or `POST /ask/` to ask a question.
4. Use `POST /faq/` only when the user explicitly requests adding an FAQ. Confirm the question and answer with the user if either is unclear. Never invent business facts.
5. Summarize the API response faithfully. Report connection, HTTP, or application errors instead of claiming success.
6. For failures, follow [troubleshooting and security notes](references/troubleshooting-security.md).

## Inputs and outputs

- FAQ creation input: `question` and `answer` strings; optional `category` string (defaults to `"general"`) and `tags` array of strings.
- Ask input: JSON object with a `question` string.
- FAQ listing output: up to 100 stored FAQ documents. The current endpoint also returns stored embedding vectors.
- Ask output: `answer`, `source` (`embedding_db` or `ollama_ai`), and `category`.

Validate that required input is present before sending a request. Do not send sensitive or personal data unless the user confirms that the configured service is appropriate for it.

## Commands

Replace the base URL and JSON values as appropriate. These examples use `curl`; in Windows PowerShell, invoke `curl.exe` to avoid the `curl` alias for `Invoke-WebRequest`. No skill-specific package or script is needed.

List FAQs:

```sh
curl -sS "http://127.0.0.1:8000/faq/"
```

Ask a question:

```sh
curl -sS -X POST "http://127.0.0.1:8000/ask/" \
  -H "Content-Type: application/json" \
  -d '{"question":"How do I reset my password?"}'
```

Add an FAQ only on explicit user request:

```sh
curl -sS -X POST "http://127.0.0.1:8000/faq/" \
  -H "Content-Type: application/json" \
  -d '{"question":"How do I reset my password?","answer":"Use the password reset link on the sign-in page.","category":"account","tags":["password","account"]}'
```

## Error handling and security

- Check the HTTP status and response body. The current API may return a successful HTTP response containing an `"AI Error: ..."` answer when Ollama fails; do not present that text as a generated answer.
- `POST /ask/` currently expects `question` but has no request schema; a missing or invalid value can cause an application error.
- This project has no API authentication or authorization. Only call a trusted, intended service endpoint. Do not expose it publicly or send credentials in commands, prompts, examples, or logs.
- FAQ listing returns embedding vectors and is limited to 100 records. Avoid dumping or retaining full listings when a specific item or summary is sufficient.
- Never infer that a question was stored or answered unless the API response supports that conclusion.

## Examples

- “Show me the FAQs in my local SmartHelp instance.” → call `GET /faq/` and summarize the returned question, answer, and category without reproducing embedding vectors.
- “Ask SmartHelp whether returns are accepted.” → call `POST /ask/`; report its answer and whether it came from `embedding_db` or `ollama_ai`.
- “Add this approved FAQ to SmartHelp: …” → verify the provided question and answer, then call `POST /faq/` and report the returned ID.
- “Why are questions falling back to Ollama?” → inspect the API result and use the troubleshooting reference; do not claim the model or database is healthy without evidence.
