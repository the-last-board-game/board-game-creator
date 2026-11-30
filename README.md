# Board Game Creator

Create, test, and play original board games right in chat. Start from scratch or a template, customize the rules and tile art, and try your game on an interactive 36-tile board. When it is ready, share a link to play with friends online—or bring it to the table on [The Last Board Game](https://thelastboardgame.com) set.

- **Remote MCP Endpoint:** `https://mcp.thelastboardgame.com/mcp` (Streamable HTTP + OAuth 2.1 with Dynamic Client Registration; guest playtesting and creation supported without an account)
- **Inline Interactive Board:** Supports **MCP Apps** (`ui://lastgame/studio.html`) in Claude, ChatGPT, Google Antigravity, Cursor, and VS Code
- **Design Studio:** [create.thelastboardgame.com](https://create.thelastboardgame.com) · **Guides:** [create.thelastboardgame.com/guides](https://create.thelastboardgame.com/guides)

---

## Try These Prompts

- *"Create a 4-in-a-row Tic-Tac-Toe game on a 6×6 board where each player gets 2 blocker tiles, and let me play it."*
- *"Remix the Memory board game and give 3 of its pairs special powers."*
- *"Open the last board game I was making so I can playtest it and get a link to play online with my friends."*

---

## Quick Setup

### Claude (Web & Desktop)
Install **Board Game Creator** from the [Claude Connectors Directory](https://claude.ai/directory/board-game-creator), or add `https://mcp.thelastboardgame.com/mcp` under **Settings → Connectors**.

### Google Antigravity
Install **Board Game Creator** from the Agent Marketplace, or via the CLI:
```bash
agy plugin install https://github.com/the-last-board-game/board-game-creator
```

### Cursor
Install **Board Game Creator** from the Cursor Marketplace, or add the remote MCP server to `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "board-game-creator": {
      "url": "https://mcp.thelastboardgame.com/mcp"
    }
  }
}
```

### Claude Code
```bash
claude mcp add --transport http board-game-creator https://mcp.thelastboardgame.com/mcp
```

### Gemini CLI
```bash
gemini extensions install https://github.com/the-last-board-game/board-game-creator
```

### VS Code
Search `@mcp thelastboardgame` in the Extensions view, or add `https://mcp.thelastboardgame.com/mcp` to `.vscode/mcp.json`.

---

## Links & Support

- **Website:** [thelastboardgame.com](https://thelastboardgame.com)
- **Design Studio:** [create.thelastboardgame.com](https://create.thelastboardgame.com)
- **Guides & Documentation:** [create.thelastboardgame.com/guides](https://create.thelastboardgame.com/guides)
- **Privacy Policy:** [thelastboardgame.com/privacy](https://thelastboardgame.com/privacy)
- **Terms of Service:** [thelastboardgame.com/terms](https://thelastboardgame.com/terms)
- **Contact:** [info@thelastboardgame.com](mailto:info@thelastboardgame.com)

Operated by **Fifth Axiom d.o.o.** Manifests and agent skill files in this repository are released under the [MIT License](LICENSE).
