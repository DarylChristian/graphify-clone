# graphify — VS Code GitHub Copilot integration

> This is a reduced distribution of [graphify](https://github.com/safishamsi/graphify) (v8),
> trimmed to only the **VS Code Copilot Chat** and **GitHub Copilot CLI** skill files.
> All Python source files are identical to the upstream project; only non-VSCode/Copilot
> platform skill files have been removed.

Type `/graphify` in VS Code Copilot Chat and it maps your entire project — code, docs, PDFs,
images, videos — into a knowledge graph you can query instead of grepping through files.

```
graphify-out/
├── graph.html       # open in any browser — click nodes, filter, search
├── GRAPH_REPORT.md  # key concepts, surprising connections, suggested questions
└── graph.json       # full graph — query it anytime without re-reading files
```

---

## Prerequisites

| Requirement | Minimum | Check |
|---|---|---|
| Python | 3.10+ | `python --version` |
| uv *(recommended)* | any | `uv --version` |

---

## Install from source (internal registry workflow)

```bash
# Clone this repo
git clone https://github.com/<your-username>/graphify-clone.git
cd graphify-clone

# Build a wheel
python -m pip install build
python -m build

# Publish to your internal registry (Artifactory, Nexus, etc.)
# twine upload --repository-url https://<your-registry>/simple dist/*

# Or install directly from source with uv
uv tool install .
```

Once installed, register the skill with VS Code Copilot Chat:

```bash
graphify vscode install
```

That writes a `.github/instructions/graphify.instructions.md` into your project root.
Open VS Code and type `/graphify .` in Copilot Chat.

---

## Install the GitHub Copilot CLI skill

```bash
graphify install --platform copilot
```

Then in your terminal: `gh copilot suggest "/graphify ."` or just type `/graphify` in Copilot Chat.

---

## Quick usage

```bash
# Build the graph for the current directory
/graphify .

# Query the existing graph (no rebuild)
/graphify query "how does the auth flow work?"

# Find the shortest path between two concepts
/graphify path "UserService" "Database"

# Explain a single concept
/graphify explain "SwinTransformer"

# Incremental update after code changes
/graphify . --update
```

---

## What's included

```
graphify-clone/
├── graphify/
│   ├── *.py                          # full Python source (unchanged from upstream)
│   ├── skill-copilot.md              # GitHub Copilot CLI skill
│   ├── skill-vscode.md               # VS Code Copilot Chat skill
│   ├── always_on/
│   │   └── vscode-instructions.md   # always-on context block for VS Code
│   └── skills/
│       ├── copilot/references/*.md  # progressive-disclosure refs for Copilot CLI
│       └── vscode/references/*.md   # progressive-disclosure refs for VS Code Chat
├── pyproject.toml
├── LICENSE
└── README.md
```

Other platform skill files (Claude Code, Codex, Gemini CLI, etc.) have been removed.

---

## License

MIT — same as upstream [graphify](https://github.com/safishamsi/graphify).
