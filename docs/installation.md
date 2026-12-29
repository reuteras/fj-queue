# Installation

## Requirements

- **Python 3.11 or newer.**
- **[`uv`](https://docs.astral.sh/uv/)** installed on the host (including any
  agent host that shells out to `fj_queue.py`). Runtime libraries (`rich`,
  `httpx`) are declared in a PEP-723 inline header; `uv run` resolves and
  caches them on first invocation. No manual venv or `pip install` needed.
- **An admin-scoped Forgejo API token.** The dashboard talks to
  `/api/v1/admin/actions/runners` and `/api/v1/admin/actions/runners/jobs`,
  which require `is_admin: true`. A non-admin token returns HTTP 403 and the
  tool exits 3.

## Running from GitHub with uvx

No clone needed; `uvx` builds the package from the repository into a cached,
isolated environment:

```bash
# Latest commit on main (re-checked on every run)
uvx --from git+https://github.com/reuteras/fj-queue fj-queue --host git.example.com

# A specific release
uvx --from git+https://github.com/reuteras/fj-queue@v0.3.0 fj-queue --host git.example.com

# A specific commit
uvx --from git+https://github.com/reuteras/fj-queue@<commit-sha> fj-queue --host git.example.com
```

Without a tag or commit, `uvx` checks the branch tip on every run and rebuilds
when it has moved, so you always run the latest `main`. Pin a release tag or
a commit SHA if you want the code to change only when you decide. Dependencies are resolved
fresh in that environment; the versions in `uv.lock` apply only when running
from a checkout.

## Running from a checkout

Clone the repository, then run from its root:

```bash
uv run fj_queue.py --host git.example.com
```

Or use the console script, which is equivalent:

```bash
uv run fj-queue --host git.example.com
```

## Token setup

There is no `--token` flag (command-line arguments are visible to every
local user via `ps`). Use one of:

**1Password** (recommended for interactive use). Store the token in
1Password, install the [1Password CLI](https://developer.1password.com/docs/cli/)
(`op`), and reference the secret from your config file
(`~/.config/fj-queue/config.toml`):

```toml
host = "git.example.com"
token_ref = "op://Private/Forgejo admin token/credential"
```

fj-queue runs `op read` once at startup; with the 1Password desktop app
integration this prompts for Touch ID / your password.

**Environment variable** (recommended for scripts and CI; takes precedence
over `token_ref`):

```bash
export FORGEJO_TOKEN=<your-token>
uv run fj_queue.py --host git.example.com
```

The token itself is never read from a config file. See
[Configuration](configuration.md) for the full precedence rules.
