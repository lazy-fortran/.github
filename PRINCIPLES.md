# Engineering principles

Most code in our projects is written by AI agents, and contributions written
by people or with any tool are equally welcome. These rules keep the code
robust, auditable and cheap to review.

## Trust

- People review a small set of trusted inputs: requirements, architecture and
  interface contracts, formulas taken from papers or books, and the
  statements of formal theorems.
- Everything derived from them is checked by machines: proof kernels, two
  independent computer algebra engines, reference implementations, tests of
  generated code against exact or interval evaluation of the same formula,
  convergence and conservation checks, comparisons with independent codes.
- A result is a candidate until a test or second engine confirms it
  (checked), a proof kernel accepts it (proved), or a public formal-proof
  registry accepts it (registered). Each repository's `PLAN.md` records these
  levels.
- Maintainers turn review findings into automated checks or rules in
  `AGENTS.md`.

## Review

- Maintainers run an independent review of every pull request by a fresh AI
  agent without the author's context and post its result as a comment.
- People review:
  - changes to architecture and interface contracts
  - formulas and theorem statements against their sources
  - high-risk changes, labelled `high-risk` by the author or reviewer: secrets
    and authentication, deletion or migration of data, payments, new shared
    mutable state or synchronisation, external publication, and code whose
    output is cited as a verified result
  - a small random sample of other changes, for style and conventions

## Process

- One pull request per change, squashed. `fo test` passes before it lands
  after CI passes.
- A pull request shows its evidence: a passing test, a run log or a figure.
- Each repository plans its work in `PLAN.md`. Issues are for bug reports and
  feature requests. Proposals to adopt a third-party tool or dependency are
  declined.

## Dependencies

- Code uses its language's standard library and code we own. `golang.org/x`
  counts as a dependency, not as standard library.
- A needed third-party component is either rewritten cleanly or forked and
  vendored into the repository, with its origin recorded in `THIRD_PARTY.md`
  and tests that compare it with an independent reference.
- Exempt are compiler runtimes, BLAS and LAPACK, MPI, OpenMP, HDF5 and NetCDF
  as system libraries, and the platform SDKs of iOS, Android and browsers.
- Front-end runtime libraries are vendored. Build tools such as the
  TypeScript compiler are development-only and pinned in a hashed lockfile.
- Toolchains are pinned by checksum where they can be downloaded, otherwise
  their version is recorded in the build log. Releases are reproducible from
  the pinned set.

## Languages and interfaces

- Fortran for everything we write: numerics, command-line tools, servers and
  user interfaces. Closed-form expressions evaluated per point, such as
  metric coefficients or element kernels, are generated with
  [fortsym](https://github.com/lazy-fortran/fortsym) instead of written by
  hand.
- Another language only where a platform demands it, as thin as possible:
  JavaScript in browsers, Swift or Kotlin on telephones. Existing Go programs
  stay until a Fortran part replaces them.
- Python for scripts and for separate machine-learning worker processes.
  Python is never a build or runtime dependency of a library or server.
- Components in one process call each other through the C ABI (Fortran
  `bind(C)`). Separate processes use HTTP/JSON for control and HDF5,
  NetCDF or a binary record format documented in the repository for bulk
  data. HPC jobs use MPI.

## Code shape

- Source files below 500 lines (hard limit 1000) and functions below 50 lines
  (hard limit 100). Generated files are exempt.
- Input is validated at boundaries. Interfaces stay small. Wrappers that only
  forward a call are avoided, except bindings between languages. Comments say
  why.
- Tools run fully offline unless their purpose is networking, collect no
  telemetry, and keep secrets in the operating system's credential store or an
  environment variable, never in tracked files.
