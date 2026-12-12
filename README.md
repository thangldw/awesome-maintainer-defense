# Awesome Maintainer Defense

**Latest release:** [v1.2.0](https://github.com/thangldw/awesome-maintainer-defense/releases/tag/v1.2.0) · Python package `maintainer-defense-kit`

Awesome Maintainer Defense is an offline, read-only repository auditor and a set of reversible maintainer controls. It inspects local governance files and GitHub Actions trust boundaries without a token or network request. It does not execute repository code, inspect live GitHub settings, or identify who wrote a contribution.

## Quickstart

Python 3.10 or newer is required.

```bash
make standalone
python3 dist/maintainer-defense-kit.py audit .
```

The audit prints evidence, severity, and a stable rule ID. A finding is a review lead, not proof that a repository is compromised or a contributor is malicious.

Output formats: `--format human|summary|json|sarif|html|markdown|badge` (`badge` writes an SVG for a README). `--baseline previous.json --new-only` reports only findings that are new since an earlier run. See [Auditor CLI](docs/AUDITOR.md).

The `html`, `markdown` and `badge` formats and the `--color` option are on `main` but not yet in a release; the v1.2.0 package and release files below support `human|summary|json|sarif` only. A build from source still reports version 1.2.0.

## What the auditor checks

- Missing security, ownership, structured-intake, dependency-update, and branch-policy evidence.
- Excessive workflow token authority, mutable Action references, privileged execution of pull-request input, shell interpolation, and unsafe cross-workflow artifacts.
- Destructive moderation, identity/history proxies, and missing appeal paths.

The rule registry and review requirements are in [Auditor rules](docs/AUDITOR_RULES.md).

## From finding to reviewed patch

`fix` generates a unified diff and never edits the target repository:

```bash
python3 dist/maintainer-defense-kit.py fix . --output recommended.patch
git apply --check recommended.patch
```

Review the evidence and patch in repository context. Apply it only through the repository's normal ownership and CI process.

The [audit-to-action diagram](docs/diagrams/audit-to-action.html) shows the complete governance path: scope the authorized target, inspect it offline, assess evidence, propose a patch, obtain an owner decision, then apply and record the change through the normal repository workflow.

## Evidence boundaries

Tested contracts cover deterministic detection, JSON/SARIF output, patch-only remediation, installer conflict handling, and shipped workflow invariants. The project does not claim field accuracy across representative repositories, live GitHub-settings coverage, compliance, or proof of authorship or intent. See [Kit assurance](docs/KIT_ASSURANCE.md) and [Threat model](docs/THREAT_MODEL.md).

## Install

```bash
pipx install maintainer-defense-kit==1.2.0
maintainer-defense audit .
```

Or download the standalone file and verify its checksum (POSIX shown; PowerShell is in [Getting started](docs/GETTING_STARTED.md)):

```bash
curl -fLO https://github.com/thangldw/awesome-maintainer-defense/releases/download/v1.2.0/maintainer-defense-kit.py
curl -fLO https://github.com/thangldw/awesome-maintainer-defense/releases/download/v1.2.0/maintainer-defense-kit.py.sha256
shasum -a 256 -c maintainer-defense-kit.py.sha256
python3 maintainer-defense-kit.py audit .
```

Release channels and recovery rules: [Distribution](docs/DISTRIBUTION.md).

The repository also ships an agent skill (`skills/audit-repository-workflows`) with plugin manifests for Claude Code, Codex and Kimi.

## Documentation

- [Getting started](docs/GETTING_STARTED.md)
- [Auditor CLI](docs/AUDITOR.md)
- [Configuration](docs/CONFIGURATION.md)
- [Operational playbook](docs/PLAYBOOK.md)
- [Documentation map](docs/README.md)
- Vietnamese and Japanese guides: [docs/vi](docs/vi), [docs/ja](docs/ja)

## Curated catalog

The catalog is a secondary, evidence-reviewed index of maintainer-defense resources. Inclusion is not an endorsement. Review permissions, data boundaries (see `audits.json`), maximum effects, maintenance state, and licensing before adoption. See the generated [catalog](docs/CATALOG.md).

## Contributing and support

Read [Contributing](CONTRIBUTING.md) before proposing a rule, product change, or catalog entry; it lists the local checks (`make test`, `make validate`, `make standalone`). `make test` verifies pilot evidence against pinned commits that are not on `main`; in a fresh clone, fetch them first with `git fetch origin <commit>` (the IDs are the `source_commit` values under `pilots/`). Use [Support](SUPPORT.md) for public requests and [Security](SECURITY.md) for private vulnerability reporting.

## License

Released under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE).
