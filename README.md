# Hi, I'm Rafael Augusto

**Data & AI engineer.** I build data platforms and AI-facing data tooling that are idempotent, tested and documented:
layered pipelines, entity resolution, data quality and governance, a governed metric layer, and guardrails that let an
LLM query data without being trusted. I like making data quality and metric definitions *visible and enforceable*.

I'm looking for **data engineering / analytics engineering / AI engineering roles in Spain, Ireland or remote within the EU**.
Spanish and Brazilian dual citizen: no visa or sponsorship needed in the EU.

## Projects

All projects run locally (Python + DuckDB), use **fully synthetic data** (a fictional bookstore, "Lumen Books"),
have tests, CI, a **specification and a design document** (decisions, rejected alternatives, residual risks), and report
their real measured results and their honest limits.

| Project | What it shows | Measured |
|---|---|---|
| [retail-data-foundation](https://github.com/Rafapizzas/retail-data-foundation) | Medallion warehouse (bronze, silver, gold), idempotent and backfillable loads, quality gates between layers, Airflow DAG | 11 tests; re-run and reverse-order backfill give identical tables |
| [customer-identity-resolution](https://github.com/Rafapizzas/customer-identity-resolution) | Normalise, block, score, cluster and build golden customer records; human review queue | precision 1.00, recall 0.885, blocking recall 0.996 (seed 7); 24 tests |
| [text-to-sql-guardrails](https://github.com/Rafapizzas/text-to-sql-guardrails) | **AI safety for data**: parse LLM SQL into an AST, enforce a data contract (PII, limits, partition filter), retry loop, prompt-injection evals | 90 tests; 40/40 adversarial queries blocked for the expected rule |
| [data-catalog-quality](https://github.com/Rafapizzas/data-catalog-quality) | Declarative data-quality checks, lineage, PII-safe catalog, strict config, quality gate for CI | finds 10/10 injected defects with no false alarms; 73 tests |
| [bi-semantic-layer](https://github.com/Rafapizzas/bi-semantic-layer) | One metric model to DAX, Power Query, Tableau fields and a dictionary; numbers verified | 45 tests against an independent oracle (BI outputs not run in a real BI tool, said so in the README) |

## Toolbox

Python · SQL · BigQuery · Airflow · GCP · ETL/ELT · REST APIs · LLM agents and guardrails · Power BI · Tableau · JavaScript · pytest · GitHub Actions

## How I work

- Tests with **negative controls** (a check that cannot fail proves nothing).
- Every repo has a **specification** (requirements, each linked to a test) and a **design document** (decisions and
  residual risks).
- Honest limits in every README: what the project does *not* do. Documentation is checked against the code and the
  tests, claim by claim.
- Security by default: bound SQL parameters, validated identifiers, PII never in outputs.

---

## Resumen en español

**Ingeniero de datos e IA.** Construyo plataformas de datos y herramientas de datos para IA que son idempotentes,
probadas y documentadas. Busco puestos de ingeniería de datos, analytics engineering o ingeniería de IA en **España,
Irlanda o en remoto dentro de la UE** (ciudadano español y brasileño: sin visado ni patrocinio).

Mis proyectos (arriba) usan **datos totalmente sintéticos**, tienen pruebas, CI, especificación y documento de diseño,
y publican resultados reales medidos: un almacén por capas con controles de calidad, resolución de identidades de
clientes, un puente seguro de texto a SQL para LLM con evaluaciones de ataques, un catálogo con calidad de datos y
linaje, y una capa semántica que genera DAX, Power Query y Tableau desde una única definición de métricas.
