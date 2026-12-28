# NextEO for Gemini CLI

Official Gemini CLI extension for [NextEO](https://www.nexteo.ai). It connects Gemini CLI to the NextEO remote MCP server at `https://api.nexteo.ai/mcp`.

**Plans:** NextEO MCP access is included on every NextEO plan, including Free. Your plan sets the request limits, and each website returns the data its own plan includes.

## Install

```bash
gemini extensions install https://github.com/nathanialgeorge/nexteo-gemini-extension
```

Restart Gemini CLI after installing.

## Sign in

NextEO uses OAuth, so no API key is needed. Inside Gemini CLI, run:

```text
/mcp auth nexteo
```

Choose **Yes** when Gemini CLI asks to open your browser, then sign in to NextEO and approve access.

## Check the connection

Run `/mcp list` inside Gemini CLI. After you sign in, `nexteo` shows as Ready with its tools. Before that, it shows as Disconnected.

## Update

```bash
gemini extensions update nexteo
```

## Links

- Website: https://www.nexteo.ai
- Connect AI guide: https://www.nexteo.ai/connect-ai
- MCP endpoint: https://api.nexteo.ai/mcp

## License

MIT
