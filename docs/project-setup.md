# Ein neues Projekt einrichten

`sk-init`, `sbxenv.yaml` anpassen, Provider wählen, Dev-Tools und Umgebungsvariablen.

Im Projektverzeichnis:

```sh
cd ~/projekte/mein-projekt
sk-init
```

## sk-init

`sk-init` legt im aktuellen Verzeichnis die Projektdatei `sbxenv.yaml` an.

1. Im Home-Verzeichnis selbst bricht es ab: `~` darf nie der Workspace einer Sandbox werden.
2. Es fragt nach dem **Namen der Sandbox**. Der Default ist der Name des aktuellen Verzeichnisses, auf die erlaubten Zeichen gekürzt: Andere Zeichen (auch `_`) und doppelte `.`, `-` werden zu einem `-`, auf höchstens 63 Zeichen, z. B. `my__app (2)` → `my-app-2`. ENTER übernimmt ihn. Eine ungültige Eingabe (Regeln siehe Checkliste) bricht ab.
3. Existiert schon eine `sbxenv.yaml`, fragt es vor dem Überschreiben nach (Default Nein). Ist sie ein Symlink, ersetzt es nur den Link, nie die Datei, auf die er zeigt.
4. Es erzeugt `sbxenv.yaml` aus der Vorlage `~/.sandkasten/templates/sbxenv.yaml` (bzw. `$XDG_CONFIG_HOME/sandkasten/templates/sbxenv.yaml`, wenn `XDG_CONFIG_HOME` gesetzt ist). Dabei setzt es den Namen in Anführungszeichen als `args.sandboxName.default` (damit Namen wie `true` oder `123` Text bleiben) und ersetzt `<SK_KITS_DIR>` (sowie älteres `<HOME>`) durch den konkreten absoluten Kit-Pfad (`$XDG_DATA_HOME/sandkasten/kits` bzw. `$HOME/.sandkasten/kits`), denn sbx löst weder `~` noch Umgebungsvariablen in Kit-Pfaden auf. Fehlt die Vorlage oder hat sie kein `args.sandboxName.default`, bricht es ab. Dann zuerst `./sk-setup` ausführen.

Die Vorlage liegt im Repository unter `home/.sandkasten/templates/sbxenv.yaml`. Sie nutzt `<SK_KITS_DIR>` statt eines festen Pfads und enthält Requesty als Provider. Für andere Provider oder eigene Defaults die installierte Vorlage (unter `~/.sandkasten/templates/` bzw. `$XDG_CONFIG_HOME/sandkasten/templates/`) anpassen. Beim nächsten `sk-setup` fragt das Script dann vor dem Überschreiben nach. Alternativ nach `sk-init` die erzeugte `sbxenv.yaml` ändern.

`sk-init` legt **keine** `mise.sandbox.toml` an. Die Sandbox startet auch ohne. Für Dev-Tools legst du sie selbst im Projekt an (siehe [Dev-Tools](#dev-tools)).

Danach die erzeugte `sbxenv.yaml` anpassen:

## Checkliste

- [ ] **Sandbox-Name:** `args.sandboxName.default`. `sk-init` hat ihn gesetzt. Er muss eindeutig sein und bestimmt Sandbox und Historie-Ordner. Erlaubt sind 2 bis 63 Buchstaben, Ziffern, `.` und `-` (kein `_`, wie in `sbx`). Am Anfang und Ende muss ein Buchstabe oder eine Ziffer stehen, `default` ist reserviert. `sk-init` prüft das; `.sbxenv.yaml` prüft nur die Zeichen.
- [ ] **Provider:** `providerId`, `providerHost` und optional `providerPort`, `providerName` und `providerBasePath` (siehe [Provider wählen](#provider-wählen)).
- [ ] **Secret und Binding:** Der Schlüssel muss gleich `providerId` sein, die Domain gleich `providerHost`. Über diesen Host wird das Secret in den Call injiziert und ist nicht innerhalb der Sandbox sichtbar.
- [ ] **Dev-Tools:** `mise.sandbox.toml`. Hier unter `[tools]` eine Liste der Anwendungen aufnehmen, die in der Sandbox verfügbar sein sollen.
- [ ] **Netzfreigaben für die Tools:** Brauchen die Tools weitere Download-Hosts, ein Projekt-Kit mit `network-policy@1` anlegen und unter `kits:` eintragen, siehe [Weitere Hosts freigeben](network-access.md).
- [ ] **Kits:** Hier können optional lokale Kits eingestellt werden und solche, die aus dem Internet geladen werden. An dieser Stelle können keine kits selektiert werden, die im $HOME-Verzeichnis liegen, denn Umgebungsvariablen und `~` werden nicht aufgelöst.

## Provider wählen

Es genügt eine OpenAI-kompatible API, die unter `<host>[:<port>]<basePath>/models` ihre Modelle auflistet. Das Kit `llm-provider` kennt keinen Provider. `id` und `host` haben keinen Default. Fehlen sie, bricht das Erstellen ab.

Beispiel Requesty (so steht es in der Vorlage `home/.sandkasten/templates/sbxenv.yaml`):

```yaml
args:
  providerId:   { default: requesty }
  providerName: { default: Requesty }
  providerHost: { default: router.eu.requesty.ai }

secrets:
  requesty:
    ref: op://Employee/RequestyApiKey/password

bindings:
  requesty:
    apiKey:
      domains: [router.eu.requesty.ai]
```

Beispiel OpenRouter: `providerId: openrouter`, `providerHost: openrouter.ai`, `providerBasePath: /api/v1`, dazu `secrets.openrouter` und `bindings.openrouter` mit Domain `openrouter.ai`.

Läuft die API nicht auf dem HTTPS-Standardport, kommt `providerPort` dazu. Beispiel: `providerHost: llm.example.com`, `providerPort: "8443"`. Das Kit gibt dann nur `llm.example.com:8443` frei (nicht Port 443) und nutzt `https://llm.example.com:8443<basePath>` als API-URL. Die `domains` im Binding bleiben der reine Host ohne Port. Ob der Proxy die Key-Injection bei einem Nicht-Standardport mit dieser Schreibweise zuordnet, ist noch nicht gegen das echte `sbx` geprüft. Zeigt die Sandbox einen Platzhalter-Key als 401, im Binding `llm.example.com:8443` versuchen.

Map-Schlüssel in `secrets` und `bindings` können keine Args verwenden. Deshalb müssen sie von Hand zu `providerId` passen. sbx prüft das nicht und bricht bei einer Abweichung nicht ab (getestet). Ein Tippfehler fällt deshalb nicht beim Erstellen auf. Nach dem Erstellen mit `sbx secret ls` und `sbx env plan` kontrollieren, dass die Namen übereinstimmen.

| Arg                | Default       | Bedeutung                                                                                                                                                 |
| ------------------ | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `providerId`       | –             | Provider-ID in opencode und Service-Name des Secrets                                                                                                      |
| `providerHost`     | –             | API-Host, einziges Ziel für Key-Injection und Netzfreigabe                                                                                                |
| `providerPort`     | `443`         | TCP-Port des API-Hosts. Nur dieser Port wird freigegeben (`host:port`). Als String angeben, z. B. `"8443"`                                                |
| `providerName`     | ID            | Anzeigename in opencode                                                                                                                                   |
| `providerBasePath` | `/v1`         | Pfad der API auf dem Host                                                                                                                                 |
| `providerEnvName`  | `LLM_API_KEY` | Variable mit dem Platzhalter in der Sandbox. Diese enthält nicht selbst das Secret sondern nur einen Platzhalter, der durch sbx beim Aufruf ersetzt wird. |
| `defaultModel`     | leer          | Modell-ID ohne Provider-Präfix. Leer: das erste Modell der Liste, nur solange in `opencode.json` noch keins steht                                         |

## Dev-Tools

`mise.sandbox.toml` im Projekt bearbeiten. Nur diese Datei zählt, eine vorhandene `mise.toml` ignoriert die Sandbox. Die Tools werden einmal beim Erstellen installiert. Danach braucht die Sandbox dafür keinen Netzzugang.

- **Neuer Download-Host:** Ein Tool, das beim `mise install` weitere Hosts braucht, scheitert, solange sie gesperrt sind. Wie du sie freigibst, steht in [Weitere Hosts freigeben](network-access.md).
- **Fehlende Systembibliothek** (z. B. `libatomic1` für Node): das apt-Paket im ersten Install-Hook von `project-tools` ergänzen.

## Umgebungsvariablen

`env:` in `sbxenv.yaml`, z. B. `JAVA_TOOL_OPTIONS`. Zentral steht `EDITOR: vim`.
