# Djinnletter skill and plugin

[Djinnletter](https://djinnletter.com) delivers newsletters that your AI agent writes. The agent brings the words; Djinnletter keeps the audience, the sender domain, the draft, the approval, the delivery and the numbers. Prepaid by the email, with no monthly fee; the price is on [djinnletter.com](https://djinnletter.com). The first 1,000 are free once you verify a sender domain and confirm your email, once per person.

This repository holds what an agent needs to use it:

- `skills/djinnletter/SKILL.md`: the skill, in the [Agent Skills](https://agentskills.io) format. It describes the REST API, the MCP server and what stays with the person (approving a send, paying).
- A Claude Code plugin that installs the skill and connects the MCP server.
- `server.json`: the entry in the official MCP registry.

## Claude Code

```bash
claude plugin marketplace add DjinnFoundry/djinnletter-skill
claude plugin install djinnletter@djinnfoundry
```

Then run `/mcp` and sign in to Djinnletter in the browser to choose the workspace the agent may use.

Only the skill, without the plugin:

```bash
mkdir -p ~/.claude/skills/djinnletter
curl -fsSL https://raw.githubusercontent.com/DjinnFoundry/djinnletter-skill/main/skills/djinnletter/SKILL.md \
  -o ~/.claude/skills/djinnletter/SKILL.md
```

## Claude.ai and ChatGPT

Add `https://mcp.djinnletter.com/mcp` as a custom connector. You sign in to Djinnletter and choose a workspace; no key is pasted anywhere.

## Other agents

- **MCP:** connect to `https://mcp.djinnletter.com/mcp` (Streamable HTTP) with OAuth, or send a workspace key as `Authorization: Bearer sk_live_...`.
- **Skill:** any client that reads Agent Skills can load `skills/djinnletter/`. OpenClaw users can install it from ClawHub.
- **REST:** the skill is the guide; the API reference is at `https://api.djinnletter.com/api/v1/docs`.

## Source

`SKILL.md` is copied from the Djinnletter product repository on each release. Changes made here directly are overwritten; write to founders@djinnfoundry.com with corrections.

MIT license. Privacy: https://djinnletter.com/privacy.
