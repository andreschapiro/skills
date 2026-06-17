# ai-skills

Public, tool-agnostic AI skills.

Skills live under `skills/<skill-name>/SKILL.md` so `npx skills add` and compatible tools can discover them.

Includes skills adapted from [Rhys Sullivan's skills repository](https://github.com/RhysSullivan/skills).

## Layout

```text
skills/
  example-skill/
    SKILL.md
```

## Install

Install all skills globally for OpenCode:

```bash
npx -y skills add ~/ai-skills -g --skill '*' -a opencode -y
```

Install for multiple agents:

```bash
npx -y skills add ~/ai-skills -g --skill '*' -a opencode -a claude-code -a codex -y
```

Restart any running agent after adding or changing skills.

## Skills

- **[no-ui-flash](skills/no-ui-flash/SKILL.md)** — stop apps flashing the wrong UI before client data resolves (skeleton-then-login, skeleton-then-empty-state, theme flash): resolve the state at the edge, seed correct paints from a hint cookie, and test the loading window by holding the probe open.
- **[quality-code](skills/quality-code/SKILL.md)** — principles for writing quality full-stack TypeScript: branded types, discriminated unions, end-to-end types, real tests over mocks, OpenTelemetry, picking the right abstractions.
- **[write-better-error-messages](skills/write-better-error-messages/SKILL.md)** — review and rewrite product error messages so users understand what happened, what was preserved, and what to do next. Adapted from Jenni Nadler's Wix UX article "When life gives you lemons, write better error messages."
