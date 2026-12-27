# Troubleshooting

Diagnostic commands on the host and typical cases.

On the host:

| Question                             | Command                                                          |
| ------------------------------------ | ---------------------------------------------------------------- |
| What would sbx do?                   | `sbx env plan`                                                   |
| Which hosts are blocked?             | `sbx policy log`                                                 |
| What happened at the install hooks?  | `sbx exec <name> -- sh -c 'cat /var/log/*-kits/*/install-*.log'` |
| What happened at startup?            | `sbx exec <name> -- sh -c 'cat /var/log/*-startup.log'`          |
| Which plugins does opencode know?    | `sbx exec <name> -- opencode plugin list`                        |
| What is in the TUI config?           | `sbx exec <name> -- cat /home/agent/.config/opencode/cli.json`   |

Typical cases:

- **Creation aborts:** The output names the hook and its message. Then `sk-remove`, fix the cause, `sk-start`.
- **A kit change has no effect:** The sandbox must be recreated. Also check whether the change really arrived in the central kits folder (`~/.sandkasten/kits` or `$XDG_DATA_HOME/sandkasten/kits`). The copy in the repository is not automatically used: run `./sk-setup`, then `sk-restart`.
- **`mise install` fails with connection or 403 errors:** A download host is blocked. `sbx policy log` names it. Allow it as described in [Allowing Additional Hosts](network-access.md), then `sk-restart`.
- **The provider shows no models:** Check `sbx policy log` for blocked hosts, and whether `providerId`, `providerHost`, and the keys in `secrets` and `bindings` match.
- **The plugin is missing in the TUI:** Check `opencode plugin list` and `cli.json`. No display despite entry: does the key have the `manage` permission?
