# fence-mcp

An [MCP](https://modelcontextprotocol.io) server that lets an AI assistant operate `fence`.
`fence` sets up, syncs and tears down an ecosystem of AI agents: the agents, their project repo, the tracker and a worker.

> **You need access to `fence` itself.** This server only runs the `fence` command, and the `mtel-thailand/fence` repo is private.
> Without a checkout of that repo, the server stops with an error.

## Tools

| Tool | What it does |
|---|---|
| `fence_list` | Lists the fences that this machine has used |
| `fence_setup` | Creates or repairs a fence |
| `fence_sync` | Shows changes made outside `fence`, and records them in the state |
| `fence_teardown` | Deletes the agents and the worker with their data, and archives the project repo |
| `fence_init` | Creates a new fence repo from an example |
| `fence_bots` | Creates and installs one GitHub App for each agent, with your Chrome |
| `fence_recover` | Pushes state that an earlier run could not push |
| `fence_job` | Reads the output of a long run |

`fence_setup`, `fence_sync` and `fence_teardown` return only the plan. To make the change, the assistant must repeat the fence name in `confirm`.

There is no tool for a full wipe, for `unlock` or for secrets. Do those in a terminal.

## Install

### 1. Install the requirements

You need macOS or Linux, and these programs on your `PATH`:

- Node.js 20 or later
- [OpenTofu](https://opentofu.org/docs/intro/install/) 1.10 or later
- [GitHub CLI](https://cli.github.com), `git`, `jq` and `curl`
- Only for `fence_bots`: Chrome and [browser-harness](https://github.com/browser-use/browser-harness)

On macOS with Homebrew:

```sh
brew install node opentofu gh git jq
```

### 2. Get `fence`

```sh
gh auth login
gh repo clone mtel-thailand/fence ~/fence
```

### 3. Add the server to your MCP client

Replace `/Users/you/fence` with the full path of your checkout. `~` does not work here.

**OpenCode**

```sh
opencode mcp add fence --global --env FENCE_DIR=/Users/you/fence -- npx -y github:mtel-thailand/fence-mcp#v1.0.0
opencode mcp list
```

**Claude Code**

```sh
claude mcp add fence --scope user --env FENCE_DIR=/Users/you/fence -- npx -y github:mtel-thailand/fence-mcp#v1.0.0
claude mcp list
```

**Claude Desktop, Cursor and other clients that use `mcpServers`**

```json
{
  "mcpServers": {
    "fence": {
      "command": "npx",
      "args": ["-y", "github:mtel-thailand/fence-mcp#v1.0.0"],
      "env": { "FENCE_DIR": "/Users/you/fence" }
    }
  }
}
```

### 4. Make your client ask before a change

The `confirm` value prevents accidents. It does not prove that a person approved, because the assistant fills it in.
Make your client ask you before it runs these tools, and do not choose "always allow" for them.

For OpenCode, add this to `~/.config/opencode/opencode.jsonc`. The first `fence` in each name is the server, the second is part of the tool name.

```jsonc
"permissions": [
  { "action": "fence_fence_setup", "resource": "*", "effect": "ask" },
  { "action": "fence_fence_sync", "resource": "*", "effect": "ask" },
  { "action": "fence_fence_teardown", "resource": "*", "effect": "ask" },
  { "action": "fence_fence_init", "resource": "*", "effect": "ask" },
  { "action": "fence_fence_bots", "resource": "*", "effect": "ask" },
  { "action": "fence_fence_recover", "resource": "*", "effect": "ask" }
]
```

OpenCode then also asks before a preview.

### 5. Try it

Ask your assistant: *"List my fences, and show what a sync would change."* `fence_list` returns `none` until this machine has used a fence.

## The state passphrase

Each fence has a passphrase that opens its encrypted state. On macOS, `fence` reads it from the keychain.
On Linux, set `FENCE_PASSPHRASE` in the environment that starts your MCP client. Do not write it in a config file that you share.

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `FENCE_DIR` | none, required | Full path of the `fence` checkout |
| `FENCE_HOME` | `~/.local/state/fence` | Local data of `fence`, and the job logs in `.jobs` |
| `FENCE_MCP_WAIT_MS` | `45000` | How long a tool waits before it answers "still running" |

A run continues when the client disconnects. The job logs contain plans, which can name your repos and settings. Only your user can read them.

## Problems

| Message | What to do |
|---|---|
| `set FENCE_DIR to the full path...` | Correct the path in the client config |
| `tofu: not found`, or `gh`, `jq` | A desktop app often has a shorter `PATH` than your terminal. Add a `PATH` value to the `env` of the server, for example `/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin` |
| `the state passphrase is missing` | See [The state passphrase](#the-state-passphrase) |
| `Job ... is still running` | Ask the assistant to read the job in a minute. Do not start it again |

## Development

```sh
git clone https://github.com/mtel-thailand/fence-mcp && cd fence-mcp
npm ci --ignore-scripts
npm test   # uses a fake fence command
```
