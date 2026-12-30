# Options of the stack

Every part of the stack can be public software, our own, or a service that somebody else runs, and the choices can be mixed: Fortran, Python or both, GPU or processor, own machines or cloud.
Parts fit together because they meet only at the [connections](#connections). The [architecture](ARCHITECTURE.md) stays binding for what we build. This file says what can stand in its place, and at what price.

State: December 2026. *Planned* marks what does not exist yet. Prices, package counts and licences were looked up on 28 December 2026.

| Question | Section |
|---|---|
| What do the short names mean? | [Words](#words) |
| Which parts meet where? | [Connections](#connections) |
| Which combinations are ready to choose? | [Four profiles](#four-profiles) |
| Who runs it, and where? | [Six levels of operation](#six-levels-of-operation) |
| What is worth replacing by our own? | [Public or own](#public-or-own) |
| Fortran, JAX, PyTorch or Warp? | [Computing](#computing) |
| Where do data, code and models live? | [Data](#data), [code](#code), [models](#models) |
| How is a result repeated, and what does an organisation need? | [Chain](#chain-from-source-to-result), [professional operation](#professional-operation) |

## Words

| Word | Meaning |
|---|---|
| value, place | data named by their hash, and where they lie: disk, S3, tape |
| name, log | a name points to a value, the log keeps the order of its changes |
| conditional write | succeeds only if nobody has changed the object meanwhile |
| recipe, record | what is needed to compute a value again, and the note that it was done |
| sealed | a program that sees only its declared files and no network |
| [ffc](https://github.com/lazy-fortran/ffc), [fo](https://github.com/lazy-fortran/fo) | our Fortran compiler, our build and test program |
| [fortsched](https://github.com/lazy-fortran/fortsched), [dat](https://github.com/lazy-fortran/dat) | our tasks and workers, our data and records |
| [fortsym, fortgen, fortad](#computing) | our computer algebra, generator of kernels, and derivatives of programs |

## Connections

A part may be exchanged if both sides use the form in this table and the same test passes before and after.

| Between | Fixed form | Test of an exchange |
|---|---|---|
| kernel and program | C call with pointer, shape and unit. Between Python libraries [DLPack](https://dmlc.github.io/dlpack/latest/), without a copy | same numbers within a stated error, derivative against finite differences |
| program and program | files: NetCDF-4 or HDF5 for fields, Parquet for tables. In fusion with the names of the [IMAS data dictionary](https://github.com/iterorganization/IMAS-Data-Dictionary) | written by one side, read by the other |
| task and scheduler | command, input files, output files, limits, exit code | same outputs from fortsched, Slurm and a plain shell |
| data and place | file or S3 object, named by its hash | write, cut off, read back, compare the hash |
| run and record | text file in git with the hashes of code, inputs, environment and outputs | repeat on another machine |
| code and forge | git commit. The forge calls one command, `fo test` or `make test` | same result on a laptop |
| environment and machine | lock file with hashes, or an image named by its hash | build it again without the first machine |
| model and user | HTTP interface of OpenAI | same request to both servers |
| people and services | OpenID Connect for login | a removed person loses access everywhere |

Three rules keep a mixture sound:

1. **One owner for each decision.** One scheduler places a task, one log orders the names of a project, one tool fixes an environment.
2. **Special functions stay outside the core.** Stored procedures, pipeline languages of a forge and private interfaces of a cloud are the usual way to lose the exchange.
3. **A second option is run, not only listed.** A small test uses it every week. An option that is never run is no option.

## Four profiles

Each row can be changed on its own. The parts of the first three columns exist, but no column has been run as a whole on a real simulation. This is [step 1](#steps).
The last column is a goal. Its libraries work within the limits in their README, the other limits stand in the [ladder](#public-or-own).

| Part | Fortran | Python | Both | All our own |
|---|---|---|---|---|
| production code | Fortran | JAX, PyTorch or Warp | Fortran, called from Python | Fortran |
| compiler | gfortran, for GPUs nvfortran | none, or that of the library | both | ffc, checked against gfortran |
| GPU kernels | [fortgen](https://github.com/lazy-fortran/fortgen) to CUDA and Metal, OpenACC | JAX, PyTorch, Warp | fortgen to all of them from one source | fortgen. Driver and GPU compiler stay with the vendor |
| parallel over several machines | MPI, coarrays | `jax.distributed`, `torch.distributed`, mpi4py | MPI in the Fortran part | MPI. Nothing of our own |
| derivatives | [fortad](https://github.com/lazy-fortran/fortad), [fortsym](https://github.com/lazy-fortran/fortsym) | built in | `fortad op` makes a Fortran procedure a function of JAX, PyTorch or Warp | fortad, fortsym |
| numerics | [fortnum](https://github.com/lazy-fortran/fortnum), [fortsparse](https://github.com/lazy-fortran/fortsparse), [fortfem](https://github.com/lazy-fortran/fortfem), or LAPACK, MUMPS, PETSc | NumPy, SciPy | either | fortnum, fortsparse, fortfem |
| fields | [fortio](https://github.com/lazy-fortran/fortio) or the NetCDF library | xarray with NetCDF or Zarr | NetCDF-4 | fortio |
| environment | fo and a lock file | uv lock file with hashes | Guix, Nix, Spack or an Apptainer image | fo recipes in dat, planned |
| tasks | Slurm | Snakemake above Slurm | the same | [fortsched](https://github.com/lazy-fortran/fortsched) |
| record of a run | files in git. [dat](https://github.com/lazy-fortran/dat) once `dat run` exists | DVC or Snakemake | the same | dat, planned |
| tables | DuckDB on Parquet | DuckDB, Polars, Delta Lake | the same | dat, planned |
| history of code | git with any forge | the same | the same | git, its packs in fortstor, planned |
| models | llama.cpp | vLLM, SGLang, MLX | any | [fortai](https://github.com/lazy-fortran/fortai) |
| system | Linux | Linux | Linux | [FortOS](https://github.com/lazy-fortran/fortos), GPU in a Linux guest, planned |

**Recommended start: Both.** New kernels exist once and are generated for processor and GPU, existing codes stay as they are, and Python steers and evaluates. This rests on maintenance, not on speed: the same kernel from fortgen, JAX and Warp has not been compared on one GPU yet ([step 3](#steps)).

What does not mix:

- Warp needs NVIDIA for its GPU kernels. On a Mac, use Metal through fortgen, or MLX. GPUs of Apple compute in single precision only.
- A program that only knows files cannot work on S3 directly. Its inputs are copied to a local disk first, and its outputs afterwards.
- Slurm does not hide undeclared files from a job. A record made there is a statement, while a sealed worker of fortsched proves it.
- A place without conditional writes can keep values, but not the order of names.
- FortOS has no GPU driver yet, [fortgpu](https://github.com/lazy-fortran/fortgpu) is planned. It runs no program that needs a Linux kernel module.

## Six levels of operation

From our own system on our own metal to a cloud that runs everything. A project may use a different level for each layer.

| Level | Who runs what | Gain | Price |
|---|---|---|---|
| 1. FortOS on own machines | everything is ours | every line can be read and changed | all repairs are ours, no GPU driver yet, not yet proved in daily use |
| 2. Linux on own machines | our programs on a public system | all hardware and programs work | updates, disks and power are our work |
| 3. shared cluster or computing centre, with Slurm | an institute runs the machines, we are users | large machines without own staff | waiting times, no administrator rights, rules of others |
| 4. rented machines | a provider runs hardware, we run the rest | any size within minutes, ends when it is not needed | hourly price, data leave slowly and for money |
| 5. rented storage, database, Kubernetes, public software in it | the provider also runs the software | less work at night | a version is changed when the provider wants it |
| 6. all from one provider, for example Azure | identity, batch, storage, database, models, keys | one contract, one login, certificates of the provider | private interfaces, one party can change price, terms or access to everything |

Azure is the worked example here. AWS and Google offer the same kinds of service.

The same layer at each end:

| Layer | Own machines | Hosted | Azure | Keeps the way back open |
|---|---|---|---|---|
| processors | FortOS or Linux, with fortsched or Slurm | any rented Linux machine | virtual machines, Batch, CycleCloud with Slurm | tasks as command and files |
| GPUs | workstation, Mac, small server | rented by the hour | NC and ND machines | kernels from one source, CUDA and Metal |
| objects | disk, [Ceph](https://github.com/ceph/ceph), [SeaweedFS](https://github.com/seaweedfs/seaweedfs), [RustFS](https://github.com/rustfs/rustfs) | S3 of many providers | Blob Storage. It speaks no S3 and needs its own adapter | encrypted before it leaves, a second copy with somebody else |
| files | btrfs, ZFS, NFS, Lustre | file service of the provider | Azure Files, Managed Lustre | nothing is kept only there |
| database | SQLite, DuckDB, PostgreSQL | hosted PostgreSQL | Azure Database for PostgreSQL | usual SQL, regular export to Parquet |
| code | bare git over ssh, [Forgejo](https://forgejo.org), GitLab | GitHub, gitlab.com, Codeberg | Azure DevOps, GitHub | full mirror every night, issues exported |
| models | llama.cpp, vLLM, MLX, fortai | OpenAI, Anthropic and others | Azure AI Foundry | the HTTP interface, open weights as second choice |
| login | Keycloak, or keys for a few people | university or research login | Entra ID | OpenID Connect |
| keys and passwords | file encrypted for its readers, hardware key, OpenBao | secret service of the provider | Key Vault | the recovery key lies outside, on paper |

### Own machines against cloud

List prices of Azure in West Europe, Linux, from its [price interface](https://prices.azure.com/api/retail/prices):

| | On demand | Can be taken away at any time (spot) | Reserved for 3 years |
|---|---:|---:|---:|
| one NVIDIA H100 (`NC40ads_H100_v5`) | 8.28 €/h | 3.02 €/h | 4.55 €/h, used or not |
| 176 processor cores (`HB176rs_v4`) | 8.53 €/h | 1.58 €/h | 4.27 €/h, used or not |

| Blob Storage, one building | Storing 1 TB for a month | Reading 1 TB back from the class |
|---|---:|---:|
| hot | 17.9 € | 0 € |
| cold | 4.1 € | 27.3 € |
| archive | 1.6 € | 21.9 €, after hours of waiting |

Sending 1 TB to the internet costs up to another 72.9 €. Keeping 100 TB hot costs about 21,100 € a year, and taking them out once about 5,800 €, both with the discount for large amounts.

An own machine is cheaper if it is busy for more than the fraction

$$
u = \frac{P/L + E + W}{8760\,\mathrm{h}\cdot p}
$$

of the year, with purchase price $P$, years of use $L$, yearly cost of electricity and cooling $E$, yearly cost of work $W$, and price of the cloud per hour $p$.
Example with assumed values: $P$ = 40,000 € for a server with one H100, $L$ = 5 years, $E$ = 2,100 €, $W$ = 5,000 €. This gives $u$ = 21 % against on demand and 57 % against spot.
Reserved for 3 years, the cloud costs 39,900 € a year and the own server 15,100 €. The work decides: with $W$ = 20,000 € the fractions are 41 % and more than 100 %.

A shared cluster of a university, and computing time that a national or European centre grants after an application, are often free for the project. Their price is waiting time, applications and foreign rules.

| Better on own machines or a shared cluster | Better rented |
|---|---|
| steady load, large data that are read often, data that must not leave, development with many short runs | rare peaks, a GPU that is needed for a week, the copy in another place, services for people outside |

**Recommendation:** steady work on levels 2 and 3, the second copy and peaks on level 4. Level 5 for a service that must answer at night when nobody is on call. Level 6 when an organisation already has the contract and its staff,
with the last column of the table above as condition. Level 1 grows in parallel and takes over a layer when it passes the same test.

## Public or own

The usual reason against own code is work, the usual reason against public code is trust in people one does not know. [MinIO](https://github.com/minio/minio) shows the second one: the widely used S3 server first stopped offering ready-made programs,
then its repository was archived in 2026, and the README now points to products of the company. Whoever used only the S3 interface can change the server. Whoever used its private functions cannot.

Every public part is therefore checked once a year: more than one organisation behind it, a licence that allows a fork, a build from source, few dependencies, and a second option that passes our test.

Our own part is worth it when at least one of these holds:

- we use a small piece of something large,
- it decides what makes us different: the link between data, recipe and cost, or derivatives that are right,
- public ones can be silently wrong in our use,
- it must run where the public one does not, such as FortOS or Metal.

The ladder starts with the most useful replacement. Each rung stands alone and can be taken back.

| Rung | Public | Our own | Reason for ours | Loss with ours |
|---|---|---|---|---|
| 1 | formulas and derivatives written by hand, SymPy | fortsym, fortgen | one source for Fortran, CUDA, Metal, JAX, PyTorch and Warp | smaller algebra. fortsym needs SymEngine, FLINT, MPFR and GMP |
| 2 | Tapenade, Enzyme | fortad | refuses what it cannot differentiate, readable Fortran | not all of Fortran, slower in some cases, see [below](#computing) |
| 3 | HDF5 and NetCDF libraries | fortio | no foreign library, built together with the program | a stated part of the formats |
| 4 | CMake, fpm, ccache | [fo](https://github.com/lazy-fortran/fo) | tests selected by what has changed, one cache | Fortran only. CMake projects keep CMake |
| 5 | DVC (42 direct dependencies), Snakemake (31) | dat | a record that is checked, choice between storing and computing again | planned, no users yet |
| 6 | LAPACK, SuperLU, MUMPS, UMFPACK | fortnum, fortsparse | no foreign library, one interface for all solvers | large parallel systems stay with MUMPS or PETSc |
| 7 | Slurm | fortsched | same tasks on laptop, Mac and server | no priorities, no users, no jobs over several machines yet |
| 8 | vLLM (79 direct dependencies), llama.cpp | fortai | small enough to read | few models, slower with long texts |
| 9 | gfortran | ffc | path from the first machine code, no foreign code | translates less of Fortran and optimises less. gfortran stays as comparison |
| 10 | restic with S3 or Ceph | fortstor with dat | cost rule, one history for all | young. restic remains the second copy |
| 11 | Linux | FortOS | small and complete | drivers, programs that need all of Linux |

**Better kept public:**

| Part | Choice | Reason |
|---|---|---|
| encryption and connections | OpenSSL, libsodium, OpenSSH, WireGuard | errors stay invisible in tests. Our own needs an outside review before it alone protects anything important |
| large database | PostgreSQL | decades of repaired special cases |
| agreement between machines, until ours has passed the same failures | etcd | rare failures decide |
| CUDA and its compiler | vendor | not open to us. [fortback](https://github.com/lazy-fortran/fortback/blob/main/docs/graphics.md) is to write machine code itself |
| git format | git | everybody uses it |

## Computing

### Fortran, JAX, PyTorch and Warp

| | Fortran with fortgen and fortad | JAX | PyTorch | [Warp](https://nvidia.github.io/warp/) |
|---|---|---|---|---|
| suited for | everything on processors, loops with branches, long production runs | arrays, optimisation, many equal cases at once | learning | particles, meshes, sparse systems, loops with branches on GPUs |
| installed packages | none for generated code | 5 on a processor, 20 with CUDA | 29 with CUDA | 2, with NumPy |
| NVIDIA | CUDA, OpenACC, OpenMP | yes | yes | yes |
| AMD, Apple | Metal in single precision, no tested way for AMD, OpenMP is the likely one | AMD on Linux, Apple experimental | AMD on Linux, Apple | no, kernels run on the processor |
| on a processor | all cores | all cores | all cores | one core |
| precision without a setting | as declared | single | single | single for numbers in the code |
| derivatives | forward, reverse, Hessian products, sparse | forward, reverse, Hessian products, but no reverse mode through `while_loop` | forward, reverse, Hessian products | reverse, forward experimental |
| what it cannot differentiate | refused with a message | mostly error, rounding counts as constant | mostly error, rounding counts as constant | [some cases give a wrong gradient without an error](https://nvidia.github.io/warp/stable/user_guide/differentiability.html) |
| equal bits in a second run | on a processor, with the same program, threads and instruction set | on GPUs [with settings](https://openxla.org/xla/determinism) | [with settings](https://pytorch.org/docs/stable/notes/randomness.html), not across versions | with its deterministic mode |

**Warp in detail.** It translates Python functions to C++ and CUDA, by reverse mode also their derivatives, and shares arrays with JAX and PyTorch without a copy. It brings trees for geometry, meshes, sparse matrices, iterative solvers and finite elements.
Captured programs can be saved and run from C++ without Python. That makes it the best Python option for irregular GPU work. Its limits decide the use:

- A loop with a length known only at run time, whose intermediate values the derivative needs, gives a wrong gradient. So do `*=` and `/=` on arrays in place. The values must be stored by hand.
- No complex numbers, at most four array dimensions, NVIDIA only.

Rule for all tools: every gradient is checked against finite differences, and where two tools can derive the same kernel, against each other.

**Other ways.** Not in the profiles, but possible behind the same C call:

| | For | Reason it is not a profile |
|---|---|---|
| C++ with Kokkos | one source for NVIDIA, AMD and processors, used by large codes | a third language for groups that write Fortran and Python |
| Julia | one language for steering and kernels | an environment of its own, none of the plasma codes below |
| Numba, CuPy | single functions of an existing Python code | no derivatives |
| Fortran `do concurrent`, OpenACC, OpenMP | existing Fortran codes on GPUs | support differs between compilers |
| ifx, Flang, compilers of Cray and AMD | fast code for the machine of a centre | good as second compiler, chosen by the centre |

### Measurements

No language wins everywhere. Method and memory layout matter more.

One explicit step of the heat equation with 65,536 points on the processor of a workstation, compilation excluded, number of threads not stated, from [differentiable-fortran](https://github.com/lazy-fortran/differentiable-fortran):

| | Step | Reverse derivative |
|---|---:|---:|
| Fortran, derivative by hand | 54.8 µs | 175 µs |
| JAX, compiled | 38.9 µs | 258 µs |
| PyTorch, compiled | 84.5 µs | 299 µs |

fortad against Enzyme on small kernels, from [fortad-bench](https://github.com/lazy-fortran/fortad-bench): equal within 10 % for a scalar product with sine, 1.7 to 2.2 times slower for reverse mode of sums and stencils.

Fusion alphas in a stellarator for 10 ms (QA, ARIES-CS, W7-X), from the [comparison in SIMPLE](https://github.com/itpplasma/SIMPLE/blob/main/tools/code_comparison/README.md). The codes use different methods, so the times compare codes, not languages.
The lost fraction of all rows agrees with that of SIMPLE with many more steps within three standard deviations:

| Code | Written in | 1024 alphas, 16 cores of EPYC 7452 | 8192 alphas, RTX 5060 Ti |
|---|---|---:|---:|
| SIMPLE, midpoint, Boozer coordinates | Fortran | 1.1, 1.7, 1.9 s | 1.3, 4.3, 4.1 s |
| ASCOT5, tolerance 1e-8 | C and Python | 130, 207, 173 s | 369, 609, 415 s |
| ESSOS, Dormand-Prince 8 | Python with JAX | 41, 81, 63 s | 118, 224, 165 s |

Per alpha, the small GPU is 3 to 7 times as fast as the 16 cores with SIMPLE, and about 3 times with ESSOS and ASCOT5.

### Choice for a program

| Program | Way |
|---|---|
| many independent equal cases: particles, field lines, surfaces, scans | GPU, one kernel from fortgen or Warp |
| arrays with smooth formulas, optimisation, learning | JAX or PyTorch, or fortgen with fortad |
| one large problem over many machines | MPI in the existing code. JAX for arrays that split evenly |
| large sparse direct solves, branches that differ from case to case, little parallel work | processor |
| existing code that is trusted | unchanged on the processor, sealed as a task. Only its measured hot loop moves to a GPU |
| existing code with GPU support | as its authors deliver it |

### Languages of plasma codes

Share of the largest languages in the public repositories, from the GitHub statistics. The [MILCA](https://github.com/itpplasma/milca) list of quantities and codes names which code delivers what.

| Kind | Codes | Fits as |
|---|---|---|
| Fortran, often with MPI | STELLOPT with VMEC and BEAMS3D (89 %), GPEC (84 %), KAMEL (79 %), SFINCS (78 %), NEO-2 (71 %), GVEC (68 %), GACODE with NEO, CGYRO and TGLF (66 %), GORILLA (61 %), stella (58 %), M3D-C1 (58 %), SIMPLE (51 %), KNOSOS | task on a cluster, NetCDF or own files. Hot loops through fortgen and OpenACC |
| C or C++ | BOUT++ (74 %), VMEC++ (74 %), DREAM (69 %), ASCOT5 (45 % C) | the same, called from Python |
| Python with JAX | DESC, TORAX, ESSOS, MONKES, sfincs_jax | environment with lock file, GPU |
| Python with other parts | SIMSOPT (with C++), FreeGS | steering of other codes |

JOREK, MARS, GENE, ORB5, ASTRA, TRANSP and others give access only on request or by licence and are not counted here. They fit in as sealed programs: hash of the program and its inputs, no redistribution.

## Data

**Delta Lake is right for tables, not for large fields.** It keeps Parquet files and a numbered log of changes. A simulation writes arrays, and those need another form.

| Data | Form | Public tools | Our own |
|---|---|---|---|
| fields, distributions, equilibria | NetCDF-4 or HDF5, never changed, named by their hash | NetCDF library, xarray | fortio, fortstor |
| fields read in small pieces from object storage | Zarr, with versions through [Icechunk](https://github.com/earth-mover/icechunk) | zarr, Icechunk | not planned |
| list of runs, scans, results as numbers | Parquet, with Delta Lake as soon as several write | [delta-rs](https://github.com/delta-io/delta-rs) (2 dependencies, no Spark), DuckDB, Polars | tables above fortstor, planned, readable as Delta Lake |
| changes of many people within seconds | rows in a database | PostgreSQL | the same border |
| meaning and units | IMAS data dictionary | [IMAS-Python](https://github.com/iterorganization/IMAS-Python) | reader above fortio, planned |
| code, inputs written by people, records | text in git | git | git, its packs in fortstor, planned |
| publication | ordinary files with [RO-Crate](https://www.researchobject.org/ro-crate/), DOI | Zenodo | export of dat, planned |

Rules for every option:

- What came from outside is copied at once to a second place. Results with a tested recipe may be deleted when room is needed.
- A table never holds a field, only its hash and some numbers.
- Three places for important data: working disk, second machine, another organisation with protection against deletion.

| Object storage | For | Against |
|---|---|---|
| folder on a disk or cluster | nothing to run | no conditional write between machines, no protection against its user |
| own Ceph | large, proven, S3, files and blocks | many servers and a person who knows it |
| SeaweedFS, RustFS | small to run, Apache licence | younger or fewer maintainers, first tested by us |
| commercial S3 | no work, other building, [conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) on AWS | price of reading, foreign law, account can be closed |
| Azure Blob | the same, one contract with the rest | no S3 |

restic and rclone write to all of them. Conditional writes differ between servers and versions, so a place must pass a test of them before it may keep the names of a project.

## Code

**git is fixed, the forge is an option.** Commits, branches and signed tags live in every copy. Reviews, issues, rights and pipelines live only in the forge and are what binds.

| | For | Against | Use |
|---|---|---|---|
| bare git over ssh | nothing to maintain | no reviews, no issues | few people, second copy of everything |
| Forgejo | one program, own server, yearly version with long support | fewer functions for auditors | own machines, small institute |
| GitLab, own server | code, reviews, pipelines, packages, rights in one | [8 processors and 16 GB](https://docs.gitlab.com/install/requirements/) as a start, monthly updates | institute or company with staff |
| GitHub or gitlab.com | no work, everybody has an account | foreign rules, may lock an account | open source, together with a mirror |

- The pipeline file has a few lines and calls the command that a developer also calls. Then a change of forge costs an afternoon.
- Large files do not go into git. The record names their hash and dat, DVC or a folder keeps them.
- Protected main branch, review by a second person, signed release tags, a mirror in another organisation.
- [fortgit](https://github.com/lazy-fortran/fortgit) is a user interface above git, not a forge.

## Models

| | Hardware | For | Against |
|---|---|---|---|
| llama.cpp | processor, NVIDIA, AMD, Apple | C++, runs everywhere, MIT | fewer users at once |
| vLLM, SGLang | mostly NVIDIA and AMD | many users at once, reading and writing on different machines | 79 and 84 direct dependencies, so only in a sealed image |
| MLX | Apple | large shared memory, one dependency | one vendor |
| fortai | processor, NVIDIA | our own, reads short texts faster | few models. With 16,000 tokens it reads at 55 % and writes at 72 % of the speed of [llama.cpp](https://github.com/lazy-fortran/fortai#measured-serving) |
| hosted | none | strongest models, no hardware | text leaves the house, price per token, versions end |

- Programs see one address with the interface of OpenAI. Behind it a rule chooses: confidential text only to own machines, the rest by quality and price.
- Weights are values with a hash and licence. Text from a hosted model has no recipe and is stored like input of a person.
- One GPU has one owner at a time. Simulations and models share it through the scheduler.

## Chain from source to result

A result is reproducible when each link is named by its hash and a second run on another machine confirms it. All profiles can do this. They differ in how much is proved.

| Link | Public | Our own |
|---|---|---|
| source | signed git commit | the same |
| libraries and compiler | Guix or Nix. Simpler: Apptainer image or uv lock file, both by hash | fo recipes, from the first machine code upwards |
| inputs | hashes in DVC, or a text file with `sha256sum` | dat |
| run | Snakemake above Slurm, in the image, without network | fortsched with sealed jobs. `dat run`, planned |
| record | Snakemake report, [provenance of SLSA](https://slsa.dev/spec/v1.2/build-provenance) for programs | dat, planned, with export to both |
| second run | weekly job on another machine | `dat repeat`, planned |
| publication | Zenodo with RO-Crate | the same, by dat |

| Level of proof | Meaning |
|---|---|
| A | equal bytes on another machine: compilers, tables, runs of the same program with fixed threads and fixed instruction set |
| B | equal within an error that was stated before: GPU, MPI, other program, other kind of processor |
| C | equal statistics: random numbers without a kept seed, scheduling that changes the order |
| none | people, instruments, network, hosted models. The original is kept |

**On an existing cluster with Slurm, without administrator rights:**

1. Code in git, environment as an Apptainer image or lock file, built once and named by its hash.
2. Each job is a script that checks the hashes of its inputs, computes on the local disk, writes to a new folder and renames it at the end.
3. A record per run goes into git, a row per run into a Parquet table. DuckDB answers questions about it.
4. restic copies inputs and records every day to another organisation, results by their cost.
5. dat later replaces steps 2 to 4 with one command. It needs no server and no rights. Slurm stays.

## Professional operation

Certificates such as ISO 27001 are given to an organisation, not to software. The stack has to deliver the evidence, at every level of operation.

| Requirement | Smallest way that holds | Evidence |
|---|---|---|
| who may do what | login through one service with a second factor, rights by group, no shared accounts | list of rights, checked twice a year |
| what happened | log on a machine that its users cannot change | a sample question answered from the log |
| loss | copies in three places, one without deletion | a restore every three months, with time taken |
| known parts | list of all packages with version and licence for each release, automatic warning about known errors | the list is part of the release |
| safe build | built from a commit by a machine, not by a person, signed | provenance of SLSA, a second build with equal bytes |
| updates | test machine first, then one after the other, way back kept | an update taken back once a year |
| failure | who is called, what is switched off first, how long it may take | exercise once a year |
| retention, erasure | class for each project, own key for each project | a project erased by destroying its key |
| person leaves | two people for each service, written instructions | the second one has done it alone |
| support | contract for what must run, our own hands for the rest | named person or company for each part |

[TRUST.md](TRUST.md) says how a part of our own earns its place beside proven ones.
For parts of our own, the missing outside review, the few maintainers and the short history are the largest risks. Therefore each has a public second option, open formats, and no important data exist only in it until both have been used side by side for a year.

## Steps

| Step | Result | Independent of our own parts |
|---|---|---|
| 1 | one real simulation on the shared cluster with image, hashes, record, table and copy in another place | yes |
| 2 | the same task on an own machine and on a rented one, compared by hash, time and price | yes |
| 3 | one kernel from fortgen in Fortran, CUDA, JAX and Warp, with derivatives checked against each other | no |
| 4 | dat takes over record and copies of step 1, the public way keeps running beside it | no |
| 5 | fortsched places the task on own machines, Slurm on the cluster, from one description | no |
| 6 | the first layer on FortOS | no |

Steps 1 to 3 need nothing from the later stages of the architecture and disturb none of them.
