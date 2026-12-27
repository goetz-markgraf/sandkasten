# Allowing Additional Hosts

In `sbxenv.yaml` there is **no field for network rules**.

Permissions always live in a kit (`network-policy@1`) or in the host policy. `sbx policy log` shows which hosts are missing after a failed start.

| For what | Way | Applies to |
| -------- | --- | ---------- |
| A project needs download hosts for its mise tools (only at creation) | **Project kit** with `install.allow` (see [Creating a Project Kit](#creating-a-project-kit)) | this project |
| A project needs a host permanently, e.g. an API or documentation | **Project kit** with `runtime.allow` | this project |
| All projects need the host | `install.allow` or `runtime.allow` in `project-tools/project-tools.yaml` (in the repository: `home/.sandkasten/kits/…`, installed under `~/.sandkasten/kits/` or `$XDG_DATA_HOME/sandkasten/kits/`), then `./sk-setup` | all projects |
| Quick try | `sbx policy allow network --sandbox <name> <host>` | only this sandbox, permanent, not stored in the project |

## Creating a Project Kit

Example for Rust:

`.sbx/mise-hosts/mise-hosts.yaml`
```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
displayName: Extra hosts for mise tools
description: Download hosts for this project's mise tools.

kind: mixin
version: "1.0.0"

capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      install:
        allow:
          - static.rust-lang.org
          - static.crates.io
      runtime:
        allow:
          - docs.rs:443
```

Add the kit to `sbxenv.yaml`:

`sbxenv.yaml`
```yaml
kits:
  - ./.sbx/mise-hosts
```

- **`install.allow`** is only open while the install hooks run, and closes again afterwards. This fits mise because the tools are installed once at creation. **`runtime.allow`** is permanently open and needs the port (`host:443`).
- **The path** is relative to `sbxenv.yaml`. The directory name (`mise-hosts`) is the kit name and must match the descriptor (`mise-hosts.yaml`).
- **Only takes effect after `sk-restart`.** The sandbox keeps its old rules until it is recreated.
- **Hosts with wildcard** also work (`*.example.com`). The narrower, the better: every permission is a host the agent can reach.
- **Examples for typical hosts:** Rust `crates.io`, `static.crates.io`, `static.rust-lang.org`; Maven `repo.maven.apache.org`; Python `pypi.org`, `files.pythonhosted.org`. More are listed as comments in `project-tools.yaml`.
- **Security:** A project kit is writable by the agent. It could allow itself more hosts there at the next creation. Review with `git diff` and `sbx env plan` before recreating (see [Security with Project Kits](custom-kits.md#security-with-project-kits)).
- **Not suitable for this:** `lifecycle` in the project file with `sbx policy allow`. Host commands only belong in `~/.sbxenv.yaml`.

More about the structure of a kit is in [Custom Kits](custom-kits.md#writing-a-kit).
