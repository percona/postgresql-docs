> For the complete documentation index, see [llms.txt](https://docs.percona.com/postgresql/16/llms.txt).

# Install Percona Distribution for PostgreSQL on Debian and Ubuntu

This document describes how to install Percona Server for PostgreSQL from Percona repositories on DEB-based distributions such as Debian and Ubuntu. [Read more about Percona repositories](https://docs.percona.com/postgresql/16/repo-overview.md).

## Preconditions

1. Debian and other systems that use the `apt` package manager include the upstream PostgreSQL server package `postgresql-16` by default. The components of Percona Distribution for PostgreSQL 16 can only be installed together with the PostgreSQL server shipped by Percona (`percona-postgresql-16`). If you wish to use Percona Distribution for PostgreSQL, uninstall the `postgresql-16` package provided by your distribution and then install the chosen components from Percona Distribution for PostgreSQL.
1. Install `curl` for [Telemetry](https://docs.percona.com/postgresql/16/telemetry.md). We use it to better understand the use of our products and improve them.

The commands below use `wget`, `gnupg2`, `curl`, and `lsb-release`. Minimal and container images often don’t include them. Install them first:

```bash
$ sudo apt update
$ sudo apt install -y wget gnupg2 curl lsb-release
```

## Procedure

Run all the commands in the following sections as root or using the `sudo` command:

### Configure Percona repository

1. Install the `percona-release` repository management tool to subscribe to Percona repositories:

   - Fetch `percona-release` packages from Percona web:

     ```bash
     $ wget https://repo.percona.com/apt/percona-release_latest.$(lsb_release -sc)_all.deb
     ```

   - Install the downloaded package with `dpkg`:

     ```bash
     $ sudo dpkg -i percona-release_latest.$(lsb_release -sc)_all.deb
     ```

   - Refresh the local cache:

     ```bash
     $ sudo apt update
     ```

1. Enable the repository

Percona provides [two repositories](https://docs.percona.com/postgresql/16/repo-overview.md) for Percona Distribution for PostgreSQL. We recommend enabling the Major release repository to timely receive the latest updates.

```bash
$ sudo percona-release setup ppg-16
```

### Install packages

**Install using meta-package (deprecated)**

The [meta package](https://docs.percona.com/postgresql/16/repo-overview.md#percona-ppg-server) enables you to install several components of the distribution in one go.

```bash
$ sudo apt install percona-ppg-server-16
```

**Install packages individually**

Run the following commands:

1. Install the PostgreSQL server package:

   ```bash
   $ sudo apt install percona-postgresql-16
   ```

1. Install the components:

   Install `pg_repack`:

   ```bash
   $ sudo apt install percona-postgresql-16-repack
   ```

   Install `pgAudit`:

   ```bash
   $ sudo apt install percona-postgresql-16-pgaudit
   ```

   Install `pgBackRest`:

   ```bash
   $ sudo apt install percona-pgbackrest
   ```

   Install `Patroni`:

   ```bash
   $ sudo apt install percona-patroni
   ```

   [Install `pg_stat_monitor` :octicons-external-link-16:](https://docs.percona.com/pg-stat-monitor/install.html):

   Install `pgBouncer`:

   ```bash
   $ sudo apt install percona-pgbouncer
   ```

   Install `pgAudit-set_user`:

   ```bash
   $ sudo apt install percona-pgaudit16-set-user
   ```

   Install `pgBadger`:

   ```bash
   $ sudo apt install percona-pgbadger
   ```

   Install `wal2json`:

   ```bash
   $ sudo apt install percona-postgresql-16-wal2json
   ```

   Install PostgreSQL contrib extensions:

   ```bash
   $ sudo apt install percona-postgresql-contrib
   ```

   Install HAProxy

   ```bash
   $ sudo apt install percona-haproxy
   ```

   Install pgpool2

   ```bash
   $ sudo apt install percona-pgpool2
   ```

   Install `pg_gather`

   ```bash
   $ sudo apt install percona-pg-gather
   ```

   Install `pgvector`

   ```bash
   $ sudo apt install percona-postgresql-16-pgvector
   ```

   Some extensions require additional setup in order to use them with Percona Distribution for PostgreSQL. For more information, refer to [Enabling extensions](https://docs.percona.com/postgresql/16/enable-extensions.md).

### Start the service

The installation process automatically initializes and starts the default database. You can check the database status using the following command:

```bash
$ sudo systemctl status postgresql.service
```

Congratulations! Your Percona Distribution for PostgreSQL is up and running.

## Next steps

[Enable extensions](https://docs.percona.com/postgresql/16/enable-extensions.md)

[Connect to PostgreSQL](https://docs.percona.com/postgresql/16/connect.md)
