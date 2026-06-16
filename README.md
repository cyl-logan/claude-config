# claude-config

Portable Claude Code containerization policies. Point Claude at this repo when setting up a new machine.

## OS routing

- **macOS** → use Apple's `container` tool. Read [`CONTAINER.md`](./CONTAINER.md).
- **Linux** → use Docker. Read [`DOCKER.md`](./DOCKER.md).

Both enforce the same principle: run project-specific runtimes/build tools inside a container, keep general host utilities (git, grep, curl, ssh) on the host.

## Use on a new machine

In your global `~/.claude/CLAUDE.md`, reference the file for the current OS, e.g.:

```
# macOS
@CONTAINER.md

# Linux
@DOCKER.md
```

Or fetch the raw files directly:

- https://raw.githubusercontent.com/cyl-logan/claude-config/main/CONTAINER.md
- https://raw.githubusercontent.com/cyl-logan/claude-config/main/DOCKER.md
