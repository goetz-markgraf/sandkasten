# Sandkasten

**run `opencode` in an isolated Docker Sandbox: a template for [`sbx`](https://docs.docker.com/ai/sandboxes/).**

With Sandkasten you start the AI agent [opencode](https://opencode.ai) in a Docker Sandbox. The sandbox knows neither your API keys nor can it access the open internet. It is configurable per project with a single file.

The abbreviation `sk` in the commands stands for *Sandkasten*.

## The Problem

An AI coding agent reads code, executes commands, and downloads packages. On your own machine it has access to everything you can see: API keys in environment variables, SSH keys, the entire network. A manipulated prompt, a malicious package, or a plugin with a vulnerability is enough for secrets to leak (see [Further Reading](#further-reading)).

A Docker Sandbox solves part of this. But per-project setup is often complex: model providers, network permissions, dev tools, and history must be rewired every time. Sandkasten takes this work off your hands.

## What Sandkasten Solves

- **Network locked down.** Only individually, explicitly allowed hosts are reachable from the sandbox.
- **No API keys in the sandbox.** The keys stay on the host, e.g. in 1Password. The sandbox only sees a placeholder. The host's proxy injects the real key, and only for the allowed provider host.
- **History on the host.** The opencode sessions live under `~/.sandkasten/history/` (or `$XDG_STATE_HOME/sandkasten/history/` if `XDG_STATE_HOME` is set). You can analyze them, and they survive recreating the sandbox.
- **Any provider.** Any OpenAI-compatible API works, including a local server like ollama or LM Studio (see `sk-init local`). The model list is queried dynamically, you don't need to enumerate models in `opencode.json`.
- **Dev tools per project.** Java, Node, Python, Gradle, Rust … are defined in a `mise.sandbox.toml` and installed once at creation time.
- **Minimal configuration in the project.** Everything shared lives centrally in the home directory. A project only needs a `sbxenv.yaml` and optionally a `mise.sandbox.toml`.

## Prerequisites

- [`sbx`](https://docs.docker.com/ai/sandboxes/get-started/install/) (Docker Sandboxes CLI)
- bash and git
- optional: the [1Password CLI](https://developer.1password.com/docs/cli/) (`op`), signed in. It is the default source for secrets. Other sources work too (see [sbx docs](https://docs.docker.com/ai/sandboxes/)).

Developed and tested with `sbx` on macOS.

This project is still a work in progress. It may not fit your situation perfectly, but I trust you can easily adjust it for your case.

## Quick Start

Once per machine:

```sh
git clone <this-repository> && cd sandkasten
./sk-setup
```

`sk-setup` copies the central files to `~` and installs the commands `sk-init`, `sk-start`, `sk-restart`, and `sk-remove`. It asks before every change. Without `sbx` installed it aborts without changing anything. Details: [Host Setup](docs/installation.md).

Then in each project:

```sh
cd ~/projects/my-project
sk-init       # creates sbxenv.yaml (name, provider, secret)
# edit sbxenv.yaml
sk-start      # creates the sandbox and starts opencode
```

Before the first `sk-start`, review the generated `sbxenv.yaml`. At minimum the provider and the path to the secret must match your setup, see [Setting Up a New Project](docs/project-setup.md).

## Everyday Usage

All commands run in the project directory, without a path argument:

| Command               | Effect                                                                 |
| --------------------- | ---------------------------------------------------------------------- |
| `sk-init`             | Set up directory for a sandbox (create `sbxenv.yaml`)                  |
| `sk-init local`       | like `sk-init`, with template for a local model server (HTTP, no secret) |
| `sk-start`            | Create sandbox and start opencode, or reattach                         |
| `sk-start --continue` | Start opencode with parameters, here: `--continue` to continue last session |
| `sk-restart`          | Remove sandbox and recreate (after configuration changes)              |
| `sk-remove`           | Remove sandbox. History is preserved.                                  |

Changes to kits, secrets, bindings, mounts, or `mise.sandbox.toml` only take effect after `sk-restart`. More in [Everyday Usage](docs/commands.md).

## Documentation

| Topic                                                            | Content                                                                                                    |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [How It Works](docs/how-it-works.md)                             | Structure (central and in project), interaction with `sbx env`, the kits, background, configuration protection |
| [Host Setup](docs/installation.md)                               | One-time steps, what `sk-setup` does exactly                                                               |
| [Setting Up a New Project](docs/project-setup.md)                | `sk-init`, adjusting `sbxenv.yaml`, choosing a provider, dev tools, environment variables                  |
| [Everyday Usage](docs/commands.md)                               | `sk-start`, `sk-restart`, `sk-remove`, what happens on first creation, what takes effect when              |
| [Allowing Additional Hosts](docs/network-access.md)              | Network permissions for tools and APIs                                                                     |
| [Custom Kits](docs/custom-kits.md)                               | Writing a kit, building blocks, credentials, rules and pitfalls                                            |
| [Publishing Kits](docs/publishing-kits.md)                       | Sharing kits via GitHub or Docker Hub within a team                                                        |
| [Requesty Budget Plugin](docs/requesty-plugin.md)                | Optional: budget and usage in the opencode TUI                                                             |
| [Troubleshooting](docs/troubleshooting.md)                       | Diagnostic commands and typical cases                                                                      |

## Repository Structure

```
sk-setup        # sets up the host (the only script you call here)
bin/            # sk-init, sk-start, sk-restart, sk-remove
home/           # template for the home directory; sk-setup copies it to ~
docs/           # detailed documentation
```

## Security Model in Brief

- Keys and host commands live outside the workspace and cannot be modified by the agent.
- `sk-setup` optionally sets the network policy to "Locked Down". Every permission is a host the agent can reach.
- `mise.sandbox.toml` and project kits are writable by the agent. Review changes before recreating with `git diff` and `sbx env plan`.

The detailed description is under [Configuration Protection](docs/how-it-works.md#configuration-protection).

## Further Reading

- [Docker Sandboxes (`sbx`)](https://docs.docker.com/ai/sandboxes/)
- [opencode](https://opencode.ai)
- Background article: [A leaky AI supply chain is exposing secret user data at an alarming rate](https://arstechnica.com/security/2026/11/a-leaky-ai-supply-chain-is-exposing-secret-user-data-at-an-alarming-rate/) (Ars Technica)
