# Claude Adapter

Use the core `SKILL.md` instructions as the source of truth.

- Treat `agents/openai.yaml` as Codex/OpenAI-only metadata.
- Use Claude's available project, artifact, connector, browser, MCP, or tool-use capabilities when configured.
- Do not assume shell, browser, screenshot, or network access unless the Claude environment exposes those tools.
- If browser automation is unavailable, perform source and screenshot review when possible and clearly mark live browser flows as untested.
- Preserve the evidence standard: findings should include observed behavior, reproduction steps, and tested coverage.
