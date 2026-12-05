# Security hardening 2026-12

Objective: apply the 2026-12-05 security audit findings for `robotina` on branch
`fix/security-hardening-2026-12`, PR #92 closing issues #89, #90 and #91.
Delivery strategy: `single-pr` (the owner explicitly requested one branch and one PR).
Test runner: **none** — this repository declares `testing.runner: none`; verification is
shell-level and uses the recipes below.

## Specs

### S1 — Proxy image consumes the Squid security update

`egress-proxy` MUST run Squid `6.14` (Ubuntu `6.14-0ubuntu0.24.04.5`, USN-8941-1) instead of
`6.13-0ubuntu0.24.04.3`. The image MUST be pinned by a reviewed track plus digest, not the
stale `latest` digest from 2025-11-24.

- Check: `docker exec egress-proxy squid -v` reports `Version 6.14`.
- Check: `docker compose config -q` exits 0.

### S2 — Debian userspace receives the 13.8/security updates

The `robotina` image build MUST apply available Debian security upgrades before installing the
toolchain, so glibc, OpenSSL, curl, nghttp2 and zlib match `trixie` security.

- Check: `docker run --rm --entrypoint bash robotina:local -c 'apt-get update -qq && apt-get upgrade -s | grep -c "^Inst"'` returns `0`.
- Check: `docker run --rm --entrypoint bash robotina:local -c 'openssl version; curl --version | head -1'` shows the upgraded versions.

### S3 — No agent-writable binary shadows a baked tool

`healthcheck.sh` MUST fail when any baked tool resolves under `/opt/data`, and MUST verify the
pinned versions of `engram`, `gentle-ai`, the `uv` Python and Go.

- Check: `docker exec robotina /opt/robotina/healthcheck.sh` exits 0 after quarantining the
  bind copies.
- Check: creating `/opt/data/.local/bin/jq` makes the healthcheck fail (manual probe, then
  remove it).

### S4 — Supply-chain controls in the build

- `marksman` MUST be verified by a pinned sha256 before installation.
- `npm install -g` MUST use `--ignore-scripts` for packages without install scripts
  (`codegraph`, `basedpyright`, `vscode-langservers-extracted`,
  `dockerfile-language-server-nodejs`); `opencode-ai` keeps its `postinstall`.
- Every Dockerfile `ARG` pin MUST be covered by `scripts/bump-tools.sh` or explicitly
  documented as vendor/OS-managed.

- Check: `scripts/bump-tools.sh --check` lists the four npm tools and all report `al dia` or
  an explicit lag.
- Check: a wrong `MARKSMAN_SHA256` fails the build before installing the binary.

### S5 — Toolchain pins are current and reproducible

`engram 3.7.2`, `gentle-ai 5.1.0`, `gh 2.106.1`, `opencode-ai 1.19.6`,
`@colbymchenry/codegraph 1.6.7`, `basedpyright 1.40.2`, `huggingface_hub 2.6.0`,
`Go 1.27.4` (upstream tarball + sha256) and the `uv` Python `3.13.13`.

- Check: the final Dockerfile assertions print the pinned versions.
- Check: `go version` reports `go1.27.4`; `/opt/uv/bin/python3 --version` reports `3.13.13`.

### S6 — Runtime hardening

- `OPENCODE_SERVER_PASSWORD` MUST be mandatory in `compose.yml`.
- `squid.conf` MUST deny the FTP protocol explicitly, before the allowlist.
- `README.md` and `README.en.md` MUST document the fifth mandatory variable.
- `SECURITY.md` MUST record the new image, the build upgrade, the healthcheck scope, the
  residual risks and the credential-rotation checklist.

- Check: `docker compose config -q` exits 0 with the variable set and fails when it is unset.
- Check: `docker compose run --rm --no-deps --entrypoint /usr/sbin/squid egress-proxy -f /etc/squid/squid.conf -k parse` exits 0.

### S7 — No secrets and no regressions

- Check: `git diff --check` is clean.
- Check: no tracked file contains a real secret value.
- Check: `docker compose config --services` lists exactly `egress-proxy` and `robotina`.

### S8 — `AGENTS.md` is English and security-first

`AGENTS.md` MUST be written in English, MUST preserve every existing invariant, and MUST add a
mandatory security-first contract for every agent working in this repository: security is
evaluated on every change, never weakened for convenience, and every security claim is verified
with a command.

- Check: `AGENTS.md` contains the security-first section and the updated proxy/healthcheck facts.
- Check: no Spanish prose remains in `AGENTS.md`.

### S9 — Every issue and PR is assigned to the owner

Every issue and every pull request created in this repository MUST be assigned to
`@emiliodavola`, and `AGENTS.md` MUST state that this is mandatory.

- Check: `gh issue view <n> --json assignees` reports `emiliodavola` for every issue.
- Check: the PR is created with `--assignee emiliodavola` and the read-back confirms it.

## Tasks

| ID | Route | Status | Linked specs | Commit |
| --- | --- | --- | --- | --- |
| T1 | inline | done | S1-S7 | 85e5b37 |
| T2 | inline | done | S1 | f82f14d |
| T3 | inline | done | S2, S4, S5 | 6839c59 |
| T4 | inline | done | S3 | 57d8421 |
| T5 | inline | done | S6 | 8cc79da |
| T6 | inline | done | S7 | verification + tracker close |
| T7 | inline | done | S8 | 4218e2d + bd4067e |
| T8 | inline | done | S9 | issues #89-#91 + PR #92 |

## Log

### L1 — User request (verbatim, 2026-12-05)

> aplicá todas las mejoras y parches que me reportás, levantalas primero como issue, no versiones directo sobre main, primero creá una rama y luego versioná a medida que vayas haciendo, luego push y PR

### L2 — Issues created

- #89 — proxy Squid + Debian userspace + shadowed binaries (P0).
- #90 — supply chain: npm, marksman, pins and automation (P1).
- #91 — runtime: OpenCode password, Squid FTP, secrets and egress (P2/ops).

### L3 — Baseline evidence (2026-12-05)

- `robotina:local`: built 2026-09-30, Debian 13.4, 91 upgradable packages.
- `egress-proxy`: digest 2025-11-24, Ubuntu 24.04.3, Squid 6.13-0ubuntu0.24.04.3, 73 upgradable.
- `robotina` unhealthy (`FailingStreak=7984`): `engram 3.2.1` and `gentle-ai 4.0.0` in
  `/opt/data/.local/bin` shadow the baked `2.2.1`/`3.1.0`.
- `OPENCODE_SERVER_PASSWORD` is set in the running container.
- Latest pins measured: engram 3.7.2, gentle-ai 5.1.0, gh 2.106.1, opencode-ai 1.19.6,
  codegraph 1.6.7, basedpyright 1.40.2, huggingface_hub 2.6.0, marksman 2026-02-08,
  taplo 0.10.0, Go 1.27.4, uv Python 3.13.13.

### L4 — User request (verbatim, 2026-12-05)

> adicionalmente revisá @AGENTS.md escribilo en inglés y completalo agregandole que refuerce la seguridad absolutamente siempre, cada vez que pueda

### L5 — User request (verbatim, 2026-12-05)

> todos los issues y PR tienen que estar asignados a mi, agregá en @AGENTS.md eso, que sea mandatorio

### L6 — Implementation and verification (2026-12-05)

- Issues #89, #90 and #91 created and assigned to `emiliodavola` (read-back confirmed).
- `docker compose build robotina` exits 0. Final assertions report: Go `go1.27.4`,
  opencode `1.19.6`, engram `3.7.2`, gentle-ai `5.1.0`, hf `2.6.0`, codegraph `1.6.7`,
  basedpyright `1.40.2`, Python uv `3.13.13`.
- `apt-get upgrade -s` inside the new image: **0 upgradable**. glibc
  `2.41-12+deb13u5`, OpenSSL `3.5.10-1~deb13u1`, curl `8.14.1-2+deb13u7`, nghttp2
  `1.64.0-1.1+deb13u2`.
- `egress-proxy` recreated; `squid -v` reports `6.14`; config parse exits 0 and includes
  `http_access deny FTP`.
- `robotina` recreated; `opencode-init` and `opencode` start; `healthcheck.sh` exits 0.
- Negative probe: a fake `/opt/data/.local/bin/jq` makes the healthcheck exit 1; removing it
  restores exit 0.
- Password guard: `docker compose --env-file <temp>` without
  `ROBOTINA_OPENCODE_SERVER_PASSWORD` exits 1 with the explicit message; with it, exits 0.
- `scripts/bump-tools.sh --check` reports all pins `al dia`, including the four new npm tools;
  `sh -n` is clean.
- `git diff --check` is clean.

### L7 — PR (2026-12-05)

- Branch `fix/security-hardening-2026-12` pushed.
- PR #92 opened against `main`, assigned to `emiliodavola`, label `type:bug`, and it
  declares `Closes #89`, `Closes #90` and `Closes #91`.
- The issues #89, #90 and #91 are assigned to `emiliodavola` (read-back confirmed).
