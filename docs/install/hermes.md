# Install context-mode v2 on Hermes

Hermes is an MCP-only host: setup registers context-mode's MCP server with Hermes' own command, `hermes mcp add`. Hermes runs no hooks, so setup writes no hooks for it and doctor skips its hook checks. The `ctx_*` tools reach the model as `mcp__context-mode__ctx_search` and friends.

## Install

```sh
npm i -g context-mode
context-mode setup --agents hermes
```

Setup runs `hermes mcp add context-mode` for you: it names the package's `server.mjs` with the absolute node command and pins `CONTEXT_MODE_DATA_DIR` so the server and the `context-mode` CLI share one data root. Hermes stores the entry in its own config file; context-mode never edits that file itself.

Update:

```sh
context-mode upgrade
```

`upgrade` runs the Hermes update (`npm i -g context-mode`, then `context-mode setup --agents hermes`) and keeps the entry pointed at the new package. Restart Hermes after it. To do the steps by hand, run `context-mode setup --print hermes` and follow what it prints.

Check: `context-mode doctor`

## What setup changes

- The `context-mode` MCP entry in Hermes' config, added by `hermes mcp add` (the only write, and it is Hermes' own command that writes it).
- Nothing else: Hermes has no hook file, and the `/ctx-doctor`, `/ctx-stats` and `/ctx-upgrade` skills ship in the npm package's `skills/` folder.

## Verify

```sh
context-mode doctor --agents hermes
hermes mcp list
hermes mcp get context-mode
```

`hermes mcp get context-mode --probe` connects to the server and lists its tools. `context-mode doctor` reports `hook-runs` for Hermes as a warning: the host runs no hooks.

## Remove

```sh
context-mode setup --remove --agents hermes
```

That runs `hermes mcp remove context-mode`.

## Known limits

- No hooks: a large tool result is neither denied nor replaced. The saving comes from the model choosing the `ctx_*` tools and from the instruction block reaching the session via the ADR-0009 path.
- Doctor's `hook-seen` line stays a warning until Hermes' server run records its first journal row for the agent.
- Hermes has no compaction hook channel, so context-mode injects its summary block through the instruction path instead of a host hook.
