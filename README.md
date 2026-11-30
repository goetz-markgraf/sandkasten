# Sandkasten

**opencode in einer abgeschotteten Docker Sandbox: ein Template für [`sbx`](https://docs.docker.com/ai/sandboxes/).**

Mit Sandkasten startest du den KI-Agenten [opencode](https://opencode.ai) in einer Docker Sandbox. Die Sandbox kennt weder deine API-Keys noch das offene Internet. Sie ist pro Projekt mit einer einzigen Datei konfigurierbar.

Das Kürzel `sk` in den Befehlen steht für *Sandkasten*.

## Das Problem

Ein KI-Coding-Agent liest Code, führt Befehle aus und lädt Pakete nach. Auf dem eigenen Rechner hat er damit Zugriff auf alles, was du auch siehst: API-Keys in Umgebungsvariablen, SSH-Schlüssel, das ganze Netz. Ein manipulierter Prompt, ein bösartiges Paket oder ein Plugin mit Schwachstelle genügen, damit Geheimnisse abfließen (siehe [Weiterführendes](#weiterführendes)).

Eine Docker Sandbox löst einen Teil davon. Die Einrichtung pro Projekt ist aber aufwendig: Modell-Provider, Netzfreigaben, Dev-Tools und Historie müssen jedes Mal neu verdrahtet werden. Sandkasten nimmt dir diese Arbeit ab.

## Was Sandkasten löst

- **Netz gesperrt.** Aus der Sandbox sind nur einzelne, ausdrücklich freigegebene Hosts erreichbar.
- **Keine API-Keys in der Sandbox.** Die Keys bleiben auf dem Host, z. B. in 1Password. Die Sandbox sieht nur einen Platzhalter. Der Proxy des Hosts setzt den echten Key ein, und nur für den freigegebenen Provider-Host.
- **Historie auf dem Host.** Die opencode-Sessions liegen unter `~/.sandkasten/history/`. Du kannst sie auswerten, und sie überstehen das Neuaufsetzen der Sandbox.
- **Jeder Provider.** Jede OpenAI-kompatible API funktioniert. Die Modellliste wird dynamisch abgefragt, du musst die Modelle nicht in der `opencode.json` aufzählen.
- **Dev-Tools pro Projekt.** Java, Node, Python, Gradle, Rust … stehen in einer `mise.sandbox.toml` und werden einmal beim Erstellen installiert.
- **Wenig Konfiguration im Projekt.** Alles Gemeinsame liegt zentral im Home-Verzeichnis. Ein Projekt braucht nur eine `sbxenv.yaml` und optional eine `mise.sandbox.toml`.

## Voraussetzungen

- [`sbx`](https://docs.docker.com/ai/sandboxes/get-started/install/) (Docker Sandboxes CLI)
- bash und git
- optional: die [1Password CLI](https://developer.1password.com/docs/cli/) (`op`), angemeldet. Sie ist die Standard-Quelle für Secrets. Andere Quellen funktionieren auch (siehe [sbx-Doku](https://docs.docker.com/ai/sandboxes/)).

Entwickelt und getestet wurde mit `sbx` auf macOS. Was sonst noch geprüft ist, steht im [Teststand](docs/testing-status.md).

## Schnellstart

Einmal pro Rechner:

```sh
git clone <dieses-repository> && cd sandkasten
./sk-setup
```

`sk-setup` kopiert die zentralen Dateien nach `~` und installiert die Befehle `sk-init`, `sk-start`, `sk-restart` und `sk-remove`. Es fragt vor jeder Änderung nach. Ohne installiertes `sbx` bricht es ab, ohne etwas zu ändern. Details: [Einrichtung auf dem Host](docs/installation.md).

Dann in jedem Projekt:

```sh
cd ~/projekte/mein-projekt
sk-init       # legt sbxenv.yaml an (Name, Provider, Secret)
sk-start      # erstellt die Sandbox und startet opencode
```

Vor dem ersten `sk-start` die erzeugte `sbxenv.yaml` prüfen. Mindestens der Provider und der Pfad zum Secret müssen zu deinem Setup passen, siehe [Ein neues Projekt einrichten](docs/project-setup.md).

## Benutzung im Alltag

Alle Befehle laufen im Projektverzeichnis, ohne Pfad-Argument:

| Befehl                  | Wirkung                                                         |
| ----------------------- | --------------------------------------------------------------- |
| `sk-init`               | Verzeichnis für eine Sandbox einrichten (`sbxenv.yaml` anlegen) |
| `sk-start`              | Sandbox erstellen und opencode starten, oder wieder anhängen    |
| `sk-start --continue`   | opencode mit Parametern starten, hier: letzte Session fortsetzen |
| `sk-restart`            | Sandbox entfernen und neu erstellen (nach Konfigurationsänderungen) |
| `sk-remove`             | Sandbox entfernen. Die Historie bleibt erhalten.                |

Änderungen an Kits, Secrets, Bindings, Mounts oder `mise.sandbox.toml` wirken erst nach `sk-restart`. Mehr dazu in [Im Alltag benutzen](docs/commands.md).

## Dokumentation

| Thema                                                 | Inhalt                                                                                                         |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| [So funktioniert es](docs/how-it-works.md)            | Aufbau (zentral und im Projekt), Zusammenspiel mit `sbx env`, die Kits, Hintergründe, Schutz der Konfiguration |
| [Einrichtung auf dem Host](docs/installation.md)      | Einmalige Schritte, was `sk-setup` genau tut                                                                   |
| [Ein neues Projekt einrichten](docs/project-setup.md) | `sk-init`, die `sbxenv.yaml` anpassen, Provider wählen, Dev-Tools, Umgebungsvariablen                          |
| [Im Alltag benutzen](docs/commands.md)                | `sk-start`, `sk-restart`, `sk-remove`, was beim ersten Erstellen passiert, was wann wirkt                      |
| [Weitere Hosts freigeben](docs/network-access.md)     | Netzfreigaben für Tools und APIs                                                                               |
| [Eigene Kits](docs/custom-kits.md)                    | Ein Kit schreiben, Bausteine, Credentials, Regeln und Fallen                                                   |
| [Kits veröffentlichen](docs/publishing-kits.md)       | Kits per GitHub oder Docker Hub im Team teilen                                                                 |
| [Requesty-Budget-Plugin](docs/requesty-plugin.md)     | Optional: Budget und Verbrauch in der opencode-TUI                                                             |
| [Fehlersuche](docs/troubleshooting.md)                | Diagnose-Befehle und typische Fälle                                                                            |

## Repository-Struktur

```
sk-setup        # richtet den Host ein (das einzige Script, das du hier aufrufst)
bin/            # sk-init, sk-start, sk-restart, sk-remove
home/           # Vorlage für das Home-Verzeichnis; sk-setup kopiert sie nach ~
docs/           # ausführliche Dokumentation
```

## Sicherheitsmodell in Kürze

- Keys und Host-Befehle liegen außerhalb des Workspaces und sind für den Agenten nicht änderbar.
- `sk-setup` setzt auf Wunsch die Netzrichtlinie „Locked Down“. Jede Freigabe ist ein Host, den der Agent erreicht.
- `mise.sandbox.toml` und Projekt-Kits sind für den Agenten schreibbar. Prüfe Änderungen vor dem Neuerstellen mit `git diff` und `sbx env plan`.

Die ausführliche Beschreibung steht unter [Schutz der Konfiguration](docs/how-it-works.md#schutz-der-konfiguration).

## Status

Das Projekt ist ein Template im Aufbau. Die Kits sind mit `sbx` auf macOS getestet. Die `sk-*`-Scripts sind bisher nur mit einem Ersatz-`sbx` unter Linux getestet, nicht mit dem echten `sbx`. Die Liste der offenen Punkte steht im [Teststand](docs/testing-status.md).

## Weiterführendes

- [Docker Sandboxes (`sbx`)](https://docs.docker.com/ai/sandboxes/)
- [opencode](https://opencode.ai)
- Artikel zum Hintergrund: [A leaky AI supply chain is exposing secret user data at an alarming rate](https://arstechnica.com/security/2026/11/a-leaky-ai-supply-chain-is-exposing-secret-user-data-at-an-alarming-rate/) (Ars Technica)
