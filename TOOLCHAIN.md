# Design of the Lazy Fortran toolchain

One command, small parts, one front end for all. The structure follows the Go tools and the libraries of Clang, the guarantees follow SPARK. This file owns the
borders between the projects of the toolchain and their common order of work, inside the [architecture](ARCHITECTURE.md) of the whole stack. Each repository plans only its own steps and links here.

## Parts

| Project | One task | Uses |
|---|---|---|
| [standard](https://github.com/lazy-fortran/standard) | syntax of every Fortran edition, later of C, and the numbered rules in our own words | fortgram |
| [fortgram](https://github.com/lazy-fortran/fortgram) | describes grammars in Fortran | |
| [FortFront](https://github.com/lazy-fortran/fortfront) | understands Fortran: tokens, tree, names, types, rules of the standard, contracts as syntax | code generated from standard |
| [fortcheck](https://github.com/lazy-fortran/fortcheck) | judges programs: safety, contracts, complete cases, performance | FortFront |
| [fortfmt](https://github.com/lazy-fortran/fortfmt) | formats source: text in, text out | tokens of FortFront |
| [fortfuzz](https://github.com/lazy-fortran/fortfuzz) | random input and programs, small examples for failures | fortgram |
| [ffc](https://github.com/lazy-fortran/ffc) | translates Fortran and C | FortFront |
| [fortrt](https://github.com/lazy-fortran/fortrt) | runtime library, also for other compilers, and C library for the C mode | |
| [fortstd](https://github.com/lazy-fortran/fortstd) | standard library for programs | fortrt |
| [fortplate](https://github.com/lazy-fortran/fortplate) | expands Fortran 2028 templates until compilers have them | |
| [fo](https://github.com/lazy-fortran/fo) | the command: build, test, check, format, profile, documentation, dependencies, editors, agents | fortsched, FortFront, fortcheck, fortfmt, fortfuzz. Starts compilers as programs |
| [fortsched](https://github.com/lazy-fortran/fortsched) | build graph, tasks, claims, choice of place and workers. Its cache moves to fortstor, and the program that uses fortsched supplies it | fortstd, fortweb |
| [dat](https://github.com/lazy-fortran/dat) | origin, repetition and publication of results, and the service for several machines | fortstor, fortsched, fortstd |
| [fortcov](https://github.com/lazy-fortran/fortcov) | reports of code coverage | |
| [fortcache](https://github.com/lazy-fortran/fortcache) | cache of compiler results: key and stored files of one call of a compiler | fortsched |
| [fpm-cache](https://github.com/lazy-fortran/fpm-cache) | the same cache as a compiler wrapper for fpm and CMake | fortcache |
| [fortstor](https://github.com/lazy-fortran/fortstor), begun | all [storage](STORAGE.md): values, sorted maps of values and names, folders, history, places | |

Columns, indices and SQL above the store begin only when fo or dat needs them, as libraries of their own. What all this does for agents is in [AI.md](AI.md).

C enters in ffc, beside FortFront. fo, fortcheck, fortfmt and fortad need Fortran only, so FortFront stays free of C.

```
Fortran → FortFront (tokens, tree, names, types) → src/fortran ─┐
                                                                ├→ IR → src/back → machine code, WebAssembly, LLVM IR
C       → src/c     (tokens, tree, names, types) ───────────────┘
          grammars of both from standard with fortgram
```

| Shared by Fortran and C | Separate |
|---|---|
| generator of parsers (fortgram), intermediate representation, optimisation, machine code, object files, debug information, exact arithmetic, preprocessor with one token set per language | grammar, tree, types, checks of the language |

| Question | Place |
|---|---|
| Does the standard define it? | FortFront |
| Is it about risk, contracts or speed? | fortcheck |
| Is it about machine code? | ffc |
| Is it about files, projects, tests? | fo |
| Does a translated program need it because of the language? | fortrt |
| Is it a useful addition to the language? | fortstd |

A new repository needs two real users or a clearly separate subject. Commands have short names (`fo`, `ffc`, `dat`, `tx`), libraries begin with `fort`.

## Rules

1. Dependencies point one way. FortFront knows nothing of ffc, ffc nothing of fo and fortcheck.
2. What the standard defines is generated. Expansion of macros, checks and optimisation are written.
3. The tree does not change after parsing. Types and findings stand in tables beside it.
4. The procedure is the unit of work. Only what a change affects is done again.
5. Results are stored under the hash of their content, never under a folder or a time.
6. Every place with a risk is proven, checked while the program runs, or marked. No place is passed over in silence.
7. The bootstrap from machine code needs FortFront, ffc and fortrt only. Neither fortcheck nor a solver nor fo take part.
8. Every project also builds with gfortran, so that results can be compared.
9. First correct, then fast by measurement.
10. When a new part gives the results of the old one, the old one is deleted in the same step. Git is the archive.
11. License MIT.

## Interfaces

These are hard to change later, so each has one owner and one description.

| Interface | Owner | Content |
|---|---|---|
| tree | FortFront | integers in arrays, nodes named by number, functions for access. Later parsers fill the same tree |
| module interface | FortFront | the module as Fortran text without what its users cannot see: public names, types, contracts, later the effects of procedures. If it is unchanged, users of the module are not translated again |
| messages | FortFront | one record: place, rule, cause, possible repair. The same for ffc, fortcheck and fo |
| proven places | fortcheck | file with the hash of the source and of the module interfaces used. ffc leaves out the run-time checks of these places, and ignores the file if a hash differs |
| intermediate representation | ffc | the same for Fortran and C, independent of the processor |

**fo and compilers.** fo starts ffc like gfortran and Flang. It gives source, options and folders for modules and cache. It receives object file, module interface, list of
files read and messages. fo decides which files are translated, ffc which procedures in a file.

**One cache for all builds.** fo, fpm and CMake use fortcache, so a file that one of them compiled is there for the others and in every folder.

- The key has the source and all files it reads by content, the compiler, its options and the module files used. Folders do not enter it.
- `__FILE__` and debug information contain folders. They are mapped to names relative to the project. Where the compiler cannot do this, the folder is part of the key.
- A result gets its name by a rename after it was written completely, and every reader checks the hash.

**fo and fpm.** Every project also builds with fpm alone. What fo does better goes to fpm in small pieces: first the open corrections, then selection of affected tests and reuse of
their results.

**fo and checks.** fortcheck and fortfmt are linked into fo, so there is one program to install.

| Command | Checks |
|---|---|
| `fo build` | those of the compiler. In strict projects fortcheck has to pass |
| `fo test` | certain errors in changed files, then affected tests |
| `fo check` | build, all of fortcheck, affected tests, only new findings |
| `fo lint` | fortcheck alone, with all details |
| commit | format, certain errors in changed files |

A check runs without being asked only if false alarms are practically excluded.

## Speed of the test loop

Seconds from an edit to the test result, median of three, in a project of 200 units and 20 tests that [a script](https://github.com/lazy-fortran/fo/blob/main/bench/loop.py) writes in each language. Ryzen with 32 threads, December 2026.

| | fo | Go | Rust | fpm |
|---|---|---|---|---|
| first build and all tests | 0.69 | 3.91 | 1.47 | 0.67 |
| nothing changed | 0.03 | 0.13 | 0.02 | 0.02 |
| body of a tested unit | 0.26 | 0.23 | 0.30 | 0.21 |
| body of the unit all others use | 0.28 | 0.33 | 0.30 | 0.21 |
| new procedure in that unit | 0.28 | 0.35 | 0.34 | 0.28 |
| back to the first state | 0.18 | 0.12 | 0.31 | 0.26 |

fo and fpm use gfortran with their own default options. fpm runs all tests after every edit and builds only the units that a test uses. An edit should give its result within 0.1 s.

The same with 1,500 units and 100 tests. fo has been measured for two rows so far:

| | fo | Go | Rust | fpm |
|---|---|---|---|---|
| first build and all tests | | 8.98 | 9.98 | 1.83 |
| nothing changed | 0.12 | 0.56 | 0.02 | 0.13 |
| body of a tested unit | 0.66 | 0.69 | 1.69 | 0.77 |
| body of the unit all others use | | 1.51 | 1.66 | 0.74 |
| new procedure in that unit | | 1.52 | 1.88 | 0.77 |
| back to the first state | | 0.60 | 1.86 | 0.79 |

## Order

Done: steps 1, 2 and 4. In step 3 fo uses the cache, fpm waits for its maintainers and CMake is open. In step 5 only fortad has not changed yet. In step 6 fortcheck and
fortfmt are part of fo, and the old analysis and fluff are gone. Of step 7, ffc translates C and Fortran to WebAssembly.

At most one large step is open at a time. [GCC and Linux](https://github.com/lazy-fortran/fortos/blob/main/design/C.md) from machine code is worked on inside FortOS beside them.

1. Sound base: all repositories green with one [shared CI workflow](https://github.com/lazy-fortran/fo/blob/main/.github/workflows/check.yml) that runs the last tested fo.
2. `fo update --pins` raises the pins of all repositories in the order of their dependencies, `fo test --users` tests the users of a library before it lands. All repositories on one version of each library.
3. fortcache for fo, fpm and CMake.
4. Terminal, network and processes in the [system interface](https://github.com/lazy-fortran/fortstd/blob/main/SYSTEM.md) of fortstd, with fortui and fortweb as first users.
5. FortFront beyond Core with comments, contracts and the interfaces above. fo and fortad change to it.
6. fortcheck with the findings of the old analysis, and fortfmt. fo made smaller: one build graph, continuous testing on the ordinary cache.
7. ffc: system calling convention, object files, debug information, Fortran beyond Core, OpenMP with a library of its own in fortrt for programs without LLVM. C parser generated from the standard.

Beside these steps, in small parts: fortfuzz with random input for the readers of fortstd, and fortstor, whose [disk format](https://github.com/lazy-fortran/fortstor/blob/main/FORMAT.md) is written. The library follows.

Documentation: fo writes it. [fdoc](https://github.com/lazy-fortran/fdoc) reads projects of FORD and shares no code with fo yet. One of the two keeps the
work after step 6, when both can use the new FortFront.

## Gaps compared with other languages

| Missing | Example | Place | Priority |
|---|---|---|---|
| debug information | C, C++ | ffc | high |
| messages with cause and repair | Rust | FortFront, fortcheck | high |
| all cases handled, no error ignored | Rust, Kotlin | fortcheck | high |
| profiler as one command | Go | fo | high |
| translation for another system with one option | Go, Zig | ffc, fo | high |
| generic procedures | C++, Rust | ffc, fortplate until then | medium |
| rename, completion, definition | C# | fo on FortFront | medium |
| tests of conformity for each edition | Ada | standard | medium |
| packages with checksums and security notices | Rust, Go | fpm registry, fo | medium |
| ranges and units of numbers | Ada | fortcheck | medium |
| many waiting tasks | Go, Kotlin | fortstd | later |

Not planned: garbage collection, a virtual machine, macros that change the language, exceptions, a C++ compiler.
