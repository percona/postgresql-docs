> For the complete documentation index, see [llms.txt](https://docs.percona.com/postgresql/14/llms.txt).

# Uninstalling Percona Distribution for PostgreSQL

To uninstall Percona Distribution for PostgreSQL, remove all the installed packages and data / configuration files.

**NOTE**: Should you need the data files later, back up your data before uninstalling Percona Distribution for PostgreSQL.

**On Debian and Ubuntu using apt**

To uninstall Percona Distribution for PostgreSQL on platforms that use **apt** package manager such as Debian or Ubuntu, complete the following steps.

Run all commands as root or via **sudo**.

1. Stop the Percona Distribution for PostgreSQL service.

   ```bash
   $ sudo systemctl stop postgresql.service
   ```

1. Remove the **percona-postgresql** packages.

   ```bash
   $ sudo apt remove percona-postgresql-14* percona-patroni percona-pgbackrest  percona-pgbadger percona-pgbouncer
   ```

1. Remove configuration and data files.

   ```bash
   $ rm -rf /etc/postgresql/14/main
   ```

**On Red Hat Enterprise Linux and derivatives using yum**

To uninstall Percona Distribution for PostgreSQL on platforms that use **yum** package manager such as Red Hat Enterprise Linux or CentOS, complete the following steps.

Run all commands as root or via **sudo**.

1. Stop the Percona Distribution for PostgreSQL service.

   ```bash
   $ sudo systemctl stop postgresql-14
   ```

1. Remove the **percona-postgresql** packages

   ```bash
   $ sudo yum remove percona-postgresql14* percona-pgbadger
   ```

1. Remove configuration and data files

   ```bash
   $ rm -rf /var/lib/pgsql/14/data
   ```

## Uninstall from tarballs

If you [installed Percona Distribution for PostgreSQL from binary tarballs](https://docs.percona.com/postgresql/14/tarball.md), stop the PostgreSQL server and remove the folder with the binary tarballs.

1. Stop the `postgres` server:

   ```bash
   $ /path/to/tarballs/percona-postgresql14/bin/pg_ctl -D path/to/datadir -l logfile stop
   ```

   Sample output

   ```text
   waiting for server to shut down.... done
   server stopped
   ```

1. Remove the directory with extracted tarballs

   ```bash
   $ sudo rm -rf /path/to/tarballs/
   ```
