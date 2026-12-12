# Uiuno Skills

Skills that teach AI agents to work with [Uiuno](https://uiuno.com), the shadcn/ui workspace for humans and AI agents. With them, your agent finds components on Uiuno, installs them into your project with the shadcn CLI, and publishes and changes components in your own registries.

| Skill                                              | What your agent does with it                                                                                |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [`uiuno-registry`](skills/uiuno-registry/SKILL.md) | Finds and installs components from Uiuno registries, with access tokens, and publishes and changes your own |

## Install

Pick the way that fits your agent. Every method installs the same skill.

### skills CLI

Works with Claude Code, Codex, Cursor, Grok Build, GitHub Copilot, Gemini CLI, OpenCode and [many more agents](https://github.com/vercel-labs/skills#supported-agents).

```bash
npx skills add https://uiuno.com
```

Add `-a claude-code` (or `codex`, `grok`, `github-copilot`, `gemini-cli`, `opencode`) to pick the agent, and `-g` to install it for every project. `npx skills add uiuno-labs/skills` installs the same skill from this repository.

### Claude Code

```bash
claude plugin marketplace add uiuno-labs/skills
claude plugin install uiuno@uiuno-labs
```

Or in Claude Code, run `/plugin marketplace add uiuno-labs/skills`, then `/plugin install uiuno@uiuno-labs`.

### GitHub CLI

```bash
gh skill install uiuno-labs/skills uiuno-registry
```

Add `--agent claude-code` (or another agent) to pick the agent. Needs GitHub CLI 2.90 or later.

### Gemini CLI

```bash
gemini extensions install https://github.com/uiuno-labs/skills
```

### Uiuno CLI

`npx uiuno init` sets up your project for Uiuno and offers to install the skill for the agent you connect.

### By hand

Download [`SKILL.md`](https://uiuno.com/.well-known/agent-skills/uiuno-registry/SKILL.md) into your agent's skills folder:

| Agent                                     | Folder                             |
| ----------------------------------------- | ---------------------------------- |
| Claude Code                               | `~/.claude/skills/uiuno-registry/` |
| Codex, Cursor, GitHub Copilot, Gemini CLI | `~/.agents/skills/uiuno-registry/` |

For claude.ai, download the [ZIP](https://uiuno.com/.well-known/agent-skills/uiuno-registry/uiuno-registry.zip) and upload it under **Customize → Skills**.

## Try It

Ask your agent:

- "Install @acme/button from Uiuno."
- "Find a pricing table on Uiuno and add it to the landing page."
- "Publish this component to my @acme registry on Uiuno."
- "Add a loading state to @acme/button and save it to Uiuno."

Private and premium components need an [access token](https://uiuno.com/docs/get-started/access-tokens). Publishing needs a **Read and write** token, and works best with [Uiuno's MCP server](https://uiuno.com/docs/agents/mcp) connected.

## Updates

Run `npx skills update`, `gh skill update` or `claude plugin update uiuno@uiuno-labs`, depending on how you installed it.

## License

MIT
