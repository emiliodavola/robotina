# AGENTS.md — instructions for agents working in this repository

This repo defines a **single agent container** (`robotina`). The image is built from
`robotina/Dockerfile` on top of the Hermes vendor base
(`nousresearch/hermes-agent:<tag>@sha256:<digest>`), and does not rebuild that base: it adds the
toolchain (opencode, LSPs, gh, codegraph, engram, gentle-ai, R, Go). The stack is started with
`compose.yml`.

## Security is the first requirement (MANDATORY)

Security is not a phase, a checklist item, or an optional hardening pass. **Every change MUST
preserve or improve the security posture, and MUST be evaluated for security impact before it is
written.** When the choice is between convenience and a smaller attack surface, choose the
smaller attack surface and document the tradeoff.

Before writing any change, answer these questions:

1. Does this weaken an existing guarantee (no published ports, no direct Internet, no Docker
   socket, allowlist-only egress, `cap_drop: [ALL]`, `no-new-privileges`, resource limits,
   pinned tools, secrets only from `.env`)?
2. Does it add a new input, identity, network destination, privilege, dependency, or writable
   path that an attacker could use?
3. Is the new dependency pinned by version and checksum/digest? Is it still supported upstream?
4. Does the change require a rebuild, a new pin, or a new verification recipe?
5. If the change cannot be made safe, does it need an explicit, documented, owner-approved
   residual risk?

Rules that MUST hold:

- **Never** publish a port, mount `/var/run/docker.sock`, or give the agent a direct route to
  the Internet. Egress goes only through `egress-proxy` and only to `squid/allowlist.txt`.
- **Never** weaken `cap_drop: [ALL]`, `no-new-privileges`, resource limits, core-dump
  suppression, or log rotation. Add a capability only with measured evidence and the narrowest
  set.
- **Never** commit, print, paste, or log a secret. Secrets live only in the gitignored `.env`
  (or the agent's own `/opt/data` state). Use a narrow `docker inspect --format` that excludes
  `.Config.Env`; **never** run `docker compose config` without `-q`.
- **Pin every baked tool** by version and, when published, by checksum/digest. Never use a
  floating `latest` tag for a long-lived service. Bump deliberately, rebuild, and verify.
- **A reachable CVE is a blocker.** Patch, pin, rebuild, verify, and document; never merge a
  known high/critical reachable vulnerability with a "later" note.
- **Prefer deny-by-default.** Add an egress domain, a capability, a mount, or a writable path
  only with evidence and the smallest scope; remove it when the need disappears.
- **Treat the agent and its model output as untrusted.** Assume prompt injection can reach every
  credential and every writable path the container has. Scope tokens to the minimum (fine-grained
  PAT, read-only tokens where possible) and keep the blast radius bounded.
- **Verify with a command, not a claim.** A pass is an observed command and its output, not an
  inference. If a check cannot run, say so and keep the work incomplete.
- **Do not silently expand scope.** A security fix that requires a breaking change is still the
  right change: make it, document the migration, and keep the verification honest.

## Invariants that must not break

- **Dockerfile `ARG`s are the single source of version for tools baked from a release, an npm
  asset, or an upstream tarball** (engram, gentle-ai, marksman, opencode, gh, taplo, codegraph,
  the LSPs, huggingface_hub, Go, the `uv` Python), and "which version runs" is answered from the
  repo and from the image. The vendor base and the proxy are not `ARG`s: they are pinned by
  track and digest (`FROM …:v2026.9.24@sha256:…` and
  `ubuntu/squid:6.6-24.04_edge@sha256:…`).
- **`/usr/local/bin` is `root:root` and services run as `hermes` (uid 10000).** No baked tool
  self-updates inside the container: the `gentle-ai` updater, for example, stages a temporary
  next to the binary and dies with an opaque `EACCES`. Updating = bump the pin and rebuild.
- **Agent state lives in the `/opt/data` bind.** What is baked is image; what the agent produces
  (config, memory, `uv` tools) is state and survives recreates because it is in the bind. The
  healthcheck MUST fail when an agent-writable binary shadows a baked one.
- **The `uv` interpreter volume is state, not image.** `robotina_uv_python` shadows
  `/opt/uv/python`; after a Python pin bump, recreate the volume (or run `uv python install`) so
  the baked interpreter is the one that runs. The healthcheck compares
  `/opt/uv/bin/python3` against `ROBOTINA_UV_PYTHON_VERSION`.

## How to update a baked tool

```sh
scripts/bump-tools.sh --check          # which pin is behind
scripts/bump-tools.sh --write <tool>   # rewrite the corresponding ARG
docker compose build robotina          # rebuild with the new pin
docker compose up -d --force-recreate robotina
docker exec robotina /opt/robotina/healthcheck.sh
```

Dependabot does not see `ARG`s, so this script is the supported path. The Dockerfile also applies
Debian security upgrades during the build, so a rebuild is the supported way to consume OS
patches; rebuild at least monthly, or immediately when a CVE affects a pinned component.
Changing the Dockerfile does not recreate the container: `docker compose up -d` compares declared
config, not image contents.

## Contract, tracker and verification

- `openspec/specs/*` is the **contract**: the AC requirements and the shell recipes that prove
  them; `odd/tasks/*` is the **per-feature tracker**.
- There is no test runner (`openspec/config.yaml` → `testing.runner: none`): verification is
  shell-level and uses the recipes named by the specs (`docker compose exec`,
  `docker compose config -q`). Never run `docker compose config` without `-q`: the bare form
  prints resolved secrets.
- `SECURITY.md` is the security model and the residual-risk record.
  `odd/tasks/security-hardening-2026-12.md` records the 2026-12 audit and the patches applied
  from it.
- For a security change, record the command and its observed output. A missing or unavailable
  check is reported as incomplete, not as a pass.

## Issue and PR ownership (MANDATORY)

Every issue and every pull request created in this repository MUST be assigned to the repository
owner (`@emiliodavola`). Creating an unassigned issue or PR is not acceptable. When an agent
creates an issue or a PR, it MUST add the owner as assignee in the same operation and verify the
assignee with a read-back before reporting completion. If the assignee cannot be set, the agent
MUST stop and report the blocker instead of publishing an unassigned issue or PR.

## Secrets

Secrets travel through `.env` and environment variables. **Never** print them in logs, issues,
comments, or artifacts: `docker inspect` without a narrow `--format`, for example, shows them.
Rotate a credential if it was exposed; use the checklist and order in `SECURITY.md`.
