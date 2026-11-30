# Fehlersuche

Diagnose-Befehle auf dem Host und typische Fälle.

Auf dem Host:

| Frage                                | Befehl                                                                     |
| ------------------------------------ | -------------------------------------------------------------------------- |
| Was würde sbx tun?                   | `sbx env plan`                                                             |
| Welche Hosts sind gesperrt?          | `sbx policy log`                                                           |
| Was passierte bei den Install-Hooks? | `sbx exec <name> -- sh -c 'ls /var/log/sbx-kits; cat /var/log/sbx-kits/*'` |
| Was passierte beim Start?            | `sbx exec <name> -- cat /var/log/sbx-kit-startup.log`                      |
| Welche Plugins kennt opencode?       | `sbx exec <name> -- opencode plugin list`                                  |
| Was steht in der TUI-Config?         | `sbx exec <name> -- cat /home/agent/.config/opencode/cli.json`             |

Typische Fälle:

- **Das Erstellen bricht ab:** Die Ausgabe nennt den Hook und seine Meldung. Danach `so-remove`, Ursache beheben, `so-start`.
- **Eine Kit-Änderung wirkt nicht:** Die Sandbox muss neu erstellt werden. Außerdem prüfen, ob die Änderung wirklich in `~/.sbx-kit` angekommen ist. Die Kopie im Repository wird nicht automatisch verwendet: `./so-setup` ausführen, dann `so-restart`.
- **`mise install` scheitert mit Verbindungs- oder 403-Fehlern:** Ein Download-Host ist gesperrt. `sbx policy log` nennt ihn. Freigeben wie in [Weitere Hosts freigeben](network-access.md) beschrieben, dann `so-restart`.
- **Der Provider zeigt keine Modelle:** `sbx policy log` auf gesperrte Hosts prüfen, und ob `providerId`, `providerHost` und die Schlüssel in `secrets` und `bindings` zusammenpassen.
- **Das Plugin fehlt in der TUI:** `opencode plugin list` und `cli.json` prüfen. Ohne Anzeige trotz Eintrag: Hat der Key die Berechtigung `manage`?
