# How It Works

Configuration structure, interaction between host and sandbox, kits, and protection mechanisms.

The configuration is split in two:

- **Centrally** in the home directory is what is the same for all projects.
- **In the project** there are only one or two files: `sbxenv.yaml` and, if the sandbox needs dev tools, `mise.sandbox.toml`.

```
~/                                   # home directory (default without XDG_*_HOME)
├── .sbxenv.yaml                     # central defaults for all projects (expected by sbx)
├── .config/opencode/                # optional, belongs to you: theme and shortcuts (or $XDG_CONFIG_HOME/opencode)
└── .sandkasten/
    ├── history/                     # history per sandbox (or $XDG_STATE_HOME/sandkasten/history)
    ├── config-stage/                # staging for opencode config (or $XDG_CACHE_HOME/sandkasten/config-stage)
    ├── templates/
    │   └── sbxenv.yaml              # template for sk-init (or $XDG_CONFIG_HOME/sandkasten/templates)
    └── kits/                        # central kits (or $XDG_DATA_HOME/sandkasten/kits)
        ├── llm-provider-remote/     #   model provider via HTTPS: key, network, model list
        ├── llm-provider-local/      #   local model server via HTTP: network, model list, no key
        ├── opencode-config/         #   theme and shortcuts from the host
        ├── project-tools/           #   dev tools from mise.sandbox.toml
        └── requesty-plugin/         #   optional: budget display for Requesty

<project>/                           # workspace and starting directory
├── sbxenv.yaml                      # name, provider, secrets, optional kits
└── mise.sandbox.toml                # dev tools of this project
```

This repository is structured as follows:

```
sk-setup                             # sets up the host (see installation.md)
bin/                                 # sk-init, sk-start, sk-restart, sk-remove
home/                                # template for the home directory, sk-setup copies it to ~
docs/                                # detailed documentation
```

## How sbx Combines Both

`sk-start` uses `sbx env` to build the sandbox.

`sbx env run` merges `~/.sbxenv.yaml` and `./sbxenv.yaml`:

| Part                           | Rule                                                             |
| ------------------------------ | ---------------------------------------------------------------- |
| Single values                  | The project overrides the defaults.                              |
| `args`                         | By name. The project overrides individual `default` values.      |
| `kits`                         | The lists are concatenated.                                      |
| `secrets`, `bindings`, `env`   | Merged by key.                                                   |
| `additionalWorkspaces`         | Concatenated. Same `target` replaces the entry.                  |
| `entrypoint`, `cmd`            | Later lists replace earlier ones.                                |

Two rules:

- `name` may only appear in `./sbxenv.yaml` (in the project).
- If you pass a path to `sbx env`, it skips `~/.sbxenv.yaml`. Therefore always start **without a path from the project folder**.

## What Lives Centrally

`~/.sbxenv.yaml` contains:

- the agent `shell`, which starts `opencode` in a login shell (so that the mise tools are in `PATH`),
- the workspace `${{ env.projectDir }}`, i.e. the directory you start from,
- the list of global kits that should be loaded into every sandbox,
- a host command (`lifecycle.initialize`) that creates the history folder and provides the opencode config,
- the mounts for history and config,
- generic defaults like `providerBasePath` and `EDITOR`.

There is **no provider, no secret, and no binding** there. Each project defines that itself.

## The Kits

Kits have no Dockerfile. Everything is in the descriptor (`<name>.yaml`).

| Kit                    | Origin                            | Task                                                                                                     |
| ---------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `sbx/shell`            | Docker                            | Base: Debian, bash, git, user `agent`, vim, jq                                                           |
| `sbx/opencode-mixin`   | Docker                            | opencode 2.x                                                                                             |
| `sbx/mise`             | Docker                            | `mise`                                                                                                   |
| `project-tools`        | central                           | `mise install` at creation (download network only during that), sandbox hint for the agent               |
| `llm-provider-remote`  | central (default)                 | Key injection and network permission for an HTTPS host, plugin with dynamic model list, default model    |
| `llm-provider-local`   | central, only with `providerKind: local` | Network permission for a local model server via HTTP (no key), plugin with dynamic model list, default model |
| `opencode-config`      | central                           | copies `cli.json` and `themes/` from the host on every start                                             |
| `requesty-plugin`      | central, **optional per project** | Budget and usage of the Requesty key in the opencode TUI                                                 |

## Background

- **Credential:** The sandbox only sees a placeholder in `LLM_API_KEY` (with the plugin kit also in `REQUESTY_API_KEY`). The host proxy injects the real key only for the provider host.
- **Network:** Default is "everything locked". At runtime, the API host, the documentation hosts, and GitHub (`github.com`, `api.github.com`) from `project-tools` and the hosts of the opencode mixin are open. The download hosts for the tools are only open during `mise install` at creation time.
- **mise:** `MISE_OVERRIDE_CONFIG_FILENAMES=mise.sandbox.toml` is in the container env, mise only reads this file. The install hook runs `mise trust` once. The Docker kit `sbx/mise`, on the other hand, writes `MISE_TRUSTED_CONFIG_PATHS="/"` into `~/.bashrc`. In interactive shells, mise thus trusts every file. This cannot be changed here.
- **opencode config:** The host command copies only `cli.json` and `themes/` from `~/.config/opencode` (or `$XDG_CONFIG_HOME/opencode`) to `~/.sandkasten/config-stage/<name>/` (or `$XDG_CACHE_HOME/sandkasten/config-stage/<name>/`). The folder is mounted read-only to `~/.host-config/opencode`. `opencode-config` copies to `~/.config/opencode` on every start. Not copied:
  - `AGENTS.md`, `agents/`, `commands/`, `skills/`: host instructions (Mac, Nix, etc.) would be wrong in the sandbox. The project brings its own.
  - `opencode.json`: so that the host provider doesn't collide with the plugin and no key hints come along.
  - `plugins/` and the `plugins` field of `cli.json`: host plugins would need network permissions.
- **`config-stage`:** The folder contains only generated copies and is refilled on every start. It therefore lives under `~/.sandkasten/config-stage/` (or `$XDG_CACHE_HOME/sandkasten/config-stage/`).
- **Hint for the agent:** The last install hook of `project-tools` writes a section into the global `~/.config/opencode/AGENTS.md` of the sandbox: restricted network, installed tools (`mise ls`). The project's `AGENTS.md` remains untouched.
- **Model list:** The plugin `~/.config/opencode/plugins/<providerId>.ts` queries `<basePath>/models` at startup and registers provider and models with opencode.
- **History:** `~/.sandkasten/history/<name>/` (or `$XDG_STATE_HOME/sandkasten/history/<name>/`) is mounted as `~/.local/share/opencode`. Each sandbox needs its own folder because each starts its own opencode server with its own SQLite DB. Since sbx expands neither `~` nor environment variables, `sk-setup` enters the concrete absolute paths in `~/.sbxenv.yaml`. The name is used as directory name (also with `rm -rf`). The pattern of `sandboxName` excludes `..`, `/`, and `'`.

## Configuration Protection

- `~/.sbxenv.yaml` and the central `kits/` directory (`~/.sandkasten/kits/` or `$XDG_DATA_HOME/sandkasten/kits/`) lie outside every workspace. The agent cannot modify them. This corresponds to the recommendation of the sbx docs.
- The project's `sbxenv.yaml` lies in the workspace root. sbx mounts it there read-only. It contains no host commands.
- All host commands are in `lifecycle.initialize` of `~/.sbxenv.yaml`. They appear in the plan and need approval. Review the plan before confirming.
- `mise.sandbox.toml` and project kits are writable. Changes only take effect at the next creation. Before that, run `git diff` and `sbx env plan`.
