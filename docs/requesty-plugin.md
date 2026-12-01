# Optional: Requesty-Budget-Plugin

Budget, Monatsverbrauch und Kosten je Modell in der opencode-TUI.

Das Kit `requesty-plugin` zeigt Budget, Monatsverbrauch und Kosten je Modell in der opencode-TUI (Sidebar, Prompt, `/requesty`). Es nutzt das npm-Paket `@christiangalsterer/opencode-requesty-plugin` und ist nur für Projekte mit Requesty gedacht.

Einschalten im Projekt:

```yaml
kits:
  - <kits-dir>/requesty-plugin

secrets:
  requesty-management:
    ref: op://<1password-path>

bindings:
  requesty-management:
    apiKey:
      domains: [api-v2.requesty.ai]
```

Mit Plugin-Optionen:

```yaml
kits:
  - source: <kits-dir>/requesty-plugin
    args:
      options: '{"sidebar":{"showKeyName":true},"prompt":{"showKeyName":true}}'
```

Hinweise:

- **Absoluter Pfad:** `~`, `$HOME` und `${HOME}` werden in Kit-Pfaden nicht aufgelöst. `<kits-dir>` steht für den absoluten Pfad zum zentralen Kits-Ordner (`~/.sandkasten/kits` bzw. `$XDG_DATA_HOME/sandkasten/kits`). `sk-init` trägt diesen Pfad automatisch in den auskommentierten Beispielen der Vorlage ein. Er enthält deinen Benutzernamen und passt deshalb nicht in ein gemeinsames Projekt. Für ein Team ist eine Veröffentlichung besser ([Kits veröffentlichen](publishing-kits.md)).
- **Eigener Service:** Die Management-API (`api-v2.requesty.ai`) ist ein anderer Host als der Router. Sie hat ein eigenes Secret und Binding. Der Key darf derselbe sein, braucht aber die Berechtigung `manage`.
- **Variablen:** Das Plugin liest `REQUESTY_API_KEY`. Der Modell-Provider nutzt deshalb standardmäßig `LLM_API_KEY`.
- **Args:** `version`, `options` (JSON-Objekt), `service`, `host`, `envName`.
- **Netz:** Beim Erstellen `registry.npmjs.org`, zur Laufzeit nur `api-v2.requesty.ai`.
- **Ohne Requesty:** Kit-Eintrag und die `requesty-management`-Einträge in `secrets` und `bindings` weglassen.

So arbeitet das Kit:

1. Ein Install-Hook (als root) übergibt `~/.config/opencode` und `~/.cache/opencode` an den Benutzer `agent`. Der Hook des opencode-Mixins macht das erst später. Ohne diesen Schritt scheitert `opencode plugin add` mit `EACCES`.
2. Ein zweiter Install-Hook holt das Paket mit `opencode plugin add` und trägt es in `~/.config/opencode/cli.json` ein. Scheitert das, bricht das Erstellen mit Fehlermeldung ab.
3. Ein Startup-Hook trägt den Eintrag bei jedem Start erneut ein, weil `opencode-config` die `cli.json` jedes Mal vom Host neu kopiert.
