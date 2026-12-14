# Roadmap

Planned and under-consideration work. This is directional, not a commitment to dates
or scope. Feedback and requests are welcome via GitHub Issues and Discussions.

The dataset is updated monthly on a best-effort basis, sometimes more often. Every
item below follows the same rule as the rest of the dataset: lifecycle dates come
from the AWS Health Version Catalog API or, where the API does not cover a version,
from official AWS documentation cited in `provenance.sourceUrl`.

## Shipped in v2.0

- Rebuilt on the AWS Health Version Catalog API (see `MIGRATING.md`).
- A documentation-sourced overlay for versions the API does not return: 13 deprecated
  AWS Lambda runtimes, Amazon Aurora PostgreSQL 18, Aurora MySQL 8.4 (undated until
  AWS publishes exact dates), and Amazon MQ (ActiveMQ and RabbitMQ, 9 versions).
  Overlay entries are marked `DOCS_CRAWLED` / `NEEDS_REVIEW` and are replaced by the
  API entry once the API returns that version.
- The cost join with the companion pricing dataset, through its `match` block.
- **Stricter schema** - enums for `serviceCode` and every `behavior` outcome, and an
  official AWS `sourceUrl` required on documentation-sourced entries. Lifecycle
  event types and impact risks come from the API and stay open; the build warns
  when AWS adds a new value.
- **Build safeguards** - the build fails if two entries share a join key, and warns
  when a documentation-sourced entry has not been re-checked for more than 35 days.
- **`generatedAt` and `lastUpdated`** - when the dataset was last checked, and when
  the data last changed.

## Shipped in v2.1

- **Flat exports** - `data/exports/events.csv` and `events.ndjson`, one row per
  lifecycle event, for Amazon Athena, Amazon QuickSight, or a spreadsheet.
- **Release change log** - `data/changes.json`, generated with each build: added and
  removed versions, status changes, moved dates, and added events.
- **Retired versions** - a version the API stops returning stays in the dataset with
  `provenance.source` set to `DERIVED`, its last API sighting in `lastVerified`, and
  its status recomputed from the dates. If the API returns the version again, the API
  entry wins.
- **Lifecycle events from the documentation** - an event the API does not list can be
  added from AWS documentation (used for AWS Lambda `nodejs26.x` and `python3.15`).
- **Amazon EMR dates aligned with the EMR documentation** - the API dates for EMR
  releases differ from the Amazon EMR standard support page, which changed on
  14 August 2026 (free Extended Support for releases 5.36, 6.6 to 6.15 and 7.0 to
  7.10). The build replaces the affected API dates with the documented ones, marks
  each in its `correction` object, and drops a correction once the API returns the
  documented date. The API lists 5.x and 6.x as ranges; until they are split, those
  two ranges take the earliest documented date.

## Shipped in v2.2

- **Amazon RDS for SQL Server 2012, 2014 and 2016** through the documentation overlay
  (`engine` `sqlserver`, `versionNumber` the RDS major version: `11.00`, `12.00`,
  `13.00`). The RDS API returns no lifecycle dates for SQL Server, so the dates come
  from the RDS User Guide deprecation schedule.
- **Retired Lambda runtimes** `dotnetcore3.1`, `nodejs12.x` and `python3.6`, so a
  status-based check finds them as `DEPRECATED` instead of "not found".
- **Amazon EMR `emr-spark-8.0`, `8.1` (LTS) and `8.2`**, which the API does not return
  yet.
- **Every documentation-sourced entry and correction re-checked** against the cited AWS
  page on the release date, and the entries the API now returns (RDS for MySQL 9.7,
  Aurora PostgreSQL 18, Aurora MySQL 8.4, Lambda `nodejs26.x` and `python3.15`)
  switched to API data.

## Planned

- **More coverage through the documentation overlay** - Amazon RDS for Oracle and Db2,
  and SQL Server 2017 and later once RDS publishes dates for them (every major or
  minor version the RDS documentation gives a deprecation date for; none of them has
  RDS Extended Support). Only dates the AWS documentation states are added.
- **Freshness automation** - a scheduled monthly rebuild with tests, validation, and
  the pricing join check. A person reviews each rebuild before it is published.
- **Upcoming-milestones view** - a generated file of lifecycle events in the next
  180 days. For automation, computing from `lifecycleEvents` stays the recommended
  path, because a generated view is only as fresh as the last build.
- **Operational metadata** - per service, engine, and upgrade type (minor or major):
  upgrade complexity, upgrade path and successor version, upgrade methods, expected
  upgrade time, expected downtime, what you control if you upgrade early versus what
  AWS does at the date (and with how much notice), rollback options, and what one
  upgrade touches. This lets you rank your fleet by how hard each upgrade is, not
  only by date. Each row cites AWS documentation; where the docs give no figure, the
  field is left out.

## Under consideration

- **Amazon ElastiCache for Memcached**, if the ElastiCache documentation publishes
  end dates per version.
- **What happens when a forced upgrade fails** - a per-event fallback outcome, where
  the AWS documentation describes one.
- **Security metadata** - per lifecycle milestone: whether security patches and
  technical support continue, which fixes continue (for example all, critical and
  high CVEs only, OS only, or none), a severity derived from that by a fixed rule,
  and compliance references (for example PCI DSS, HIPAA, SOC 2, FedRAMP) only where
  the framework's own text is cited. Exposure (internet-facing, data
  classification) stays in your inventory; join it on `serviceCode`, `engine`, and
  `versionNumber`.
- **Successor version** - the version a resource moves to next, only where AWS
  names it.
- **Amazon Bedrock model identity** - the model ID split into provider, model
  family, variant, and version, so retiring models can be filtered by family.
- A helper for the Amazon Bedrock model-capability (modality) join against
  `ListFoundationModels`.

## Companion dataset

- Cost is answered by the companion
  [aws-service-extended-support-pricing](https://github.com/awslabs/aws-service-extended-support-pricing)
  dataset: each of its entries has a `match` block naming the `serviceCode`, `engine`,
  and optionally `versionNumbers` and `capacityMode` it prices.
