> For the complete documentation index, see [llms.txt](https://docs.percona.com/postgresql/16/llms.txt).

# Percona Distribution for PostgreSQL 16.16 Update (2026-12-18)

[Installation](https://docs.percona.com/postgresql/16/installing.md)

Percona Distribution for PostgreSQL is a solution that includes PostgreSQL server and the collection of tools from PostgreSQL community. These tools are tested to work together and serve to assist you in deploying and managing PostgreSQL.

The aim of Percona Distribution for PostgreSQL is to address the operational issues like High-Availability, Disaster Recovery, Security, Observability, Spatial data handling, Performance and Scalability, and others that enterprises are facing.

This update of Percona Distribution for PostgreSQL 16.16 delivers security fixes in PgBouncer and in the Docker images. PostgreSQL remains at version 16.16: no server changes are included, so you only need to update the packages or pull the new images.

## Release Highlights

### PgBouncer 1.26.2

PgBouncer is updated from 1.26.1 to 1.26.2. This version fixes the following vulnerabilities:

- CVE-2026-145678
- CVE-2026-145679
- CVE-2026-145680
- CVE-2026-145681
- CVE-2026-145682
- CVE-2026-145683
- CVE-2026-145684
- CVE-2026-145685
- CVE-2026-145686
- CVE-2026-145687

We recommend that you update PgBouncer as soon as possible. See the [PgBouncer 1.26.2 release notes](https://github.com/pgbouncer/pgbouncer/releases/tag/pgbouncer_1_26_2) for details.

### Docker image updates

All Docker images have been rebuilt to address high-severity CVEs for which fixes were available:

| Image                                                                                                | Updated libraries                                                 |
| ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `percona/percona-distribution-postgresql` and `percona/percona-distribution-postgresql-with-postgis` | glibc, OpenSSL, expat, dbus, libzstd, Python, Go standard library |
| `percona/percona-distribution-postgresql-upgrade`                                                    | glibc, OpenSSL, expat, dbus, libzstd, Python                      |
| `percona/percona-pgbouncer`                                                                          | PgBouncer 1.26.2, expat, dbus                                     |
| `percona/percona-pgbackrest`                                                                         | expat, dbus                                                       |

The images also include curl 8.24.0.

Pull the images again to get the fixes. See [Run Percona Distribution for PostgreSQL in a Docker container](https://docs.percona.com/postgresql/16/docker.md).

### Tarball updates

The binary tarballs for x86_64 and ARM64 architectures have been rebuilt and now include PgBouncer 1.26.2. See [Install Percona Distribution for PostgreSQL from binary tarballs](https://docs.percona.com/postgresql/16/tarball.md) for the download links.

### Rebuilt components

etcd and the Percona telemetry agent have been rebuilt with Go 1.26.12, which includes security fixes in the Go standard library.

## Component updates

The following components have been updated since the initial [16.16 release](https://docs.percona.com/postgresql/16/release-notes/release-notes-v16.16.md):

| Component                                                                   | Version |
| --------------------------------------------------------------------------- | ------- |
| [PgAudit](https://www.pgaudit.org/)                                         | 16.2    |
| [pgBackRest](https://pgbackrest.org/)                                       | 2.60.1  |
| [PgBouncer](https://www.pgbouncer.org/)                                     | 1.26.2  |
| [PostgreSQL Commons](https://salsa.debian.org/postgresql/postgresql-common) | 297     |

All other components remain at the versions listed in the [16.16 release notes](https://docs.percona.com/postgresql/16/release-notes/release-notes-v16.16.md#supplied-third-party-extensions).
