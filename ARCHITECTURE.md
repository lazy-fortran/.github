# Architecture of the stack

Binding for all repositories. If another document says something else, this one counts. A change here is decided by a person. Everything else may be redesigned at any time, also what exists already.
[STACK.md](STACK.md) lists what can stand in place of each part, public, our own or hosted, and what that costs.
[STORAGE.md](STORAGE.md) says which part stores what, and compares related projects.
[DATA.md](DATA.md) gives the rules for data in memory.
[TRUST.md](TRUST.md) says how new parts are tested against proven ones, and what they may be used for until then.
State: decided in December 2026, built only where a repository says so.

## Vision

**One stack for data and computing that one person can understand, from a USB stick to a data center.** It is our own from the first machine code to the application,
and it speaks the standards of everybody else. Whoever uses it says what is needed, not where and how. What it decides can be looked up and overruled.

**Data and computing are one thing.** A cache keeps data to save computing. A recipe keeps computing to save data. Both are forms of the same value, and measured cost decides which form exists where.
Cache, copy, backup, archive, exchange between machines and repair after a failure are therefore one decision and not six systems. Only what came from outside has no recipe: input of people, answers of AI, network, instruments.

## Requirements

| # | Requirement | Tested by |
|---|---|---|
| 1 | What is confirmed survives the failures that its [class](#classes) names, and a mistake of its user | failures at every write, in simulation and on machines |
| 2 | Existing programs run unchanged and get the results they get under Linux | a named list of programs with their own test suites. Known differences stand beside it |
| 3 | Safe without a decision: encrypted on every disk and on every way out unless a domain is declared open when it is created, denied by default, every change on record | attacks by a stolen disk, a storage provider, another user, an agent and a program with an error |
| 4 | One program for every size | the benchmark of one machine loses less than 2 % by a feature for several machines |
| 5 | Works at every size as the [table](#failure-and-failover) says, without a network and after a failure | cutting links and power during work |
| 6 | Fast | published comparison with the best system for each use, with the same safety. A mode counts as finished within a factor of 1.5 |
| 7 | Each implementation behind a border can be exchanged, and all data leave as ordinary files | the same tests above each of them |
| 8 | People and agents use the same commands, rights and record | every command has text and JSON output and is a tool for agents (MCP) |
| 9 | Small enough to be understood | core of the service without adapters below 30,000 lines, one kind of server, no file to edit before the start |

## Core

| Thing | Property | Kept by |
|---|---|---|
| value | never changes, named by its hash | places |
| name | points to a value, has one order of changes | log of its domain |
| task | values in, values out, can run anywhere and again | list of tasks in a log |
| service | keeps a state that changes, has one owner at a time | claim in a log |

- A **domain** is a project, a person or a job with a key, a class and a log of its own. In fortstor it is called a vault. Domains do not wait for each other.
- A **claim** is the right to run one task, own one service, write one open file or visit one foreign site. The log grants it for some seconds with a number that only grows, and its owner extends it.
- What comes from **outside**, such as a web page, a measurement or a mail, enters through a service and never through a task, since it cannot be repeated. It is an [original](https://github.com/lazy-fortran/dat/blob/main/MODEL.md#originals). Everything computed from it is a result of tasks.
- The **cost rule** compares storing, moving and computing again by measured time, price and risk of loss, and takes the cheapest.

Everything offered is a combination of these four. A feature that needs a fifth is redesigned. The [model](https://github.com/lazy-fortran/dat/blob/main/MODEL.md) gives the laws and the cost rule.

## Borders

The architecture consists of its borders. Behind each stands at least one implementation of ours and one of somebody else, so both can be compared and exchanged.

| Border | Operations | Ours | Others behind the same border |
|---|---|---|---|
| system: [interface in fortstd](https://github.com/lazy-fortran/fortstd/blob/main/SYSTEM.md) | files, confined programs, memory, network, clock | FortOS | Linux, macOS, Windows |
| place for values | add if absent, read, list, remove | bare disk | folder, S3, Ceph, tape |
| order of names, one kind for each domain | read, change all or none | lock on one machine, or three or five machines with a majority | conditional writes of S3 |
| execution of tasks | start, follow, stop, result | workers of fortsched | Slurm, rented machines |
| computing device | list, place memory, submit, wait | processor, `fortgpu` in FortOS | CUDA and i915 in Linux, Metal in macOS |
| language | standard Fortran | ffc | gfortran, LFortran |

```text
programs        our own                          everybody else's
                   |                                    |
                   |            files  S3  SQL  Redis  Slurm  MPI  models  MCP  git
                   |                                    |          adapters, without data of their own
                   +------------------+-----------------+
                                      |
service on each machine      data (fortstor)     tasks (fortsched)        one program, two libraries
                                      |
system interface             FortOS  or  Linux  or  macOS
```

- **One service, two libraries.** One program on each machine keeps data and runs tasks, so that work goes to its data. The service is a small part of dat, which joins both libraries. fortsched does not know fortstor: it asks for values and names through
  the operations above, and the program that uses fortsched supplies them. Either half can stand on Slurm or S3 instead.
- **Without the service** the same libraries work inside a program, and copying and repair happen only while one runs. A single machine needs no resident process. Machines that share data run the service.
- **Vertical integration is an optimisation, never a condition.** FortOS may save copies and changes between programs. The result is the same on Linux.

## Standards outside

An adapter translates and keeps nothing. What it does not support it rejects with a clear error. It is a module of its own that can be left out.

| Known as | Name in the core | Changes together | Adapter |
|---|---|---|---|
| file | path | one file, `rename` | Linux layer in FortOS. On Linux FUSE (file systems as programs), and a library for MPI-IO (parallel files) |
| object | bucket and key | one object | S3 |
| table, rows and columns | table | any transaction | protocol and usual SQL of PostgreSQL. Data also as Parquet and Delta Lake |
| cache, key and value | key with an end | one key or a short list | basic commands of Redis, above memory |
| block | number of a block | until a flush | only when a user needs it |
| document, passage | text and its source | with the source | search through SQL and MCP |
| batch job | task | one submission | `sbatch`, `srun`, `squeue`, `scancel`, `#SBATCH` |
| coupled program | group of tasks | start and end together | MPI, coarrays. The program exchanges data itself |
| model | service with weights as values | one request | interfaces of OpenAI and Anthropic |
| tool for agents | command | one call | MCP |
| web service | service | one request | HTTP |
| history of code | commit | one push | git |

These are one problem: names for values, with different rules for what changes together. One layout cannot be the fastest for all of them. Rows, columns and indices are therefore values that can be computed
again from each other, and the cost rule decides which ones exist.

Our own programs use the core directly. They say what a file cannot: inputs, outputs, changes that belong together, and cost.
**Derive only what can be proved.** What is not declared counts as an original and is kept. A missing statement costs space, never data.

## Decided trade-offs

Where both sides cannot be had, there are three ways, in this order:

1. The program has already said it: `fsync`, `BEGIN`, `EXPIRE` and `If-Match` keep their meaning.
2. The class of the domain decides.
3. One side is given up for everybody, because it would spoil the core.

### Classes

| | `scratch` | `work`, the default | `keep` |
|---|---|---|---|
| confirmed as soon as | written to one machine | on disk on one machine, on two as soon as the domain has two | on disk on two machines, or on one and in object storage |
| survives | the end of the program | one machine if there are two, one building after a day | one machine, one building after an hour |
| further copies | none | off site within a day | off site within an hour, one that refuses deletion |
| ends | when room is needed | when a person deletes it, earlier states stay for months | after its storage period |

A name is confirmed only after its values are. For a value with a tested recipe, [recipe, inputs and hash](https://github.com/lazy-fortran/dat/blob/main/MODEL.md#confirmed-by-its-recipe) at the required places are enough,
if computing again is cheaper than copying. What came from outside is always copied. Contradictions are refused when a class is set. More rules are in [dat](https://github.com/lazy-fortran/dat/blob/main/SCALE.md#rules-of-a-domain).

### Decisions

| Conflict | Decision |
|---|---|
| always current, or always writable when the network breaks | current. The side with the majority writes, the other one reads the last known state with its age. A domain can choose otherwise, as for a laptop: the side without a majority then writes a branch, a second name, until a rule or a person joins both. The first name keeps one order |
| several machines write the same file, at full speed | right results always, full speed for one writer at a time. The claim to write moves on demand, so alternating writers are slow. Parallel programs that write parts and confirm them together are fast |
| memory that looks shared between machines | given up. Values can be read everywhere, exchange stays visible in the program |
| own drivers for GPUs, small kernel | own drivers, outside the kernel. [fortgpu](https://github.com/lazy-fortran/fortgpu) is a process that holds the device and gives out address spaces, queues and time. The kernel only passes on registers, interrupts and memory. Intel first, NVIDIA later. Where no driver of ours exists, a worker runs on Linux or macOS |
| storage provider sees nothing, search on the server | storage never has a key. Members and machines marked as trusted have one |
| encrypted everywhere, read without a copy | encrypted by default. The contents of an open domain are only checked for damage. The mode is fixed when the domain is created, and a change means copying into a new one |
| cannot be deleted, must be erased | every copy may refuse deletion, the key is destroyed |
| automatic decisions, control | automatic with a reason on request. Only a person decides about originals, keys, money and publication |
| complete Slurm, SQL or Redis, small stack | the usual part. Whoever needs all of it runs the original at the border |
| copying everything, computing again | the cheaper one for what has a recipe, always copies of what came from outside |
| all cores for a computation, supervision | one core of a node stays with the system |

## Failure and failover

A domain lies on one machine, in object storage, or on three or five machines. For the last case there is **one** algorithm: [Raft](https://raft.github.io/raft.pdf), a log with one elected leader.
An entry is confirmed when Raft has it on the disks of a majority. Three machines survive the loss of one, five that of two. In object storage, a conditional write of the next numbered entry decides instead, without a leader.

| Machines | One is lost | Cut off from the network |
|---|---|---|
| one | work stops until it is repaired or restored from the off-site copy | everything goes on, copies follow later |
| two | reading goes on, writing after a person or a third, small machine with the log has decided | the same. Two machines cannot know which of them has failed |
| three and more | everything goes on after a new election, below 5 s | the majority goes on, the others read the last known state or write a branch |

| Failure | Reaction |
|---|---|
| request sent twice | it carries sender and number. The log keeps the last number and answer of each sender with an open claim, and answers a repetition with them |
| machine with values | read elsewhere, or [computed again](https://github.com/lazy-fortran/dat/blob/main/MODEL.md#confirmed-by-its-recipe). New copies by many machines, the most endangered values first |
| worker | its claim ends, the task [continues elsewhere](#stop-move-continue). The first result that enters the log counts. A different second one is recorded as a finding and changes nothing |
| group of an MPI program | the whole program starts again, from its last saved state |
| owner of a service or of an open file | it stops as soon as its claim cannot be extended. The next owner gets a higher number, and the log refuses changes with a lower one |
| the majority is lost for good | reading goes on. A person starts a new group from the most recent copy with one command. It shows what may be missing, gets a new identity, and machines of the old group are refused from then on |
| wrong command, attack | earlier states, and an off-site copy that refuses deletion |

- **Adding a value needs no agreement**, since it never changes. **Removing a copy does**: it goes through the log, so that two machines never drop the last two copies, and a value named meanwhile stays.
- A value written by an old owner is harmless, because only the log makes it visible. What acts outside, such as a device, is released by the end of a claim. This is the only place that needs clocks running at nearly the same rate, never the same time.
- `current` reading asks the leader, which asks a majority. A claim on a file saves this for as long as it lasts.
- A group lies in one building or in three. Other buildings follow later by a stated time.
- A version is replaced one machine after the other. Two neighbouring versions understand each other. Members change through the log itself.

## Stop, move, continue

A saved state is a value like every other: encrypted, checked, only changed parts sent, readable on every machine. A job therefore moves by saving there and continuing here. Four ways, the first possible one is taken:

| Way | Who saves | Works for | Not for | Precedents |
|---|---|---|---|---|
| run again | nobody | short tasks | long ones | Slurm requeue |
| own state | the program, at a point that it chooses | every long simulation, also MPI and GPU, also on another kind of machine | programs without such a function | [HTCondor](https://htcondor.readthedocs.io/en/latest/users-manual/self-checkpointing-applications.html): the program writes its files and ends with code 85, then the files are safe before it goes on. [SCR](https://github.com/LLNL/scr) for MPI |
| image of the processes | the system | programs without a change, same kind of processor, same files | open connections to others. GPU only with the [tool of the vendor](https://github.com/NVIDIA/cuda-checkpoint) | CRIU, DMTCP, [MANA](https://github.com/mpickpt/mana) for MPI |
| image of a guest | the monitor | a complete system | devices passed through | live migration of virtual machines, [Remus](https://www.usenix.org/legacy/event/nsdi08/tech/full_papers/cully/cully.pdf) |

| Event | What happens |
|---|---|
| machine shall go down, or a more important job comes | no new tasks. Running ones get a warning and the time to save, then continue elsewhere. Values with a single copy are copied. After that the machine reports that it can be switched off |
| machine fails | claims end, other machines continue from the last saved state. Lost is the time since then. The best interval follows from the [duration of saving and the failure rate](https://github.com/lazy-fortran/dat/blob/main/MODEL.md#5-failure-and-redundancy) |
| values are gone | copy, then parity, then recipe, back to the inputs. What cannot be restored is listed by name with everything that depends on it |

**Services with high availability** put each change into the log before they answer, and a second machine follows the log and takes over within seconds. A memory image alone is not enough: it would forget what a client was already told.
Remus shows the price of doing without the log: the output of the program is held back until the image has arrived, up to 40 times a second. This way stays open for foreign programs in a guest and is not planned.
Two machines that compute in step are given up: every instruction would have to be repeatable, for twice the cost.

State: FortOS saves and continues a whole Linux guest. The other ways are not built. Needed are, in this order: the claim with a warning, the saved state as an output of a task that has not ended, images of sealed jobs in FortOS and by CRIU on Linux.

## Kernel and programs

One question decides: **must it hold even against a faulty or hostile program?**

| In the kernel | In programs |
|---|---|
| memory, processor time, handles, budgets, queues between programs | service, places, log, list of tasks, Raft |
| devices with direct access to memory | file systems, SQL, S3, Redis, web servers, model servers |
| start of checked programs, record of events for the audit | detection, updates, remote management, shell |
| switch to guests | drivers in guests, drivers for GPUs |

A program for a cluster never needs a change in the kernel. On Linux no module of ours enters the kernel.

## AI and different machines

A model server is a service, its weights are values, and the states of conversations are values with a cost, which are kept, moved or computed again as all others.

- A request consists of reading the text (needs computing speed) and writing the answer (needs memory bandwidth). Both can run on different machines, such as NVIDIA for the first and Apple for the second. The state moves between them layer by layer.
- Measured links and devices decide about a split, by the same cost rule as for every task. If one machine is faster alone, it works alone.
- A GPU has one owner at a time. Background work leaves when a person waits.

## Repositories

Every repository has one role. What exists may be merged, rewritten or ended if that makes the whole smaller.

| Role | Repository | Change |
|---|---|---|
| language | ffc, fortfront, fortrt, fortgram, standard, fortcheck, fortfmt | as planned in [TOOLCHAIN.md](TOOLCHAIN.md) |
| system | [fortos](https://github.com/lazy-fortran/fortos), [fortstd](https://github.com/lazy-fortran/fortstd) | fortstd owns the system interface |
| data | [fortstor](https://github.com/lazy-fortran/fortstor) | stays a library of its own. Contents, names, folders, history, classes, places and the log with Raft live here. Tables and search become libraries above it |
| research data | [dat](https://github.com/lazy-fortran/dat) | origin, repetition and publication of results, and the service |
| tasks | [fortsched](https://github.com/lazy-fortran/fortsched) | formerly fx. Gives up its store. Its general helpers move to fortstd. Tasks, claims, choice of place, workers. Runs above Slurm, and answers its commands |
| code | [fo](https://github.com/lazy-fortran/fo) | uses both libraries. `gremlin` becomes background tasks of fortsched |
| cache of compilers | [fortcache](https://github.com/lazy-fortran/fortcache), [fpm-cache](https://github.com/lazy-fortran/fpm-cache) | only the key of a compiler call stays, stored in fortstor. One repository is enough |
| network | [fortweb](https://github.com/lazy-fortran/fortweb) | HTTP for every service. TLS in `fortcrypt`, planned |
| search | `fortsearch`, planned | index of words and ranking as a library above fortstor, for the web, documents and code |
| tools for agents | [fortmcp](https://github.com/lazy-fortran/fortmcp) | adapter for every command |
| formats | [fortzip](https://github.com/lazy-fortran/fortzip), [fortio](https://github.com/lazy-fortran/fortio) | compression for the store, NetCDF and HDF5 above values, later Parquet |
| GPU | fortgpu, fortshade | planned. Driver service for computing and graphics, and Vulkan above it. Code for GPUs comes from fortback |
| models | [fortai](https://github.com/lazy-fortran/fortai) | worker and service for models. llama.cpp, vLLM and MLX run beside it as programs behind the same border |
| applications | forty, fortshell, fortedit, fortgit, fortterm, fortoffice | use the core for documents, history and agents |
| ended | fortyard | its build cache and merge queue come back as uses of dat and fortsched |

A repository for the exchange of messages between machines is not needed: HTTP for commands, plain streams of values beside it. MPI stays inside a task.

## Against bloat

- **The plan is wide, the work is narrow.** Only the current [stage](#order) is built. The rest exists as a border that costs no code today.
- A part is written when somebody uses it now, and a border gets a module of its own only with its second implementation.
- No option without two users who need different things. A measured rule or a class comes first.
- A new part names what it makes superfluous, and that is deleted in the same change.
- The core knows no adapter. Without any of them it is complete and passes its tests.
- The limits of size, speed and number of servers in the [requirements](#requirements) are tests. What breaks them is not taken in, however useful.

## Kept open

What can wait is decided later, by a measurement. Each has a border above, so that a decision changes one module.

| Open | Until |
|---|---|
| parity instead of copies | five machines with data that are rarely read |
| own SQL engine, or DuckDB and PostgreSQL above our tables | the first use where rows and columns change together |
| network cards with direct access to remote memory | the network measurably limits a real program |
| FUSE or another way for files on Linux | the comparison with btrfs and NFS |
| own model server | a measurement against vLLM and MLX |
| FortOS on nodes of a cluster | it beats Linux in [decision N](https://github.com/lazy-fortran/fortos/blob/main/design/CLOUD.md#steps) |

## Order

| Stage | Result | Done when |
|---|---|---|
| 1 | stick that develops itself | it builds, tests and renews FortOS |
| 2 | **own machines**: PC, Macs and a server share data, builds and tasks, with a copy off site | each machine can be switched off during work, and a new one is in use after one command |
| 3 | models on these machines | a pair of different machines answers faster than the better one alone, or the split is dropped |
| 4 | research cluster with saving and moving of jobs, beside and then below Slurm | a real simulation runs unchanged, compared with BeeGFS or Lustre |
| 5 | teams: login, rights for several users, audit, S3 and SQL | an outside firm has reviewed it |

Stage 2 in this order: the store in a folder on Linux, a copy off site, a folder shared by two machines, the log on three machines, tasks where their data are.

### First service

The first serious service is a search engine for more than 100 million web pages, and later for own files, mail and code. It drives stage 2, because it needs nearly every part of the core at once and never stops running.

| Part of the core | Proved by the search engine |
|---|---|
| originals and results | pages are kept, text and index are computed again when a parser improves |
| names with versions | each page at each time it was fetched |
| layers | an SSD with a fixed limit above object storage, without rewriting data to make room |
| sealed tasks | hostile input from the whole web is parsed without a right to anything else |
| claims | thousands of crawlers on foreign computers that may vanish or lie |
| domains | an open one for the web, encrypted ones for accounts and own files, one question to several |
| one kind of server | the search engine is a library in the service of dat, not a server of its own |
| agents as users | the same four questions as for a person: find, read, related, changed since |

Order: the folder, object storage and the layers between them, the service, `fortsearch`, `fortcrypt`. A general part that it needs is built in its library, and a limit or rule here that does not hold under this load is changed.
