# Optional: Requesty Budget Plugin

Budget, monthly usage, and cost per model in the opencode TUI.

The kit `requesty-plugin` shows budget, monthly usage, and cost per model in the opencode TUI (sidebar, prompt, `/requesty`). It uses the npm package `@christiangalsterer/opencode-requesty-plugin` and is only intended for projects with Requesty.

Enable in the project:

```yaml
kits:
  - <kits-dir>/requesty-plugin

secrets:
  requesty-management:
    ref: op://<1password-path>

bindings:
  requesty-management:
    apiKey:
      domains: [api-v2.requesty.ai]
```

With plugin options:

```yaml
kits:
  - source: <kits-dir>/requesty-plugin
    args:
      options: '{"sidebar":{"showKeyName":true},"prompt":{"showKeyName":true}}'
```

Notes:

- **Absolute path:** `~`, `$HOME`, and `${HOME}` are not resolved in kit paths. `<kits-dir>` stands for the absolute path to the central kits folder (`~/.sandkasten/kits` or `$XDG_DATA_HOME/sandkasten/kits`). `sk-init` automatically enters this path in the commented examples of the template. It contains your username and therefore does not fit in a shared project. For a team, publishing is better ([Publishing Kits](publishing-kits.md)).
- **Own service:** The management API (`api-v2.requesty.ai`) is a different host than the router. It has its own secret and binding. The key may be the same, but needs the `manage` permission.
- **Variables:** The plugin reads `REQUESTY_API_KEY`. The model provider therefore uses `LLM_API_KEY` by default.
- **Args:** `version`, `options` (JSON object), `service`, `host`, `envName`.
- **Network:** `registry.npmjs.org` at creation, only `api-v2.requesty.ai` at runtime.
- **Without Requesty:** omit the kit entry and the `requesty-management` entries in `secrets` and `bindings`.

This is how the kit works:

1. An install hook (as root) chowns `~/.config/opencode` and `~/.cache/opencode` to the user `agent`. The hook of the opencode mixin does this only later. Without this step, `opencode plugin add` fails with `EACCES`.
2. A second install hook fetches the package with `opencode plugin add` and enters it in `~/.config/opencode/cli.json`. If this fails, creation aborts with an error message.
3. A startup hook re-enters the entry on every start, because `opencode-config` re-copies `cli.json` from the host every time.
