# Percona Distribution for PostgreSQL 14.25 Update ({{date.14_25_1}})

[Installation](../installing.md){.md-button}

--8<-- "release-notes-intro.md"

This update of Percona Distribution for PostgreSQL 14.25 delivers security fixes in PgBouncer and in the Docker images. PostgreSQL remains at version 14.25: no server changes are included, so you only need to update the packages or pull the new images.

## Release Highlights

### PgBouncer 1.26.2

PgBouncer is updated from 1.26.1 to 1.26.2. This version fixes the following vulnerabilities:

* CVE-2026-145678
* CVE-2026-145679
* CVE-2026-145680
* CVE-2026-145681
* CVE-2026-145682
* CVE-2026-145683
* CVE-2026-145684
* CVE-2026-145685
* CVE-2026-145686
* CVE-2026-145687

We recommend that you update PgBouncer as soon as possible. See the [PgBouncer 1.26.2 release notes :octicons-link-external-16:](https://github.com/pgbouncer/pgbouncer/releases/tag/pgbouncer_1_26_2) for details.

### Docker image updates

All Docker images have been rebuilt to address high-severity CVEs for which fixes were available:

| Image | Updated libraries |
| --- | --- |
| `percona/percona-distribution-postgresql` and `percona/percona-distribution-postgresql-with-postgis` | glibc, OpenSSL, expat, dbus, libzstd, Python, Go standard library |
| `percona/percona-distribution-postgresql-upgrade` | glibc, OpenSSL, expat, dbus, libzstd, Python |
| `percona/percona-pgbouncer` | PgBouncer 1.26.2, expat, dbus |
| `percona/percona-pgbackrest` | expat, dbus |

The images also include curl 8.24.0.

Pull the images again to get the fixes. See [Run Percona Distribution for PostgreSQL in a Docker container](../docker.md).

### Tarball updates

The binary tarballs for x86_64 and ARM64 architectures have been rebuilt and now include PgBouncer 1.26.2. See [Install Percona Distribution for PostgreSQL from binary tarballs](../tarball.md) for the download links.

### Rebuilt components

etcd and the Percona telemetry agent have been rebuilt with Go 1.26.12, which includes security fixes in the Go standard library.

## Component updates

The following components have been updated since the initial [14.25 release](release-notes-v14.25.md):

| Component | Version |
| --- | --- |
| [PgAudit :octicons-link-external-16:](https://www.pgaudit.org/) | 1.6.4 |
| [pgBackRest :octicons-link-external-16:](https://pgbackrest.org/) | 2.60.1 |
| [PgBouncer :octicons-link-external-16:](https://www.pgbouncer.org/) | 1.26.2 |
| [PostgreSQL Commons :octicons-link-external-16:](https://salsa.debian.org/postgresql/postgresql-common) | 297 |

All other components remain at the versions listed in the [14.25 release notes](release-notes-v14.25.md#supplied-third-party-extensions).
