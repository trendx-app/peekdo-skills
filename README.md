# Peekdo skills

Agent skill and connector settings for [Peekdo](https://trendx-company.vercel.app/peekdo), the to-do and habit app that sorts tasks into four boxes by urgency and importance.

Your tasks stay in your Peekdo account. The AI only connects to it, after you sign in, and only to your own data.

## Install

```sh
npx skills add trendx-app/peekdo-skills
```

Or as a Claude Code plugin (skill + MCP connector):

```sh
claude plugin marketplace add trendx-app/peekdo-skills
claude plugin install peekdo@peekdo-skills
```

Or add the connector by hand in any MCP client:

- URL: `https://trendx-company.vercel.app/peekdo/mcp`
- Transport: streamable HTTP
- Auth: OAuth (dynamic client registration)

## What's inside

| Path | What |
|---|---|
| `skills/peekdo/SKILL.md` | How an agent should use the Peekdo tools: boxes, ids, dates, confirming before changes, two-step delete |
| `.mcp.json` | The Peekdo MCP server |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |

## Try

- "What's left on my Peekdo list today?"
- "Add 'Call the dentist' to important, not urgent, tomorrow at 3 PM."
- "Mark 'Pay the bill' as done."

## Links

[Support](https://trendx-company.vercel.app/peekdo/support) · [Privacy](https://trendx-company.vercel.app/peekdo/privacy) · [Terms](https://trendx-company.vercel.app/peekdo/terms)

© TrendX. Skill text: MIT License (see `LICENSE`).
