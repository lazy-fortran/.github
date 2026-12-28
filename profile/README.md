# Lazy Fortran

Modern tools and libraries for Fortran, written in Fortran: from a compiler that starts from a few hundred bytes of machine code to editors, documents and
numerical libraries. All of our own code is under the MIT license.

Most projects are young and change quickly. Each README says what works today.

## Tools

| | |
|---|---|
| [fo](https://github.com/lazy-fortran/fo) | builds, tests, checks and formats Fortran projects |
| [ffc](https://github.com/lazy-fortran/ffc) | Fortran compiler with a C mode. It translates itself and GCC 4.0.4 |
| [dat](https://github.com/lazy-fortran/dat) | records where results come from and manages their data |

The [architecture](https://github.com/lazy-fortran/.github/blob/main/ARCHITECTURE.md) says what the whole is to become and where one part ends and the next begins. The [options of the stack](https://github.com/lazy-fortran/.github/blob/main/STACK.md) compare public, own and hosted parts. The [design of the toolchain](https://github.com/lazy-fortran/.github/blob/main/TOOLCHAIN.md) shows how the parts fit together, what is planned and what is missing.

## Libraries

| | |
|---|---|
| Language | [standard](https://github.com/lazy-fortran/standard), [FortFront](https://github.com/lazy-fortran/fortfront), [fortgram](https://github.com/lazy-fortran/fortgram), [fortplate](https://github.com/lazy-fortran/fortplate), [fortrt](https://github.com/lazy-fortran/fortrt), [fortstd](https://github.com/lazy-fortran/fortstd) |
| Numerics | [fortnum](https://github.com/lazy-fortran/fortnum), [fortfem](https://github.com/lazy-fortran/fortfem), [fortsparse](https://github.com/lazy-fortran/fortsparse), [fortad](https://github.com/lazy-fortran/fortad), [fortsym](https://github.com/lazy-fortran/fortsym) |
| Data and plots | [fortio](https://github.com/lazy-fortran/fortio), [fortplot](https://github.com/lazy-fortran/fortplot) |
| Interfaces | [fortui](https://github.com/lazy-fortran/fortui), [fortweb](https://github.com/lazy-fortran/fortweb), [fortmcp](https://github.com/lazy-fortran/fortmcp) |

## Systems

[FortOS](https://github.com/lazy-fortran/fortos) is an operating system in Fortran, bootstrapped from machine code. [FortHDL](https://github.com/lazy-fortran/forthdl) describes
hardware in Fortran, and [fortcpu](https://github.com/lazy-fortran/fortcpu) is a processor written with it.
