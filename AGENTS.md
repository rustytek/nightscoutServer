# AGENTS.md — nightscoutServer

This is the authoritative project and agent-instruction file for this repository. `CLAUDE.md` is a compatibility pointer only.

## Project overview

`nightscoutServer` is a Home Assistant add-on repository that packages upstream [Nightscout](https://github.com/nightscout/cgm-remote-monitor) as a self-hosted Home Assistant add-on. The add-on image combines:

- the upstream Nightscout Node.js application;
- an embedded MongoDB server for application data;
- an nginx reverse proxy exposed to users and upload clients.

The repository is fork-derived from [`marciogranzotto/addon-nightscout`](https://github.com/marciogranzotto/addon-nightscout). It is not merely an untouched upstream checkout: local commits add `repository.yaml` for `rustytek/nightscoutServer`, remove the prebuilt upstream image reference so the add-on is built locally, and apply Dockerfile/runtime build fixes. Most application behavior still comes from upstream Nightscout and most operational scripts remain inherited from the upstream add-on.

Current local state:

- Add-on metadata version is `15.0.2-3` in `nightscout/config.json`.
- The Dockerfile clones upstream Nightscout tag `15.0.2` during image builds.
- Declared architectures are `amd64` and `aarch64`.
- There is no evidence in the repository of a recent end-to-end deployment test or runtime test results.

This is diabetes-related software infrastructure. Document and modify deployment/software behavior only. Do not provide medical advice, interpret glucose values, recommend treatment actions, or present generated output as clinically validated.

## Repository layout

```text
repository.yaml                  Home Assistant add-on-repository metadata for this fork
README.md                        Human-facing overview and usage documentation
AGENTS.md                        This file; canonical agent/project instructions
CLAUDE.md                        Pointer-only compatibility file
CHANGELOG.md                     Legacy upstream changelog; currently stale
LICENSE.md                       GNU GPL v3 license text
images/sample.png                Nightscout interface screenshot used by documentation
build_local_amd64.sh             Local Docker build helper for amd64
build_local_aarch64.sh           Local Docker build helper for aarch64
nightscout/
  config.json                    Home Assistant add-on metadata, options, schema, ports
  build.json                     Home Assistant builder base-image mapping
  Dockerfile                     Add-on image build; downloads and builds upstream Nightscout
  DOCS.md                        Legacy upstream add-on documentation; useful history, not authoritative
  icon.png, logo.png             Add-on store artwork
  rootfs/etc/cont-init.d/        s6/container initialization scripts
  rootfs/etc/services.d/         s6 service run/finish scripts
  rootfs/etc/nginx/              Plain HTTP and TLS nginx reverse-proxy configurations
.github/workflows/               Inherited CI/publish workflow definitions
.github/dependabot.yml           Inherited Dependabot configuration
.devcontainer/                   Inherited Ubuntu/hadolint development container definition
```

## Build-time control flow

`nightscout/Dockerfile` is the only image definition:

1. It starts from a Home Assistant Ubuntu base image supplied by `BUILD_FROM` or its default.
2. It installs MongoDB, Node.js 16 from NodeSource, nginx with Lua modules, git, webpack, Python 3, and build tools.
3. It clones `nightscout/cgm-remote-monitor` at the `NIGHTSCOUT_VERSION` tag into `/opt/app`.
4. It runs `npm install`, `npm run postinstall`, `npm run env`, and then installs `jsdom@21.1.1`.
5. It copies `nightscout/rootfs/` over the container root filesystem.

Because application source and most dependencies are downloaded at build time, builds depend on GitHub, npm, Ubuntu package repositories, NodeSource, and the availability of the referenced base images. The build is not self-contained or fully reproducible from this repository alone.

## Runtime control flow

The container uses the Home Assistant/base-image s6 supervision environment.

Initialization scripts:

- `rootfs/etc/cont-init.d/mongodb.sh` creates `/data/nightscout/mongodb`, replaces `/var/lib/mongodb` with a symlink to that persistent path, and fixes ownership.
- `rootfs/etc/cont-init.d/nginx.sh` validates SSL requirements and substitutes the configured certificate and key filenames into `nginx-ssl.conf` when TLS is enabled.
- `rootfs/etc/cont-init.d/nightscout.sh` reads `api_key` and `mongodb_uri` and exports them as Nightscout environment variables. It currently logs both values at info level; treat this as a sensitive-data handling issue.

Supervised services:

- `services.d/mongodb/run` starts `mongod` with data in `/var/lib/mongodb` and binds only to `127.0.0.1` inside the container.
- `services.d/nightscout/run` waits for MongoDB on port `27017`, exports Nightscout settings, enables configured plugins, sets theme/import configuration, then runs `node server.js` from `/opt/app` on `127.0.0.1:1337`.
- `services.d/nginx/run` waits for Nightscout on port `1337` and starts nginx with either the plain HTTP or TLS configuration.
- nginx listens on TCP port `5423` and proxies to the loopback Nightscout server. Home Assistant maps that port according to `nightscout/config.json`.

The default `mongodb_uri` points at the embedded loopback MongoDB instance. A different URI can be configured, but the embedded MongoDB service still starts; the add-on does not have a cleanly separated external-database-only mode.

## Configuration surface

The authoritative user-facing schema is `nightscout/config.json`. Current options are:

- `log_level`
- `ssl`
- `certfile`
- `keyfile`
- `api_key`
- `mongodb_uri`
- `auth_default_roles`
- `theme`
- `import_config_url`
- `plugins`

Important defaults and effects:

- `ssl` defaults to `true`; certificate files are expected in Home Assistant's `/ssl` directory.
- `api_key` defaults to empty and must be configured before meaningful use.
- `auth_default_roles` defaults to `readable`, which can allow unauthenticated read access to anyone who can reach the exposed service.
- `theme` defaults to `colors`.
- Many Nightscout plugins are enabled by default through the `plugins` list.
- `import_config_url`, when set, is passed to upstream Nightscout as `IMPORT_CONFIG` and can alter additional upstream-controlled settings.

## Build, verification, and deployment commands

### Cheap local verification

These commands check file syntax only; they do not validate runtime behavior:

```bash
python3 -m json.tool nightscout/config.json >/dev/null
python3 -m json.tool nightscout/build.json >/dev/null
for script in build_local_amd64.sh build_local_aarch64.sh; do bash -n "$script"; done
for script in nightscout/rootfs/etc/cont-init.d/*.sh nightscout/rootfs/etc/services.d/*/run; do bash -n "$script"; done
```

Do not run `bash -n` on the `finish` files indiscriminately: some are execline scripts, not bash scripts.

### Local image builds

Docker and network access are required:

```bash
./build_local_amd64.sh
./build_local_aarch64.sh
```

Caveats:

- Both scripts tag the result as local image `nightscout`; one can overwrite the other.
- Cross-architecture builds may require appropriate host architecture or emulation; the scripts do not configure Buildx/platforms.
- Builds can be slow and may fail because of external package, npm, base-image, or upstream Nightscout changes.
- These scripts do not start or test the resulting image.

### Home Assistant deployment

The repository is structured so `https://github.com/rustytek/nightscoutServer` can be added as a custom Home Assistant add-on repository. The normal flow is:

1. Add the repository URL in the Home Assistant Add-on Store.
2. Install the **Nightscout** add-on.
3. Configure `api_key` and review TLS, authentication, MongoDB, theme, and plugin settings.
4. Ensure configured TLS certificate/key files exist under `/ssl` if `ssl` is enabled.
5. Start the add-on and inspect logs for startup errors.
6. Access the web UI through the mapped port, normally `5423`.

Do not treat this flow as verified by an automated test; no end-to-end test exists in the repository.

### CI

`.github/workflows/test.yml` defines pull-request checks for hadolint, Markdown links, and Docker test builds for `amd64` and `aarch64`. It is inherited and uses old action versions, but it is the closest existing automated verification.

`.github/workflows/publish.yml` and `.github/workflows/manually_update_repo.yml` are inherited release/publishing workflows that still target upstream Docker Hub/account/repository settings and secret names. Do not run, depend on, or adapt them without explicit user direction. They are not evidence of working publication automation for this fork.

## Project conventions and constraints for agents

- Do not commit, push, pull, rebase, reset, or change git configuration as part of routine documentation or analysis work. Git operations are coordinated centrally unless the user explicitly instructs otherwise.
- Do not expose secrets, certificate contents, tokens, real API keys, personal medical data, glucose-history data, exact private network details, or user-specific log output in documentation or reports.
- Do not paste or preserve secret-bearing Nightscout upload URLs. Describe the configuration pattern at a high level instead.
- Do not provide medical advice. Limit claims to software packaging, deployment, security, and operational behavior.
- Do not reintroduce the removed upstream prebuilt-image reference in `nightscout/config.json` without explicit user approval; its removal is an intentional local change to force local builds.
- Do not casually change the exposed port (`5423`), internal ports (`1337`, `27017`), or persistent data path (`/data/nightscout/mongodb`); users and upstream integrations may depend on them.
- Treat upstream Nightscout behavior as external. If application behavior is wrong, first determine whether the add-on wrapper or `nightscout/cgm-remote-monitor` owns the behavior.
- Do not treat `nightscout/DOCS.md` as authoritative. It is inherited documentation with stale upstream references. Use actual config/scripts plus `README.md` and this file.
- Preserve GPL v3 licensing and upstream attribution. The upstream author/maintainer labels in inherited files should not be misrepresented as current local maintenance without user approval.
- Avoid adding heavyweight dependencies or a parallel packaging system unless explicitly requested; this repository is a small Home Assistant add-on wrapper.
- Do not enable broad network exposure or internet-facing publication automation as a side effect of edits.

## Security, privacy, and operational notes

- **Sensitive startup logging:** `cont-init.d/nightscout.sh` logs the configured API secret and MongoDB URI at info level. Do not copy add-on logs into public issues or shared notes without redaction.
- **Readable-by-default role:** the default `auth_default_roles` value is `readable`. If the port is reachable beyond trusted users, glucose data may be readable without a user-specific token.
- **TLS handling:** nginx can terminate TLS using files under `/ssl`. The internal Nightscout process uses plain HTTP on loopback; that is expected behind nginx, but external traffic should not bypass the TLS proxy when TLS is required.
- **Embedded database:** MongoDB binds to loopback inside the container. Persistence is local add-on data; no backup, replication, migration, monitoring, or restore procedure is implemented here.
- **Remote config import:** `import_config_url` causes upstream Nightscout to load additional configuration from a URL. Treat that URL and its contents as security-sensitive configuration input.
- **Dependency age:** Node.js 16 is end-of-life upstream, and the image depends on old base images and npm transitive dependencies. Treat internet exposure as a risk decision requiring explicit user review.
- **Log confidentiality:** operational logs may contain client IP addresses, endpoints, configuration details, or sensitive values. Redact before sharing.
- **Health data:** Nightscout data can be health-related personal data. Never include real database contents, screenshots with real values, API responses, or patient-identifying details in commits or documentation.

## Implemented vs partial vs absent

Implemented in this repository:

- Home Assistant add-on metadata and schema.
- Dockerfile-based assembly of upstream Nightscout, MongoDB, nginx, and s6 scripts.
- Embedded persistent MongoDB storage path.
- Optional TLS reverse proxy on port `5423`.
- Config-to-environment mapping for a limited set of Nightscout settings.
- Local Docker build helper scripts.
- Basic inherited CI definitions for lint/test builds.

Partial, stale, or inherited:

- `nightscout/DOCS.md` is upstream legacy documentation and contains stale references.
- `CHANGELOG.md` stops at an older upstream-oriented `v1.2.0` entry and does not describe the current `15.0.2-3` add-on state.
- Dockerfile OCI labels, maintainer metadata, `config.json`'s `url`, workflow targets, and Dependabot reviewer settings still refer to the upstream project or upstream maintainer.
- Release/publish automation is not adapted to this fork.
- `nightscout/build.json` references aarch64 base image `ghcr.io/hassio-addons/ubuntu-base/aarch64:6.2.1`, while `build_local_aarch64.sh` uses `...:6.1.3`; local and builder builds may differ.
- `VOLUME ["/data/db"]` in the Dockerfile does not match the actual runtime MongoDB path under `/data/nightscout/mongodb`; do not assume that volume declaration provides useful persistence behavior in Home Assistant.
- No runtime healthcheck or post-build smoke test is defined.

Absent:

- No unit tests, integration tests, end-to-end deployment tests, backup tests, or security tests.
- No Home Assistant ingress implementation.
- No independent Nightscout application source or forked application patches in this repository.
- No formal support matrix beyond `amd64` and `aarch64`.
- No documented backup/restore, upgrade migration, monitoring, or disaster-recovery procedure.

## When changing this repository

Before editing source behavior, inspect the actual add-on scripts and `nightscout/config.json`; do not rely on stale upstream documentation. After documentation-only edits, run the cheap syntax checks listed above when practical. After Dockerfile or startup-script edits, ask the user before running a full Docker build because builds are slow and network-dependent. After any behavioral change, report explicitly whether validation was syntax-only, build-only, or a real Home Assistant runtime test.
