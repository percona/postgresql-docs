> For the complete documentation index, see [llms.txt](https://docs.percona.com/postgresql/19/llms.txt).

# Supported platforms

Percona Distribution for PostgreSQL 19 is available for the following 64-bit Linux operating systems. Percona supports an operating system until its vendor’s end-of-life (EOL) date.

## Operating systems

| Operating system                                           | Versions                 | OS end of life | Install with                                           |
| ---------------------------------------------------------- | ------------------------ | -------------- | ------------------------------------------------------ |
| Red Hat Enterprise Linux (RHEL), Oracle Linux, Rocky Linux | 8                        | 2029-05-31     | [`yum`](https://docs.percona.com/postgresql/19/yum.md) |
|                                                            | 9                        | 2032-05-31     | [`yum`](https://docs.percona.com/postgresql/19/yum.md) |
|                                                            | 10                       | 2035-05-31     | [`yum`](https://docs.percona.com/postgresql/19/yum.md) |
| Ubuntu LTS                                                 | 22.04 (Jammy Jellyfish)  | 2027-04-30     | [`apt`](https://docs.percona.com/postgresql/19/apt.md) |
|                                                            | 24.04 (Noble Numbat)     | 2029-04-30     | [`apt`](https://docs.percona.com/postgresql/19/apt.md) |
|                                                            | 26.04 (Resolute Raccoon) | 2031-04-30     | [`apt`](https://docs.percona.com/postgresql/19/apt.md) |
| Debian                                                     | 12 (bookworm)            | 2028-06-30     | [`apt`](https://docs.percona.com/postgresql/19/apt.md) |
|                                                            | 13 (trixie)              | 2030-06-30     | [`apt`](https://docs.percona.com/postgresql/19/apt.md) |

## Architectures

| Installation method                                                      | x86_64 | ARM64 |
| ------------------------------------------------------------------------ | ------ | ----- |
| DEB and RPM packages                                                     |        |       |
| [Tarballs](https://docs.percona.com/postgresql/19/tarball.md)            |        |       |
| [Docker images](https://docs.percona.com/postgresql/19/docker/docker.md) |        |       |

Tarballs are built for OpenSSL 1.1, 3.x and 3.5. Pick the one that matches the OpenSSL version on your system. See [Install from tarballs](https://docs.percona.com/postgresql/19/tarball.md).

## Other versions

For the supported platforms of other major versions, see the documentation for that version or the [Percona Software for PostgreSQL release lifecycle](https://www.percona.com/services/policies/percona-software-support-lifecycle#pgsql) . For release and end-of-life dates, see [Release lifecycle](https://docs.percona.com/postgresql/19/release-lifecycle.md).
