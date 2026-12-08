# So funktioniert es

Aufbau der Konfiguration, Zusammenspiel von Host und Sandbox, Kits und Schutzmechanismen.

Die Konfiguration ist zweigeteilt:

- **Zentral** im Home-Verzeichnis liegt, was für alle Projekte gleich ist.
- **Im Projekt** liegen nur ein oder zwei Dateien: `sbxenv.yaml` und, wenn die Sandbox Dev-Tools braucht, `mise.sandbox.toml`.

```
~/                                   # Home-Verzeichnis (hier: ./home/)
├── .sbxenv.yaml                     # zentrale Defaults für alle Projekte
├── .config/opencode/                # optional, gehört dir: Theme und Shortcuts, wird nur gelesen
└── .sandkasten/
    ├── history/                     # Historie je Sandbox (entsteht automatisch)
    ├── templates/
    │   └── sbxenv.yaml              # Vorlage, aus der sk-init die Projektdatei erzeugt
    └── kits/                        # zentrale Kits
        ├── llm-provider-remote/     #   Modell-Provider per HTTPS: Key, Netz, Modellliste
        ├── llm-provider-local/      #   lokaler Modell-Server per HTTP: Netz, Modellliste, kein Key
        ├── opencode-config/         #   Theme und Shortcuts vom Host
        ├── project-tools/           #   Dev-Tools aus mise.sandbox.toml
        └── requesty-plugin/         #   optional: Budget-Anzeige für Requesty

<projekt>/                           # Workspace und Startverzeichnis
├── sbxenv.yaml                      # Name, Provider, Secrets, optionale Kits
└── mise.sandbox.toml                # Dev-Tools dieses Projekts
```

Dieses Repository ist so aufgebaut:

```
sk-setup                             # richtet den Host ein (siehe installation.md)
bin/                                 # sk-init, sk-start, sk-restart, sk-remove
home/                                # Vorlage für das Home-Verzeichnis, sk-setup kopiert es nach ~
docs/                                # ausführliche Dokumentation
```

## Wie sbx beides zusammensetzt

`sk-start` benutzt `sbx env`, um die Sandbox aufzubauen.

`sbx env run` führt `~/.sbxenv.yaml` und `./sbxenv.yaml` zusammen:

| Teil                         | Regel                                                       |
| ---------------------------- | ----------------------------------------------------------- |
| Einzelwerte                  | Das Projekt überschreibt die Defaults.                      |
| `args`                       | Je Name. Das Projekt überschreibt einzelne `default`-Werte. |
| `kits`                       | Die Listen werden aneinandergehängt.                        |
| `secrets`, `bindings`, `env` | Je Schlüssel zusammengeführt.                               |
| `additionalWorkspaces`       | Aneinandergehängt. Gleiches `target` ersetzt den Eintrag.   |
| `entrypoint`, `cmd`          | Spätere Listen ersetzen frühere.                            |

Zwei Regeln:

- `name` darf nur in `./sbxenv.yaml` (im Projekt) stehen.
- Wer `sbx env` einen Pfad übergibt, überspringt `~/.sbxenv.yaml`. Deshalb immer **ohne Pfad aus dem Projektordner** starten.

## Was zentral steht

`~/.sbxenv.yaml` enthält:

- den Agent `shell`, der `opencode` in einer Login-Shell startet (damit die mise-Tools im `PATH` sind),
- den Workspace `${{ env.projectDir }}`, also das Verzeichnis, aus dem man startet,
- die Liste der globalen Kits, die in jede Sandbox geladen werden sollen,
- einen Host-Befehl (`lifecycle.initialize`), der den Historie-Ordner anlegt und die opencode-Config bereitstellt,
- die Mounts für Historie und Config,
- generische Defaults wie `providerBasePath` und `EDITOR`.

Dort stehen **kein Provider, kein Secret und kein Binding**. Das legt jedes Projekt selbst fest.

## Die Kits

Kits haben kein Dockerfile. Alles steht im Descriptor (`<name>.yaml`).

| Kit                  | Herkunft                          | Aufgabe                                                                                           |
| -------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------- |
| `sbx/shell`          | Docker                            | Basis: Debian, bash, git, Benutzer `agent`, vim, jq                                               |
| `sbx/opencode-mixin` | Docker                            | opencode 2.x                                                                                      |
| `sbx/mise`           | Docker                            | `mise`                                                                                            |
| `project-tools`      | zentral                           | `mise install` beim Erstellen (Download-Netz nur währenddessen), Sandbox-Hinweis für den Agenten  |
| `llm-provider-remote` | zentral (Standard)               | Key-Injection und Netzfreigabe für einen HTTPS-Host, Plugin mit dynamischer Modellliste, Default-Modell |
| `llm-provider-local` | zentral, nur bei `providerKind: local` | Netzfreigabe für einen lokalen Modell-Server per HTTP (ohne Key), Plugin mit dynamischer Modellliste, Default-Modell |
| `opencode-config`    | zentral                           | kopiert `cli.json` und `themes/` vom Host bei jedem Start                                         |
| `requesty-plugin`    | zentral, **pro Projekt optional** | Budget und Verbrauch des Requesty-Keys in der opencode-TUI                                        |

## Hintergründe

- **Credential:** Die Sandbox sieht nur einen Platzhalter in `LLM_API_KEY` (mit dem Plugin-Kit auch in `REQUESTY_API_KEY`). Der Host-Proxy setzt den echten Key nur für den Provider-Host.
- **Netz:** Standard ist „alles gesperrt“. Zur Laufzeit offen sind der API-Host, die Doku-Hosts und GitHub (`github.com`, `api.github.com`) aus `project-tools` und die Hosts des opencode-Mixins. Die Download-Hosts für die Tools sind nur während `mise install` beim Erstellen offen.
- **mise:** `MISE_OVERRIDE_CONFIG_FILENAMES=mise.sandbox.toml` steht im Container-Env, mise liest nur diese Datei. Der Install-Hook führt einmal `mise trust` aus. Das Docker-Kit `sbx/mise` trägt dagegen `MISE_TRUSTED_CONFIG_PATHS="/"` in die `~/.bashrc` ein. In interaktiven Shells vertraut mise damit jeder Datei. Das lässt sich hier nicht ändern.
- **opencode-Config:** Der Host-Befehl kopiert aus `~/.config/opencode` nur `cli.json` und `themes/` nach `~/.sandkasten/history/.config-stage/<name>/`. Der Ordner ist read-only nach `~/.host-config/opencode` gemountet. `opencode-config` kopiert bei jedem Start nach `~/.config/opencode`. Nicht kopiert werden:
  - `AGENTS.md`, `agents/`, `commands/`, `skills/`: Host-Anweisungen (Mac, Nix usw.) wären in der Sandbox falsch. Das Projekt bringt seine eigenen mit.
  - `opencode.json`: damit der Host-Provider nicht mit dem Plugin kollidiert und keine Key-Hinweise mitkommen.
  - `plugins/` und das Feld `plugins` der `cli.json`: Host-Plugins bräuchten Netzfreigaben.
- **Hinweis für den Agenten:** Der letzte Install-Hook von `project-tools` schreibt einen Abschnitt in die globale `~/.config/opencode/AGENTS.md` der Sandbox: eingeschränktes Netz, installierte Tools (`mise ls`). Die `AGENTS.md` des Projekts bleibt unberührt.
- **Modellliste:** Das Plugin `~/.config/opencode/plugins/<providerId>.ts` fragt beim Start `<basePath>/models` ab und registriert Provider und Modelle bei opencode.
- **Historie:** `~/.sandkasten/history/<name>/` ist als `~/.local/share/opencode` gemountet. Jede Sandbox braucht einen eigenen Ordner, weil jede ihren eigenen opencode-Server mit eigener SQLite-DB startet. sbx expandiert `~` und `$HOME` nicht, deshalb nutzt `~/.sbxenv.yaml` `${{ env.fileDir }}`, das Verzeichnis der Datei, also das Home-Verzeichnis. Der Name wird als Verzeichnisname benutzt (auch mit `rm -rf`). Das Muster von `sandboxName` schließt `..`, `/` und `'` aus.

## Schutz der Konfiguration

- `~/.sbxenv.yaml` und `~/.sandkasten/kits/` liegen außerhalb jedes Workspaces. Der Agent kann sie nicht ändern. Das entspricht der Empfehlung der sbx-Doku.
- `sbxenv.yaml` des Projekts liegt im Workspace-Root. sbx mountet sie dort schreibgeschützt. Sie enthält keine Host-Befehle.
- Alle Host-Befehle stehen in `lifecycle.initialize` von `~/.sbxenv.yaml`. Sie erscheinen im Plan und brauchen Zustimmung. Den Plan vor dem Bestätigen prüfen.
- `mise.sandbox.toml` und Projekt-Kits sind schreibbar. Änderungen wirken erst beim nächsten Erstellen. Vorher `git diff` und `sbx env plan`.
