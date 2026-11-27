# Curation Space plugin

Curation Space is where people keep the links they would recommend, in named, ordered collections called curations, with a note in their own words beside each link. This plugin connects Claude Code or Codex to your Curation Space account, so your agent can work there as you.

It contains:

- **The Curation Space MCP server**, a remote server at `https://mcp.curation.space/mcp`. Through it your agent can create and edit curations, add, annotate, and order links, search public curations, keep a curation current from a feed or sitemap, and set up delivery by email, text, phone call, webhook, or agent.
- **Two skills**, written instructions that teach the agent the common jobs:
  - `curate-links` turns a pile of links into curations, or saves them into ones you already have.
  - `set-up-delivery` has new links delivered to you on a schedule you choose.

The plugin runs nothing on your computer. Its only connection is to the MCP server above, and it holds no keys or tokens.

## Signing in

The first time your agent uses Curation Space, it opens a browser window. Sign in to Curation Space there and approve access. Your agent then acts as you, and sees and changes only what your account can.

The server accepts only its own OAuth sign-in. Curation Space API keys and website sessions don't work with it.

## Install in Claude Code

```sh
claude plugin marketplace add mpsuesser/curation-space-plugin
claude plugin install curation-space@curation-space
```

Then run `/mcp` in Claude Code, choose `curation-space`, and sign in.

To try the plugin for one session without installing it, clone this repository and start Claude Code with `claude --plugin-dir ./curation-space-plugin`.

## Install in Codex

Codex speaks the server's MCP revision, 2026-07-28, only with its `mcp_2026_07_28` feature turned on. Turn it on once, in `~/.codex/config.toml`:

```toml
[features]
mcp_2026_07_28 = true
```

Then add this repository as a marketplace and install the plugin:

```sh
codex plugin marketplace add mpsuesser/curation-space-plugin
codex plugin add curation-space@curation-space
```

The first time Codex uses Curation Space, it opens your browser so you can sign in.

Without the feature, Codex fails to connect with the error "MCP-Protocol-Version header is required."

## Files

| File | Read by |
| --- | --- |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude Code |
| `.claude-plugin/marketplace.json` | Claude Code, to install from this repository |
| `plugin.json`, `mcp.json` | Codex and other Agent Plugins hosts |
| `.agents/plugins/marketplace.json` | Codex, to install from this repository |
| `skills/` | both |

## Help

Questions and problems: email [support@curation.space](mailto:support@curation.space), or ask your agent to send feedback to Curation Space with its `submit_feedback` tool.

## License

MIT. See [LICENSE](LICENSE). The license does not cover the Curation Space name or icon.
