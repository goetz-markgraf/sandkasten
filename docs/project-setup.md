# Setting Up a New Project

`sk-init`, adjusting `sbxenv.yaml`, choosing a provider, dev tools, and environment variables.

In the project directory:

```sh
cd ~/projects/my-project
sk-init
```

## sk-init

`sk-init` creates the project file `sbxenv.yaml` in the current directory. `sk-init local` uses the template for a local model server instead (see [Local Model Server](#local-model-server)).

1. In the home directory itself it aborts: `~` must never become the workspace of a sandbox.
2. It asks for the **name of the sandbox**. The default is the name of the current directory, truncated to the allowed characters: other characters (including `_`) and double `.`, `-` become a `-`, at most 63 characters, e.g. `my__app (2)` → `my-app-2`. ENTER accepts it. An invalid entry (rules see checklist) aborts.
3. If a `sbxenv.yaml` already exists, it asks before overwriting (default No). If it is a symlink, it only replaces the link, never the file it points to.
4. It generates `sbxenv.yaml` from the template `~/.sandkasten/templates/sbxenv.yaml` (with `local`: `sbxenv-local.yaml`). If `XDG_CONFIG_HOME` is set, `$XDG_CONFIG_HOME/sandkasten/templates/` is used.
5. It sets the name in quotes as `args.sandboxName.default` (so that names like `true` or `123` remain text) and replaces every `<SK_KITS_DIR>` of the template with the absolute kits path (`~/.sandkasten/kits` or `$XDG_DATA_HOME/sandkasten/kits` if `XDG_DATA_HOME` is set absolutely), because sbx does not resolve `~` and environment variables in kit paths. If the template is missing or has no `args.sandboxName.default`, it aborts. Run `./sk-setup` first then.

> **Note on `XDG_*_HOME`:** `sk-init` evaluates `XDG_CONFIG_HOME` and `XDG_DATA_HOME` anew on every call, while `sk-setup` fixes the paths when rendering `~/.sbxenv.yaml`. Use the same environment for `sk-setup` and `sk-init` (e.g. not once login shell and once IDE terminal with different variables), otherwise the template or kits path points to a directory where nothing is installed.

The template lives in the repository under `home/.sandkasten/templates/sbxenv.yaml`. It uses `<SK_KITS_DIR>` instead of a fixed path and contains Requesty as provider. For other providers or custom defaults, adjust the installed template (under `~/.sandkasten/templates/` or `$XDG_CONFIG_HOME/sandkasten/templates/`). On the next `sk-setup`, the script will then ask before overwriting. Alternatively, change the generated `sbxenv.yaml` after `sk-init`.

`sk-init` does **not** create a `mise.sandbox.toml`. The sandbox also starts without one. For dev tools, create it yourself in the project (see [Dev Tools](#dev-tools)).

Then adjust the generated `sbxenv.yaml`:

## Checklist

- [ ] **Sandbox name:** `args.sandboxName.default`. `sk-init` has set it. It must be unique and determines sandbox and history folder. Allowed are 2 to 63 letters, digits, `.` and `-` (no `_`, as in `sbx`). A letter or digit must be at the beginning and end, `default` is reserved. `sk-init` checks this; `.sbxenv.yaml` only checks the characters.
- [ ] **Provider:** `providerId`, `providerHost`, and optionally `providerPort`, `providerName`, and `providerBasePath` (see [Choosing a Provider](#choosing-a-provider)).
- [ ] **Secret and binding** (only for `remote`; a local server needs neither): The key must equal `providerId`, the domain must equal `providerHost`. The secret is injected into the call via this host and is not visible inside the sandbox.
- [ ] **Dev tools:** `mise.sandbox.toml`. Add a list of applications under `[tools]` that should be available in the sandbox.
- [ ] **Network permissions for the tools:** If the tools need additional download hosts, create a project kit with `network-policy@1` and add it under `kits:`, see [Allowing Additional Hosts](network-access.md).
- [ ] **Kits:** Local kits can optionally be configured here, as well as those loaded from the internet. Kits located in the $HOME directory cannot be selected here, because environment variables and `~` are not resolved.

## Choosing a Provider

An OpenAI-compatible API that lists its models under `<host>[:<port>]<basePath>/models` is sufficient. The kits `llm-provider-remote` and `llm-provider-local` don't know any provider. `id` and `host` have no default. If they are missing, creation aborts.

Example Requesty (as it appears in the template `home/.sandkasten/templates/sbxenv.yaml`):

```yaml
args:
  providerId:   { default: requesty }
  providerName: { default: Requesty }
  providerHost: { default: router.eu.requesty.ai }

secrets:
  requesty:
    ref: op://Employee/RequestyApiKey/password

bindings:
  requesty:
    apiKey:
      domains: [router.eu.requesty.ai]
```

Example OpenRouter: `providerId: openrouter`, `providerHost: openrouter.ai`, `providerBasePath: /api/v1`, plus `secrets.openrouter` and `bindings.openrouter` with domain `openrouter.ai`.

If the API does not run on the HTTPS standard port, `providerPort` is added. Example: `providerHost: llm.example.com`, `providerPort: "8443"`. The kit then only allows `llm.example.com:8443` (not port 443) and uses `https://llm.example.com:8443<basePath>` as API URL. The `domains` in the binding remain the pure host without port. Whether the proxy associates key injection with a non-standard port using this notation has not yet been verified against the real `sbx`. If the sandbox shows a placeholder key as 401, try `llm.example.com:8443` in the binding.

Map keys in `secrets` and `bindings` cannot use args. Therefore they must manually match `providerId`. sbx does not check this and does not abort on a mismatch (tested). A typo therefore doesn't become apparent at creation. After creation, verify with `sbx secret ls` and `sbx env plan` that the names match.

| Arg                | Default       | Meaning                                                                                                                                          |
| ------------------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `providerKind`     | `remote`      | `remote`: HTTPS API with key from the vault. `local`: model server on your own machine via HTTP, without key (see [Local Model Server](#local-model-server)) |
| `providerId`       | –             | Provider ID in opencode and service name of the secret                                                                                           |
| `providerHost`     | –             | API host, only target for key injection and network permission                                                                                   |
| `providerPort`     | `443`         | TCP port of the API host. Only this port is allowed (`host:port`). Specify as string, e.g. `"8443"`                                              |
| `providerName`     | ID            | Display name in opencode                                                                                                                         |
| `providerBasePath` | `/v1`         | Path of the API on the host                                                                                                                      |
| `providerEnvName`  | `LLM_API_KEY` | Variable with the placeholder in the sandbox. This does not contain the secret itself but only a placeholder that is replaced by sbx on the call. |
| `defaultModel`     | empty         | Model ID without provider prefix. Empty: the first model of the list, only as long as none is in `opencode.json` yet                             |

## Local Model Server

For ollama, LM Studio, llama.cpp, vLLM, and similar servers on your own machine, there is a dedicated kit, `llm-provider-local`. It is the exception: without `providerKind`, `remote` applies. The difference from `remote`:

- **HTTP instead of HTTPS.** The API URL is `http://<host>:<port><basePath>`.
- **No secret, no binding.** Over HTTP, the sbx proxy does not inject keys. The kit therefore has no credential capability, and `secrets` and `bindings` are omitted. The plugin sends the fixed key `local`, which local servers ignore. You can set any other text under `env:` (`LLM_API_KEY: ...`). It then lies in plaintext in the sandbox, so never a real secret.
- **Port adjustable.** `providerPort` (template default: `11434`, ollama). Only this port is allowed, for `host.docker.internal` and `localhost`.
- **Full access to the server.** There is no path restriction. The agent can call everything the server offers, e.g. with ollama also load or delete models.

The easiest way to start is with the template for local servers:

```sh
sk-init local
```

It contains:

```yaml
args:
  providerKind: { default: local }
  providerId:   { default: ollama }
  providerName: { default: Ollama }
  providerHost: { default: host.docker.internal }
  providerPort: { default: "11434" }
```

Common ports: ollama `11434`, LM Studio `1234`, llama.cpp `8080`, vLLM `8000`.

- **Host:** `host.docker.internal` is the machine on which `sbx` runs. If the server only listens on `127.0.0.1` and is not reachable, bind it to all interfaces (ollama: `OLLAMA_HOST=0.0.0.0`).
- **Server not running:** Then the model list is empty and no default model is set. Start the server and `sk-restart`, or select the model manually in opencode.
- **Not verified:** Whether `sbx` accepts the permission `localhost:<port>` without asking and whether the plugin's HTTP calls go through the proxy has not yet been tested against the real `sbx`. `sbx env plan` and `sbx policy log` show it.

## Dev Tools

Edit `mise.sandbox.toml` in the project. Only this file counts, an existing `mise.toml` is ignored by the sandbox. The tools are installed once at creation. After that, the sandbox needs no network access for them.

- **New download host:** A tool that needs additional hosts during `mise install` fails as long as they are locked. How to allow them is described in [Allowing Additional Hosts](network-access.md).
- **Missing system library** (e.g. `libatomic1` for Node): add the apt package in the first install hook of `project-tools`.

## Environment Variables

`env:` in `sbxenv.yaml`, e.g. `JAVA_TOOL_OPTIONS`. Centrally there is `EDITOR: vim`.
