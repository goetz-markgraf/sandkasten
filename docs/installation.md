# One-Time Setup on the Host

Prerequisites and `sk-setup`: what happens once per machine.

Points 1 and 2 are handled by [`sk-setup`](#sk-setup) (point 4) after asking. They are listed here so you know what happens there, and to set them manually.

1. **Set network policy** to "Locked Down". This only works as long as no policy has been chosen yet:
   ```sh
   sbx policy init deny-all
   ```
2. **Remember host commands**, so sbx doesn't ask on every start:
   ```sh
   sbx settings set env.rememberHostCommands true
   ```

   The command in `~/.sbxenv.yaml` that is executed on the host (`initialize`) appears in the plan and needs approval. With this setting, sbx only asks on the first start and when the command changes. It applies to all environments on the host.
3. **Install 1Password CLI** (`op`) and sign in. The directory of `op` must be in `PATH` as an absolute path. Other secret sources work too (`command`, `value`, see sbx docs).
4. **Run `sk-setup`** (see [sk-setup](#sk-setup)). It sets points 1 and 2, copies the central files into the home directory, and installs the `sk-*` scripts.

## sk-setup

`sk-setup` is located in the root directory of this repository and is the **only script you call there**. It copies all other scripts to a location in `PATH`. It builds everything on a "bare" system so that `sk-init` works in the first project afterwards.

```sh
./sk-setup
```

It needs no parameters and can run any number of times. It performs three steps that run sequentially. Without `sbx` installed, none of them gets past the test in step 1:

**1. Check `sbx` and set the one-time settings**

- If `sbx` is not installed, **the script aborts here** and changes nothing: it copies no files and installs no scripts. It prints the hint to install `sbx` ([guide](https://docs.docker.com/ai/sandboxes/get-started/install/)) and run `sk-setup` again afterwards.
- If `sbx` is present, the script asks individually for both settings (`[y/N]`, default No), because they apply to the whole machine:
  - `sbx policy init deny-all` (network policy "Locked Down"). sbx only allows this as long as no policy has been chosen yet. If the command fails, either a policy is already set (it remains unchanged) or sbx reports a different error. The script does not distinguish between the two.
  - `sbx settings set env.rememberHostCommands true`.
- Between the two questions, the script **always** shows the active network policy (`sbx policy ls`) with a hint on what to look for: the default must be "deny", and no rule may allow all hosts (`**`). Every allow rule is a host that all sandboxes may reach. This way you can also see whether "Locked Down" really applies if `policy init` failed. Change or reset an existing policy: `sbx policy reset` (also deletes all local rules), then run `sk-setup` again.

**2. Install central files**

By default, the central files land under `~/.sandkasten/`. If XDG environment variables (as absolute paths) are set, `sk-setup` uses the respective XDG base instead – individually per variable:

| Source                                       | Target (default)                      | Target with XDG variable                        | Treatment                              |
| -------------------------------------------- | ------------------------------------- | ----------------------------------------------- | -------------------------------------- |
| `home/.sbxenv.yaml`                          | `~/.sbxenv.yaml`                      | `~/.sbxenv.yaml` (specified by `sbx`)           | individually                           |
| `home/.sandkasten/templates/sbxenv.yaml`     | `~/.sandkasten/templates/sbxenv.yaml` | `$XDG_CONFIG_HOME/sandkasten/templates/sbxenv.yaml` | individually                       |
| `home/.sandkasten/templates/sbxenv-local.yaml` | `~/.sandkasten/templates/sbxenv-local.yaml` | `$XDG_CONFIG_HOME/sandkasten/templates/sbxenv-local.yaml` | individually                   |
| `home/.sandkasten/kits/`                     | `~/.sandkasten/kits/`                 | `$XDG_DATA_HOME/sandkasten/kits/`               | **as one unit**, all kits together     |
| –                                            | `~/.sandkasten/history/`              | `$XDG_STATE_HOME/sandkasten/history/`           | only created as empty directory        |
| –                                            | `~/.sandkasten/config-stage/`         | `$XDG_CACHE_HOME/sandkasten/config-stage/`      | only created as empty directory        |

Only these entries are installed. The script ignores everything else under `home/`, including newly added files.

- **`config-stage/` is volatile:** It lies under `~/.sandkasten/config-stage/` (with `XDG_CACHE_HOME` under `$XDG_CACHE_HOME/sandkasten/config-stage/`). Its content is regenerated from `cli.json` and `themes/` on every start.
- When installing `~/.sbxenv.yaml`, `sk-setup` replaces the placeholders (`<SK_KITS_DIR>`, `<SK_HISTORY_DIR>`, `<SK_CONFIG_STAGE_DIR>`, `<OPENCODE_CONFIG_DIR>`) with the concrete absolute paths, because `sbx` resolves neither `~` nor environment variables. If you change an `XDG_*_HOME` variable later, run `./sk-setup` again and update `~/.sbxenv.yaml`.
- **Keep `XDG_*_HOME` consistent:** `sk-setup` fixes the paths when rendering `~/.sbxenv.yaml`. `sk-init`, on the other hand, evaluates `XDG_CONFIG_HOME` and `XDG_DATA_HOME` anew on every call. If the environment differs (e.g. login shell vs. IDE terminal, or a variable set afterwards), the template or kits path in `sk-init` points to a location where nothing is installed.
- If the target does not exist yet, it is copied.
- If it is identical, nothing happens (`up to date`).
- **If it differs, the script asks individually for this entry** (`[y/N]`, default No). On "No", the existing file remains unchanged (`kept`).
- **The `kits/` directory is one unit.** If even a single file in a kit differs, there is a single confirmation for all kits together. On "Yes", the target directory (`~/.sandkasten/kits/` or `$XDG_DATA_HOME/sandkasten/kits/`) is **completely deleted and re-copied**: all kits are overwritten, own changes in them are lost, and kits that only exist there and not in the repository are **deleted**. Therefore maintain your own central kits in `home/.sandkasten/kits/` of the repository.
- File permissions do not come from the repository. The script sets them itself: directories `755`, files `644`, scripts `755`.
- `~/.config/opencode` (or `$XDG_CONFIG_HOME/opencode`) is never touched by `sk-setup`: it creates nothing there and overwrites nothing. If you use opencode on the host, its `cli.json` (theme, shortcuts) and `themes/` are taken over by the sandbox as a copy at creation and on every start. If the folder does not exist, opencode starts in the sandbox with its default settings.
- `~/.sbxenv.yaml` must not contain a `name`.

**3. Install the scripts from `bin/`**

The script only installs `sk-init`, `sk-start`, `sk-restart`, and `sk-remove`. It ignores other files in `bin/`. Only these directories are eligible as targets, in this order:

1. `~/bin`, if it exists, is writable, and is in `PATH`.
2. `~/.local/bin`, under the same conditions.
3. If none fits, it says so and asks whether it should create `~/bin` (or use the existing one). On "Yes", a hint appears afterwards that this directory must be added to `PATH`, e.g. with
   ```sh
   export PATH="$HOME/bin:$PATH"
   ```
   in `~/.zshrc` or `~/.bashrc` (depending on shell). Then open a new terminal. On "No", the script installs no scripts. Then copy `bin/*` yourself into a directory in `PATH`.

Here too, each script is compared individually and asked individually on deviation.

Finally, `sk-setup` warns if `op` is not in `PATH`. It does not install and configure the 1Password CLI (point 3 of the list above).

**After changes to the repository:** run `./sk-setup` again. Changed kits and scripts are adopted after confirmation. Existing sandboxes keep their old kits until you recreate them (`sk-restart`).
