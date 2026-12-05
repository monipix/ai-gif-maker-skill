# Monipix GIF Maker (`monipix-gif-maker`)

Turn MP4, MOV, WebM, and MKV video clips into crisp animated GIFs with custom FPS and width using Monipix GIF Maker.

Powered by **Monipix** Remote MCP (`https://gif-maker.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-gif-maker-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-gif-maker-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-gif-maker": {
      "url": "https://gif-maker.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Turn seconds 2 to 7 of this video into a smooth 15 FPS, 480px animated GIF`
- `Convert the first 8 seconds of this screen recording into a crisp 640px demo GIF`
- `Make a compact 3-second 10 FPS reaction GIF at 320px wide from 10s to 13s`

## Links
- Product page: https://monipix.com/tools/video-to-gif
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
