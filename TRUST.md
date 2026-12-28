# Trust in new software

A program that has been in use for thirty years has met more situations, failures and people than a new one. Most of the situations and failures can be made up for in weeks by machines. The rest needs time beside a proven tool.
This plan says how each part of the [stack](STACK.md) gets there, and what it may be used for until then.

## What thirty years consist of

| Years of use bring | Faster way | What remains |
|---|---|---|
| many different situations | generated operations, compared with a proven program, the **twin** | situations that nobody generates |
| power cuts, full disks, broken networks | simulated failures at every step, thousands in an hour | real disks and controllers that lie |
| errors found and repaired | the tests of the old program, and its list of known errors, run against ours | errors of our own kind |
| attacks | random and deliberately wrong input, review by outsiders | new ideas of attackers |
| long running times | clock and counters set close to their limits | slow growth over years |
| use by many people | no substitute | friends first, then other groups |
| trust in the makers | no substitute | open records, a second maintainer |

[SQLite](https://sqlite.org/testing.html) is trusted for its tests as much as for its age: 590 times as much test code as program, four independent test programs, every branch executed, simulated failures of memory, disk and power,
and 7.2 million queries whose answers are compared with PostgreSQL, MySQL, SQL Server and Oracle.
[FoundationDB](https://apple.github.io/foundationdb/testing.html) runs a whole cluster inside one process that can be repeated exactly, with tens of thousands of simulated runs with failures each night.

## What a number of tests proves

If \(n\) independent random tests find no error, then with 95 % confidence the share of failing cases is

$$
p \le \frac{3}{n},
$$

but only for cases drawn in the same way. A thousand repetitions of one sequence count as one. More tests of the same kind make \(p\) small, only another kind of test widens what \(p\) speaks about.

First trial, 28 December 2026, with our [encrypted store](https://github.com/lazy-fortran/fortstore): its test always used the same random numbers and passed. With 60 other sequences 45 runs failed.

| Found | Kind | Data lost |
|---|---|---|
| a removed name came back after a recovery without start records | error in the store | none |
| a nearly full disk with little in it stayed full after such a recovery | error in the store | none |
| the test filled its disk beyond the reserve that every user has to leave | error in the test | |

After the repair 96 of 96 sequences pass, so \(p\le 3\,\%\) for this kind of case. For 0.1 % it takes 3000 runs, about half an hour on one PC. Normal opening, writing and power cuts failed in none of them.

Then ten errors were planted in the store, one at a time, and four sequences run with each. The test noticed six. Unnoticed were: no flush behind the start record, an envelope that may reach 4096 bytes
beyond its region, a log whose entries are not checked for their predecessor, and empty values dropped by a cleaning. Each is a hole in the test or has to be shown to be harmless.

## Rules

1. **A twin for every part.** The same operations go to ours and to the proven program, and all results are compared. MILCA does this between [models of plasma physics](https://github.com/itpplasma/milca/blob/main/docs/verification-chain.md). A difference is an error in one of both, or a stated difference.
2. **Agreement is no proof.** Two programs may share an assumption, and code and test of one author, person or AI, may share a misunderstanding. So every part also has laws that hold without a twin: what was confirmed is there, equal input gives equal output, reading changes nothing.
3. **The test is tested.** Errors are planted in the program: a missing flush, a swapped comparison, a limit off by one. Each one that is not noticed is a hole in the test.
4. **Every error stays.** Its case becomes a permanent test, and the question follows which others of its kind exist.
5. **New random numbers every night**, the failing ones are printed so that anybody can repeat them.
6. **Tests of others are run, not copied.** Their licence stays with them, and nobody of us has bent them to our program.
7. **Numbers are published, also bad ones**: cases, kinds of failures, errors found, errors planted and noticed.

## Twins

| Part | Twin | Tests of others | Laws |
|---|---|---|---|
| store | a model in memory, later SQLite and btrfs with the same operations | sequences of [CrashMonkey and ACE](https://github.com/utsaslab/crashmonkey) | confirmed changes survive each cut, a change is complete or absent |
| files in the Linux layer | Linux on the same PC | [pjdfstest](https://github.com/pjd/pjdfstest), [xfstests](https://github.com/kdave/xfstests), tests of SQLite and git run inside | rules of POSIX |
| Linux layer | Linux | [Linux Test Project](https://github.com/linux-test-project/ltp), test suites of Bash, Git, Python | |
| compilers | gfortran, GCC, Clang | test suite of GCC, random programs of [Csmith](https://github.com/csmith-project/csmith) | the compiler translates itself with equal bytes |
| encryption | OpenSSL, libsodium | published test vectors | decrypting gives the original, a changed bit is noticed. Then a review from outside |
| numerics, derivatives | LAPACK, SciPy, JAX | exact solutions | conservation, finite differences |
| NetCDF and HDF5 | the original libraries, in both directions | files of other programs | written and read is equal |
| tasks | Slurm with the same tasks | | each task counts once, limits hold |
| tables and SQL | SQLite, DuckDB, PostgreSQL | sqllogictest | the same question asked in two ways has one answer |
| several machines | etcd | [Jepsen](https://jepsen.io) | one order for all, tested with cut networks and wrong clocks |

## Levels of use

| Level | Allowed use | Condition for the next one |
|---|---|---|
| 1 experiment | play, nothing that matters | twin and laws exist, 3000 sequences without error |
| 2 compared | own work, everything also elsewhere | failures simulated at every step, planted errors noticed, tests of others pass or differences are listed |
| 3 beside | the proven tool leads, ours does the same work at the same time and is compared | three months of real work without unexplained difference |
| 4 leading | ours leads, the proven tool holds the second copy | a year, two restores, a second user group, an outside review for encryption and rights |
| 5 alone | organisations, with open formats as the way out | |

An error that loses confirmed data or gives a wrong answer without notice sets a part back to level 1. The [profile](STACK.md#four-profiles) of an organisation takes a part of ours only from level 4 on, and the public part until then.

| Part | Level today | Missing for the next |
|---|---|---|
| store | 1 | 3000 sequences, the four unnoticed planted errors |
| Linux layer of FortOS | 1 | sequences of file operations against Linux, pjdfstest |
| other parts | not assessed | |

## Steps

| | Start, on one PC | Later, on all free machines |
|---|---|---|
| 1 | store: random numbers of its test vary, `make test-seeds` | every night, with cuts at every write instead of random ones |
| 2 | files: the same 10,000 random operations in the Linux layer and on Linux, then compare all folders | with power cuts in between, sequences shortened automatically until they are small |
| 3 | SQLite, built in the Linux layer, passes its own tests there as it does on Linux | the same for Git, Python, GCC |
| 4 | tests for the four planted errors that nobody noticed, then twenty more | in every part, automatically |
| 5 | one table for each part: level, cases, found errors | public page, made by the nightly run |
| 6 | dat beside restic with the same data for three months | dat beside Slurm records in a second group |
| 7 | | a cluster in one process with a clock of its own, as FoundationDB has it, before the first line of our own Raft goes into use |

Steps 1 to 4 take machine time more than work. They come before new functions in the store.
