# Codex Adapter

Use the core `SKILL.md` instructions as the source of truth.

- Keep `name: a28-web-tester` unchanged so `$a28-web-tester` continues to work.
- Keep `agents/openai.yaml`; it is Codex/OpenAI UI metadata.
- Prefer available Codex browser, Playwright, shell, screenshot, and MCP tools for runtime evidence.
- Follow Codex sandbox and approval rules before installing Playwright browsers or dependencies.
- Report unavailable browser coverage explicitly instead of silently substituting static inspection.
