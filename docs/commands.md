# Im Alltag benutzen

Die `so-*`-Befehle im Überblick und was beim Erstellen und Ändern einer Sandbox passiert.

Alle Befehle im Projektverzeichnis, ohne Pfad-Argument. Die `so-*`-Scripts sind dünne Hüllen um `sbx env`:

| Aufgabe                                                      | Script                    | Entspricht                                    |
| ------------------------------------------------------------ | ------------------------- | --------------------------------------------- |
| Verzeichnis für eine Sandbox einrichten                      | `so-init`                 | – (siehe [Projekt einrichten](project-setup.md))                         |
| Sandbox erstellen und opencode starten, oder wieder anhängen | `so-start`                | `sbx env run`                                 |
| opencode mit Parametern starten                              | `so-start <parameter>`    | `sbx env run -- "exec opencode <parameter>"`  |
| Sandbox entfernen und neu starten                            | `so-restart`              | `sbx env rm`, dann `so-start`                 |
| Sandbox entfernen (Historie bleibt)                          | `so-remove`               | `sbx env rm`                                  |

Für alles andere direkt `sbx` benutzen:

| Aufgabe                              | Befehl                     |
| ------------------------------------ | -------------------------- |
| Shell statt opencode                 | `sbx env run -- bash`      |
| Einen Befehl in der Sandbox ausführen | `sbx env exec -- <befehl>` |

## so-start

```sh
so-start                       # opencode starten (Sandbox wird bei Bedarf erstellt)
so-start --continue            # opencode mit Parametern, hier: letzte Session fortsetzen
so-start -s <session-id>       # eine bestimmte Session öffnen
```

- Ohne Parameter läuft `sbx env run`. Es startet `opencode` mit dem zentralen Standard und hängt sich an eine laufende Sandbox an.
- Mit Parametern startet `so-start` `opencode` mit genau diesen Parametern (`sbx env run -- "exec opencode …"`). Anführungszeichen und Leerzeichen in den Parametern bleiben erhalten.
- Es startet **immer nur opencode**. Wer etwas anderes in der Sandbox ausführen will, ruft `sbx env run -- <befehl>` direkt auf, z. B. `sbx env run -- bash`.
- Steht im aktuellen Verzeichnis weder `sbxenv.yaml` noch `.sbxenv.yaml`, bricht das Script mit dem Hinweis ab, zuerst `so-init` auszuführen.
- Im Home-Verzeichnis selbst bricht es immer ab. Dort liegt `~/.sbxenv.yaml`, und `~` würde sonst samt `~/.ssh` und der zentralen Konfiguration zum beschreibbaren Workspace. Diese Prüfung haben alle `so-*`-Scripts.

## so-restart

```sh
so-restart                     # Sandbox entfernen und neu erstellen
so-restart --continue          # danach opencode mit Parametern starten
```

Das ist der übliche Weg nach einer Konfigurationsänderung, die erst bei einer neuen Sandbox wirkt (Kits, Secrets, Bindings, Mounts, `mise.sandbox.toml`, siehe [Was wann wirkt](#was-wann-wirkt)). Es entfernt die Sandbox mit `sbx env rm` und startet sie über `so-start` neu. Parameter gehen wie bei `so-start` an opencode. Die Historie bleibt erhalten. Wie `so-start` bricht es ab, wenn im aktuellen Verzeichnis weder `sbxenv.yaml` noch `.sbxenv.yaml` steht, und im Home-Verzeichnis. Scheitert `sbx env rm`, etwa weil es noch keine Sandbox gibt, startet es nichts. Dann `so-start` benutzen.

## so-remove

```sh
so-remove                      # Sandbox entfernen
so-remove --prune-bindings     # zusätzlich die host-globalen Bindings löschen
```

Entfernt die Sandbox des aktuellen Verzeichnisses mit `sbx env rm`. Zusätzliche Optionen gehen unverändert an `sbx env rm`. Die Historie unter `~/.sbx-history/<name>/` bleibt bestehen. Ohne `sbxenv.yaml` oder `.sbxenv.yaml` im aktuellen Verzeichnis und im Home-Verzeichnis bricht es ab. Zu `--prune-bindings` siehe unten.

## Beim ersten Erstellen

- sbx zeigt den **Plan** (Kits, Mounts, Host-Befehl, Secrets). Prüfe ihn und bestätige.
- Es kommt die Abfrage **„This kit wants to use these credentials“**. Sie stammt von `sbx/opencode-mixin`, nicht von unseren Kits. Wir nutzen keinen der genannten Dienste, deshalb ist **3 (No)** richtig (Default, ENTER). „Approve all“ ist host-global und wird nicht empfohlen: Ein später gesetzter Key, etwa `sbx secret set github`, würde dann auch in dieser Sandbox injiziert.
- Die Warnung „no OpenAI credentials available“ ist harmlos. Wir nutzen den Provider aus der Projektdatei.

## Was wann wirkt

| Änderung                                                                                 | Wirkt                                  |
| ---------------------------------------------------------------------------------------- | -------------------------------------- |
| `env:`, `entrypoint`, `cmd`                                                              | beim nächsten `run`                    |
| `kits`, `secrets`, `bindings`, Kit-Args, Mounts, `mise.sandbox.toml`, Änderungen an Kits | erst nach `so-restart` (`sbx env rm` und neuem `run`) |

Schlägt das Erstellen fehl, können Teile zurück bleiben (Secrets, halbe Sandbox). Dann immer zuerst `so-remove` (`sbx env rm`).

Was `sbx env rm` (also auch `so-remove` und `so-restart`) laut sbx-Doku entfernt: die Sandbox und ihre Secrets (Secrets gelten pro Sandbox). Die Bindings sind host-global und bleiben stehen. Nur `sbx env rm --prune-bindings` (oder `so-remove --prune-bindings`) löscht sie, und das betrifft auch andere Sandboxen mit denselben Bindings.
