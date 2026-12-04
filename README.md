# Latin America Digital Infrastructure

![Research project header](assets/research-card.svg)

[![Data Package Integrity](https://github.com/selguetagodoy/latin-america-digital-infrastructure/actions/workflows/data-package.yml/badge.svg)](https://github.com/selguetagodoy/latin-america-digital-infrastructure/actions/workflows/data-package.yml)

**Latest release:** [v0.2.0](https://github.com/selguetagodoy/latin-america-digital-infrastructure/releases/tag/v0.2.0) · [Concept DOI: 10.5281/zenodo.22921174](https://doi.org/10.5281/zenodo.22921174) · [Version DOI: 10.5281/zenodo.22921175](https://doi.org/10.5281/zenodo.22921175)

**Citable release date:** 2026-09-23

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22921174.svg)](https://doi.org/10.5281/zenodo.22921174)
[![Source URL Liveness](https://github.com/selguetagodoy/latin-america-digital-infrastructure/actions/workflows/source-urls.yml/badge.svg)](https://github.com/selguetagodoy/latin-america-digital-infrastructure/actions/workflows/source-urls.yml) [![Data checks](https://github.com/selguetagodoy/latin-america-digital-infrastructure/actions/workflows/data-check.yml/badge.svg)](https://github.com/selguetagodoy/latin-america-digital-infrastructure/actions/workflows/data-check.yml)

**Public dataset landing page:** https://selguetagodoy.github.io/dataset-latin-america-digital-infrastructure.html  
**Author profile:** https://selguetagodoy.github.io/
**Thematic analysis:** [Data centers e infraestructura digital en Chile](https://selguetagodoy.github.io/infraestructura-digital.html)

Public, source-backed observatory for comparing digital infrastructure across Latin America.

The current release covers eight benchmark markets — Argentina, Brazil, Chile, Colombia, Costa Rica, Mexico, Panama and Peru — and combines country indicators with separate datasets for cloud, Internet exchange, submarine connectivity and operator market presence.

## Regional snapshot

- 8 benchmark markets
- 27 comparable variables
- 16 active full cloud regions
- 92 active IXPs
- 1,045 MW of comparable operational data-center inventory across four harmonized markets

## Visual analysis

![Operational data center inventory](assets/market_scale.svg)

![Cloud regions and IXPs](assets/cloud_ixp_landscape.svg)

![Renewable generation and carbon intensity](assets/energy_profile.svg)

## Current release — v0.2

Start with:

- `PROJECT_OVERVIEW.md` — project scope and benchmark markets
- `data/regional_benchmark_2026.csv` — 27 comparable variables across eight countries
- `data/cloud_regions.csv` — AWS, Google Cloud, Microsoft Azure and Oracle Cloud Infrastructure
- `data/ixps.csv` — initial Internet exchange inventory
- `data/submarine_cables.csv` — selected regional submarine systems
- `data/operator_country_presence.csv` — public operator presence by country and market
- `docs/key_findings.md` — principal analytical findings
- `docs/country_profiles.md` — eight concise country profiles
- `docs/data_dictionary.md` — field definitions
- `docs/methodology.md` — evidence and comparability rules
- `site/` — static observatory website prepared for publication
- `CHANGELOG.md` — release history

## Public affairs data

### [Chile State Institutional Map](https://github.com/selguetagodoy/chile-state-institutional-map-)

Independent companion repository with a machine-readable institutional map of the Chilean State for **public affairs, public policy, regulatory analysis and stakeholder mapping**. The current release contains 849 institutional records with explicit source and coverage controls.

## Reproducibility

Run:

```bash
python scripts/benchmark_summary.py
python scripts/coverage_summary.py
```

GitHub Actions runs the same checks on pushes and pull requests.

## Research principles

The repository keeps infrastructure categories separate, uses harmonized comparisons only when definitions are sufficiently comparable, preserves missing values instead of estimating them, and distinguishes operational from announced infrastructure.

The public release is intentionally analytical rather than a directory of individual facilities.

## Provenance and QA

The canonical evidence hierarchy is documented in [SOURCE_OF_TRUTH.md](SOURCE_OF_TRUTH.md). The new [sources.csv](sources.csv) maps the explicit `source_ref` families used by the cloud-region, IXP, submarine-cable and operator-presence layers to public source URLs. Those URLs are checked automatically every week.

**Current lineage status:** `data/metric_source_ledger.csv` now maps every column in `data/regional_benchmark_2026.csv` to an external source family, project metadata, or a reproducible derived transformation. This is complete **metric-level provenance**. The harmonized CSV still does not embed a separate source URL in every individual cell; detailed infrastructure tables retain row-level `source_ref` values where available.

## Author

**[Sebastián Elgueta Godoy](https://selguetagodoy.github.io/)** — sociologist and public affairs professional working on public policy, telecommunications, data centers, digital infrastructure, connectivity and comparative analysis in Latin America.

Profiles: [GitHub](https://github.com/selguetagodoy) · [LinkedIn](https://cl.linkedin.com/in/sebastian-elgueta-godoy) · [Substack](https://substack.com/@sebastianelguetagodoy) · [Coordenadas Públicas](https://www.coordenadaspublicas.cl/nosotros/)

## License

MIT for repository code. Third-party source data remain subject to the terms of their original publishers.


## Citation and metadata

- [CITATION.md](CITATION.md) — copy-ready human citation guide
- [CITATION.cff](CITATION.cff) — GitHub/academic citation metadata
- [CITATION.bib](CITATION.bib) — BibTeX citation
- [codemeta.json](codemeta.json) — machine-readable research metadata
- [ro-crate-metadata.json](ro-crate-metadata.json) — RO-Crate 1.2 research object metadata
- [datapackage.json](datapackage.json) — machine-readable public data resources
- [PUBLIC_RESOURCES.md](PUBLIC_RESOURCES.md) — human-readable index of declared public resources
- [NOTICE.md](NOTICE.md) — authorship and third-party reuse boundaries
- [CHANGELOG.md](CHANGELOG.md) — version history and documented changes
- [CONTRIBUTING.md](CONTRIBUTING.md) — evidence requirements for corrections and updates
- [RELEASE_POLICY.md](RELEASE_POLICY.md) — versioning and Zenodo archival policy

## Related research

- [Chile Digital Inclusion](https://selguetagodoy.github.io/dataset-chile-digital-inclusion.html) — territorial connectivity and digital inclusion in Chile.
- [Chile State Institutional Map](https://selguetagodoy.github.io/dataset-chile-state-institutional-map.html) — institutional structure for regulatory and public-affairs analysis.
- [Stakeholder Routes Chile](https://selguetagodoy.github.io/dataset-stakeholder-routes-chile.html) — decision routes for regulation and infrastructure projects.

## Chile: September 2026 administrative context

[Supplementary national indicators](data/chile_subtel_context_2026q3.csv) (22 indicators, SUBTEL). These are country-specific and not substituted into the eight-market comparable benchmark. Source: https://www.subtel.gob.cl/estudios-y-estadisticas/internet/. [Upstream data and provenance](https://github.com/selguetagodoy/Chile-Digital-Inclusion/blob/main/data/subtel_sector_2026/sector_snapshot_2026q3.csv).


## Actualización complementaria Q3 2026 · 3 de diciembre de 2026

Ookla julio–septiembre de 2026: descarga fija 422,733 Mbps (637.455 tests), móvil 90,920 Mbps (137.207 tests); variación Q2–Q3 +0,396% y −4,625%. Promedios de tiles ponderados por tests, no medianas del índice global ni cobertura de hogares.

- [Nueve bases Q3: agregados, rankings, comparaciones y serie longitudinal](https://github.com/selguetagodoy/Ookla/tree/main/data/q3-2026)
- [Tiles canónicos y datos territoriales](https://github.com/selguetagodoy/Chile-Digital-Inclusion/tree/main/data/ookla)
- [Series SUBTEL septiembre 2026](https://github.com/selguetagodoy/Chile-Digital-Inclusion/tree/main/data/subtel_sector_series)

Fuente: [Speedtest® by Ookla® Global Fixed and Mobile Network Performance Maps](https://github.com/teamookla/ookla-open-data), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/); análisis de Sebastián Elgueta Godoy. Datos complementarios; no modifican el universo ni el snapshot citable del estudio original.
