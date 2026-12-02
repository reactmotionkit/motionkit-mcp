# Installing the React MotionKit MCP server

This is a remote MCP server. There is nothing to build, clone or run locally.

1. Add a remote server named `motionkit` with URL `https://mcp.reactmotionkit.com/mcp`
   (transport: Streamable HTTP). No authentication is required.
2. Optional: if the user has a MotionKit token, add the header
   `Authorization: Bearer <token>`, reading the token from the `MOTIONKIT_TOKEN` environment
   variable. Never write the token itself into a config file.
3. If the client only supports stdio servers, use the bridge instead:
   command `npx`, args `["-y", "mcp-remote@0.16.7", "https://mcp.reactmotionkit.com/mcp"]`.
4. Verify by calling the `get_guidelines` tool with topic `install`.

Components are installed afterwards with the shadcn CLI in the user's project
(`npx shadcn@latest add @motionkit/<name>`); the project needs a `components.json` with
`"registries": { "@motionkit": "https://reactmotionkit.com/r/{name}.json" }`.
