# Changelog

## 1.0.0

- Initial Agent Skills package for the repository's implemented FAQ API.
- Documented setup, configuration, routes, service behavior, and security limitations.
- Packaged only skill instructions and references; no application files or executable scripts.

## Validation checklist

- [x] `SKILL.md` uses YAML frontmatter with required `name` and `description`.
- [x] Skill name `smarthelp-ai-faq` matches the package directory and uses lowercase letters and hyphens.
- [x] Referenced files are relative to the skill root and included in the package.
- [x] Documented routes and behavior were checked against the application source.
- [x] No secrets, tokens, private URLs, or customer data are included.
- [ ] Manually test against a configured MongoDB/Ollama environment.
- [ ] Test discovery and API workflows in Claude Code, Codex, and Cursor.
- [ ] Submit the ZIP to Agensi and complete its review/listing flow.
