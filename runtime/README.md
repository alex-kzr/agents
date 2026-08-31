# Shared Agents Runtime

The shared `.agents` repository owns the runtime used by skill scripts. Runtime state lives here;
its lifecycle commands live in `skills/software-development/agents-runtime`. Windows PowerShell
is supported. Linux/macOS and `psmux` require future work.

```text
runtime/
├── python/
│   ├── pyproject.toml
│   └── uv.lock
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
are git-ignored. Node 24 LTS and Python 3.12 are required. Python uses `uv`
only; `python/pyproject.toml`, `python/uv.lock`, and Node's manifests/lockfile
are committed.

## Preparing the base runtime

Use the managed skill. A feature pipeline may invoke only the read-only
`doctor` command; `bootstrap`, `sync`, and `clean-cache` are maintenance
commands that may change only this runtime directory.

### Windows PowerShell

```powershell
$AgentsRoot = "C:\Users\admin\Syncthing\agents"

& "$AgentsRoot\skills\software-development\agents-runtime\scripts\runtime.ps1" doctor
& "$AgentsRoot\skills\software-development\agents-runtime\scripts\runtime.ps1" bootstrap
```

Linux/macOS and `psmux` are not yet supported by this runtime skill.

## Runtime discovery

The runtime script locates the agents root by walking upward from its own
location until it finds both `skills/` and `runtime/`. It does not fall back to
pip, venv, or global packages.
