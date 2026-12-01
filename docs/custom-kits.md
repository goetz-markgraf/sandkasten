# Eigene Kits

Wo ein Kit liegt, wie man eines schreibt und worauf man achten muss. Zum Weitergeben an ein Team siehe [Kits veröffentlichen](publishing-kits.md).

Ein Kit bündelt Tools, Netzfreigaben, Credentials und Startbefehle. Es ist ein Verzeichnis mit einem Descriptor `<verzeichnisname>.yaml`.

## Wo ein Kit liegt

| Ort                               | Eintrag in `kits:`                                                       | Wann                                                                                 |
| --------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| **Im Projekt**                    | `./.sbx/mein-kit` (relativ zur `sbxenv.yaml`)                            | Nur dieses Projekt braucht es. Es wandert mit dem Projekt ins Git.                   |
| **Zentral, für alle**             | `<SK_KITS_DIR>/mein-kit` in `home/.sbxenv.yaml` (`sk-setup` ersetzt es in `~/.sbxenv.yaml` durch den absoluten Pfad unter `~/.sandkasten/kits/` bzw. `$XDG_DATA_HOME/sandkasten/kits/`) | Alle Projekte brauchen es. Der Agent kann es nicht ändern.                           |
| **Zentral, pro Projekt optional** | absoluter Pfad `<kits-dir>/mein-kit` (`~/.sandkasten/kits/mein-kit` bzw. `$XDG_DATA_HOME/sandkasten/kits/mein-kit`) in der Projektdatei | Nur du nutzt es, aber nicht in jedem Projekt. Beispiel: `requesty-plugin`.           |
| **Geteilt**                       | Git-URL oder OCI-Referenz in der Projektdatei                            | Ein Team teilt es, ohne Benutzernamen im Pfad. Anleitung: „Ein Kit veröffentlichen“. |

Beispiele:

```yaml
kits:
  - ./.sbx/mein-kit
  - source: ./.sbx/anderes-kit
    args:
      flag: wert
  - <kits-dir>/requesty-plugin # absoluter Pfad zu ~/.sandkasten/kits bzw. $XDG_DATA_HOME/sandkasten/kits
  - source: "git+https://github.com/<name>/<project>&dir=mein-kit"
  - docker.io/<namespace>/tool:1.0.0
```

Die Liste wird an die zentralen Kits angehängt. Für Git und OCI gilt:

- Quellen außer Docker Hub brauchen `sbx settings set kit.allowedSources '["docker.io/","github.com/<ORG>/"]'`. Die Einstellung ersetzt die ganze Liste.
- Git-Kits mit `ref=<Commit>` und OCI-Kits mit Tag oder Digest festlegen.

Wie ein Kit ohne Benutzernamen im Pfad zu den Projekten kommt, steht in [Kits veröffentlichen](publishing-kits.md).

## Ein Kit schreiben

Beispiel: `.sbx/postgres-client/postgres-client.yaml` im Projekt. Das Kit installiert beim Erstellen ein apt-Paket und gibt zur Laufzeit einen Host frei.

```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
displayName: Postgres client
description: psql plus egress to the project's dev database.

kind: mixin
version: "1.0.0"

args:
  dbHost:
    required: true
    pattern: '^[a-z0-9.-]+$'
    description: Host of the dev database

capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      install:
        allow:
          - deb.debian.org
      runtime:
        allow:
          - ${{ kit.args.dbHost }}:5432

  - type: com.docker.sandbox/lifecycle@1
    config:
      install:
        - command: apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends postgresql-client
          user: "0"
          env: [HTTP_PROXY, HTTPS_PROXY, NO_PROXY, http_proxy, https_proxy, no_proxy]
          description: Install psql
```

Eintrag im Projekt:

```yaml
kits:
  - source: ./.sbx/postgres-client
    args:
      dbHost: db.dev.example.com
```

## Bausteine

| Baustein               | Zweck                                                                                                                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kind: mixin`          | Ergänzt einen Workload (hier `sbx/shell`). Eigene Kits sind fast immer Mixins.                                                                                               |
| `args`                 | Parameter, im Descriptor als `${{ kit.args.name }}`. `default` oder `required: true`, dazu `pattern` oder `enum`. Mit `env: NAME` landet der Wert als Variable im Container. |
| `network-policy@1`     | `install.allow`: nur während der Install-Hooks offen. `runtime.allow`: dauerhaft. Hosts mit Port, z. B. `host:443`.                                                          |
| `credential@1`         | Proxy-verwalteter Key: `service`, `phase`, `apiKey.name` (Platzhalter-Variable), `inject` (Domain, Header, Format). Die Domain muss in `network-policy` freigegeben sein.    |
| `lifecycle@1`          | `install`: einmal beim Erstellen, Netz offen. `startup`: bei jedem Start. `files`: schreibt Dateien. Ein Hook sieht nur die in `env` genannten Variablen.                    |
| `requires`, `provides` | Abhängigkeiten zwischen Kits, z. B. `requires: ["mise"]`, damit `sbx/mise` zuerst läuft.                                                                                     |

Weiter in der sbx-Doku (Abschnitt „Kits“) und in der Spezifikation `docker/sandbox-kit-spec`.

## Credentials in eigenen Kits

Ein Kit nennt nur den Service, nie den Key:

1. Das Kit deklariert `credential@1` mit `service: mein-dienst`.
2. Die Projektdatei liefert Key und Freigabe:
   ```yaml
   secrets:
     mein-dienst:
       ref: op://Vault/Item/password
   bindings:
     mein-dienst:
       apiKey:
         domains: [api.example.com]
   ```

Pro Service und Phase darf nur ein Kit zuständig sein.

## Regeln und Fallen

- **Hook-Reihenfolge:** Install-Hooks laufen in Kit-Reihenfolge. Der Hook von `sbx/opencode-mixin`, der `~/.config/opencode` an `agent` übergibt, läuft **nach** den Hooks unserer Kits. Ein Kit, das dort schreibt, setzt den Besitzer vorher selbst (siehe `requesty-plugin`).
- **Fehler nicht verschlucken:** Ein Install-Hook mit `exit 0` am Ende meldet immer Erfolg. Bei Dingen, die da sein müssen, den Fehler durchreichen. sbx zeigt dann die Ausgabe des Hooks.
- **Startup-Hooks** laufen bei jedem Start und müssen mehrfach laufen können.
- **`cli.json`:** `opencode-config` überschreibt sie bei jedem Start, behält aber die `plugins`, die ein Kit eingetragen hat. TUI-Plugins gehören dorthin. Plugin-Kits sollten sich im Startup-Hook erneut eintragen.
- **Kit-Name:** Bei lokalen Kits ist der Verzeichnisname der Name. Er sollte unter allen Kits der Sandbox eindeutig sein.
- **Dateien und Variablen:** Zwei Kits dürfen nicht dieselbe Datei in `lifecycle.files` schreiben. Dieselbe Umgebungsvariable zu setzen vermeiden. Deshalb nutzt der Provider `LLM_API_KEY` und das Plugin `REQUESTY_API_KEY`.
- **Änderungen:** Nach Änderungen an einem Kit `sbx env rm` und `sbx env run`. Eine vorhandene Sandbox behält ihre Kits. sbx baut Kit-Images aus lokalen Verzeichnissen nur neu, wenn sich der Inhalt ändert.

## Sicherheit bei Projekt-Kits

Ein Kit im Projektverzeichnis ist für den Agenten schreibbar. Die Änderung wirkt erst beim nächsten Erstellen der Sandbox. Das ist der Unterschied zu zentralen Kits.

- Änderungen an `.sbx/` vor dem Neuerstellen mit `git diff` und `sbx env plan` prüfen.
- Host-Befehle (`lifecycle.initialize`) gehören nicht in Projekt-Kits oder die Projektdatei, sondern nur in `~/.sbxenv.yaml`.
- Eine Netzfreigabe oder ein `credential@1` in einem Projekt-Kit erweitert, was die Sandbox erreichen darf. Der Plan zeigt das.
