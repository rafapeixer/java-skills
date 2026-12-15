# Changelog

English | [Português](CHANGELOG.pt-BR.md)

All notable changes to this project are recorded here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/):

- **MAJOR:** a rule changes its position and code that followed it must change.
- **MINOR:** a new skill, workflow, recipe or eval task.
- **PATCH:** facts re-verified, fixes, documentation.

`Measured` lists numbers that changed, before → after, with a link to the evidence.

## [Unreleased]

### Added
- CI: pull requests that touch migrations are reviewed by lurie-guard (`.github/workflows/lurie-guard.yml`, `.lurie-guard.yml`).
- `CHANGELOG.md` and `CHANGELOG.pt-BR.md`.
- README: a Versions section with the current version, its date and the review cadence.

### Changed
- README, BENCHMARKS and CLAUDE.md no longer use "v1/v1.1/v2/v3" as if they were versions. The skill groups are named by topic (Core, Production, Ahead of the mainstream) and the benchmarked drafts are called rounds 1–3. The version is the SemVer in `.claude-plugin/plugin.json`.

## [0.1.0] — 2026-10-19

First release.

### Added
- 24 skills, each with a good example (run on JDK 25 and 27) and a bad example (compiled): `project-layout`, `exceptions`, `timeouts-and-deadlines`, `virtual-threads`, `http-server`, `postgres-hikari-pool`, `secure-defaults`, `testing`, `sql-and-transactions`, `db-migrations`, `logging-structured`, `ci-guardrails`, `container-runtime-tuning`, `overload-protection`, `outbound-http-client`, `java-version-policy`, `observability-otel`, `profiling-jfr`, `fast-startup-aot-cache`, `background-jobs-outbox`, `json-jackson3`, `scoped-values`, `null-safety-jspecify`, `mcp-server-java`.
- Repository tooling: `validate.sh`, `test-examples.sh`, `check-freshness.sh` and CI.
- Evals: 11 cases run with and without the plugin, 10 runs per side ([evals/](evals/)).
- Benchmark of the `orders-api` service generated with and without the skills, plus a hand-tuned version ([BENCHMARKS.md](BENCHMARKS.md)).
- Reference service `reference/orders-api/`, generated with the skills, with tests and CI.

### Changed
- Skills updated with the lessons measured while tuning `orders-api`; `http-server` now requires an in-flight cap at the edge when using virtual threads.

[Unreleased]: https://github.com/rafapeixer/java-skills/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/rafapeixer/java-skills/releases/tag/v0.1.0
