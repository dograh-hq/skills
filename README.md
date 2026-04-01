# Dograh Skills

[Agent Skills](https://github.com/anthropics/skills) that teach AI coding assistants (Claude Code, Cursor, etc.) how to build with [Dograh](https://github.com/dograh-hq/dograh) — the open-source voice AI platform for building and deploying conversational AI agents.

## Available skills

| Skill | Description |
|---|---|
| `dograh` | Build voice AI agents, trigger outbound calls, run campaigns, and process results via webhooks using the Dograh API |

## Installation

### Cursor plugin

```
/add-plugin dograh
```

### Skills CLI

```bash
npx skills add dograh-hq/skills --skill "dograh"
```

### Manual

Clone this repo and symlink the skill into your agent's skills directory:

```bash
git clone https://github.com/dograh-hq/skills.git
ln -s $(pwd)/skills/dograh ~/.claude/skills/dograh
```

## Prerequisites

- A running Dograh instance ([self-hosted](https://docs.dograh.com/deployment/docker) or [hosted](https://app.dograh.com))
- A Dograh API key (create one in **Settings > API Keys**)
- A configured telephony provider for outbound calls (Twilio, Vonage, etc.)

## Resources

- [Dograh Documentation](https://docs.dograh.com)
- [Dograh GitHub](https://github.com/dograh-hq/dograh)
- [API Reference](https://docs.dograh.com/api-reference/overview)
