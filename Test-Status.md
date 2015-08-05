## Version
* mysql-server mysql-5.7.8
* tokudb-engine my578p
* tokudb-percona-server-5.6 master
* tokudb-mysql-5.7 master
* ft-index master

## MTR tokudb debug build
* funcs.out:Completed: Failed 2/309 tests, 99.35% were successful.
* iuds.out:Completed: Failed 1/12 tests, 91.67% were successful.
* parts.out:Completed: Failed 32/44 tests, 27.27% were successful.
* rpl.out:Completed: Failed 28/59 tests, 52.54% were successful.
* tokudb.add_index.out:Completed: Failed 14/29 tests, 51.72% were successful.
* tokudb.alter_table.out:Completed: Failed 20/66 tests, 69.70% were successful.
* tokudb.bugs.out:Completed: Failed 40/108 tests, 62.96% were successful.
* tokudb.out:Completed: Failed 93/234 tests, 60.26% were successful.

***
## Version
* MySQL 5.7.7
* TokuDB master (pre 7.5.8)

## MTR tokudb debug build
* funcs.out:Completed: Failed 2/309 tests, 99.35% were successful.
* iuds.out:Completed: Failed 1/12 tests, 91.67% were successful.
* parts.out:Completed: Failed 32/44 tests, 27.27% were successful.
* rpl.out:Completed: Failed 27/59 tests, 54.24% were successful.
* tokudb.add_index.out:Completed: Failed 14/29 tests, 51.72% were successful.
* tokudb.alter_table.out:Completed: Failed 20/66 tests, 69.70% were successful.
* tokudb.bugs.out:Completed: Failed 40/108 tests, 62.96% were successful.
* tokudb.out:Completed: Failed 93/233 tests, 60.09% were successful.

Test failure causes
* No clustering key patch
* No row format patch
* Explain output difference from 5.6
* XA crash in MYSQL_BINLOG::prepare assert thd->slave_thread ? opt_log_slave_updates : thd->variables.sql_log_bin