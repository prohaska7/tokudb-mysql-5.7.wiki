## Version
* MySQL 5.7.7
* TokuDB master (pre 7.5.8)

## MTR tokudb debug build
* funcs.innodb.out:Completed: All 309 tests were successful.
* funcs.tokudb.out:Completed: Failed 2/309 tests, 99.35% were successful.
* iuds.innodb.out:Completed: All 12 tests were successful.
* iuds.out:Completed: Failed 1/12 tests, 91.67% were successful.
* parts.out:Completed: Failed 32/44 tests, 27.27% were successful.
* rpl.out:Completed: Failed 25/59 tests, 57.63% were successful.
* tokudb.add_index.out:Completed: Failed 14/29 tests, 51.72% were successful.
* tokudb.alter_table.out:Completed: Failed 20/66 tests, 69.70% were successful.
* tokudb.bugs.out:Completed: Failed 43/108 tests, 60.19% were successful.
* tokudb.out:Completed: Failed 93/233 tests, 60.09% were successful.

Test failure causes
* No clustering key patch
* No row format patch
* Explain output difference from 5.6
* XA not compiled in
