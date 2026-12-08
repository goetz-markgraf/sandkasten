# Kits veröffentlichen

Ein absoluter Pfad wie `/Users/<username>/.sandkasten/kits/requesty-plugin` gehört in kein gemeinsames Projekt. Dieses Dokument zeigt, wie ein Kit ohne Benutzernamen im Pfad zu den Projekten kommt.

Ein absoluter Pfad wie `/Users/<username>/.sandkasten/kits/requesty-plugin` gehört in kein gemeinsames Projekt. Mit einer Veröffentlichung steht in der Projektdatei stattdessen eine URL oder Referenz, die für alle gleich ist. Es gibt zwei Wege:

|                      | GitHub (Git)                   | Docker Hub (OCI-Image)               |
| -------------------- | ------------------------------ | ------------------------------------ |
| Was liegt dort       | der Quelltext des Kits         | das fertig gebaute Image             |
| Wer baut             | sbx beim Erstellen der Sandbox | du, einmal beim Veröffentlichen      |
| Version festlegen    | Commit oder Tag (`ref=`)       | Tag oder Digest                      |
| Signieren            | nicht möglich                  | `sbx kit sign` und `verify`          |
| `kit.allowedSources` | muss ergänzt werden            | Docker Hub ist schon erlaubt         |
| Voraussetzung        | ein Git-Repository             | ein Docker-Hub-Konto, `docker login` |

Für den Anfang genügt Git. Docker Hub lohnt sich, wenn ihr Signaturen verlangt (`kit.requireSignature`) oder das Kit fertig gebaut verteilen wollt.

Die Kits von Sandkasten enthalten keine Secrets, nur Hostnamen und Skripte. Sie dürfen in einem öffentlichen Repository liegen. Secrets bleiben in der Projektdatei und im Vault.

## Weg 1: GitHub

1. **Repository anlegen.** Jedes Kit ist ein Verzeichnis mit einem Descriptor `<verzeichnisname>.yaml`. Die Verzeichnisse aus `home/.sandkasten/kits/` können direkt die Wurzel des Repositories sein:
   ```text
   sandkasten-kits/
   ├── requesty-plugin/requesty-plugin.yaml
   ├── llm-provider-remote/llm-provider-remote.yaml
   ├── llm-provider-local/llm-provider-local.yaml
   ├── opencode-config/opencode-config.yaml
   └── project-tools/project-tools.yaml
   ```
2. **Quelle erlauben**, einmal pro Rechner. Die Einstellung ersetzt die ganze Liste:
   ```sh
   sbx settings set kit.allowedSources '["docker.io/","github.com/<ORG>/"]'
   ```

   Das Muster passt auf Pfadgrenzen. `github.com/<ORG>/` erlaubt die Repositories dieser Organisation, nicht `github.com/<ORG>-andere/`.
3. **Im Projekt eintragen**, mit `dir` für das Kit-Verzeichnis und `ref` für den Commit:
   ```yaml
   kits:
     - "git+https://github.com/<ORG>/sandkasten-kits.git#ref=<COMMIT>&dir=requesty-plugin"
   ```

   Mit Args:
   ```yaml
   kits:
     - source: "git+https://github.com/<ORG>/sandkasten-kits.git#ref=<COMMIT>&dir=requesty-plugin"
       args:
         options: '{"sidebar":{"showKeyName":true}}'
   ```

   Die URL steht in Anführungszeichen, weil sie `&` und `#` enthält. `ref` wählt laut Doku eine Revision (Commit, Tag oder Branch). Ein Commit ist unveränderlich und deshalb die sicherere Wahl. Tags und Branches können verschoben werden.
4. **Prüfen:** `sbx env plan` zeigt, welche Quelle sbx verwendet.

Ein privates Repository ist denkbar (`git+ssh://git@github.com/<ORG>/sandkasten-kits.git#…` ist als Präfix dokumentiert). Wie sbx dabei an die Zugangsdaten kommt, steht in der Doku nicht. Das ist nicht getestet.

## Weg 2: Docker Hub

1. **Anmelden und veröffentlichen.** Mit Docker Buildx, nicht mit `sbx kit push` (das ist für ältere Kit-Formate):
   ```sh
   docker login
   docker buildx build ./requesty-plugin -f ./requesty-plugin/requesty-plugin.yaml \
       -t docker.io/<NAMESPACE>/requesty-plugin:1.0.0 --push
   ```

   `<NAMESPACE>` ist dein Docker-Hub-Benutzer oder deine Organisation. Für Macs mit Apple Silicon und Linux-Rechner mit Intel zugleich ergänzt du `--platform linux/amd64,linux/arm64` (nicht getestet).

      Das Image muss in der Registry liegen. Ein Image nur im lokalen Docker reicht nicht.
2. **Im Projekt eintragen:**
   ```yaml
   kits:
     - docker.io/<NAMESPACE>/requesty-plugin:1.0.0
   ```

   Mit Args:
   ```yaml
   kits:
     - source: docker.io/<NAMESPACE>/requesty-plugin:1.0.0
       args:
         options: '{"sidebar":{"showKeyName":true}}'
   ```

   Für eine feste Version statt des Tags den Digest verwenden: `docker.io/<NAMESPACE>/requesty-plugin@sha256:…`. `docker buildx imagetools inspect <referenz>` zeigt ihn.
3. **Privates Repository:** Für Docker Hub nutzt sbx die Anmeldung von `sbx login`. Für andere Registries (z. B. `ghcr.io`) braucht sbx Zugangsdaten: `gh auth token | sbx secret set --registry ghcr.io --password-stdin`.
4. **Optional signieren:** `sbx kit sign docker.io/<NAMESPACE>/requesty-plugin:1.0.0`. Dann `kit.trustedSigners` und `kit.requireSignature` setzen, siehe sbx-Doku.

Der Repository-Name auf Docker Hub ist der Kit-Name. Er sollte zum Verzeichnisnamen passen und unter allen Kits einer Sandbox eindeutig sein.

## Danach

- **Die zentralen Kits** können genauso aus Git oder Docker Hub kommen. Dann entfällt das Kopieren nach `~/.sandkasten/kits`, und `~/.sbxenv.yaml` enthält URLs statt `./.sandkasten/kits/...`. Das ist möglich, aber nicht getestet.
- **Aktualisieren:** Kit ändern, neuen Commit oder Tag veröffentlichen, die Referenz im Projekt anpassen, dann `sbx env rm` und `sbx env run`. Eine bestehende Sandbox behält die Fassung, mit der sie erstellt wurde.
- **Lokal testen,** bevor du veröffentlichst: den Pfad des Kit-Verzeichnisses in `kits:` eintragen. Auf die URL umstellen, wenn es läuft.
- **Vertrauen:** Ein veröffentlichtes Kit läuft bei jedem, der es einträgt, mit Install-Hooks (teils als root) in dessen Sandbox. Das Repository oder die Registry sollte euch gehören. Commit oder Digest festlegen und Änderungen prüfen, bevor die Referenz angehoben wird.
- **Args sind Klartext.** Sie landen im Zustand der Sandbox. Secrets gehören nicht in Kit-Args.
