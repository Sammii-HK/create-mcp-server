# Contributing

Thanks for taking an interest. This is a small project, so the process is light.

## Set up

You need Node 18 or later.

```bash
git clone https://github.com/Sammii-HK/create-mcp-server.git
cd create-mcp-server
npm ci
```

## Useful commands

| Command | What it does |
|---------|--------------|
| `npm run build` | Bundles `src/index.ts` and `src/scaffold.ts` into `dist/` with tsup |
| `npm test` | Builds, then runs `node --test tests/*.test.mjs` |
| `npm run typecheck` | Runs `tsc --noEmit` |

`dist/` is committed because the package publishes it. Run `npm run build` before you commit and include the regenerated files, otherwise the tests (which run against `dist/`) will not match your source.

## Trying a change by hand

```bash
npm run build
mkdir -p /tmp/scratch && cd /tmp/scratch
node /path/to/create-mcp-server/dist/index.js my-test-server
```

Then build the generated project and connect to it with an MCP client, for example the MCP Inspector CLI:

```bash
cd my-test-server
npm run build
npx @modelcontextprotocol/inspector --cli node dist/index.js --method tools/list
```

## Where things live

- `src/index.ts`: the interactive CLI (prompts, next steps output)
- `src/project.ts`: project name validation and the target directory check
- `src/scaffold.ts`: writes the files, installs dependencies, initialises Git
- `src/templates/`: the text of every generated file
- `src/templates/tools/`: one file per example tool
- `tests/scaffold.test.mjs`: regression tests that run against the built `dist/`

## Adding an example tool to the generator

1. Add a template in `src/templates/tools/<name>.ts` that returns the source of the tool file.
2. Add the tool name to `EXAMPLE_TOOLS` in `src/project.ts`.
3. Map it in `TOOL_FILES` in `src/scaffold.ts` and in `TOOL_IMPORTS` and `TOOL_FILES` in `src/templates/server-index.ts`.
4. Add it to the `EXAMPLES` list in `src/index.ts` so it appears in the prompt.
5. Extend the generated-project test in `tests/scaffold.test.mjs`.

## Pull requests

- Keep changes focused and describe what you changed and why.
- Add or update a test when behaviour changes.
- Run `npm test` and `npm run typecheck` before opening the PR.
- Use UK English in documentation and user-facing text, and avoid em dashes.

By contributing you agree that your contribution is licensed under the MIT licence in `LICENCE`.
