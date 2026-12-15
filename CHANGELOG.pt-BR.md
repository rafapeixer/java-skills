# Changelog

[English](CHANGELOG.md) | Português

Todas as mudanças relevantes do projeto ficam registradas aqui. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), e o projeto usa [Versionamento Semântico](https://semver.org/lang/pt-BR/):

- **MAJOR:** uma regra muda de posição, e o código que a seguia precisa mudar.
- **MINOR:** uma skill, workflow, receita ou tarefa de eval nova.
- **PATCH:** fatos revisados, correções, documentação.

`Measured` lista os números que mudaram, antes → depois, com o link para a evidência.

## [Unreleased]

### Added
- CI: pull requests que mexem em migrations são revisados pelo lurie-guard (`.github/workflows/lurie-guard.yml`, `.lurie-guard.yml`).
- `CHANGELOG.md` e `CHANGELOG.pt-BR.md`.
- README: seção Versões com a versão atual, a data dela e a cadência de revisão.

### Changed
- README, BENCHMARKS e CLAUDE.md não usam mais "v1/v1.1/v2/v3" como se fossem versões. Os grupos de skills têm nome de assunto (Base, Produção, À frente do mainstream) e os rascunhos medidos no benchmark viraram rodadas 1–3. A versão é o SemVer do `.claude-plugin/plugin.json`.

## [0.1.0] — 2026-10-19

Primeiro release.

### Added
- 24 skills, cada uma com exemplo bom (roda no JDK 25 e 27) e exemplo ruim (compila): `project-layout`, `exceptions`, `timeouts-and-deadlines`, `virtual-threads`, `http-server`, `postgres-hikari-pool`, `secure-defaults`, `testing`, `sql-and-transactions`, `db-migrations`, `logging-structured`, `ci-guardrails`, `container-runtime-tuning`, `overload-protection`, `outbound-http-client`, `java-version-policy`, `observability-otel`, `profiling-jfr`, `fast-startup-aot-cache`, `background-jobs-outbox`, `json-jackson3`, `scoped-values`, `null-safety-jspecify`, `mcp-server-java`.
- Ferramentas do repositório: `validate.sh`, `test-examples.sh`, `check-freshness.sh` e CI.
- Evals: 11 casos rodados com e sem o plugin, 10 execuções por lado ([evals/](evals/)).
- Benchmark do serviço `orders-api` gerado com e sem as skills, mais uma versão ajustada à mão ([BENCHMARKS.pt-BR.md](BENCHMARKS.pt-BR.md)).
- Serviço de referência `reference/orders-api/`, gerado com as skills, com testes e CI.

### Changed
- Skills atualizadas com as lições medidas no ajuste do `orders-api`; `http-server` agora exige um limite de requisições em andamento na entrada quando usa virtual threads.

[Unreleased]: https://github.com/rafapeixer/java-skills/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/rafapeixer/java-skills/releases/tag/v0.1.0
