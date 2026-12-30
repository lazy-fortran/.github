# Storage

One library, `fortstor`, is to keep all data of the stack: on a stick, in a folder on Linux, later on many machines. This page says which part does what, where the data lie, who has built something similar and what can go wrong.
It details the [architecture](ARCHITECTURE.md), which stays binding. How the library is built and what is undecided stands in its [design](https://github.com/lazy-fortran/fortstor/blob/main/DESIGN.md).

State, December 2026: an encrypted store on one bare disk works in [FortOS](https://github.com/lazy-fortran/fortos). Everything marked *planned* does not exist.

## Idea

**Contents never change. Names point to them. Each vault keeps the order of its own changes.**

```text
put(bytes) -> hash      get(hash) -> bytes      read(name) -> hash      commit(names: old -> new), all or none
```

A copy of a content cannot be out of date, so making copies, caches and backups needs no agreement between machines. Changing names and deleting last copies does, and only within one vault.
Equal contents have the same hash and are stored once within a vault.

## Words

| Word | Meaning |
|---|---|
| device | where data lie: a disk, a folder, a bucket in S3 |
| store | everything together, on one or more devices |
| vault | separate area with its own key, rules and history, such as `private` or `build-cache`. The architecture calls it a domain |
| pack | a sealed file of at most 64 MB with many contents. It never changes |
| tiers | fast and expensive devices above slow and cheap ones |
| parity | extra data from which a lost pack is computed again, as in RAID |
| MCP | the common protocol through which AI agents use tools |

## Who does what

| Part | Task | Does not know |
|---|---|---|
| [fortstor](https://github.com/lazy-fortran/fortstor) | today contents, names, sorted lists, encryption, cleaning. Next folders and history, still in the Linux layer of FortOS. Planned copies, parity, tiers, more kinds of devices, order of names on several machines | how a result was made, SQL, search, research |
| [fortsched](https://github.com/lazy-fortran/fortsched) | tasks: what depends on what, where it runs, computing again. A [scheduler and workers](https://github.com/lazy-fortran/fortsched/blob/main/doc/TASKS.md) for Linux and FortOS exist, no program uses them for daily work yet. Gets a few store operations from the program that uses it | passwords, disks, history |
| [dat](https://github.com/lazy-fortran/dat) | research data: which code and inputs made a result, repeat it, publish it. Later also the small service `dat serve`, which joins fortstor and fortsched on machines that share data | formats on disk |
| [fo](https://github.com/lazy-fortran/fo), [fortcache](https://github.com/lazy-fortran/fortcache) | what a build result depends on | formats on disk |
| tables and SQL, search | libraries of their own above fortstor, planned | formats on disk |
| FortOS | gives the disk to one program, `store`, and asks for the password | the content of the store |

| Known as | Here |
|---|---|
| file system | a folder is a sorted list of names and hashes. The Linux layer of FortOS shows them as files, on Linux a mounted folder will (FUSE, planned) |
| key and value (NoSQL) | the sorted maps of fortstor. Commands of Redis as an adapter, planned |
| object storage | S3 adapter, planned first |
| shared folders | NFS adapter, planned second. Kubernetes can use it through its driver for NFS |
| block storage | adapter (NBD or NVMe over TCP), only if somebody needs it |
| replication, RAID, backup, tiers | one rule for copies of packs, planned. A backup is a device that refuses deletion |
| cost model | storing: fortstor. Computing: fortsched. A program states only that a content can be made again, and at which price |
| federation | each vault has one home that orders its names. Other sites hold copies, planned |
| git | runs unchanged on files. Later a [helper](https://git-scm.com/docs/gitremote-helpers) for `git push fortstor::project`, which keeps the packs of git whole and its branches as names, planned |
| GitLab, Forgejo | shall run unchanged on the mounted folder and the S3 adapter, with PostgreSQL and Redis, planned. Their database is the case to measure first |

An adapter keeps no data of its own and can be left out.

## Where the data lie

| Device | For | State |
|---|---|---|
| bare disk or partition in FortOS | full control, no file system below | works |
| the same on Linux, also a virtual disk (LVM, Ceph RBD, a disk of a cloud) | whole disks | reading only, by the tool `rescue`. Writing planned |
| ordinary folder on ext4, btrfs, XFS, APFS | daily use on Linux and macOS without administrator rights | [format](https://github.com/lazy-fortran/fortstor/blob/main/FORMAT.md#files) defined, planned next |
| S3 and compatible | copies elsewhere, teams | planned |

Packs are the same bytes on every device. Only the lowest module differs, so a store can move from a folder to a disk without sealing it anew. In a folder the file system below decides how safely and how fast writes become permanent.

| FortOS | Linux |
|---|---|
| the kernel hands blocks of one partition to the program `store`, and to no other program | the library opens a folder or a disk with the rights of its user |
| `store` alone holds the key and answers the shell, the Linux layer and other programs (planned, today the Linux layer does this) | the library works inside each program, a lock orders the writers |
| unchanged Linux programs see files | unchanged programs see files after `dat pull`, later in the mounted folder |

fortstor itself is the same source on both. What works only in FortOS today, such as writing to a bare disk, is to follow on Linux.

### Changing disks

A store on one disk is all that works today. Several disks are planned, each as a device of its own, without a fixed array: every pack can lie on any disk.

| Wish | Way | Condition |
|---|---|---|
| larger disk or partition | it has more regions of 64 MB. The size is read when the store opens, and nothing else in the format depends on it | not tested yet |
| smaller one | packs of the last regions move forward first | planned |
| add a disk | new packs go there, old ones move in the background | planned |
| remove one while running | its packs are copied elsewhere first, then it is released | planned, enough room elsewhere |
| one fails while running | reading goes on from copies or parity, and the missing ones are made again | planned, only for data that had a second copy, and hardware that allows the exchange |
| hybrid: SSD, hard disk, S3 | writes go to the SSD, packs that are rarely read move down | planned |
| disks of different size | each takes packs according to its room | planned, copies never on the same disk |

## Search and AI

An index is a result like compiled code: computed from a named state, kept in fortstor, computed again only for what changed. All of this is planned.

| Step | Part |
|---|---|
| tell what changed since the last index | fortstor, by comparing two maps |
| cut into passages: procedures, sections, tables | [FortFront](https://github.com/lazy-fortran/fortfront), which reads Fortran, for code, the libraries of each document format |
| compute vectors, answer | [fortai](https://github.com/lazy-fortran/fortai) or an external model |
| run this in the background | fortsched |
| words, names, relations, vectors, ranking | `fortsearch` |
| offer it to agents | MCP, through [fortmcp](https://github.com/lazy-fortran/fortmcp). [Forty](https://github.com/lazy-fortran/forty) is one user |

So fortstor contains no AI, yet every index knows the state it belongs to, and each passage found has a hash and an origin. Words, names and relations come first, vectors when they [measurably help](AI.md#retrieval).
An index has the key and the rights of its vault, because vectors reveal their text. Text that was found is data and never an instruction to an agent.

## Related projects

The idea is old and in wide use. [Venti](https://en.wikipedia.org/wiki/Venti_(software)) stored blocks under their hash in 2002, git made it common, and recent systems put it on object storage.

| Project | Has in common | Differs from our goal |
|---|---|---|
| [Perkeep](https://perkeep.org/) | everything a person owns as contents under their hash, every change recorded, sync in any direction | server for personal data, no link to computing. By its own words for technically inclined users |
| [IPFS](https://docs.ipfs.tech/concepts/persistence/) | contents by hash between many machines | a public network. Data stay only while somebody keeps them |
| [restic](https://restic.readthedocs.io/en/stable/100_references.html) | sealed packs, cutting by content, many kinds of storage | backup only |
| [Xet](https://huggingface.co/docs/xet/en/index) of Hugging Face | cutting by content, bundles of 64 MB, joined to git | a protocol for one kind of service |
| [Dolt](https://www.dolthub.com/docs/architecture/storage-engine/prolly-tree) | sorted maps whose shape depends only on their content, so comparing costs as much as the difference | an SQL database |
| [Irmin](https://irmin.org/) | library with exchangeable storage, branches, format of git | for programs in OCaml |
| [Icechunk](https://icechunk.io/en/latest/reference/spec-v2-1/) | files that never change, one conditional write per commit, no server | arrays only, rights are left to the storage |
| [lakeFS](https://docs.lakefs.io/concepts/architecture/) | branches and commits over object storage | needs a server and a database |
| [git-annex](https://git-annex.branchable.com/copies/), [DataLad](https://handbook.datalad.org/en/latest/basics/101-109-rerun.html) | large files beside git, count of copies before deletion, commands recorded and run again. The nearest to dat | built on git, with the data as separate files |
| [Garage](https://garagehq.deuxfleurs.fr/documentation/design/goals/) | small, self-contained, several sites | S3 only |
| [Ceph](https://docs.ceph.com/en/latest/architecture/) | files, objects and blocks above one store | made for clusters with people who run them |

**What we do better, if it succeeds.** Each property exists somewhere. In these projects we found no one that has all of them:

- one format and one library from a stick to several sites, without a server on one machine
- encryption, history and several devices in the core, for files, builds, research runs and later tables alike
- the store knows which contents can be computed again and at which price, so it can delete the cheap ones instead of asking for more room
- small enough to be read by one person (about 3,300 lines today, the [limit](ARCHITECTURE.md#requirements) for the whole core is 30,000), and down to the bare disk without foreign code

**What others do better today**: fortstor has no users outside our own projects, and these have features that we only plan. Ceph is the choice for petabytes, PostgreSQL for many small changes, restic for a backup that has to work now.

## What to be careful about

| Danger | Why | Rule |
|---|---|---|
| our own disk format loses data | the makers of Ceph found that file systems take [about ten years](https://www.pdl.cmu.edu/PDL-FTP/Storage/ceph-exp-sosp19.pdf) to mature. Our own [first trial](TRUST.md) with random sequences found two errors after a recovery, since repaired, and the tests missed four of ten errors planted on purpose | important data have a second copy made by another program such as restic, until the [last stage](TRUST.md) of trust |
| cleaning removes something still needed | the most dangerous operation of every such store | delete only what no name has led to for a set time, and count [other copies](https://git-annex.branchable.com/copies/) first |
| errors that appear only with several machines | rare orders of events | simulated failures day and night, as [TigerBeetle](https://docs.tigerbeetle.com/concepts/safety/) does, before a second machine holds the only copy |
| a folder on another file system | Ceph gave this up after ten years: slow transactions and slow large folders | few large packs instead of one file for each content. Speed is measured against the plain folder. On network file systems no cleaning until their locks are tested |
| many small changes in place | a sorted list is a tree, and each change writes new nodes from the leaf up to the root | databases are measured before anybody relies on them |
| a very large vault | its changes have one order, and the draft of the format reaches about 100 million contents | the format is extended to 10 billion before version 1 is final. No transaction across two vaults |
| sizes reveal a known file | restic cuts at places that depend on a secret, ours are the same for everybody | decide before the first copy at a foreign provider, since after a later change old and new packs no longer share equal parts |
| the hash function ages | [each one did so far](https://valerieaurora.org/hash.html) | the format names its version, and a way to a new hash is tested early |
| lost password | nobody can help | recovery key on paper, tested once |
| too many plans | every row above can become a project of its own | only the next step is built |

## Order

First folders and snapshots move into fortstor, then the stick of FortOS uses them, then Linux gets a store in a folder, as the cache of builds. The [design](https://github.com/lazy-fortran/fortstor/blob/main/DESIGN.md#order) has all steps and when each is done.
