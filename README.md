# nightscoutServer

`nightscoutServer` is a Home Assistant add-on repository for self-hosting [Nightscout](https://github.com/nightscout/cgm-remote-monitor), the web-based CGM remote-monitor application. It packages upstream Nightscout with an embedded MongoDB service and an nginx reverse proxy in a Home Assistant add-on container.

This repository is fork-derived from [`marciogranzotto/addon-nightscout`](https://github.com/marciogranzotto/addon-nightscout), with local repository metadata and build fixes for the `rustytek/nightscoutServer` repository. Nightscout application behavior comes from the upstream `nightscout/cgm-remote-monitor` project, not from code maintained here.

This documentation describes deployment and software behavior only. It is not medical advice, and this repository does not validate or interpret diabetes data.

![Sample Nightscout interface](images/sample.png)

## Current state

- Add-on metadata version: `15.0.2-3` in `nightscout/config.json`.
- Upstream application version cloned during image builds: Nightscout `15.0.2` in `nightscout/Dockerfile`.
- Supported add-on architectures: `amd64` and `aarch64`.
- The repository is laid out as a Home Assistant add-on repository through `repository.yaml` and the `nightscout/` add-on directory.
- The fork appears intended for local/self-hosted use. The repository does not include evidence of a current end-to-end deployment test or runtime test results.

## Capabilities

Implemented behavior in the repository:

- Builds a Home Assistant add-on image for `amd64` or `aarch64` using the Home Assistant Ubuntu base images.
- Downloads upstream Nightscout at image-build time, installs its Node.js dependencies, and bundles it with the add-on runtime.
- Runs three supervised processes inside the add-on:
  - MongoDB, bound to loopback inside the container;
  - the Nightscout Node.js server on loopback port `1337`;
  - nginx as the externally exposed reverse proxy on TCP port `5423`.
- Persists embedded MongoDB data under `/data/nightscout/mongodb` inside the add-on data storage.
- Supports optional TLS termination in nginx using certificate and private-key files from the Home Assistant `/ssl` directory.
- Exposes configuration options for log level, TLS files, API secret, MongoDB URI, default authorization role, theme, plugin list, and an optional upstream `IMPORT_CONFIG` URL. The authoritative option list is `nightscout/config.json`.
- Includes convenience scripts for local Docker builds: `build_local_amd64.sh` and `build_local_aarch64.sh`.
- Includes GitHub workflow definitions for linting and Docker test builds, although those workflows retain upstream-specific settings described below.

## Limitations and non-goals

- **No medical advice or clinical validation.** This repository only packages upstream Nightscout. It does not provide medical guidance, validate glucose values, or independently verify upstream application correctness.
- **Security posture depends on configuration.** The default `auth_default_roles` value is `readable`, which can make Nightscout data viewable without a user token to anyone who can reach the service. Restrict network exposure and choose authentication settings deliberately.
- **Sensitive values can appear in logs.** The current startup scripts log the configured API secret and MongoDB URI during initialization. Treat add-on logs as sensitive until that behavior is changed.
- **TLS is enabled by default but requires real certificate files.** If `ssl` remains enabled, the configured certificate and key must exist under `/ssl`. Disabling TLS removes transport encryption unless TLS is provided by another trusted proxy.
- **MongoDB is embedded and loopback-only.** A custom `mongodb_uri` can be configured, but the embedded MongoDB service still starts; external database operation is not a fully separate supported deployment mode.
- **No Home Assistant ingress implementation.** The add-on exposes a direct web port rather than implementing the Home Assistant ingress control-plane integration.
- **Old and network-dependent build inputs.** The image uses Node.js 16 and downloads OS packages, Node dependencies, NodeSource setup scripts, and upstream Nightscout from external services at build time. Builds are therefore network-dependent and not fully reproducible from this repository alone.
- **Architecture support is narrow.** Only `amd64` and `aarch64` are declared; `armhf`, `armv7`, and `i386` are not supported.
- **Base-image references are inconsistent.** `nightscout/build.json` and `build_local_aarch64.sh` use different aarch64 base-image versions, so Home Assistant builder output and the local script output may differ.
- **No application test suite.** The repository has no unit, integration, or live runtime tests for Nightscout behavior. Existing CI definitions only lint and attempt Docker builds.
- **Inherited release automation is not repository-ready.** `.github/workflows/publish.yml`, `.github/workflows/manually_update_repo.yml`, and `.github/dependabot.yml` still reference upstream Docker Hub users, reviewers, repository targets, and secret names. Do not assume publishing automation works for this fork without explicit adaptation.
- **Legacy documentation is stale.** `nightscout/DOCS.md` and `CHANGELOG.md` still contain upstream-oriented or outdated statements. Use this `README.md`, `AGENTS.md`, and the actual files in `nightscout/` as the local source of truth.
- **No backup, migration, monitoring, or disaster-recovery tooling is implemented.** Persistent data exists, but operational safeguards around it are outside this repository.

## Installation and use

Requirements:

- A Home Assistant installation with add-on support, such as Home Assistant OS or a supported Supervised installation.
- A machine architecture supported by the add-on metadata: `amd64` or `aarch64`.
- If TLS is enabled, a certificate chain and private key placed in the Home Assistant `/ssl` directory.

To install the add-on from this repository layout:

1. In the Home Assistant Add-on Store, add `https://github.com/rustytek/nightscoutServer` as a custom repository.
2. Install the **Nightscout** add-on.
3. Configure at least `api_key` before starting the add-on. Use a unique, sufficiently long secret and do not share it in screenshots, URLs, logs, or documentation.
4. If `ssl` is enabled, confirm that the configured `certfile` and `keyfile` exist in `/ssl`.
5. Review `auth_default_roles`, `plugins`, `theme`, and `mongodb_uri` in the add-on configuration. The valid schema is defined by `nightscout/config.json`.
6. Start the add-on and inspect its logs for startup errors. Because current startup scripts can log sensitive configuration values, protect log access.
7. Open the add-on web UI or connect to the configured host port, normally `5423`.

Uploading data and application-level behavior are controlled by upstream Nightscout and the client applications that connect to it. Consult upstream Nightscout documentation for application-specific details.

## Development and verification

There is no build step for this repository outside building the Docker image. Useful checks that do not start services are:

```bash
python3 -m json.tool nightscout/config.json >/dev/null
python3 -m json.tool nightscout/build.json >/dev/null
for script in build_local_amd64.sh build_local_aarch64.sh; do bash -n "$script"; done
for script in nightscout/rootfs/etc/cont-init.d/*.sh nightscout/rootfs/etc/services.d/*/run; do bash -n "$script"; done
```

Local image builds require Docker and network access:

```bash
./build_local_amd64.sh
./build_local_aarch64.sh
```

Both scripts tag their output as local image `nightscout`, so running one can overwrite the other's local tag. The scripts do not perform runtime validation. Docker builds may take a long time and can fail when upstream package repositories, NodeSource, npm, GitHub, or base images change.

The pull-request workflow in `.github/workflows/test.yml` describes hadolint, Markdown-link checking, and Docker test builds for both supported architectures. Those checks are the nearest existing CI verification, but they are inherited from the upstream project and are not a substitute for runtime testing.

## License

This repository is licensed under the GNU General Public License v3.0; see `LICENSE.md`.
