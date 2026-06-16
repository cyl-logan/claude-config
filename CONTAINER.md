# Container-by-Default Policy (Apple `container`)

This machine is macOS with Docker removed. Use Apple's `container` tool (https://github.com/apple/container) instead. It runs Linux containers in lightweight VMs on Apple silicon and mirrors most Docker CLI syntax.

When working inside a project, run all **project-specific runtimes / build tools** inside a container — never install or invoke them on the host. Host-side general utilities (git, ls, grep/rg, curl, ssh, `container` itself, editors) stay on the host.

## Prerequisite

The container system service must be running before any `container` command:
```bash
container system start    # starts container-apiserver; first run installs a Linux kernel
```
Run once per boot. If a command fails with a connection/daemon error, start the service and retry.

## Scope

In-container (project-specific):
- Language runtimes & package managers: python/pip/conda/uv, R/Rscript, julia, node/npm/pnpm/yarn, cargo/rustc, go, java/maven/gradle, ruby/bundler, etc.
- Build/test tools tied to the project: make, cmake, pytest, jest, jupyter, latex, project-specific CLIs
- Data/ML pipelines, ffmpeg-as-pipeline-step, anything that mutates project state

On host (general):
- git, file ops, ripgrep/grep, find, curl, ssh
- `container` itself, editors, shell builtins

## Workflow

1. **Check for an existing image/Dockerfile.** Look in this order:
   - `.docker/Dockerfile`
   - root `Dockerfile`
   - `docker-compose.yml` / `compose.yaml` (no native compose; translate services to individual `container run` invocations)
   Reuse the Dockerfile if usable — `container build` consumes standard Dockerfiles (also accepts `Containerfile`).

2. **Otherwise create `.docker/Dockerfile`** (and a root `.dockerignore` if missing). Pin a specific base image tag, install every tool the task needs, and accept `UID`/`GID` build args so the in-container user matches the host:
   ```dockerfile
   ARG UID=1000
   ARG GID=1000
   RUN groupadd -g ${GID} app && useradd -m -u ${UID} -g ${GID} app
   USER app
   WORKDIR /work
   ```

3. **Build with the host's ids** before running:
   ```bash
   container build \
     --build-arg UID=$(id -u) \
     --build-arg GID=$(id -g) \
     --tag <project>-dev \
     --file .docker/Dockerfile .
   ```
   Tag derived from the project directory name. Rebuild only when the Dockerfile or its inputs change. (`container` defaults to `arm64`; add `--arch amd64` only if you need x86 images.)

4. **Run with the host uid/gid and the project mounted:**
   ```bash
   container run --rm \
     --user $(id -u):$(id -g) \
     --volume "$PWD":/work --workdir /work \
     <project>-dev <cmd>
   ```
   Pass env vars explicitly with `--env KEY=value`.

5. **Networking.** There is no `--network=host`. Each container gets its own IP. For inter-container communication, create a named network and attach with `--network`:
   ```bash
   container network create <net>
   container run --rm --network <net> ... <project>-dev <cmd>
   ```
   To reach a service from the host, publish/inspect the container's IP (`container ls`, `container inspect <id>`).

6. **Verify ownership.** Any file written by the container must end up owned by the host user — `ls -ln` on a fresh artifact if uncertain.

## Differences from Docker to watch for

- Run `container system start` before anything else.
- Use `container` in place of `docker` (`container build`, `container run`, `container ls`, `container images`, `container exec`, ...). Most flags match; confirm uncommon ones with `container <subcommand> --help`.
- No `--network=host`; use named networks instead.
- No native `docker compose`; translate compose services to individual runs.
- `--rm` does **not** auto-remove anonymous volumes — delete them manually if you create any.

## Don't

- Do not `pip install`, `npm install -g`, `brew install <language-toolchain>`, or otherwise mutate the host to make a project tool available.
- If a tool is missing, add it to the project's Dockerfile and rebuild.
- Confirm with the user before deviating (`container` unavailable, project explicitly forbids it, etc.).
