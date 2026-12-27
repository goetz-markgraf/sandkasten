# Everyday Usage

Overview of the `sk-*` commands and what happens when creating and changing a sandbox.

All commands in the project directory, without a path argument. The `sk-*` scripts are thin wrappers around `sbx env`:

| Task                                                            | Script                    | Corresponds to                                |
| --------------------------------------------------------------- | ------------------------- | --------------------------------------------- |
| Set up directory for a sandbox                                  | `sk-init`                 | – (see [Project Setup](project-setup.md))     |
| Create sandbox and start opencode, or reattach                  | `sk-start`                | `sbx env run`                                 |
| Start opencode with parameters                                  | `sk-start <parameter>`    | `sbx env run -- "exec opencode <parameter>"`  |
| Remove sandbox and restart                                      | `sk-restart`              | `sbx env rm`, then `sk-start`                 |
| Remove sandbox (history is preserved)                           | `sk-remove`               | `sbx env rm`                                  |

For everything else, use `sbx` directly:

| Task                                   | Command                    |
| -------------------------------------- | -------------------------- |
| Shell instead of opencode              | `sbx env run -- bash`      |
| Execute a command in the sandbox       | `sbx env exec -- <command>` |

## sk-start

```sh
sk-start                       # start opencode (sandbox is created if needed)
sk-start --continue            # opencode with parameters, here: continue last session
sk-start -s <session-id>       # open a specific session
```

- Without parameters, `sbx env run` runs. It starts `opencode` with the central default and attaches to a running sandbox.
- With parameters, `sk-start` starts `opencode` with exactly these parameters (`sbx env run -- "exec opencode …"`). Quotation marks and spaces in the parameters are preserved.
- It **always only starts opencode**. If you want to run something else in the sandbox, call `sbx env run -- <command>` directly, e.g. `sbx env run -- bash`.
- If neither `sbxenv.yaml` nor `.sbxenv.yaml` exists in the current directory, the script aborts with a hint to run `sk-init` first.
- In the home directory itself it always aborts. `~/.sbxenv.yaml` lives there, and `~` would otherwise become the writable workspace along with `~/.ssh` and the central configuration. All `sk-*` scripts have this check.

## sk-restart

```sh
sk-restart                     # remove sandbox and recreate
sk-restart --continue          # then start opencode with parameters
```

This is the usual way after a configuration change that only takes effect with a new sandbox (kits, secrets, bindings, mounts, `mise.sandbox.toml`, see [What Takes Effect When](#what-takes-effect-when)). It removes the sandbox with `sbx env rm` and restarts it via `sk-start`. Parameters are passed to opencode as with `sk-start`. History is preserved. Like `sk-start`, it aborts if neither `sbxenv.yaml` nor `.sbxenv.yaml` exists in the current directory, and in the home directory. If `sbx env rm` fails, e.g. because there is no sandbox yet, it starts nothing. Use `sk-start` then.

## sk-remove

```sh
sk-remove                      # remove sandbox
sk-remove --prune-bindings     # additionally delete host-global bindings
```

Removes the sandbox of the current directory with `sbx env rm`. Additional options are passed unchanged to `sbx env rm`. The history under `~/.sandkasten/history/<name>/` (or `$XDG_STATE_HOME/sandkasten/history/<name>/`) is preserved. Without `sbxenv.yaml` or `.sbxenv.yaml` in the current directory and in the home directory it aborts. See below for `--prune-bindings`.

## On First Creation

- sbx shows the **plan** (kits, mounts, host command, secrets). Review it and confirm.
- The prompt **"This kit wants to use these credentials"** appears. It comes from `sbx/opencode-mixin`, not from our kits. We don't use any of the mentioned services, so **3 (No)** is correct (default, ENTER). "Approve all" is host-global and not recommended: a key set later, e.g. `sbx secret set github`, would then also be injected into this sandbox.
- The warning "no OpenAI credentials available" is harmless. We use the provider from the project file.

## What Takes Effect When

| Change                                                                                   | Takes Effect                            |
| ---------------------------------------------------------------------------------------- | --------------------------------------- |
| `env:`, `entrypoint`, `cmd`                                                              | on the next `run`                       |
| `kits`, `secrets`, `bindings`, kit args, mounts, `mise.sandbox.toml`, changes to kits    | only after `sk-restart` (`sbx env rm` and new `run`) |

If creation fails, parts may remain (secrets, half sandbox). Then always run `sk-remove` (`sbx env rm`) first.

According to the sbx docs, what `sbx env rm` (and thus also `sk-remove` and `sk-restart`) removes: the sandbox and its secrets (secrets apply per sandbox). Bindings are host-global and remain. Only `sbx env rm --prune-bindings` (or `sk-remove --prune-bindings`) deletes them, and that also affects other sandboxes with the same bindings.
