> For the complete documentation index, see [llms.txt](https://docs.percona.com/postgresql/19/llms.txt).

# Release lifecycle

Percona Distribution for PostgreSQL follows the [PostgreSQL community versioning policy](https://www.postgresql.org/support/versioning/) . Each major version reaches end of life (EOL) on the same date as the matching upstream PostgreSQL major version.

## How the lifecycle works

- A new major version is released about once a year.
- Each major version gets minor releases with bug and security fixes at least once every three months.
- Each major version is supported for five years after its first release. After that, it gets one final minor release and reaches end of life.

A minor upgrade doesn’t need a dump and restore. See [Minor upgrade](https://docs.percona.com/postgresql/19/minor-upgrade.md). To move to a newer major version, see [Major upgrade](https://docs.percona.com/postgresql/19/major-upgrade.md).

## Lifecycle states

| State                 | What Percona provides                                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Active**            | New builds and complete support                                                                                                |
| **Extended Support**  | New builds for critical bug fixes and security issues only                                                                     |
| **End of life (EOL)** | No new builds, bug fixes or packages. Support is limited to diagnostic and advisory help, and the recommendation is to upgrade |

## Major versions

| Version                                                 | First release | Final release | Status    |
| ------------------------------------------------------- | ------------- | ------------- | --------- |
| [19](https://docs.percona.com/postgresql/19/index.html) | 2026-11-19    | 2031-11-19    | Supported |
| [18](https://docs.percona.com/postgresql/18/index.html) | 2025-09-25    | 2030-11-14    | Supported |
| [17](https://docs.percona.com/postgresql/17/index.html) | 2024-09-26    | 2029-11-08    | Supported |
| [16](https://docs.percona.com/postgresql/16/index.html) | 2023-09-14    | 2028-11-09    | Supported |
| [15](https://docs.percona.com/postgresql/15/index.html) | 2022-10-13    | 2027-11-11    | Supported |
| [14](https://docs.percona.com/postgresql/14/index.html) | 2021-09-30    | 2026-11-12    | EOL       |

The dates are the upstream PostgreSQL release dates. Final release dates for supported versions are planned dates and can change.

Note

Always run the latest minor release of your major version. It contains the most recent bug and security fixes.

## Supported platforms

For the operating systems supported by each major version, see [Percona Software for PostgreSQL release lifecycle](https://www.percona.com/release-lifecycle-of-percona-software-for-postgresql/) .
