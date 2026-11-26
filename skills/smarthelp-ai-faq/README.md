# SmartHelp AI FAQ Skill

An Agent Skills-format skill for coding agents working with the existing SmartHelp AI FAQ API. It describes the API that this repository implements; it does not bundle or install the application.

## Contents

- `SKILL.md` — activation metadata and actionable operating instructions.
- `references/api.md` — routes, request/response behavior, and examples.
- `references/setup-and-architecture.md` — dependencies, configuration, and component overview.
- `references/troubleshooting-security.md` — observed limitations, diagnosis steps, and safe use.
- `CHANGELOG.md` — skill version history.

There are no executable scripts or extra skill dependencies. API examples require `curl` and a running, configured SmartHelp service.

## Install for a local coding agent

Copy the `smarthelp-ai-faq` directory into the workspace's skills directory for your agent:

| Agent | Workspace skill directory |
| --- | --- |
| Claude Code | `.claude/skills/smarthelp-ai-faq/` |
| Codex | `.agents/skills/smarthelp-ai-faq/` |
| Cursor | `.cursor/skills/smarthelp-ai-faq/` |

Keep `SKILL.md` at the root of that directory. Restart or reload the agent if it does not discover the skill. Exact skill support and discovery behavior can vary by agent version.

## Use through Agensi

The ZIP at `skills/smarthelp-ai-faq.zip` is arranged with `SKILL.md` at its root. Upload it through Agensi's creator submission flow; listing, review, pricing, and marketplace approval are handled there and are not performed by this repository.

To use marketplace skills, connect the agent to Agensi through its MCP setup flow. The current setup guide is [Agensi's Connect your agent page](https://www.agensi.io/docs/mcp-setup). Marketplace availability is subject to Agensi review and publication.

## Test

1. Validate the package and frontmatter with the checklist in [the changelog](CHANGELOG.md) and manually review its files.
2. Start the API with valid MongoDB and model configuration, then try the documented `curl` examples in `SKILL.md`.
3. Install the skill in one supported coding agent and ask it to list FAQs, ask a question, and add an FAQ only after explicit instruction.
4. Verify the agent reports HTTP errors and AI fallback errors accurately.

The skill cannot make the application functional if MongoDB, the embedding model, or Ollama is unavailable. See [troubleshooting](references/troubleshooting-security.md).
