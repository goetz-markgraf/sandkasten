# Publishing Kits

An absolute path into the central kits folder (under `~/.sandkasten/kits/requesty-plugin` or `$XDG_DATA_HOME/sandkasten/kits/requesty-plugin`) does not belong in a shared project. With a publication, the project file instead contains a URL or reference that is the same for everyone. There are two ways:

|                      | GitHub (Git)                   | Docker Hub (OCI image)               |
| -------------------- | ------------------------------ | ------------------------------------ |
| What lives there     | the source code of the kit     | the finished built image             |
| Who builds           | sbx at sandbox creation        | you, once at publication             |
| Pin version          | commit or tag (`ref=`)         | tag or digest                        |
| Signing              | not possible                   | `sbx kit sign` and `verify`          |
| `kit.allowedSources` | must be added                  | Docker Hub is already allowed        |
| Prerequisite         | a Git repository               | a Docker Hub account, `docker login` |

For getting started, Git is sufficient. Docker Hub is worth it if you require signatures (`kit.requireSignature`) or want to distribute the kit pre-built.

The Sandkasten kits contain no secrets, only hostnames and scripts. They may live in a public repository. Secrets remain in the project file and in the vault.

## Way 1: GitHub

1. **Create repository.** Each kit is a directory with a descriptor `<directoryname>.yaml`. The directories from `home/.sandkasten/kits/` can directly be the root of the repository:
   ```text
   sandkasten-kits/
   ├── requesty-plugin/requesty-plugin.yaml
   ├── llm-provider-remote/llm-provider-remote.yaml
   ├── llm-provider-local/llm-provider-local.yaml
   ├── opencode-config/opencode-config.yaml
   └── project-tools/project-tools.yaml
   ```
2. **Allow source**, once per machine. The setting replaces the entire list:
   ```sh
   sbx settings set kit.allowedSources '["docker.io/","github.com/<ORG>/"]'
   ```

   The pattern matches on path boundaries. `github.com/<ORG>/` allows the repositories of this organization, not `github.com/<ORG>-other/`.
3. **Enter in the project**, with `dir` for the kit directory and `ref` for the commit:
   ```yaml
   kits:
     - "git+https://github.com/<ORG>/sandkasten-kits.git#ref=<COMMIT>&dir=requesty-plugin"
   ```

   With args:
   ```yaml
   kits:
     - source: "git+https://github.com/<ORG>/sandkasten-kits.git#ref=<COMMIT>&dir=requesty-plugin"
       args:
         options: '{"sidebar":{"showKeyName":true}}'
   ```

   The URL is in quotes because it contains `&` and `#`. According to the docs, `ref` selects a revision (commit, tag, or branch). A commit is immutable and therefore the safer choice. Tags and branches can be moved.
4. **Verify:** `sbx env plan` shows which source sbx uses.

A private repository is conceivable (`git+ssh://git@github.com/<ORG>/sandkasten-kits.git#…` is documented as a prefix). How sbx gets the credentials is not stated in the docs. This is not tested.

## Way 2: Docker Hub

1. **Log in and publish.** With Docker Buildx, not with `sbx kit push` (that is for older kit formats):
   ```sh
   docker login
   docker buildx build ./requesty-plugin -f ./requesty-plugin/requesty-plugin.yaml \
       -t docker.io/<NAMESPACE>/requesty-plugin:1.0.0 --push
   ```

   `<NAMESPACE>` is your Docker Hub user or your organization. For Macs with Apple Silicon and Linux machines with Intel at the same time, add `--platform linux/amd64,linux/arm64` (not tested).

   The image must be in the registry. An image only in local Docker is not enough.
2. **Enter in the project:**
   ```yaml
   kits:
     - docker.io/<NAMESPACE>/requesty-plugin:1.0.0
   ```

   With args:
   ```yaml
   kits:
     - source: docker.io/<NAMESPACE>/requesty-plugin:1.0.0
       args:
         options: '{"sidebar":{"showKeyName":true}}'
   ```

   For a fixed version instead of the tag, use the digest: `docker.io/<NAMESPACE>/requesty-plugin@sha256:…`. `docker buildx imagetools inspect <reference>` shows it.
3. **Private repository:** For Docker Hub, sbx uses the login from `sbx login`. For other registries (e.g. `ghcr.io`), sbx needs credentials: `gh auth token | sbx secret set --registry ghcr.io --password-stdin`.
4. **Optionally sign:** `sbx kit sign docker.io/<NAMESPACE>/requesty-plugin:1.0.0`. Then set `kit.trustedSigners` and `kit.requireSignature`, see sbx docs.

The repository name on Docker Hub is the kit name. It should match the directory name and be unique among all kits of a sandbox.

## Afterwards

- **The central kits** can just as well come from Git or Docker Hub. Then the copying into the central kits folder (`~/.sandkasten/kits` or `$XDG_DATA_HOME/sandkasten/kits`) is omitted, and `home/.sbxenv.yaml` contains URLs instead of `<SK_KITS_DIR>/...`. This is possible but not tested.
- **Updating:** change kit, publish new commit or tag, adjust the reference in the project, then `sbx env rm` and `sbx env run`. An existing sandbox keeps the version it was created with.
- **Test locally** before publishing: enter the path of the kit directory in `kits:`. Switch to the URL when it works.
- **Trust:** A published kit runs in the sandbox of everyone who enters it, with install hooks (partly as root). The repository or registry should belong to you. Pin commit or digest and review changes before the reference is raised.
- **Args are plaintext.** They end up in the state of the sandbox. Secrets do not belong in kit args.
