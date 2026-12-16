# Firedrill plugin (retired repository)

[Firedrill](https://firedrill.run) tests web apps with AI users. Each AI user has its own
persona and goal, uses your app in a real browser, on localhost or a deployed address, and
reports what happened, with evidence and next steps. Results are simulated behaviour, not
measured human behaviour, and there is no pass or fail.

The Firedrill skill and coding-agent plugins now live in
[firedrill-tools/firedrill-skills](https://github.com/firedrill-tools/firedrill-skills).
This repository described an earlier Firedrill product and is no longer updated.

## Set up your coding agent

```sh
npx -y @firedrill-run/cli setup
```

It adds Firedrill to Claude Code, Codex, Grok Build (Cursor) and VS Code. Or install by hand:

```sh
npx skills add firedrill-tools/firedrill-skills
claude plugin marketplace add firedrill-tools/firedrill-skills
claude plugin install firedrill@firedrill --scope project
```

If you installed the plugin from this repository, remove it and install the one above.

## MCP server

The hosted MCP server is at `https://mcp.firedrill.run` (Streamable HTTP, sign-in in the
browser, no API key). The manifests left in this repository only add that server, for clients
that installed from here (Gemini CLI, Kiro, OpenCode, Kimi, Grok Build).

## Links

- Web app: [app.firedrill.run](https://app.firedrill.run)
- Docs: [docs.firedrill.run](https://docs.firedrill.run), including
  [Connect a coding agent](https://docs.firedrill.run/agents/setup)
- CLI: [`@firedrill-run/cli`](https://www.npmjs.com/package/@firedrill-run/cli) (command `firedrill`)

## License

See [LICENSE](LICENSE).
