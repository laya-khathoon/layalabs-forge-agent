# Layalabs Forge Agent

A coding agent as a Visual Studio Code extension, whose **agent loop runs on
[TrueForge](https://github.com/truefoundry/trueforge)**, TrueFoundry's
open-source agent harness. Built by **LayaLabs** for the TrueFoundry
Forge-a-thon (Techfest 2026-27, IIT Bombay).

Given a real repository, the agent reads the code, plans a change, edits
several files, and presents every edit for review inside the editor. Nothing
is written to disk silently.

## Competition status

Round 1 was submitted on 20 November 2026 with the write-up
(`docs/writeup-draft.md`, exported as `forge-writeup.pdf`) and a demo video.
The shortlist was expected on 30 November 2026. As of 10 December 2026 no
result has been posted on the competition page and no shortlist email has
arrived, so the status here stays "submitted".

## Starting point

**From scratch.** No fork. The extension is written for this competition; the
agent loop is entirely TrueForge (`@truefoundry/trueforge-sdk`). The editor
side uses only the VS Code API and the official MCP SDK
(`@modelcontextprotocol/sdk`). The MIT license in this repository is ours;
there is no upstream license to preserve because there is no upstream code.

## How it works

```
VS Code extension (this repo)                TrueForge local server (npx @truefoundry/trueforge@latest)
┌───────────────────────────────┐            ┌────────────────────────────────────┐
│ Agent panel (webview chat)    │  session   │  Agent loop: model calls, tool     │
│ Inline edit (Ctrl+I)          │ ─────────► │  loop, approvals, streaming        │
│ Diff review + undo            │  HTTP/SSE  │           │                        │
│ Context assembly (budgeted)   │            │      ▼ streamable HTTP (MCP)       │
│                               │ ◄───────── │  vscode-tools MCP server           │
│                               │  tool call │  (read_file, search_workspace,     │
│                               │            │   propose_write, run_command)      │
└───────────────────────────────┘            └────────────────────────────────────┘
```

- The extension is a **client** of a TrueForge agent: it creates sessions and
  sends turns through the TrueForge TypeScript SDK and renders the streamed
  events (`model.message.delta`, `tool.response`, `tool.approval_required`,
  `turn.done`) in the editor.
- The editor's capabilities are exposed to the agent as **MCP tools**
  (`src/mcpServer.ts`), served over streamable HTTP. The agent, not the
  extension, decides what to read and change.
- **How a hunk is applied** (`src/simpleDiff.ts`): `computeDiff` finds the
  longest common subsequence of lines and groups the changes into hunks, each
  carrying its 1-based line number in the original file. `applyHunks` applies
  only the accepted hunks and keeps the original lines for the rejected ones,
  so a half-accepted change leaves the untouched parts byte for byte as they
  were. `formatUnified` prints those hunks as a patch, and the new-side line
  number it writes is carried forward hunk by hunk, because every earlier
  addition or removal shifts it; `reconstructFromUnified` reads that patch
  back, so a preview and the text it produces cannot drift apart.
- `propose_write` **never writes to disk**. It returns a unified diff;
  TrueForge pauses for tool approval, and the user then reviews the diff
  hunk by hunk in VS Code's native diff view. Every applied change can be
  reverted with `Forge: Undo Last Applied Change`.
- **Context assembly** (`src/context.ts`): explicit `@file` mentions plus
  automatic retrieval - identifiers from the instruction are searched with
  ripgrep, files are ranked by identifier strength, and added until the
  configured token budget (`forge.contextBudgetTokens`, default 12000) is
  full. The panel shows which files were chosen and why.
- **Resilience**: cancellation aborts the TrueForge turn and never leaves
  half-applied edits (diffs apply only after review). If the primary model
  fails and `forge.fallbackModel` is set, the request is retried once on the
  fallback with a fresh session; otherwise the user gets a clear error and
  the workspace stays untouched.

## Setup from a clean clone

Prerequisites: Node.js LTS, VS Code, and (for Task B verification) Python
with pytest.

1. **Start TrueForge locally** (separate terminal, leave it running):

   ```sh
   npx @truefoundry/trueforge@latest
   ```

   It serves on `http://localhost:8790`.

2. **Configure a model** in the TrueForge UI (Settings -> Models). Any
   provider works - a free Google Gemini key, or a local Ollama model behind
   its OpenAI-compatible endpoint. See `config/models.example.json` for an
   example. API keys go in TrueForge's settings, never in this repo.

3. **Start the editor tools server** (separate terminal, leave it running):

   ```sh
   # PowerShell: $env:FORGE_WORKSPACE_ROOT="<absolute path to the repo you are editing>"
   # bash:       export FORGE_WORKSPACE_ROOT=<absolute path to the repo you are editing>
   node out/mcpServer.js --http 8791
   ```

   Then register it in the TrueForge UI (Settings -> Connectors -> Add MCP
   Server): name `vscode-tools`, URL `http://localhost:8791/mcp`, auth None.
   (Plain `node out/mcpServer.js` keeps a stdio mode for harnesses that
   spawn MCP processes directly.)

4. **Build the extension:**

   ```sh
   npm install
   npm run compile
   ```

5. **Run it:** open this folder in VS Code and press `F5` (Extension
   Development Host), or package it with `npx @vscode/vsce package` and
   install the `.vsix`.

The agent definition the extension sends is in `agent.yaml` (the extension
passes the same spec inline; the file is the declared definition).

## The three fixed tasks

Repository: `pallets/flask` at tag `3.1.3` (`git checkout 3.1.3`).

- **Task A (inline edit):** open `src/flask/helpers.py`, select
  `get_debug_flag`, press `Ctrl+I`, instruct it to treat `off` and `n` as
  false (case-insensitively) and update the docstring. Review and accept the
  diff. Verify: `FLASK_DEBUG=off python -c "from flask.helpers import get_debug_flag; print(get_debug_flag())"` prints `False`.
- **Task B (agent mode):** in the agent panel, with no files named: "Add a
  new built-in CLI command `flask config` that prints the loaded
  application's configuration as JSON, masking the values of any key
  containing SECRET, PASSWORD, TOKEN or KEY as `***`. It must appear in
  `flask --help`, be covered by a test, and be documented alongside the other
  built-in commands." Review the hunks and accept. Verify:
  `pytest tests/test_cli.py -q` passes and the diff touches 3+ files.
- **Task C (resilience):** point TrueForge at an unreachable endpoint or an
  invalid key and repeat Task A. The editor stays responsive with a clear
  message (or the fallback model takes over), and `git status` shows no
  changes.

## Troubleshooting

- **`422` or "model not found".** The model name must be fully qualified as
  `provider/model`, for example `google-gemini/gemini-flash-lite-latest` or
  `local-ollama/llama-3-2-3b`. A bare name is rejected.
- **"Outbound URL blocked".** Start TrueForge in the same shell after setting
  `OUTBOUND_URL_ALLOWED_HOSTS` as a JSON array, for example
  `$env:OUTBOUND_URL_ALLOWED_HOSTS='["localhost","127.0.0.1"]'`. The comma form is
  not valid JSON and fails.
- **TrueForge disappears.** It runs in the foreground: closing its window stops
  the server, and the extension then reports a connection error.
- **The Forge settings are missing in VS Code.** They exist only inside the
  Extension Development Host window that F5 opens, not in your normal window.
- **The tools server is not reachable.** Start it with
  `node out/mcpServer.js --http 8791` and point the `vscode-tools` connector at
  http://localhost:8791/mcp.

## Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `forge.trueforgeBaseUrl` | `http://localhost:8790` | Local TrueForge server |
| `forge.model` | `google/gemini-2.5-flash` | Model as configured in TrueForge |
| `forge.fallbackModel` | _(empty)_ | Second model for automatic failover |
| `forge.mcpServerName` | `vscode-tools` | MCP connector name in TrueForge |
| `forge.contextBudgetTokens` | `12000` | Budget for automatic context retrieval |

## Checks

```bash
npm run compile            # TypeScript type-check and build to out/
node security-check.cjs    # the local tool-server safety checks
```

There is no automated test suite yet. Compiling plus the security script is what
runs before a push, and the demo tasks are the real end-to-end check.

## Repo layout

- `src/extension.ts` - activation, commands, wiring
- `src/trueforgeClient.ts` - TrueForge SDK wrapper (sessions, turns, approvals, cancel)
- `src/mcpServer.ts` - MCP server: `read_file`, `search_workspace`, `propose_write`, `run_command`
- `src/agentPanel.ts` - agent chat webview (streaming, approvals, cancel)
- `src/inlineEdit.ts` - inline edit flow
- `src/diffReview.ts` / `src/simpleDiff.ts` - per-hunk review and undo
- `src/context.ts` - @mentions + budgeted automatic retrieval
- `agent.yaml` - the agent definition
- `config/models.example.json` - example model configuration (no keys)

## License

MIT - see `LICENSE`.


## Data flow

The agent loop runs on TrueForge on the same machine, and the tools server is
bound to localhost. What leaves the machine is the model traffic: the prompts and
the file contents the agent reads go to whichever model provider you configure
(a hosted Gemini model, or a local Ollama model where nothing leaves at all).
Nothing else is uploaded, and no repository content is sent anywhere without the
agent reading it as part of a task you asked for.

## Local tool server safety

The HTTP MCP tool server listens on `127.0.0.1` only. Keep it local: do not
forward its port or expose it through a tunnel. Browser-origin requests and
unrecognized Host headers are refused. File reads and proposals stay inside
the workspace, including when symlinks are present. `.env` and `.git` paths
are refused. Search does not include hidden environment files.

Shell commands are disabled by default. If a trusted local client needs them,
explicitly set `FORGE_ALLOW_COMMANDS=1` in the server's environment before
starting it. Commands are not sandboxed and have the user's filesystem access.
Keep the editor's per-command approval enabled. Do not enable this setting for
an untrusted MCP client. A local program running as the same user is still
trusted by this server; these checks are not multi-user authentication.

Run `npm run compile && node security-check.cjs` for the local safety checks.
