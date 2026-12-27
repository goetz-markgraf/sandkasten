# Custom Kits

Where a kit lives, how to write one, and what to watch out for. For sharing with a team, see [Publishing Kits](publishing-kits.md).

A kit bundles tools, network permissions, credentials, and startup commands. It is a directory with a descriptor `<directoryname>.yaml`.

## Where a Kit Lives

| Location                          | Entry in `kits:`                                                         | When                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| **In the project**                | `./.sbx/my-kit` (relative to `sbxenv.yaml`)                               | Only this project needs it. It moves with the project into Git.                        |
| **Central, for everyone**         | `<SK_KITS_DIR>/my-kit` in `home/.sbxenv.yaml` (`sk-setup` replaces it in `~/.sbxenv.yaml` with the absolute path under `~/.sandkasten/kits/` or `$XDG_DATA_HOME/sandkasten/kits/`) | All projects need it. The agent cannot modify it.                                      |
| **Central, optional per project** | absolute path `<kits-dir>/my-kit` (`~/.sandkasten/kits/my-kit` or `$XDG_DATA_HOME/sandkasten/kits/my-kit`) in the project file | Only you use it, but not in every project. Example: `requesty-plugin`.                 |
| **Shared**                        | Git URL or OCI reference in the project file                              | A team shares it without a username in the path. Guide: "Publishing a Kit".            |

Examples:

```yaml
kits:
  - ./.sbx/my-kit
  - source: ./.sbx/other-kit
    args:
      flag: value
  - <kits-dir>/requesty-plugin # absolute path to ~/.sandkasten/kits or $XDG_DATA_HOME/sandkasten/kits
  - source: "git+https://github.com/<name>/<project>&dir=my-kit"
  - docker.io/<namespace>/tool:1.0.0
```

The list is appended to the central kits. For Git and OCI:

- Sources other than Docker Hub need `sbx settings set kit.allowedSources '["docker.io/","github.com/<ORG>/"]'`. The setting replaces the entire list.
- Pin Git kits with `ref=<commit>` and OCI kits with tag or digest.

How a kit gets to the projects without a username in the path is described in [Publishing Kits](publishing-kits.md).

## Writing a Kit

Example: `.sbx/postgres-client/postgres-client.yaml` in the project. The kit installs an apt package at creation and allows a host at runtime.

```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
displayName: Postgres client
description: psql plus egress to the project's dev database.

kind: mixin
version: "1.0.0"

args:
  dbHost:
    required: true
    pattern: '^[a-z0-9.-]+$'
    description: Host of the dev database

capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      install:
        allow:
          - deb.debian.org
      runtime:
        allow:
          - ${{ kit.args.dbHost }}:5432

  - type: com.docker.sandbox/lifecycle@1
    config:
      install:
        - command: apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends postgresql-client
          user: "0"
          env: [HTTP_PROXY, HTTPS_PROXY, NO_PROXY, http_proxy, https_proxy, no_proxy]
          description: Install psql
```

Entry in the project:

```yaml
kits:
  - source: ./.sbx/postgres-client
    args:
      dbHost: db.dev.example.com
```

## Building Blocks

| Building Block        | Purpose                                                                                                                                                     |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kind: mixin`         | Extends a workload (here `sbx/shell`). Custom kits are almost always mixins.                                                                                |
| `args`                | Parameters, referenced in the descriptor as `${{ kit.args.name }}`. `default` or `required: true`, plus `pattern` or `enum`. With `env: NAME` the value lands as a variable in the container. |
| `network-policy@1`    | `install.allow`: only open during install hooks. `runtime.allow`: permanent. Hosts with port, e.g. `host:443`.                                             |
| `credential@1`        | Proxy-managed key: `service`, `phase`, `apiKey.name` (placeholder variable), `inject` (domain, header, format). The domain must be allowed in `network-policy`. |
| `lifecycle@1`         | `install`: once at creation, network open. `startup`: on every start. `files`: writes files. A hook only sees the variables named in `env`.                |
| `requires`, `provides` | Dependencies between kits, e.g. `requires: ["mise"]` so that `sbx/mise` runs first.                                                                        |

More in the sbx docs (section "Kits") and in the specification `docker/sandbox-kit-spec`.

## Credentials in Custom Kits

A kit only names the service, never the key:

1. The kit declares `credential@1` with `service: my-service`.
2. The project file provides key and permission:
   ```yaml
   secrets:
     my-service:
       ref: op://Vault/Item/password
   bindings:
     my-service:
       apiKey:
         domains: [api.example.com]
   ```

Only one kit may be responsible per service and phase.

## Rules and Pitfalls

- **Hook order:** Install hooks run in kit order. The hook from `sbx/opencode-mixin` that chowns `~/.config/opencode` to `agent` runs **after** the hooks of our kits. A kit that writes there sets the owner itself beforehand (see `requesty-plugin`).
- **Don't swallow errors:** An install hook with `exit 0` at the end always reports success. For things that must be there, propagate the error. sbx then shows the hook's output.
- **Startup hooks** run on every start and must be able to run multiple times.
- **`cli.json`:** `opencode-config` overwrites it on every start, but keeps the `plugins` that a kit has entered. TUI plugins belong there. Plugin kits should re-register in the startup hook.
- **Kit name:** For local kits, the directory name is the name. It should be unique among all kits of the sandbox.
- **Files and variables:** Two kits must not write the same file in `lifecycle.files`. Avoid setting the same environment variable. Therefore the provider uses `LLM_API_KEY` and the plugin uses `REQUESTY_API_KEY`.
- **Changes:** After changes to a kit, run `sbx env rm` and `sbx env run`. An existing sandbox keeps its kits. sbx only rebuilds kit images from local directories when the content changes.

## Security with Project Kits

A kit in the project directory is writable by the agent. The change only takes effect at the next creation of the sandbox. This is the difference from central kits.

- Review changes to `.sbx/` before recreating with `git diff` and `sbx env plan`.
- Host commands (`lifecycle.initialize`) do not belong in project kits or the project file, only in `~/.sbxenv.yaml`.
- A network permission or a `credential@1` in a project kit expands what the sandbox may reach. The plan shows this.
