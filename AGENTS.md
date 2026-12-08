# Sandkasten (sbx-kit)

Template/tooling that runs opencode inside a Docker Sandbox (`sbx`). It is config and bash only: no build, tests, lint, or CI. Verification means reading `sbx env plan` output on a host with `sbx`, which is usually unavailable in the sandbox you are in.

## Layout

- `sk-setup`: one-time host installer. It copies a fixed allowlist from `home/` to `~` and `bin/*` to `~/bin` or `~/.local/bin`. If you add a file to `home/` or `bin/`, also add it to the `home_files`, `home_dirs` or `scripts` arrays in `sk-setup`, or it is never installed.
- `bin/sk-{init,start,restart,remove}`: thin wrappers around `sbx env run` and `sbx env rm`. They must run from the project dir and refuse to run in `$HOME`.
- `home/`: template of the user's home dir.
  - `home/.sbxenv.yaml`: central defaults, including the only host command (`lifecycle.initialize`).
  - `home/.sandkasten/kits/{llm-provider-remote,llm-provider-local,opencode-config,project-tools,requesty-plugin}/<name>.yaml`: kits. The descriptor file name must equal the directory name.
  - `home/.sandkasten/templates/sbxenv.yaml` (and `sbxenv-local.yaml` for `sk-init local`): source for `sk-init`. Its `<HOME>` placeholder is substituted with the real home dir, because sbx does not expand `~` or `$HOME` in kit paths.
- `docs/`: German user documentation, linked from `README.md`.
- `/sbxenv.yaml` at the repo root is gitignored and machine-specific (it is this repo's own sandbox config, with an absolute `/Users/dragon/...` kit path). Don't commit it or treat it as a template.

## Conventions

- Docs and README are in German. YAML and bash comments, and script messages, are in English. Keep each in its language.
- Everything shared between projects belongs in `home/` (it is later copies to the host, outside the workspace, so the agent can't edit it). The project's `sbxenv.yaml` stays minimal. Don't move host commands (`lifecycle.initialize`) into the project file or project kits. That is a deliberate security boundary.
- `~/.sbxenv.yaml` picks the kit `llm-provider-${{ env.args.providerKind }}` (`remote` default, `local` for plain-HTTP servers without credential). Both kits must keep the same arg names, because one `args:` block feeds either.
- Never put provider, secret or binding config in `home/.sbxenv.yaml`. Those are per project.
- `sbxenv.yaml` merge rules:
  - `name` is only allowed in the project file.
  - `kits` lists are appended.
  - A later `entrypoint` or `cmd` replaces an earlier one.
  - Passing a path to `sbx env` skips `~/.sbxenv.yaml`, so always run it without a path from the project dir.
- `sandboxName` is used in `rm -rf` and inside single-quoted host commands. Keep its `pattern` excluding `..`, `/` and `'`.
- `sk-start` passes extra args as a single string to `bash -lc`, because the entrypoint is `/bin/bash -lc`. Keep the `printf %q` quoting.
- Map keys in `secrets` and `bindings` cannot use `${{ args }}`. They must literally equal `providerId`, and the binding domain must equal `providerHost`.
- Kit gotchas (details in `docs/custom-kits.md`):
  - Only one kit may own a credential service/phase.
  - Two kits must not write the same `lifecycle.files` path or set the same env var.
  - The `sbx/opencode-mixin` hook that chowns `~/.config/opencode` runs after our kits' install hooks.
  - Startup hooks must be idempotent.
  - An install hook ending in `exit 0` hides failures.
- Changes to kits, secrets, bindings, mounts or `mise.sandbox.toml` only take effect after `sk-restart` (`sbx env rm` + run).

## Known stale spots

- `README.md` links `docs/testing-status.md`, which doesn't exist.
- Comments in `home/.sbxenv.yaml` mention `example/sbxenv.yaml`, which doesn't exist. The template is `home/.sandkasten/templates/sbxenv.yaml`.
