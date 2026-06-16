# Docker-by-Default Policy

When working inside a project, run all **project-specific runtimes / build tools** inside Docker — never install or invoke them on the host. Host-side general utilities (git, ls, grep/rg, curl, ssh, docker itself, editors) stay on the host.

## Scope

In-Docker (project-specific):
- Language runtimes & package managers: python/pip/conda/uv, R/Rscript, julia, node/npm/pnpm/yarn, cargo/rustc, go, java/maven/gradle, ruby/bundler, etc.
- Build/test tools tied to the project: make, cmake, pytest, jest, jupyter, latex, project-specific CLIs
- Data/ML pipelines, ffmpeg-as-pipeline-step, anything that mutates project state

On host (general):
- git, file ops, ripgrep/grep, find, curl, ssh
- docker itself, editors, shell builtins

## Workflow

1. **Check for an existing image/Dockerfile.** Look in this order:
   - `.docker/Dockerfile`
   - root `Dockerfile`
   - `docker-compose.yml` / `compose.yaml`
   Reuse if usable.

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
   docker build \
     --build-arg UID=$(id -u) \
     --build-arg GID=$(id -g) \
     -t <project>-dev \
     -f .docker/Dockerfile .
   ```
   Tag derived from the project directory name. Rebuild only when the Dockerfile or its inputs change.

4. **Run with the host uid/gid and the project mounted:**
   ```bash
   docker run --rm \
     -u $(id -u):$(id -g) \
     -v "$PWD":/work -w /work \
     <project>-dev <cmd>
   ```
   Add `--network=host` only when needed. Pass env vars explicitly.

5. **Verify ownership.** Any file written by the container must end up owned by the host user — `ls -ln` on a fresh artifact if uncertain.

## Don't

- Do not `pip install`, `npm install -g`, `brew install <language-toolchain>`, or otherwise mutate the host to make a project tool available.
- If a tool is missing, add it to the project's Dockerfile and rebuild.
- Confirm with the user before deviating (Docker unavailable, project explicitly forbids it, etc.).
