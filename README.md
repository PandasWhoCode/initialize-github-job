# Initialize GitHub Job

Common steps for initializing a job for GitHub actions. This composite action consolidates setup steps for multiple programming languages and tools.

## Features

- Security hardening with Step Security's Harden Runner (configurable egress policy)
- Repository checkout with configurable options
- Multi-language support (Node.js, Java, Python, Go, Rust, Swift)
- Build tool setup (Gradle, Task, gomplate, jq, kubectl, Teleport, Helm, kind, Foundry, Docker, Buildx, grpcurl, actionlint, shellcheck)
- Automatic caching for dependencies and build artifacts

## Usage

```yaml
- name: Initialize Job
  uses: PandasWhoCode/initialize-github-job@v1
  with:
    checkout: 'true'
    checkout-token: '${{ secrets.GITHUB_TOKEN }}'
    setup-node: 'true'
    node-version: '20'
    node-cache: 'npm'
```

### Inputs

**Harden Runner**

| Input         | Description                                  | Required | Default | Options           |
|---------------|----------------------------------------------|----------|---------|-------------------|
| egress-policy | Egress policy to apply to the runner         | No       | audit   | `audit`/`block`   |

**Repository Checkout**

| Input                       | Description                                                              | Required | Default | Options                    |
|-----------------------------|--------------------------------------------------------------------------|----------|---------|----------------------------|
| checkout                    | Whether to checkout the repository                                       | No       | -       | `true`/`false`             |
| checkout-repository         | Repository name with owner to checkout                                   | No       | `${{ github.repository }}` | any `owner/repo` |
| checkout-ref                | The branch, tag or SHA to checkout                                       | No       | -       | any `branch`/`tag`/`SHA`   |
| checkout-token              | Personal access token (PAT) used to fetch the repository                 | No       | -       | `Token` used for checkout  |
| checkout-path               | Path to checkout the repository into (relative to `${GITHUB_WORKSPACE}`) | No       | `.`     | any relative path          |
| checkout-fetch-depth        | Depth of commit history to fetch                                         | No       | 1       | `0` (full)/`1`/`2`/...     |
| checkout-persist            | Whether to configure the token with the local git config                 | No       | true    | `true`/`false`             |
| checkout-submodules         | Whether to fetch submodules                                              | No       | false   | `true`/`false`/`recursive` |
| checkout-sparse             | Do a sparse checkout on given patterns                                   | No       | -       | path                       |
| checkout-sparse-cone-mode   | Specifies whether to use cone-mode when doing a sparse checkout          | No       | true    |                            |

**Java**

| Input             | Description                                               | Required | Default |
|-------------------|-----------------------------------------------------------|----------|---------|
| setup-java        | Whether to setup Java                                     | No       | -       |
| java-version      | Java version to use                                       | No       | -       |
| java-distribution | Java distribution (temurin, zulu, adopt, etc.)            | No       | -       |
| java-cache        | Build platform to cache dependencies (maven, gradle, sbt) | No       | -       |

**Gradle**

| Input                  | Description                                                                                | Required | Default  |
|------------------------|--------------------------------------------------------------------------------------------|----------|----------|
| setup-gradle           | Whether to setup Gradle                                                                    | No       | -        |
| gradle-version         | Gradle version to use                                                                      | No       | wrapper  |
| gradle-cache-disabled  | Whether to disable Gradle caching                                                          | No       | false    |
| gradle-cache-read-only | Whether to use read-only caching for Gradle                                                | No       | See note |
| cache-write-only       | When true, entries will not be restored from cache but will be saved at the end of the Job | No       | false    |

> [!NOTE]
> `gradle-cache-read-only` defaults to the same value as `setup-gradle`: `false` on the repository's
> default branch and `true` on every other branch, including pull requests. Only default-branch
> runs write to the Gradle cache, so other branches cannot evict its entries. Set it to `'false'`
> to let every branch write to the cache.

**TestLens**

| Input                    | Description                                                        | Required | Default |
|--------------------------|--------------------------------------------------------------------|----------|---------|
| setup-testlens           | Whether to setup TestLens                                          | No       | -       |
| testlens-write-log-files | Whether to instruct TestLens to write log files about its activity | No       | false   |

**Node.js**

| Input                      | Description                                                         | Required | Default                       |
|----------------------------|---------------------------------------------------------------------|----------|-------------------------------|
| setup-node                 | Whether to setup Node.js                                            | No       | -                             |
| node-version               | Node.js version to use                                              | No       | -                             |
| node-version-file          | File containing the Node.js version (e.g. `.nvmrc`, `package.json`) | No       | -                             |
| node-cache                 | Package manager for caching (npm, yarn, pnpm)                       | No       | -                             |
| node-cache-dependency-path | Lock file path(s) for the cache key (e.g. `app/package-lock.json`)  | No       | -                             |
| node-check-latest          | Whether to check for the latest Node.js version                     | No       | -                             |
| node-registry              | Registry URL to use for Node.js package installation and publishing | No       | `https://registry.npmjs.org/` |
| setup-pnpm                 | Whether to setup pnpm (automatic when `node-cache` is `pnpm`)       | No       | false                         |
| pnpm-version               | pnpm version to install (e.g. `10.34.10`)                           | No       | from `package.json`           |

> `actions/setup-node` needs `pnpm` on the `PATH` to locate the pnpm cache, so pnpm is installed
> before Node.js whenever `setup-pnpm` is `true` or `node-cache` is `pnpm`. With no `pnpm-version`,
> the version comes from the `packageManager` (or `devEngines.packageManager`) field of the
> `package.json` under `checkout-path`; if neither is set, the step fails. Don't set both
> `pnpm-version` and `packageManager` to different versions; pnpm's installer rejects the mismatch.

**Python**

| Input          | Description                                       | Required | Default |
|----------------|---------------------------------------------------|----------|---------|
| setup-python   | Whether to setup Python                           | No       | -       |
| python-version | Python version to use                             | No       | -       |
| python-cache   | Package manager for caching (pip, pipenv, poetry) | No       | -       |

> `actions/setup-python` downloads prebuilt CPython builds, which need a recent glibc. On a
> self-hosted runner with an older glibc (for example Ubuntu 22.04's 2.35), the download can
> succeed but Python cannot run. The action runs `python --version` right after setup and fails
> there with an error naming the glibc version required. On such runners, use an image with a newer
> glibc, or leave `setup-python` off and install the image's own Python (e.g. `apt-get install python3`).

**UV**

| Outputs                  | Description                                                                            | Required | Default                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------ |
| setup-uv                 | Whether or not to setup UV                                                             | false    | -                                                                                    |
| uv-version               | The UV version to install                                                              | false    | -                                                                                    |
| uv-version-file          | UV version file to install from                                                        | false    | -                                                                                    |
| uv-python-version        | Python version for UV to use                                                           | false    | -                                                                                    |
| uv-activate-env          | Whether to activate the uv environment                                                 | false    | -                                                                                    |
| uv-enable-cache          | Whether to enable caching for UV                                                       | false    | -                                                                                    |
| uv-cache-dependency-glob | Glob pattern to match files for the WD to the cache                                    | false    | [See action](https://github.com/step-security/setup-uv/blob/95bad249d015f9bc98dba3452b68580c38af759d/action.yml#L48) |
| uv-cache-suffix          | Suffix for the cache key                                                               | false    | -                                                                                    |
| uv-cache-python          | Upload managed Python instlalations to the GH Action cache                             | false    | -                                                                                    |
| uv-venv-path             | Path to the UV virtual environment                                                     | false    | -                                                                                    |
| uv-token                 | GitHub token for uv authentication                                                     | false    | -                                                                                    |
| uv-tool-dir              | Path to the uv tool directory                                                          | false    | -                                                                                    |
| uv-tool-bin-dir          | Path to the UV tool binary directory                                                   | false    | -                                                                                    |
| uv-checksum              | The checksum of the UV version to install                                              | false    | -                                                                                    |
| uv-require-checksums     | Whether to require a checksum bundled with setup-uv or supplied through checksum input | false    | -                                                                                    |

> `uv-cache-dependency-glob` defaults to the same defaults as
> `step-security/setup-uv`'s `cache-dependency-glob` input.

| Outputs              |
| -------------------- |
| uv-version           |
| uv-path              |
| uvx-path             |
| uv-cache-hit         |
| uv-venv              |
| uv-python-version    |
| uv-python-runtime-id |
| uv-python-cache-hit  |

**Go**

| Input           | Description                    | Required | Default |
|-----------------|--------------------------------|----------|---------|
| setup-go        | Whether to setup Go            | No       | -       |
| go-version      | Go version to use              | No       | -       |
| go-cache        | Whether to cache Go modules    | No       | true    |
| go-architecture | Target architecture (x86, x64) | No       | -       |

**Rust**

| Input           | Description                                       | Required | Default |
|-----------------|---------------------------------------------------|----------|---------|
| setup-rust      | Whether to setup Rust                             | No       | -       |
| rust-version    | Rust version to use                               | No       | -       |
| rust-targets    | Comma-separated list of target triples to install | No       | -       |
| rust-components | Comma-separated list of components to install     | No       | -       |

**Swift**

| Input                      | Description                                              | Required | Default |
|----------------------------|----------------------------------------------------------|----------|---------|
| setup-swift                | Whether to setup Swift                                   | No       | -       |
| swift-version              | Swift version to use                                     | No       | -       |
| swift-cache                | Whether to cache downloaded toolchain snapshots          | No       | true    |
| swift-prefer-oss-toolchain | Whether to prefer Swift open source toolchain over Xcode | No       | false   |
| swift-sdks                 | Semi-colon separated list of Swift SDKs to install       | No       | -       |

**Task**

| Input          | Description                                              | Required | Default |
|----------------|----------------------------------------------------------|----------|---------|
| setup-task     | Whether to setup Task                                    | No       | -       |
| task-version   | Task version to use                                      | No       | 3.55.0  |
| task-retries   | Number of retries to set up task                         | No       | 3       |
| checkout-token | Personal access token (PAT) used to fetch the repository | No       | -       |

**Gomplate**

| Input            | Description                           | Required | Default |
|------------------|---------------------------------------|----------|---------|
| setup-gomplate   | Whether to setup gomplate             | No       | false   |
| gomplate-version | Gomplate version to use (e.g. v5.3.1) | No       | v5.3.1  |

> [!NOTE]
> `setup-gomplate` currently installs the Linux AMD64 gomplate release artifact.

**jq**

| Input      | Description                       | Required | Default |
|------------|-----------------------------------|----------|---------|
| setup-jq   | Whether to setup jq               | No       | false   |
| jq-version | Desired jq version (e.g. 1.8.2)   | No       | 1.8.2   |

> [!NOTE]
> `setup-jq` downloads the requested jq release directly from
> `github.com/jqlang/jq` (with sha256 verification) and installs it to
> `/usr/local/bin/jq`. Supports Linux and macOS on `amd64`/`arm64`.
> jq <1.8 truncates `jq --version` to `jq-X.Y` even on patch releases — the
> binary itself is the exact requested version, but the reported version
> string cannot distinguish 1.7.0 from 1.7.1.

**SemVer**

| Input        | Description                     | Required | Default |
|--------------|---------------------------------|----------|---------|
| setup-semver | Whether to setup semver         | No       | false   |

> [!NOTE]
> `setup-semver` downloads the semver script directly from
> https://raw.githubusercontent.com/fsaintjacques/semver-tool/master/src/semver
> and installs it to `/usr/local/bin/semver`.

**Deterministic Zip**

| Input                   | Description                      | Required | Default |
|-------------------------|----------------------------------|----------|---------|
| setup-deterministic-zip | Whether to setup deterministic-zip | No     | false   |

> [!NOTE]
> `setup-deterministic-zip` installs [timo-reymann/deterministic-zip](https://github.com/timo-reymann/deterministic-zip) `6.1.0`
> to `/usr/local/bin/deterministic-zip`. The release asset is verified against a hard-coded
> per-platform SHA-256 (fail-closed) rather than the release's own `.sha256` sidecar, so an
> upstream asset swap is rejected. Supports Linux/macOS on `amd64`/`arm64`.

> [!WARNING]
> Version 2 of this action moves deterministic-zip from `1.2.0` to `6.1.0`. Since its 5.0.0
> release, deterministic-zip no longer appends `.zip` to an output name that already has an
> extension, matching GNU zip: `deterministic-zip out.tar file` now writes `out.tar`, not
> `out.tar.zip`. Names without an extension (`out` → `out.zip`) and names ending in `.zip` are
> unchanged. Stay on a `v1.x` release of this action to keep `1.2.0`.

**kubectl**

| Input           | Description               | Required | Default |
|-----------------|---------------------------|----------|---------|
| setup-kubectl   | Whether to setup kubectl  | No       | false   |
| kubectl-version | kubectl version to use    | No       | v1.38.0 |

**Teleport**

| Input            | Description                      | Required | Default  |
|------------------|----------------------------------|----------|----------|
| setup-teleport   | Whether to setup Teleport Client | No       | false    |
| teleport-version | Teleport Client version to use   | No       | 18.11.10 |

**Helm**

| Input        | Description             | Required | Default |
|--------------|-------------------------|----------|---------|
| setup-helm   | Whether to setup Helm   | No       | false   |
| helm-version | Helm version to use     | No       | v4.3.3  |

> Helm is installed with `checksum-policy: required`, so a release without a published checksum
> fails the step instead of installing unverified.

**kind**

| Input        | Description                  | Required | Default |
|--------------|------------------------------|----------|---------|
| setup-kind   | Whether to setup kind        | No       | false   |
| kind-version | kind version to use          | No       | v0.33.0 |

> `setup-kind` installs the `kind` binary only; it does not create a cluster. Run
> `kind create cluster` in a later step when you need one. kind's installer also puts `kubectl`
> on the `PATH`, pinned to the `kubectl-version` input, so the two stay in step.

**Foundry**

| Input                      | Description                                                  | Required | Default                               |
|----------------------------|--------------------------------------------------------------|----------|---------------------------------------|
| setup-foundry              | Whether to setup Foundry (forge, cast, anvil, chisel)        | No       | false                                 |
| foundry-version            | Foundry version to use (e.g. `v1.11.0`, `stable`, `nightly`) | No       | v1.11.0                               |
| foundry-cache              | Whether to cache Foundry data (RPC responses, Etherscan)     | No       | true                                  |
| foundry-cache-key          | Cache key for Foundry data                                   | No       | `${{ github.job }}-${{ github.sha }}` |
| foundry-cache-restore-keys | Newline-separated cache restore keys for Foundry data        | No       | `${{ github.job }}-`                  |

**Docker and Buildx**

| Input          | Description                     | Required | Default  |
|----------------|---------------------------------|----------|----------|
| setup-docker   | Whether to setup Docker CE      | No       | false    |
| docker-version | Docker CE version to use        | No       | v29.10.2 |
| setup-buildx   | Whether to setup Docker Buildx  | No       | false    |
| buildx-version | Docker Buildx version to use    | No       | v0.39.1  |

> GitHub-hosted Linux runners already ship Docker and Buildx; these options are mainly for pinning
> versions and for self-hosted runners. Buildx is set up after Docker, so its builder uses the
> Docker daemon that `setup-docker` started.
>
> `setup-docker` is not supported on GitHub-hosted macOS ARM64 runners (e.g. `macos-latest`): on
> macOS, Docker runs in a VM, and those runners do not provide the nested virtualization it needs.
> The action fails early there with an error. Self-hosted macOS ARM64 runners get a warning and
> proceed, since they may support it; macOS x86_64 runners are supported.

**grpcurl**

| Input           | Description               | Required | Default |
|-----------------|---------------------------|----------|---------|
| setup-grpcurl   | Whether to setup grpcurl  | No       | false   |
| grpcurl-version | grpcurl version to use    | No       | v1.9.4  |

> grpcurl is installed from its release archive and verified against the release's checksums file,
> so Go is not needed. Supports Linux/macOS on `x86_64`/`arm64`.

**actionlint and shellcheck**

| Input               | Description                                                     | Required | Default |
|---------------------|-----------------------------------------------------------------|----------|---------|
| setup-action-lint   | Whether to setup actionlint and the shellcheck it uses          | No       | false   |
| action-lint-version | actionlint version to use                                       | No       | v1.7.12 |
| shellcheck-version  | shellcheck version to use (pinned versions: v0.12.0, v0.11.0)   | No       | v0.12.0 |

> actionlint only checks `run:` scripts when `shellcheck` is on the `PATH`, so both are installed
> together. actionlint is verified against its release's checksums file. shellcheck publishes no
> checksums, so its SHA-256 is pinned in the action per version and platform (fail-closed); any
> other `shellcheck-version` fails the step. Supports Linux/macOS on `amd64`/`arm64`.

### Outputs

**Checkout Outputs**

- `checkout-ref`: The branch, tag or SHA that was checked out
- `checkout-commit`: The commit SHA that was checked out

**Java Outputs**

- `java-distribution`: Distribution of Java that has been installed
- `java-version`: Actual version of the java environment that has been installed
- `java-path`: Path to where the java environment has been installed
- `java-cache-hit`: Boolean indicating if cache was hit

**Gradle Outputs**

- `gradle-build-scan-url`: Link to the Build Scan® generated by a Gradle build
- `gradle-dependency-graph-file`: Path to the GitHub Dependency Graph snapshot file
- `gradle-version`: Version of Gradle that was setup

**Node.js Outputs**

- `node-cache-hit`: Boolean indicating if cache was hit
- `node-version`: The installed node version
- `node-registry-url`: The registry URL used for package installation and publishing

**Python Outputs**

- `python-version`: The installed Python or PyPy version
- `python-cache-hit`: Boolean indicating if cache was hit
- `python-path`: The absolute path to the Python or PyPy executable

**Go Outputs**

- `go-version`: The installed Go version
- `go-cache-hit`: Boolean indicating if cache was hit

**Rust Outputs**

- `rust-cachekey`: A short hash of the rustc version for use as a cache key
- `rust-name`: Rustups name for the selected version of the toolchain

**Swift Outputs**

- `swift-version`: The actual Swift version that was configured
- `swift-toolchain`: JSON formatted toolchain snapshot metadata
- `swift-sdks`: JSON formatted SDK snapshots metadata

**SemVer Outputs**

- `semver-version`: The installed semver version

**Helm Outputs**

- `helm-path`: Path to the cached helm binary

**Docker Outputs**

- `docker-sock`: Docker socket path of the Docker CE daemon set up by `setup-docker`
- `buildx-name`: Name of the Docker Buildx builder set up by `setup-buildx`

## Examples

**Node.js Project**

```yaml
- uses: PandasWhoCode/initialize-github-job@v1
  with:
    checkout: 'true'
    checkout-token: '${{ secrets.GITHUB_TOKEN }}'
    setup-node: 'true'
    node-version: '20'
    node-cache: 'npm'
```

**Node.js Version from a File**

Set `node-version-file` to read the version from a file in the checked-out repository instead of
hard-coding it. If `node-version` is also set, `actions/setup-node` uses `node-version` and ignores
the file.

```yaml
- uses: PandasWhoCode/initialize-github-job@v1
  with:
    checkout: 'true'
    setup-node: 'true'
    node-version-file: '.nvmrc'
    node-cache: 'npm'
```

**Node.js Project with pnpm**

pnpm is installed automatically when `node-cache` is `pnpm`, using the version in `package.json`'s
`packageManager` field (or `pnpm-version`, if set).

```yaml
- uses: PandasWhoCode/initialize-github-job@v1
  with:
    checkout: 'true'
    setup-node: 'true'
    node-version: '22'
    node-cache: 'pnpm'
```

**Java with Gradle**

```yaml
- uses: PandasWhoCode/initialize-github-job@v1
  with:
    checkout: 'true'
    setup-java: 'true'
    java-version: '21'
    java-distribution: 'temurin'
    setup-gradle: 'true'
```

**Python Project**

```yaml
- uses: PandasWhoCode/initialize-github-job@v1
  with:
    setup-python: 'true'
    python-version: '3.14'
    python-cache: 'pip'
```

**Multi-Language Setup**

```yaml
- uses: PandasWhoCode/initialize-github-job@v1
  with:
    checkout: 'true'
    setup-node: 'true'
    node-version: '20'
    node-cache: 'npm'
    setup-python: 'true'
    python-version: '3.14'
    python-cache: 'pip'
    setup-semver: 'true'
    setup-deterministic-zip: 'true'
```

**Checking Out Another Repository**

Set `checkout-repository` to check out a repository other than the one the workflow runs in. For a
private repository, pass a `checkout-token` that has read access to it; the default `GITHUB_TOKEN`
only has access to the current repository.

```yaml
- uses: PandasWhoCode/initialize-github-job@v1
  with:
    checkout: 'true'
    checkout-repository: 'my-org/my-private-repo'
    checkout-ref: 'v1.2.3'
    checkout-token: '${{ secrets.MY_ORG_READ_TOKEN }}'
    checkout-path: 'my-private-repo'
```

**Blocking Egress Traffic**

By default the Harden Runner step runs in `audit` mode. Set `egress-policy` to `block` to deny any
network traffic that has not been explicitly allowed by the runner's policy.

```yaml
- uses: PandasWhoCode/initialize-github-job@v1
  with:
    egress-policy: 'block'
    checkout: 'true'
```

**Kubernetes Tooling with a kind Cluster**

```yaml
- uses: PandasWhoCode/initialize-github-job@v1
  with:
    checkout: 'true'
    setup-kubectl: 'true'
    setup-helm: 'true'
    setup-kind: 'true'

- name: Create kind Cluster
  run: kind create cluster --wait 60s
```

## License
This repository is licensed under the Apache 2.0 License. See the [LICENSE](LICENSE) file for details.
