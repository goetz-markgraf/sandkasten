# Einmalige Einrichtung auf dem Host

Voraussetzungen und `sk-setup`: Was einmal pro Rechner passiert.

Die Punkte 1 und 2 erledigt [`sk-setup`](#sk-setup) (Punkt 4) nach Rückfrage. Sie sind hier aufgeführt, damit man weiß, was dort passiert, und um sie von Hand zu setzen.

1. **Netzrichtlinie** auf „Locked Down“ setzen. Das geht nur, solange noch keine Richtlinie gewählt ist:
   ```sh
   sbx policy init deny-all
   ```
2. **Host-Befehle merken**, damit sbx nicht bei jedem Start fragt:
   ```sh
   sbx settings set env.rememberHostCommands true
   ```

   Der Befehl in `~/.sbxenv.yaml`, der auf dem Host ausgeführt wird (`initialize`), erscheint im Plan und braucht eine Genehmigung. Mit dieser Einstellung fragt sbx nur beim ersten Start und wenn sich der Befehl ändert. Sie gilt für alle Umgebungen auf dem Host.
3. **1Password CLI** (`op`) installieren und anmelden. Das Verzeichnis von `op` muss als absoluter Pfad im `PATH` stehen. Andere Secret-Quellen gehen auch (`command`, `value`, siehe sbx-Doku).
4. **`sk-setup` ausführen** (siehe [sk-setup](#sk-setup)). Es setzt die Punkte 1 und 2, kopiert die zentralen Dateien ins Home-Verzeichnis und installiert die `sk-*`-Scripts.

## sk-setup

`sk-setup` liegt im Hauptverzeichnis dieses Repositories und ist das **einzige Script, das man dort aufruft**. Alle anderen Scripts kopiert es an einen Ort im `PATH`. Es baut auf einem „nackten“ System alles auf, damit danach `sk-init` im ersten Projekt funktioniert.

```sh
./sk-setup
```

Es braucht keine Parameter und kann beliebig oft laufen. Es führt drei Schritte aus, die nacheinander laufen. Ohne installiertes `sbx` läuft keiner davon über den Test in Schritt 1 hinaus:

**1. `sbx` prüfen und die einmaligen Einstellungen setzen**

- Ist `sbx` nicht installiert, **bricht das Script hier ab** und ändert nichts: Es kopiert keine Dateien und installiert keine Scripts. Es gibt den Hinweis aus, `sbx` zu installieren ([Anleitung](https://docs.docker.com/ai/sandboxes/get-started/install/)) und `sk-setup` danach erneut auszuführen.
- Ist `sbx` vorhanden, fragt das Script bei beiden Einstellungen einzeln nach (`[y/N]`, Default Nein), weil sie für den ganzen Rechner gelten:
  - `sbx policy init deny-all` (Netzrichtlinie „Locked Down“). sbx erlaubt das nur, solange noch keine Richtlinie gewählt ist. Scheitert der Befehl, ist entweder schon eine Richtlinie gesetzt (sie bleibt unverändert) oder sbx meldet einen anderen Fehler. Das Script unterscheidet beides nicht.
  - `sbx settings set env.rememberHostCommands true`.
- Zwischen den beiden Fragen zeigt das Script **immer** die aktive Netzrichtlinie (`sbx policy ls`) mit einem Hinweis, worauf zu achten ist: Der Default muss „deny“ sein, und keine Regel darf alle Hosts (`**`) erlauben. Jede Allow-Regel ist ein Host, den alle Sandboxen erreichen dürfen. So sieht man auch, ob „Locked Down“ wirklich gilt, wenn `policy init` gescheitert ist. Eine vorhandene Richtlinie ändern oder zurücksetzen: `sbx policy reset` (löscht auch alle lokalen Regeln), dann `sk-setup` erneut ausführen.

**2. Zentrale Dateien installieren**

Standardmäßig landen die zentralen Dateien unter `~/.sandkasten/`. Sind XDG-Umgebungsvariablen (als absolute Pfade) gesetzt, nutzt `sk-setup` stattdessen die jeweilige XDG-Basis – einzeln pro Variable:

| Quelle                                   | Ziel (Default)                        | Ziel mit XDG-Variable                          | Behandlung                               |
| ---------------------------------------- | ------------------------------------- | ---------------------------------------------- | ---------------------------------------- |
| `home/.sbxenv.yaml`                      | `~/.sbxenv.yaml`                      | `~/.sbxenv.yaml` (von `sbx` vorgegeben)        | einzeln                                  |
| `home/.sandkasten/templates/sbxenv.yaml` | `~/.sandkasten/templates/sbxenv.yaml` | `$XDG_CONFIG_HOME/sandkasten/templates/sbxenv.yaml` | einzeln                             |
| `home/.sandkasten/templates/sbxenv-local.yaml` | `~/.sandkasten/templates/sbxenv-local.yaml` | `$XDG_CONFIG_HOME/sandkasten/templates/sbxenv-local.yaml` | einzeln                             |
| `home/.sandkasten/kits/`                 | `~/.sandkasten/kits/`                 | `$XDG_DATA_HOME/sandkasten/kits/`              | **als eine Einheit**, alle Kits zusammen |
| –                                        | `~/.sandkasten/history/`              | `$XDG_STATE_HOME/sandkasten/history/`          | wird nur als leeres Verzeichnis angelegt |
| –                                        | `~/.sandkasten/config-stage/`         | `$XDG_CACHE_HOME/sandkasten/config-stage/`     | wird nur als leeres Verzeichnis angelegt |

Nur diese Einträge werden installiert. Alles andere unter `home/` ignoriert das Script, auch neu hinzugekommene Dateien.

- **`config-stage/` ist flüchtig:** Er liegt unter `~/.sandkasten/config-stage/` (mit `XDG_CACHE_HOME` unter `$XDG_CACHE_HOME/sandkasten/config-stage/`). Sein Inhalt wird bei jedem Start neu aus `cli.json` und `themes/` erzeugt.
- Beim Installieren von `~/.sbxenv.yaml` ersetzt `sk-setup` die Platzhalter (`<SK_KITS_DIR>`, `<SK_HISTORY_DIR>`, `<SK_CONFIG_STAGE_DIR>`, `<OPENCODE_CONFIG_DIR>`) durch die konkreten absoluten Pfade, weil `sbx` weder `~` noch Umgebungsvariablen auflöst. Änderst du später eine `XDG_*_HOME`-Variable, führe `./sk-setup` erneut aus und aktualisiere `~/.sbxenv.yaml`.
- **`XDG_*_HOME` konsistent halten:** `sk-setup` legt die Pfade beim Rendern von `~/.sbxenv.yaml` fest. `sk-init` wertet `XDG_CONFIG_HOME` und `XDG_DATA_HOME` dagegen bei jedem Aufruf neu aus. Unterscheidet sich die Umgebung (z. B. Login-Shell gegenüber IDE-Terminal, oder nachträglich gesetzte Variable), zeigen Vorlage oder Kits-Pfad in `sk-init` auf einen Ort, an dem nichts installiert ist.
- Gibt es das Ziel noch nicht, wird kopiert.
- Ist es identisch, passiert nichts (`up to date`).
- **Weicht es ab, fragt das Script für diesen Eintrag einzeln nach** (`[y/N]`, Default Nein). Bei „Nein“ bleibt die vorhandene Datei unverändert (`kept`).
- **Das `kits/`-Verzeichnis ist eine Einheit.** Weicht auch nur eine Datei in einem Kit ab, gibt es eine einzige Rückfrage für alle Kits zusammen. Bei „Ja“ wird das Zielverzeichnis (`~/.sandkasten/kits/` bzw. `$XDG_DATA_HOME/sandkasten/kits/`) **komplett gelöscht und neu kopiert**: Alle Kits werden überschrieben, eigene Änderungen darin gehen verloren, und Kits, die nur dort liegen und nicht im Repository, werden **gelöscht**. Eigene zentrale Kits deshalb in `home/.sandkasten/kits/` des Repositories pflegen.
- Die Dateirechte kommen nicht aus dem Repository. Das Script setzt sie selbst: Verzeichnisse `755`, Dateien `644`, Scripts `755`.
- `~/.config/opencode` (bzw. `$XDG_CONFIG_HOME/opencode`) fasst `sk-setup` nie an: Es legt dort nichts an und überschreibt nichts. Wer opencode auf dem Host nutzt, dessen `cli.json` (Theme, Shortcuts) und `themes/` übernimmt die Sandbox beim Erstellen und bei jedem Start als Kopie. Gibt es den Ordner nicht, startet opencode in der Sandbox mit seinen Standardeinstellungen.
- `~/.sbxenv.yaml` darf kein `name` enthalten.

**3. Die Scripts aus `bin/` installieren**

Das Script installiert nur `sk-init`, `sk-start`, `sk-restart` und `sk-remove`. Andere Dateien in `bin/` ignoriert es. Als Ziel kommen nur diese Verzeichnisse in Frage, in dieser Reihenfolge:

1. `~/bin`, wenn es existiert, schreibbar ist und im `PATH` steht.
2. `~/.local/bin`, unter denselben Bedingungen.
3. Passt keines, sagt es das und fragt, ob es `~/bin` anlegen (oder das vorhandene nutzen) soll. Bei „Ja“ erscheint danach der Hinweis, dass dieses Verzeichnis in den `PATH` aufgenommen werden muss, etwa mit
   ```sh
   export PATH="$HOME/bin:$PATH"
   ```
   in `~/.zshrc` bzw. `~/.bashrc` (je nach Shell). Danach ein neues Terminal öffnen. Bei „Nein“ installiert das Script keine Scripts. Dann `bin/*` selbst in ein Verzeichnis im `PATH` kopieren.

Auch hier wird jedes Script einzeln verglichen und bei Abweichung einzeln nachgefragt.

Zum Schluss warnt `sk-setup`, wenn `op` nicht im `PATH` steht. Die 1Password CLI (Punkt 3 der Liste oben) installiert und konfiguriert es nicht.

**Nach Änderungen am Repository:** `./sk-setup` erneut ausführen. Geänderte Kits und Scripts werden nach Rückfrage übernommen. Bestehende Sandboxen behalten ihre alten Kits, bis man sie neu erstellt (`sk-restart`).
