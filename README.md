# React MotionKit MCP server

<img src="icon-256.png" alt="React MotionKit" width="96" height="96" />

The official MCP server of [React MotionKit](https://reactmotionkit.com/?utm_source=github&utm_medium=mcp-directory&utm_campaign=lancio-dic):
animated React components, effects and page sections for shadcn/ui, built for product UI
(settings, tables, forms, overlays, dashboards).

Your AI assistant uses it to find the right piece for a need, plan a whole page, read props and
usage, and get the exact install command. Pieces are then installed as source with the shadcn CLI
(`npx shadcn@latest add @motionkit/<name>`), so the project gets the real, tested code instead of
a lookalike written from memory.

- **Endpoint:** `https://mcp.reactmotionkit.com/mcp` (remote, Streamable HTTP)
- **Auth:** none needed. An optional token only tells the server which pieces your plan includes.
- **Read-only:** every tool is read-only and idempotent. The server never returns component source.

## Tools

| Tool | What it does |
| --- | --- |
| `search_components` | Find components, effects and sections for a need, in English or Italian ("animated combobox", "tabella fatture con selezione"). Each result says why it matched and which plan it needs. Filters: category, context, kind, plan. |
| `recommend_for_page` | Plan a page ("settings page for a SaaS", "pricing page"): each part in page order, its role, the piece, alternatives and the plan it needs. |
| `get_component` | Everything needed to use one piece: when to use it, props, presets, temperament, keyboard map, reduced-motion behaviour, a usage example, docs link and the install command for its namespace. |
| `get_guidelines` | Rules for assistants: install, motion, temperament, palette (shadcn tokens), composition, reduced motion, frameworks, plans. |

## Free and Pro

- **Without a token** everything works: search, page plans, guidelines and full component cards
  for the whole catalog. Each answer says whether a piece is Free (`@motionkit`, install with no
  account) or needs a paid plan (`@motionkit-pro`).
- **With your token** (`Authorization: Bearer rmk_...`, created in your
  [dashboard](https://reactmotionkit.com/dashboard?utm_source=github&utm_medium=mcp-directory&utm_campaign=lancio-dic))
  answers also say "included in your plan" or which upgrade a piece needs. Pro source is
  downloaded only by the shadcn CLI from the licensed registry, never through the MCP server.

Keep the token in the `MOTIONKIT_TOKEN` environment variable. Never paste it into a config file
you commit.

## Install

### Claude Code

```bash
claude mcp add --transport http motionkit https://mcp.reactmotionkit.com/mcp
```

With the optional token, add it to `.mcp.json` at the project root instead (the value is read from
the environment):

```json
{
  "mcpServers": {
    "motionkit": {
      "type": "http",
      "url": "https://mcp.reactmotionkit.com/mcp",
      "headers": { "Authorization": "Bearer ${MOTIONKIT_TOKEN}" }
    }
  }
}
```

### Cursor

`.cursor/mcp.json` in the project, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "motionkit": {
      "url": "https://mcp.reactmotionkit.com/mcp",
      "headers": { "Authorization": "Bearer ${env:MOTIONKIT_TOKEN}" }
    }
  }
}
```

Drop the `headers` block to connect without a token.

### VS Code (GitHub Copilot)

```bash
code --add-mcp '{"name":"motionkit","type":"http","url":"https://mcp.reactmotionkit.com/mcp"}'
```

Or `.vscode/mcp.json`, which asks for the optional token once and stores it securely:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "motionkit-token",
      "description": "MotionKit token (optional, from your dashboard)",
      "password": true
    }
  ],
  "servers": {
    "motionkit": {
      "type": "http",
      "url": "https://mcp.reactmotionkit.com/mcp",
      "headers": { "Authorization": "Bearer ${input:motionkit-token}" }
    }
  }
}
```

### Windsurf / Devin Desktop

```bash
devin mcp add -s user motionkit https://mcp.reactmotionkit.com/mcp
```

Or in `.devin/mcp_config.json` (project) or `~/.config/devin/mcp_config.json` (user):

```json
{
  "mcpServers": {
    "motionkit": {
      "url": "https://mcp.reactmotionkit.com/mcp",
      "transport": "http",
      "headers": { "Authorization": "Bearer ${env:MOTIONKIT_TOKEN}" }
    }
  }
}
```

Older Windsurf builds read `~/.codeium/windsurf/mcp_config.json` with `"serverUrl"` instead of
`"url"`.

### Codex

```bash
codex mcp add motionkit --url https://mcp.reactmotionkit.com/mcp --bearer-token-env-var MOTIONKIT_TOKEN
```

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → Add custom connector, URL `https://mcp.reactmotionkit.com/mcp`. No
sign-in needed.

### stdio-only clients

```bash
npx -y mcp-remote@0.16.7 https://mcp.reactmotionkit.com/mcp
```

## Before installing pieces

The assistant installs with the shadcn CLI, so the project needs a `components.json`
(`npx shadcn@latest init`, React 19, Tailwind CSS v4) with the MotionKit registry:

```json
{
  "registries": {
    "@motionkit": "https://reactmotionkit.com/r/{name}.json"
  }
}
```

Pro pieces also need the `@motionkit-pro` registry and the token: see the
[installation guide](https://reactmotionkit.com/docs/installation?utm_source=github&utm_medium=mcp-directory&utm_campaign=lancio-dic).
Running `npx shadcn@latest mcp init` next to this server adds the shadcn MCP server, which
installs from the same registries.

## Example prompts

- "Add an animated combobox to my settings page for picking the account's country."
- "Find a MotionKit component for a sortable invoices table with row selection and add it to
  `app/invoices`."
- "Plan a settings page for a SaaS dashboard with MotionKit pieces and tell me which ones my plan
  includes."
- "I need a toggle for notification preferences that feels playful but stays calm in a back
  office. What should I use and how do I install it?"
- "Read the MotionKit guidelines and set one temperament for the whole app."

## Privacy and limits

The server is read-only and stateless, with no analytics and no accounts. Search queries with no
result are logged (first 120 characters) to improve search. Tokens are never logged and are sent only to
the MotionKit plan endpoint. Requests are rate limited per IP. Privacy policy:
[reactmotionkit.com/legal/privacy](https://reactmotionkit.com/legal/privacy).

## Links

- [Use MotionKit with AI](https://reactmotionkit.com/use-with-ai?utm_source=github&utm_medium=mcp-directory&utm_campaign=lancio-dic)
- [MCP guide for Claude Code, Cursor and Codex](https://reactmotionkit.com/docs/guides/ai-assistants-mcp?utm_source=github&utm_medium=mcp-directory&utm_campaign=lancio-dic)
- [Components](https://reactmotionkit.com/docs?utm_source=github&utm_medium=mcp-directory&utm_campaign=lancio-dic)
- [Pricing](https://reactmotionkit.com/pricing?utm_source=github&utm_medium=mcp-directory&utm_campaign=lancio-dic)
- Support: support@reactmotionkit.com
