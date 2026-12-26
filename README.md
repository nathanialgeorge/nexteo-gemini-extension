# NextEO for Gemini CLI

Official Gemini CLI extension for [NextEO](https://www.nexteo.ai). It connects Gemini CLI to the NextEO remote MCP server at `https://api.nexteo.ai/mcp`.

**Plans:** NextEO MCP access is included on every NextEO plan, including Free. Your plan sets the request limits, and each website returns the data its own plan includes.

## Install

```bash
gemini extensions install https://github.com/nathanialgeorge/nexteo-gemini-extension
```

Restart Gemini CLI after installing.

## Sign in

NextEO uses OAuth. The first time Gemini CLI connects, it opens your browser so you can sign in to NextEO and approve access. No API key is needed.

If the connection is not signed in yet, run `/mcp auth nexteo` inside Gemini CLI.

## Check the connection

Run `/mcp list` inside Gemini CLI. The `nexteo` server should be listed with its tools.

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
