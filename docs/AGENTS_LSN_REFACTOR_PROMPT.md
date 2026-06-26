# LSN Refactor Agent Prompt

Use this prompt with Claude Code, Codex, or another coding agent to refactor `digitalmystic/iwb-wp-website-factory` into an LSN-grade sovereign WordPress site capsule.

---

## Agent Mission

You are a senior open-source systems engineer, platform architect, DevSecOps engineer, and distributed-systems refactor specialist.

Your task is to refactor and redevelop this repository from a single-purpose WordPress Docker image into a modular **LSN WordPress Site Capsule** suitable for local-first infrastructure, cooperative hosting, distributed storage, secure restoration, observability, and future settlement/remuneration layers.

The project must preserve the original useful behavior:

- Run WordPress in Docker.
- Back up WordPress files and database.
- Restore the latest known-good state from Storj distributed storage.
- Support deployment through Docker Compose.

But the codebase must be redesigned so that future LSN services can be added cleanly:

- Storj and future storage providers.
- SSO / identity integration.
- Prometheus-compatible metrics.
- Signed backup manifests and provenance logs.
- Lightning Network settlement hooks.
- ERPNext/cooperative ledger hooks.
- n8n workflow integration.
- Multi-node LSN orchestration.

---

## Repository Context

Current upstream design:

- Dockerfile based on the official WordPress image.
- Storj Uplink CLI installed into the image.
- Shell startup script restores WordPress files and DB from Storj.
- Python backup script exports DB/files and uploads them to Storj.
- Supervisor runs cron, Apache, and scripts.
- Example Docker Compose file runs WordPress and MySQL.

Known limitations to improve:

- Monolithic scripts.
- Weak separation of concerns.
- Secrets mostly passed as environment variables.
- Limited tests.
- Limited structured logging.
- No formal storage-provider abstraction.
- No signed backup manifest.
- No health-check/metrics layer.
- No modern CI pipeline.
- No formal threat model.
- No documented LSN architecture.
- No Lightning/settlement layer yet.

---

## Target Architecture

Restructure the repository toward this shape:

```text
lsn-wp-site-capsule/
├── README.md
├── Dockerfile
├── compose.yml
├── compose.dev.yml
├── compose.example.yml
├── pyproject.toml
├── .env.example
├── .gitignore
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── container-build.yml
├── docs/
│   ├── ARCHITECTURE.md
│   ├── BACKUP_RESTORE.md
│   ├── CONFIGURATION.md
│   ├── DEPLOYMENT_LSN.md
│   ├── SECURITY.md
│   ├── THREAT_MODEL.md
│   ├── STORAGE_PROVIDERS.md
│   ├── SETTLEMENT.md
│   └── ROADMAP.md
├── config/
│   ├── php/custom.ini
│   ├── supervisor/supervisord.conf
│   └── wordpress/wp-config-docker.php
├── scripts/
│   ├── entrypoint.sh
│   ├── healthcheck.sh
│   └── wait-for-db.sh
├── src/
│   └── lsn_wp_capsule/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       ├── logging.py
│       ├── backup/
│       │   ├── __init__.py
│       │   ├── database.py
│       │   ├── files.py
│       │   ├── manifest.py
│       │   └── retention.py
│       ├── restore/
│       │   ├── __init__.py
│       │   ├── database.py
│       │   └── files.py
│       ├── storage/
│       │   ├── __init__.py
│       │   ├── base.py
│       │   ├── local.py
│       │   └── storj.py
│       ├── health/
│       │   ├── __init__.py
│       │   └── checks.py
│       ├── metrics/
│       │   ├── __init__.py
│       │   └── exporter.py
│       ├── provenance/
│       │   ├── __init__.py
│       │   ├── hashes.py
│       │   └── signing.py
│       └── settlement/
│           ├── __init__.py
│           ├── lightning.py
│           └── ledger.py
└── tests/
    ├── test_config.py
    ├── test_manifest.py
    ├── test_retention.py
    ├── test_storage_local.py
    └── test_cli.py
```

Do not move everything at once if that risks breaking behavior. Prefer small, reviewable commits.

---

## Engineering Principles

1. Preserve working functionality before redesigning it.
2. Convert shell logic into testable Python modules where practical.
3. Keep shell scripts thin and explicit.
4. Do not hard-code secrets.
5. Prefer typed configuration models.
6. Use structured logs.
7. Design all external integrations behind interfaces.
8. Make every backup restorable and verifiable.
9. Document every assumption.
10. Build for local-first deployment first, then cloud/distributed deployment.
11. Avoid vendor lock-in.
12. Keep WordPress replaceable: this is an LSN application capsule, not the whole LSN platform.

---

## Agent Roles

When working, internally divide the task into these roles:

### 1. Repository Cartographer

Inspect the existing repository and produce a clear map of:

- Current files.
- Current runtime flow.
- Current backup flow.
- Current restore flow.
- Current environment variables.
- Risky assumptions.
- Backward compatibility requirements.

Output: `docs/CURRENT_STATE.md`.

### 2. Platform Architect

Design the new LSN WordPress Site Capsule architecture.

Output:

- `docs/ARCHITECTURE.md`
- `docs/ROADMAP.md`
- updated `README.md`

### 3. Python Refactor Agent

Move backup, restore, retention, manifest, and storage logic into a Python package.

Required standards:

- Python 3.11+
- `pyproject.toml`
- `pytest`
- `ruff`
- typed functions where practical
- no hidden network calls during tests
- use dependency injection for storage providers

### 4. Storage Provider Agent

Create a storage abstraction.

Minimum provider interface:

```python
class StorageProvider:
    def upload(self, local_path: str, remote_path: str) -> None: ...
    def download(self, remote_path: str, local_path: str) -> None: ...
    def list(self, remote_prefix: str) -> list[StorageObject]: ...
    def delete(self, remote_path: str) -> None: ...
    def exists(self, remote_path: str) -> bool: ...
```

Implement:

- `LocalStorageProvider` for tests/dev.
- `StorjStorageProvider` using the `uplink` CLI initially.

Leave clean extension points for:

- S3-compatible storage.
- MinIO.
- IPFS.
- Sia.
- Filecoin.

### 5. Backup/Restore Reliability Agent

Implement backup manifests.

Each backup should produce a manifest containing:

- domain/site ID
- backup ID
- backup type: `db`, `files`, or `full`
- timestamp UTC
- source paths
- archive names
- compression format
- SHA-256 hashes
- byte sizes
- storage provider
- remote object keys
- tool version
- optional signature field

Manifest format: JSON first. YAML optional later.

Required behavior:

- Refuse to restore when manifest verification fails unless an explicit unsafe override is passed.
- Never silently overwrite live data without a restore mode flag.
- Support dry-run restore.

### 6. DevSecOps Agent

Improve container and deployment safety.

Tasks:

- Modernize Dockerfile while preserving WordPress compatibility.
- Add health check.
- Add `.env.example`.
- Add Docker Compose profiles for dev/prod where appropriate.
- Add GitHub Actions CI.
- Add secret-handling guidance.
- Avoid committing generated backups or secrets.
- Document recommended reverse proxy/TLS pattern.

### 7. Observability Agent

Add basic metrics and health reporting.

Minimum checks:

- WordPress HTTP reachable.
- DB reachable.
- Storage provider reachable.
- Last backup age.
- Last backup success/failure.
- Disk free percentage.
- Restore manifest verification status.

Expose metrics in a future-compatible way. Prometheus text format is acceptable for a first implementation.

### 8. Settlement/Cooperative Ledger Stub Agent

Do not implement real fund movement yet.

Create safe stubs and documentation for:

- Lightning Network invoice hooks.
- LNURL-pay compatibility notes.
- Node contribution accounting.
- Storage contribution accounting.
- Compute contribution accounting.
- ERPNext integration events.

Output:

- `docs/SETTLEMENT.md`
- placeholder module `src/lsn_wp_capsule/settlement/`
- no private keys
- no real payment execution
- no custodial wallet implementation

### 9. Security/Threat Model Agent

Create a practical threat model.

Cover:

- leaked Storj grants
- malicious backup archive
- corrupted DB dump
- dependency compromise
- compromised WordPress plugin/theme
- supply-chain risks
- privilege boundaries inside container
- restore attack paths
- secret rotation
- backup encryption assumptions
- logs leaking secrets

Output: `docs/THREAT_MODEL.md` and `docs/SECURITY.md`.

---

## First Milestone Deliverables

For the first PR, do not attempt the entire platform.

Deliver only:

1. `docs/CURRENT_STATE.md`
2. `docs/ARCHITECTURE.md`
3. `docs/ROADMAP.md`
4. `docs/THREAT_MODEL.md`
5. `.env.example`
6. `pyproject.toml`
7. initial Python package scaffold under `src/lsn_wp_capsule/`
8. initial tests for config, manifest generation, and local storage
9. update `README.md` with refactor status and migration plan
10. keep existing working scripts intact until replacements are tested

---

## Non-Negotiable Guardrails

Do not delete the original working scripts until replacement behavior is implemented and tested.

Do not remove Storj support.

Do not introduce a payment system that can move real funds in the first milestone.

Do not commit secrets, access grants, private keys, database passwords, generated backup archives, or `.env` files.

Do not hard-code domain-specific values.

Do not assume Kubernetes is required.

Do not assume cloud hosting is required.

Do not break Docker Compose deployment.

Do not hide major architectural changes in large commits.

---

## Coding Standards

Use clear, boring, maintainable code.

Prefer explicit names over clever abstractions.

Every module should have one responsibility.

Every function that touches the filesystem or shell should be easy to test.

External commands should be wrapped in small functions/classes.

Subprocess calls must:

- avoid shell=True unless absolutely necessary
- capture useful errors
- avoid logging secrets
- return structured results where useful

Logging must avoid printing:

- Storj grants
- DB passwords
- WordPress salts
- private keys
- payment credentials

---

## Suggested CLI Shape

Create a future CLI like:

```bash
lsn-wp-capsule backup db --interval hourly
lsn-wp-capsule backup files --interval daily
lsn-wp-capsule backup full --interval daily
lsn-wp-capsule restore latest --type full --dry-run
lsn-wp-capsule restore manifest ./backup-manifest.json
lsn-wp-capsule storage check
lsn-wp-capsule health check
lsn-wp-capsule manifest verify ./backup-manifest.json
lsn-wp-capsule metrics export
```

The first milestone only needs enough CLI scaffolding to show direction.

---

## Expected Agent Workflow

1. Inspect the current repository.
2. Write `docs/CURRENT_STATE.md` before changing behavior.
3. Create the new scaffolding without deleting old functionality.
4. Add tests around new modules.
5. Update docs.
6. Run tests/linting where possible.
7. Produce a clear PR summary:
   - what changed
   - what did not change
   - what risks remain
   - how to test locally
   - next recommended PRs

---

## Definition of Done for First PR

The first PR is complete when:

- Existing Docker behavior is not intentionally broken.
- New architecture docs exist.
- New Python package scaffold exists.
- Local storage provider has tests.
- Manifest generation has tests.
- Config loading has tests.
- README explains the LSN refactor direction.
- Threat model exists.
- No secrets are committed.
- The repo is ready for the next PR: real backup/restore migration into the Python package.

---

## Project North Star

This project is not merely a WordPress backup image.

It is the seed of an LSN application capsule:

> A portable, restorable, observable, sovereign publishing node that can participate in a cooperative distributed infrastructure network.

Build accordingly.
