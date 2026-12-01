<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">TSA Checkpoint Passenger Volumes by Day, Airport and Hour in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-tsa/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-tsa/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-tsa/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-tsa?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/tsa/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-tsa</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

How many people the Transportation Security Administration screens, as SQL: the nationwide
count for every day since 2019, and passengers per **hour** at each **checkpoint** of about 420
US airports, parsed from the weekly throughput reports TSA posts in its FOIA reading room.
No API key.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/tsa/">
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

ATTACH 'tsa' AS tsa (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-tsa@v0.2.0 vgi-tsa-worker'
);

-- The ten airports that screened the most passengers in the week of 1
-- November 2026
SELECT airport, sum(throughput) AS passengers
FROM tsa.main.checkpoint_throughput(DATE '2026-11-01', DATE '2026-11-07')
GROUP BY airport
ORDER BY passengers DESC
LIMIT 10;

-- JFK's passengers by hour of day over one week
SELECT hour, sum(throughput) AS passengers
FROM tsa.main.checkpoint_throughput(
  DATE '2026-11-01',
  DATE '2026-11-07',
  airport := 'JFK'
)
GROUP BY hour
ORDER BY hour;

-- Confirm a weekly report parsed cleanly: 0 rejects means every row passed
-- validation
SELECT count(*) AS rejects, count(DISTINCT reason) AS reasons,
  min(page) AS first_page
FROM tsa.main.checkpoint_throughput_rejects(
  DATE '2026-11-01',
  DATE '2026-11-07'
);
```

## Documentation

- **[Orchard: TSA Checkpoint Passenger Volumes by Day, Airport and Hour](https://query.farm/products/orchard/connectors/tsa/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/tsa/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make check                 # ruff, mypy, pydoclint, pytest, SQL tests over stdio/launch/http, vgi-lint
make test-unit
make test-sql TRANSPORT=stdio
make live-check            # opt-in: real tsa.gov (not part of check)
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
