# Shared Agents Runtime

Centralized location for Python and Node.js dependencies used by scripts
under `skills/**/scripts`. Skill scripts stay in their own skill folders;
they resolve dependencies from here via relative path discovery (see
"Runtime discovery" below), never via hardcoded absolute paths or globally
installed packages.

```text
runtime/
├── python/
│   ├── base/.venv/            # shared venv for regular skill dependencies
│   ├── ml/.venv/               # shared venv for heavy ML/LLM dependencies (optional)
│   └── requirements/
│       ├── base.txt
│       └── ml.txt
├── node/
│   ├── package.json
│   ├── package-lock.json
│   └── node_modules/
└── cache/
    ├── pip/
    ├── npm/
    ├── playwright/
    └── puppeteer/
```

`runtime/python/**/.venv/`, `runtime/node/node_modules/`, and `runtime/cache/`
are git-ignored — they're prepared locally with the commands below.
`requirements/*.txt` and `node/package.json` / `package-lock.json` are
committed.

## Preparing the base runtime

Needed for most skills (requests, Pillow, PyYAML, google-api-python-client,
pymupdf, etc. — see `python/requirements/base.txt`) plus the shared Node.js
tooling (Playwright, Puppeteer, bpmn-js — see `node/package.json`).

### Windows PowerShell

```powershell
$AgentsRoot = "C:\Users\admin\Syncthing\agents"

$env:PIP_CACHE_DIR = "$AgentsRoot\runtime\cache\pip"
$env:npm_config_cache = "$AgentsRoot\runtime\cache\npm"
$env:PLAYWRIGHT_BROWSERS_PATH = "$AgentsRoot\runtime\cache\playwright"
$env:PUPPETEER_CACHE_DIR = "$AgentsRoot\runtime\cache\puppeteer"

python -m venv "$AgentsRoot\runtime\python\base\.venv"
& "$AgentsRoot\runtime\python\base\.venv\Scripts\python.exe" -m pip install --upgrade pip
& "$AgentsRoot\runtime\python\base\.venv\Scripts\python.exe" -m pip install -r "$AgentsRoot\runtime\python\requirements\base.txt"

Push-Location "$AgentsRoot\runtime\node"
npm install
Pop-Location
```

### Linux/macOS Bash

```bash
AGENTS_ROOT="${AGENTS_ROOT:-$HOME/Syncthing/agents}"

export PIP_CACHE_DIR="$AGENTS_ROOT/runtime/cache/pip"
export npm_config_cache="$AGENTS_ROOT/runtime/cache/npm"
export PLAYWRIGHT_BROWSERS_PATH="$AGENTS_ROOT/runtime/cache/playwright"
export PUPPETEER_CACHE_DIR="$AGENTS_ROOT/runtime/cache/puppeteer"

python3 -m venv "$AGENTS_ROOT/runtime/python/base/.venv"
"$AGENTS_ROOT/runtime/python/base/.venv/bin/python" -m pip install --upgrade pip
"$AGENTS_ROOT/runtime/python/base/.venv/bin/python" -m pip install -r "$AGENTS_ROOT/runtime/python/requirements/base.txt"

cd "$AGENTS_ROOT/runtime/node"
npm install
```

## Preparing the optional ML runtime

Only needed for ML/LLM-heavy skills (torch, transformers, vllm, etc. — see
`python/requirements/ml.txt`). Not required for normal skill usage.

### Windows

```powershell
$AgentsRoot = "C:\Users\admin\Syncthing\agents"

python -m venv "$AgentsRoot\runtime\python\ml\.venv"
& "$AgentsRoot\runtime\python\ml\.venv\Scripts\python.exe" -m pip install --upgrade pip
& "$AgentsRoot\runtime\python\ml\.venv\Scripts\python.exe" -m pip install -r "$AgentsRoot\runtime\python\requirements\ml.txt"
```

### Linux/macOS

```bash
AGENTS_ROOT="${AGENTS_ROOT:-$HOME/Syncthing/agents}"

python3 -m venv "$AGENTS_ROOT/runtime/python/ml/.venv"
"$AGENTS_ROOT/runtime/python/ml/.venv/bin/python" -m pip install --upgrade pip
"$AGENTS_ROOT/runtime/python/ml/.venv/bin/python" -m pip install -r "$AGENTS_ROOT/runtime/python/requirements/ml.txt"
```

## Runtime discovery

Skill scripts locate the agents root by walking upward from their own
location until they find a directory containing both `skills/` and
`runtime/`, then read dependencies from:

- `runtime/python/base/.venv` (or `runtime/python/ml/.venv` for ML skills)
- `runtime/node/node_modules`

A script whose shared runtime isn't prepared yet fails with an explicit
error naming the missing path — it never falls back to `pip install`,
`npm install`, or globally installed packages.
