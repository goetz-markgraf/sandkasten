# Weitere Hosts freigeben

In `sbxenv.yaml` gibt es **kein Feld für Netzregeln**.

Freigaben stehen immer in einem Kit (`network-policy@1`) oder in der Host-Richtlinie. Welche Hosts fehlen, zeigt `sbx policy log` nach einem fehlgeschlagenen Start.

| Wofür | Weg | Gilt für |
| ----- | --- | -------- |
| Ein Projekt braucht Download-Hosts für seine mise-Tools (nur beim Erstellen) | **Projekt-Kit** mit `install.allow` (siehe [Projekt-Kit anlegen](#projekt-kit-anlegen)) | dieses Projekt |
| Ein Projekt braucht einen Host dauerhaft, z. B. eine API oder Doku | **Projekt-Kit** mit `runtime.allow` | dieses Projekt |
| Alle Projekte brauchen den Host | `install.allow` oder `runtime.allow` in `project-tools/project-tools.yaml` (im Repository: `home/.sandkasten/kits/…`, installiert unter `~/.sandkasten/kits/` bzw. `$XDG_DATA_HOME/sandkasten/kits/`), dann `./sk-setup` | alle Projekte |
| Schnell ausprobieren | `sbx policy allow network --sandbox <name> <host>` | nur diese Sandbox, dauerhaft, nicht im Projekt gespeichert |

## Projekt-Kit anlegen

Beispiel für Rust:

`.sbx/mise-hosts/mise-hosts.yaml`
```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
displayName: Extra hosts for mise tools
description: Download hosts for this project's mise tools.

kind: mixin
version: "1.0.0"

capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      install:
        allow:
          - static.rust-lang.org
          - static.crates.io
      runtime:
        allow:
          - docs.rs:443
```

Das Kit in die `sbxenv.yaml` aufnehmen:

`sbxenv.yaml`
```yaml
kits:
  - ./.sbx/mise-hosts
```

- **`install.allow`** ist nur offen, solange die Install-Hooks laufen, und danach wieder zu. Das passt zu mise, weil die Tools einmal beim Erstellen installiert werden. **`runtime.allow`** ist dauerhaft offen und braucht den Port (`host:443`).
- **Der Pfad** ist relativ zur `sbxenv.yaml`. Der Verzeichnisname (`mise-hosts`) ist der Kit-Name und muss zum Descriptor (`mise-hosts.yaml`) passen.
- **Wirkt erst nach `sk-restart`.** Die Sandbox behält ihre alten Regeln, bis sie neu erstellt wird.
- **Hosts mit Wildcard** gehen auch (`*.example.com`). Je enger, desto besser: Jede Freigabe ist ein Host, den der Agent erreicht.
- **Beispiele für typische Hosts:** Rust `crates.io`, `static.crates.io`, `static.rust-lang.org`; Maven `repo.maven.apache.org`; Python `pypi.org`, `files.pythonhosted.org`. Weitere stehen als Kommentar in `project-tools.yaml`.
- **Sicherheit:** Ein Projekt-Kit ist für den Agenten schreibbar. Er könnte sich dort beim nächsten Erstellen mehr Hosts freigeben. Vor dem Neuerstellen `git diff` und `sbx env plan` prüfen (siehe [Sicherheit bei Projekt-Kits](custom-kits.md#sicherheit-bei-projekt-kits)).
- **Nicht dafür geeignet:** `lifecycle` in der Projektdatei mit `sbx policy allow`. Host-Befehle gehören nur in `~/.sbxenv.yaml`.

Mehr zum Aufbau eines Kits steht in [Eigene Kits](custom-kits.md#ein-kit-schreiben).
