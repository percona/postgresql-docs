# PostgreSQL contrib modules and utilities

This list mirrors PostgreSQL contrib modules shipped with Percona Distribution for PostgreSQL.

| Name | Superuser required | Description |
| --------- | -------------------- | ------------- |
| [amcheck](https://www.postgresql.org/docs/{{pgversion}}/amcheck.html) | Yes | Provides functions to verify the logical consistency of the structure of indexes, such as B-trees. It's useful for detecting system catalog corruption and index corruption. |
| [auth_delay](https://www.postgresql.org/docs/{{pgversion}}/auth-delay.html) | Yes | Causes the server to pause briefly before reporting authentication failure, to make brute-force attacks on database passwords more difficult. |
| [auto_explain](https://www.postgresql.org/docs/{{pgversion}}/auto-explain.html) | Yes | Automatically logs execution plans of slow SQL statements. It helps in performance analysis by tracking down un-optimized queries in large applications that exceed a specified time threshold. |
| [basebackup_to_shell](https://www.postgresql.org/docs/{{pgversion}}/basebackup-to-shell.html) | No | Adds a custom basebackup target called `shell`. This enables an administrator to make a base backup of a running PostgreSQL server to a shell archive. |
|[basic_archive](https://www.postgresql.org/docs/{{pgversion}}/basic-archive.html) | Yes | An archive module that copies completed WAL segment files to the specified directory. Can be used as a starting point for developing own archive module. |
| [bloom](https://www.postgresql.org/docs/{{pgversion}}/bloom.html) | Yes | Provides an index access method based on Bloom filters. <br> A Bloom filter is a space-efficient data structure that is used to test whether an element is a member of a set. |
| [btree_gin](https://www.postgresql.org/docs/{{pgversion}}/btree-gin.html) | Yes | Provides GIN index operator classes with B-tree-like behavior. This allows you to use GIN indexes, which are typically used for full-text search, in situations where you might otherwise use a B-tree index, such as with integer or text data.|
| [btree_gist](https://www.postgresql.org/docs/{{pgversion}}/btree-gist.html) | Yes | Provides GiST (Generalized Search Tree) index operator classes that implement B-tree-like behavior. This allows you to use GiST indexes, which are typically used for multidimensional and non-scalar data, in situations where you might otherwise use a B-tree index, such as with integer or text data. |
|[citext](https://www.postgresql.org/docs/{{pgversion}}/citext.html) | No | Provides a case-insensitive character string type, citext. Essentially, it internally calls `lower` when comparing values. Otherwise, it behaves almost exactly like `text`. |
|[cube](https://www.postgresql.org/docs/{{pgversion}}/cube.html) | No | Implements a data type cube for representing multidimensional cubes |
|[dblink](https://www.postgresql.org/docs/{{pgversion}}/dblink.html) | Yes | Provides functions to connect to other PostgreSQL databases from within a database session. This allows for queries to be run across multiple databases as if they were on the same server. |
|[dict_int](https://www.postgresql.org/docs/{{pgversion}}/dict-int.html) | No | An example of an add-on dictionary template for full-text search. It's used to demonstrate how to create custom dictionaries in PostgreSQL. |
| [dict_xsyn](https://www.postgresql.org/docs/{{pgversion}}/dict-xsyn.html) | Yes | Example synonym full-text search dictionary. This dictionary type replaces words with groups of their synonyms, and so makes it possible to search for a word using any of its synonyms. |
| [earthdistance](https://www.postgresql.org/docs/{{pgversion}}/earthdistance.html) | Yes | This module  provides two different approaches to calculating great circle distances on the surface of the Earth. The first one depends on the `cube` module. The second one is based on the built-in `point` data type, using longitude and latitude for the coordinates. |
|[file_fdw](https://www.postgresql.org/docs/{{pgversion}}/file-fdw.html) | Yes | Provides the foreign-data wrapper `file_fdw`, which can be used to access data files in the server's file system, or to execute programs on the server and read their output. |
|[fuzzystrmatch](https://www.postgresql.org/docs/{{pgversion}}/fuzzystrmatch.html) | No | Provides several functions to determine similarities and distance between strings, such as Soundex, Levenshtein, Metaphone and Double Metaphone. |
|[hstore](https://www.postgresql.org/docs/{{pgversion}}/hstore.html) | No | Implements the `hstore` data type for storing sets of key/value pairs within a single PostgreSQL value. |
|[intagg](https://www.postgresql.org/docs/{{pgversion}}/intagg.html) | No | Integer aggregator and enumerator. |
|[intarray](https://www.postgresql.org/docs/{{pgversion}}/intarray.html) | No | Provides a number of useful functions and operators for manipulating null-free arrays of integers. |
|[isn](https://www.postgresql.org/docs/{{pgversion}}/isn.html) | No | Provides data types for the following international product numbering standards: EAN13, UPC, ISBN (books), ISMN (music), and ISSN (serials). |
|[lo](https://www.postgresql.org/docs/{{pgversion}}/lo.html) | No | Provides support for managing Large Objects (also called LOs or BLOBs). This includes a data type lo and a trigger lo_manage. |
|[ltree](https://www.postgresql.org/docs/{{pgversion}}/ltree.html) | No | Implements a data type `ltree` for representing labels of data stored in a hierarchical tree-like structure. Extensive facilities for searching through label trees are provided. |
|[pageinspect](https://www.postgresql.org/docs/{{pgversion}}/pageinspect.html) | Yes | Provides functions that allow you to inspect the contents of database pages at a low level, which is useful for debugging purposes. |
|[passwordcheck](https://www.postgresql.org/docs/{{pgversion}}/passwordcheck.html) | No | Checks users' passwords whenever they are set with CREATE ROLE or ALTER ROLE. If a password is considered too weak, it will be rejected and the command will terminate with an error. |
|[pg_buffercache](https://www.postgresql.org/docs/{{pgversion}}/pgbuffercache.html) | Yes | Provides the set of functions for examining what's happening in the shared buffer cache in real time. |
|[pgcrypto](https://www.postgresql.org/docs/{{pgversion}}/pgcrypto.html) | Yes | Provides cryptographic functions for PostgreSQL. |
|[pg_freespacemap](https://www.postgresql.org/docs/{{pgversion}}/pgfreespacemap.html) | Yes | Provides a means of examining the free space map (FSM), which PostgreSQL uses to track the locations of available space in tables and indexes. This can be useful for understanding space utilization and planning for maintenance operations. |
|[pg_logicalinspect](https://www.postgresql.org/docs/{{pgversion}}/pglogicalinspect.html) | Yes | Provides SQL functions that allow you to inspect the contents of logical decoding components, such as serialized logical snapshots. Useful for debugging or educational purposes. |
|[pg_overexplain](https://www.postgresql.org/docs/{{pgversion}}/pgoverexplain.html) | Yes | Extends `EXPLAIN` with new options that provide additional output. It is mostly intended to assist with debugging and development of the planner. Loaded with `LOAD`, not `CREATE EXTENSION`. |
|[pg_plan_advice](https://www.postgresql.org/docs/{{pgversion}}/pgplanadvice.html) | Yes | Allows key planner decisions to be described, reproduced, and altered using a special-purpose "plan advice" mini-language. Use it to stabilize plan choices or to experiment with alternative plans. Loaded with `LOAD` or `shared_preload_libraries`, not `CREATE EXTENSION`. |
|[pg_prewarm](https://www.postgresql.org/docs/{{pgversion}}/pgprewarm.html) | No | Provides a convenient way to load relation data into either the operating system buffer cache or the PostgreSQL buffer cache. This can be useful for reducing the time needed for a newly started database to reach its full performance potential by preloading frequently accessed data. |
|[pg_stash_advice](https://www.postgresql.org/docs/{{pgversion}}/pgstashadvice.html) | Yes | Allows you to stash plan advice strings in dynamic shared memory, where they are automatically applied to queries with matching query identifiers. Requires `pg_plan_advice`. |
|[pgrowlocks](https://www.postgresql.org/docs/{{pgversion}}/pgrowlocks.html) | Yes | Provides a function to show row locking information for a specified table. |
|[pg_stat_statements](https://www.postgresql.org/docs/{{pgversion}}/pgstatstatements.html) | Yes | A module for tracking planning and execution statistics of all SQL statements executed by a server. Consider using an advanced version of `pg_stat_statements` - [pg_stat_monitor :octicons-link-external-16:](https://docs.percona.com/pg-stat-monitor/index.html) |
|[pgstattuple](https://www.postgresql.org/docs/{{pgversion}}/pgstattuple.html) | Yes | Provides various functions to obtain tuple-level statistics. It offers detailed information about tables and indexes, such as the amount of free space and the number of live and dead tuples. |
|[pg_surgery](https://www.postgresql.org/docs/{{pgversion}}/pgsurgery.html) | Yes | Provides various functions to perform surgery on a damaged relation. These functions are unsafe by design and using them may corrupt (or further corrupt) your database. Use them with caution and only as a last resort |
|[pg_trgm](https://www.postgresql.org/docs/{{pgversion}}/pgtrgm.html) | No | Provides functions and operators for determining the similarity of alphanumeric text based on trigram matching. A trigram is a contiguous sequence of three characters. The extension can be used for text search and pattern matching operations. |
|[pg_visibility](https://www.postgresql.org/docs/{{pgversion}}/pgvisibility.html) | Yes | Provides a way to examine the visibility map (VM) and the page-level visibility information of a table. It also provides functions to check the integrity of a visibility map and to force it to be rebuilt. |
|[pg_walinspect](https://www.postgresql.org/docs/{{pgversion}}/pgwalinspect.html) | Yes | Provides SQL functions that allow you to inspect the contents of write-ahead log of a running PostgreSQL database cluster at a low level, which is useful for debugging, analytical, reporting or educational purposes. |
|[postgres_fdw](https://www.postgresql.org/docs/{{pgversion}}/postgres-fdw.html) | Yes | Provides a Foreign Data Wrapper (FDW) for accessing data in remote PostgreSQL servers. It allows a PostgreSQL database to interact with remote tables as if they were local. |
|[seg](https://www.postgresql.org/docs/{{pgversion}}/seg.html) | No | Implements a data type `seg` for representing line segments, or floating point intervals. `seg` can represent uncertainty in the interval endpoints, making it especially useful for representing laboratory measurements. |
|[sepgsql](https://www.postgresql.org/docs/{{pgversion}}/sepgsql.html) | No | SELinux-, label-based mandatory access control (MAC) security module. It can only be used on Linux 2.6.28 or higher with SELinux enabled. |
|[spi](https://www.postgresql.org/docs/{{pgversion}}/contrib-spi.html) | Yes | Provides several workable examples of using the Server Programming Interface (SPI) and triggers. |
|[sslinfo](https://www.postgresql.org/docs/{{pgversion}}/sslinfo.html) | Yes | Provides information about the SSL certificate that the current client provided when connecting to PostgreSQL. |
|[tablefunc](https://www.postgresql.org/docs/{{pgversion}}/tablefunc.html) | No | Includes various functions that return tables (that is, multiple rows). These functions are useful both in their own right and as examples of how to write C functions that return multiple rows. |
|[tcn](https://www.postgresql.org/docs/{{pgversion}}/tcn.html) | No | Provides a trigger function that notifies listeners of changes to any table on which it is attached. |
|[test_decoding](https://www.postgresql.org/docs/{{pgversion}}/test-decoding.html) | Yes | An SQL-based test/example module for WAL logical decoding |
|[tsm_system_rows](https://www.postgresql.org/docs/{{pgversion}}/tsm-system-rows.html) | No | Provides the table sampling method SYSTEM_ROWS, which can be used in the TABLESAMPLE clause of a SELECT command. |
|[tsm_system_time](https://www.postgresql.org/docs/{{pgversion}}/tsm-system-time.html) | No | Provides the table sampling method  SYSTEM_TIME, which can be used in the TABLESAMPLE clause of a SELECT command. |
|[unaccent](https://www.postgresql.org/docs/{{pgversion}}/unaccent.html) | No | A text search dictionary that removes accents (diacritic signs) from lexemes. It's a filtering dictionary, which means its output is always passed to the next dictionary (if any). This allows accent-insensitive processing for full text search. |
|[uuid-ossp](https://www.postgresql.org/docs/{{pgversion}}/uuid-ossp.html) | Yes | Provides functions to generate universally unique identifiers (UUIDs) using one of several standard algorithms |
|[xml2](https://www.postgresql.org/docs/{{pgversion}}/xml2.html) | Yes | Provides XPath querying and XSLT functionality. Deprecated upstream: consider the core XML functions instead. |

## Procedural languages

The following procedural languages and their transform extensions are shipped as separate packages:

| Package | Extensions |
| ------- | ---------- |
| PL/Perl | `plperl`, `plperlu`, `bool_plperl`, `bool_plperlu`, `hstore_plperl`, `hstore_plperlu`, `jsonb_plperl`, `jsonb_plperlu` |
| PL/Python | `plpython3u`, `hstore_plpython3u`, `jsonb_plpython3u`, `ltree_plpython3u` |
| PL/Tcl | `pltcl`, `pltclu` |

See [Procedural Languages](https://www.postgresql.org/docs/{{pgversion}}/xplang.html) in the PostgreSQL documentation for details.
