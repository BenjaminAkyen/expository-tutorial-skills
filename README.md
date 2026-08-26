# Expository Tutorial Skills

[![skills.sh](https://skills.sh/b/BenjaminAkyen/expository-tutorial-skills)](https://skills.sh/BenjaminAkyen/expository-tutorial-skills)

A portable Agent Skill for creating clear, structured, beginner-friendly educational and technical tutorials.

It is designed for Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, Windsurf, and other agents that support the [Agent Skills format](https://agentskills.io/).

Repository: [BenjaminAkyen/expository-tutorial-skills](https://github.com/BenjaminAkyen/expository-tutorial-skills)

## Included skill

### `expository-tutorial-writer`

Helps an AI agent explain a subject progressively using definitions, examples, procedures, interpretation, limitations, and a concise recap.

## Compatibility

The portable skill is defined in `skills/expository-tutorial-writer/SKILL.md`. It contains no agent-specific instructions.

The optional `agents/openai.yaml` file provides enhanced display metadata for Codex. Other agents can ignore it; it does not restrict the skill to OpenAI products.

## Install

Let the Skills CLI detect the compatible agents installed on your computer:

```sh
npx skills add BenjaminAkyen/expository-tutorial-skills \
  --skill expository-tutorial-writer
```

Install globally for Claude Code:

```sh
npx skills add BenjaminAkyen/expository-tutorial-skills \
  --skill expository-tutorial-writer \
  --agent claude-code \
  --global
```

Install globally for Codex:

```sh
npx skills add BenjaminAkyen/expository-tutorial-skills \
  --skill expository-tutorial-writer \
  --agent codex \
  --global
```

Install globally for both Claude Code and Codex:

```sh
npx skills add BenjaminAkyen/expository-tutorial-skills \
  --skill expository-tutorial-writer \
  --agent claude-code \
  --agent codex \
  --global
```

The Skills CLI supports additional agents. Substitute another supported agent identifier or omit `--agent` to use interactive detection.

## Try it locally

From inside the repository directory:

```sh
npx skills add . --list
npx skills add . \
  --skill expository-tutorial-writer
```

To target Claude Code and Codex during local testing:

```sh
npx skills add . \
  --skill expository-tutorial-writer \
  --agent claude-code \
  --agent codex
```

## Use the skill

Ask the agent in plain language so the request works across compatible agents:

- Use the expository tutorial writer skill to explain feature importance to a beginner.
- Write an expository tutorial about precision and recall, including a worked example.
- Rewrite this draft as an approachable technical tutorial for non-specialists.

Agents that support explicit skill invocation may also use their native invocation syntax. For example, in Codex:

```text
Use $expository-tutorial-writer to explain feature importance to a beginner.
```

## Repository structure

```text
expository-tutorial-skills/
├── LICENSE
├── README.md
└── skills/
    └── expository-tutorial-writer/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

## License

MIT
