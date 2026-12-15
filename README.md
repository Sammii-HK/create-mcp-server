<h1 align="center">init-mcp-server</h1>

<p align="center">
  <strong>Scaffold a working TypeScript <a href="https://modelcontextprotocol.io/">Model Context Protocol</a> server in under a minute.</strong><br>
  Answer three prompts, get a typed stdio server with example tools, dependencies installed and a first Git commit.
</p>

<p align="center">
  <a href="LICENCE"><img alt="Licence: MIT" src="https://img.shields.io/badge/licence-MIT-blue.svg"></a>
  <img alt="Node 18 or later" src="https://img.shields.io/badge/node-%3E%3D18-339933.svg">
  <img alt="TypeScript" src="https://img.shields.io/badge/built%20with-TypeScript-3178c6.svg">
  <img alt="Generates MCP SDK 1.x projects" src="https://img.shields.io/badge/generates-%40modelcontextprotocol%2Fsdk%201.x-6f42c1.svg">
</p>

<p align="center">
  <img src="docs/media/scaffold.gif" alt="Terminal recording: running init-mcp-server demo-server, answering the prompts, picking all four example tools and watching dependencies install" width="760">
</p>

<p align="center"><sub>Recorded from a local build of this repository. The prompts, output and file list are the real ones.</sub></p>

> The repository is called `create-mcp-server`; the package and the command are called `init-mcp-server`. See [Install and run](#install-and-run) for what that means in practice.

## What it generates

A new folder containing a minimal MCP server that speaks over **stdio**, which is the transport Claude Code, Claude Desktop and most other local MCP clients launch:

- TypeScript project with strict compiler settings, using the official [`@modelcontextprotocol/sdk`](https://www.npmjs.com/package/@modelcontextprotocol/sdk) (`^1.32.2`) and [`zod`](https://zod.dev/) (`^4.6.6`) for input schemas
- Up to four example tool files for you to keep, edit or delete (six MCP tools in total if you pick them all)
- `npm run dev` (tsx watch, restarts on change), `npm run build` (tsc) and `npm start`
- A generated `README.md` with `.mcp.json` and Claude Desktop configuration snippets
- `.gitignore`, dependencies installed, and a Git repository with an initial commit

## Install and run

Run it from a clone. That is what was used to produce everything in this README:

```bash
git clone https://github.com/Sammii-HK/create-mcp-server.git
cd create-mcp-server
npm ci
npm run build
node dist/index.js my-server
```

Run that last command from the directory where you want the new `my-server` folder to appear. If you want a short command on your path, `npm link` in the clone exposes `init-mcp-server` (not tested here).

**About npm.** A package called `init-mcp-server` exists on npm, but only as version `1.0.0`. This repository is at `1.1.0` and has not been published, so `npx init-mcp-server` currently fetches the older release rather than the code described here. Once `1.1.0` is published the quick start will be `npx init-mcp-server my-server`.

Node 18 or later is required (`engines` in `package.json`).

## Quick start

```bash
node dist/index.js demo-server        # from your clone, as above
```

The CLI asks two more questions: a description, and which example tools to include (space toggles, enter confirms). Then:

```bash
cd demo-server
npm run build                         # compile to dist/
npm run dev                           # or: run with auto-reload
```

`npm run dev` is for watching in a terminal. Piping a JSON-RPC line into it made `tsx watch` print "Return key Restarting..." because it treats a newline on stdin as a restart request, so point MCP clients at the compiled `dist/index.js` instead.

Project names are 1 to 214 lowercase letters, numbers or hyphens and must start with a letter or number. The generator only creates a **new** child directory; it refuses to touch an existing directory or symlink.

If you leave out the name, it is the first prompt (default `my-mcp-server`).

## Options and example tools

There are no command-line flags. Everything is chosen interactively.

| Prompt | Notes |
|--------|-------|
| Project name | Skipped if given as the first argument. Same validation either way. |
| Description | Written to the generated `package.json` and `README.md`. Default: `An MCP server`. |
| Example tools | `hello` and `calculator` are pre-selected. `notes` and `summarise` are optional. |

| Example | MCP tools it registers | What it demonstrates |
|---------|------------------------|----------------------|
| `hello` | `hello` | The smallest possible tool: no parameters |
| `calculator` | `add`, `multiply` | Zod input schemas and validation of numbers |
| `notes` | `create-note`, `list-notes` | Server-side state (an in-memory `Map`, lost on restart) |
| `summarise` | `summarise` | An optional parameter with a default (`maxPoints`, default 5). It returns the first N sentences; it does not call a model. |

**Package manager.** Dependencies are installed with the package manager that launched the CLI: `pnpm` when started through `pnpm dlx` (detected from `npm_config_user_agent`), otherwise `npm`. For pnpm the generator also writes a `pnpm-workspace.yaml` that approves esbuild's build script, which `tsx` needs.

**If something fails.** If installation fails, the generated files are kept and the CLI tells you to run the install yourself. If Git is unavailable or cannot commit, it prints a note and skips the initial commit.

## Generated project structure

This is the exact listing from the recording above, with all four examples selected:

```text
demo-server/
├── .git/                     initial commit
├── .gitignore                node_modules/, dist/, .env, *.tsbuildinfo
├── README.md                 how to run it and connect a client
├── package-lock.json
├── package.json              scripts: build, start, dev
├── tsconfig.json             ES2022, strict, output to dist/
└── src/
    ├── index.ts              creates the McpServer, registers tools, connects stdio
    └── tools/
        ├── hello.ts
        ├── calculator.ts
        ├── notes.ts
        └── summarise.ts
```

`src/index.ts` is short enough to read in one go:

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { registerHello } from "./tools/hello.js";
// ...one import per selected example

const server = new McpServer({ name: "demo-server", version: "0.1.0" });

// Register tools
registerHello(server);
// ...

// Start server
const transport = new StdioServerTransport();
await server.connect(transport);
```

## Add your own tool

Create a file in `src/tools/` that exports a register function:

```ts
// src/tools/shout.ts
import { z } from "zod";
import type { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";

export function registerShout(server: McpServer) {
  server.tool(
    "shout",
    "Upper-case some text",
    { text: z.string().describe("The text to shout") },
    async ({ text }) => ({
      content: [{ type: "text", text: text.toUpperCase() }],
    })
  );
}
```

Then import and call it in `src/index.ts`:

```ts
import { registerShout } from "./tools/shout.js";
// ...
registerShout(server);
```

Rebuild (`npm run build`) or let `npm run dev` reload, and the tool appears in `tools/list`.

> `server.tool(...)` is what the generated examples use, and it works with the pinned SDK. In SDK 1.32.2 it is marked `@deprecated` in favour of `registerTool`. See [Known limitations](#known-limitations).

## Test it with an MCP client

The [MCP Inspector](https://github.com/modelcontextprotocol/inspector) has a command-line mode that spawns your server over stdio, so you can check it without any AI client. This recording runs it against the project generated above:

<p align="center">
  <img src="docs/media/client.gif" alt="Terminal recording: building the generated server, then using the MCP Inspector CLI to list the tools, call add with 2 and 40, call summarise, and trigger an input validation error" width="760">
</p>

<p align="center"><sub><code>jq</code> is only used to tidy the output.</sub></p>

The commands, from inside the generated project:

```bash
npm run build

# List tools
npx @modelcontextprotocol/inspector --cli node dist/index.js --method tools/list

# Call one
npx @modelcontextprotocol/inspector --cli node dist/index.js \
  --method tools/call --tool-name add --tool-arg a=2 --tool-arg b=40
# -> "text": "42"

# Bad input is rejected by the Zod schema
npx @modelcontextprotocol/inspector --cli node dist/index.js \
  --method tools/call --tool-name add --tool-arg a=2 --tool-arg b=oops
# -> isError: true, "Invalid input: expected number, received null at b"
```

Each Inspector call starts a fresh server process, so in-memory state from `notes` does not persist between separate calls. That is how the example works, not a fault in the Inspector.

### Use it from Claude Code or Claude Desktop

After `npm run build`, point your client at the compiled file. The CLI prints this snippet for you at the end of a run (with your absolute path):

```json
{
  "mcpServers": {
    "demo-server": {
      "command": "node",
      "args": ["/absolute/path/to/demo-server/dist/index.js"]
    }
  }
}
```

Put it in a project's `.mcp.json` for Claude Code, or in `claude_desktop_config.json` for Claude Desktop. The generated project's own README has both variants.

## Tests and quality checks

```bash
npm test             # builds, then runs 7 tests with node:test against dist/
npm run typecheck    # tsc --noEmit
```

The tests cover name validation and unsafe targets, unsupported tool names, existing directories and symlinks, the files produced for each selected example, failed-install recovery and package-manager detection. They scaffold with installation and Git switched off, so they do not need the network.

The maintainer's notes from a manual end-to-end check (generate, install, compile, connect with an SDK client, call the tools) are in [`docs/quality/`](docs/quality/).

## Known limitations

Honest list of what this does not do, taken from reading the code and running it:

- **Stdio only.** There is no option to generate an HTTP or SSE server.
- **Interactive only.** No flags, no `--help`, no `--yes`. An unknown first argument such as `--help` is treated as a project name and rejected by the name check.
- **The example tools are examples.** `summarise` splits on `.`, `!` and `?` and keeps the first N sentences (so `3.14` counts as a sentence break). `notes` is an in-memory map.
- **`npm run dev` is not a client command.** See the note in [Quick start](#quick-start); use `node dist/index.js` in client configuration.
- **Deprecated SDK call.** The templates use `server.tool(...)`, deprecated in SDK 1.32.2 in favour of `registerTool`.
- **Deselecting every example gives a server with no tools.** That is valid, but it is an empty server.
- **No tests or CI inside the generated project, and no CI on this repository.**
- **Not verified on Windows**, and only one package manager path (npm) was exercised for the recordings. pnpm handling is covered by unit tests, not a full install here.
- **Not on npm at the current version** (see [Install and run](#install-and-run)).

Ideas that would fit, none of them started: a streamable HTTP template, non-interactive flags, `registerTool` templates, resources and prompts examples, a CI workflow.

## Contributing

Issues and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) covers setup, the commands above, where each part of the generator lives and how to add a new example tool.

## Licence

[MIT](LICENCE). Copyright (c) 2026 Sammii Kellow.
