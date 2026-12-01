<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-fred</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-fred/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-fred/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-fred/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-fred?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/fred/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-fred</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A Python VGI worker exposing **FRED and ALFRED economic data as typed SQL tables**.
Query current observations, historical snapshots, revision intervals, first
releases, vintage dates, and discovery metadata from DuckDB or Haybarn.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/fred/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'fred' AS fred (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-fred@v0.2.0 vgi-fred-worker'
);

-- Show the columns sources() returns without an API key: binding the
-- function with LIMIT 0 resolves its schema and makes no FRED API request
SELECT * FROM fred.main.sources() LIMIT 0;

-- FRED Observations
SELECT date, value
FROM fred.main.observations('UNRATE', observation_start := '2020-01-01')
ORDER BY date;

-- ALFRED Historical Snapshot
SELECT date, value
FROM fred.main.alfred_observations(
  'GDP',
  '2020-07-30',
  observation_start := '2020-01-01'
)
ORDER BY date;
```

## Documentation

- **[Orchard: vgi-fred](https://query.farm/products/orchard/connectors/fred/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/fred/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
