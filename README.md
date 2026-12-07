# LocalPilot

Published as **Saarthi AI** ([primelab.site/saarthi](https://primelab.site/saarthi/)):
VS Code Marketplace / Open VSX `thelaconicguy.ollama-pilot`, JetBrains Marketplace
`site.primelab.saarthi`. MIT licensed.

An AI coding assistant that runs entirely on your machine: inline
(ghost text) completions and an agent chat that can edit files and run commands
with your approval, backed by a local [Ollama](https://ollama.com). Nothing
leaves your machine.

Since v2 (VS Code 0.2.0): pick the chat and completion models from those
installed in Ollama, delete chat sessions, edit completion settings in the chat
view, and **adaptive completions** — the core learns per language from what you
accept or reject (logged locally in `.localpilot/completions.jsonl`) and tunes
suggestion length and style examples. JupyterLab ships the v2 core and chat UI
but wires these controls in its next update.

| Part | What it is |
| --- | --- |
| [`core/`](core/README.md) | `localpilot-core`, the Rust sidecar: document overlay, workspace index, completion engine, agent chat. Speaks JSON-RPC over stdio. |
| [`vscode/`](vscode/README.md) | The VS Code extension (bundles the core). |
| [`jupyterlab/`](jupyterlab/README.md) | The JupyterLab 4.5 extension, `localpilot-jupyter`: a server extension that runs the core and a labextension (bundles the core). |
| [`jetbrains/`](jetbrains/README.md) | The JetBrains plugin for PyCharm 2026.2 (build 262+): ghost text in files and notebook cells, chat tool window (bundles the core). |
| `chat-ui/` | The chat webview, shared by IDE clients. |
| `rpc-client/` | TypeScript JSON-RPC client for the core. |
| `sandbox/` | `no-network.sb`, the macOS sandbox profile the IDE clients bundle. |

## Privacy: nothing leaves your machine

- The core talks only to an Ollama on this machine. An `ollamaUrl` pointing at
  any other host is refused, and proxy settings are ignored.
- LocalPilot never downloads models. When a model is missing, the chat offers
  to copy the `ollama pull <model>` command for you to run in a terminal.
- **Start Ollama** (all IDEs, macOS) starts Ollama inside a no-network sandbox
  (`sandbox-exec` with [`sandbox/no-network.sb`](sandbox/no-network.sb), plus
  `OLLAMA_NO_CLOUD=1`). Only this machine is reachable, and DNS lookups are
  blocked. If a LaunchAgent named `local.ollama.sandboxed` is installed, it is
  started instead.
- Commands the agent runs (after you approve them) run in the same sandbox, so
  they have no network access. Run `npm install`, `git push` and similar
  commands in your own terminal. On other platforms, LocalPilot refuses to run
  commands rather than run them unsandboxed.
- The chat view loads nothing from the network (its Content-Security-Policy
  blocks remote images and scripts). Links open only when you click them.

Design: [`docs/superpowers/specs/2026-10-20-localpilot-design.md`](docs/superpowers/specs/2026-10-20-localpilot-design.md).

## Quick start (VS Code, macOS arm64)

```sh
ollama serve &                           # pull first; afterwards use the sandboxed "Start Ollama" in the IDE
ollama pull qwen2.5-coder:0.5b-base      # completions
ollama pull qwen3.8:27b-mlx              # chat
npm ci
bash scripts/package-vscode.sh           # → dist/localpilot-0.3.1-darwin-arm64.vsix
code --install-extension dist/localpilot-0.3.1-darwin-arm64.vsix --force
```

Open a folder in VS Code: ghost text appears as you type, and `Cmd+Shift+L`
opens the chat. Settings, the manual smoke checklist and troubleshooting are in
[`vscode/README.md`](vscode/README.md).

## Quick start (JupyterLab, macOS arm64)

```sh
pip install "jupyterlab>=4.5,<5"         # JupyterLab 4.5 in this Python env (provides jlpm)
npm ci
bash scripts/package-jupyterlab.sh       # → dist/localpilot_jupyter-0.3.0-py3-none-any.whl
pip install --no-deps --force-reinstall dist/localpilot_jupyter-0.3.0-py3-none-any.whl
jupyter lab
```

With Ollama running and the models pulled (above), ghost text appears in notebook
cells and files, and `Alt Shift L` opens the chat. Settings, the manual smoke
checklist and troubleshooting are in [`jupyterlab/README.md`](jupyterlab/README.md).

## Quick start (PyCharm 2026.2, macOS arm64)

Needs a JDK 25 (e.g. Temurin 25), Node.js 20+, and Rust to build the core (or
`SKIP_CORE_BUILD=1` to reuse an existing `dist/core/<triple>/localpilot-core`).

```sh
npm ci
bash scripts/package-jetbrains.sh        # → dist/localpilot-jetbrains-0.2.2.zip
```

In PyCharm: **Settings → Plugins → ⚙ → Install Plugin from Disk…** →
`dist/localpilot-jetbrains-0.2.2.zip` (it loads without a restart; if an open
project looks inert, reopen it). With Ollama running and the
models pulled (above), ghost text appears in files and notebook cells, and
`Cmd+Shift+L` opens the chat tool window. Settings, the manual smoke checklist and
known limitations are in [`jetbrains/README.md`](jetbrains/README.md).

## Disclaimer

Saarthi AI is provided "as is" under the MIT License, without warranty of any kind.
AI suggestions, edits and commands can be wrong or insecure: review them before you
approve or use them. You are responsible for your code, the commands you approve, and
complying with the licenses and usage policies of the models you use. Saarthi AI is not
affiliated with Ollama, the Qwen team or Microsoft, JetBrains or Project Jupyter.
