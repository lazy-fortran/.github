# What helps agents

An agent is as good as the context it gets and as the speed of honest feedback. This page says what our projects contribute, beside
[protection](https://github.com/lazy-fortran/fortos/blob/main/design/SYSTEM.md#ai-agents). Everything here also serves people and runs on Linux.

| Aim | Means | Project |
|---|---|---|
| **right context, few words** | search over words, names, relations and meaning. Passages follow the structure: procedure, section, table, message. Each comes with place, age and origin | the search library above `fortstor`, FortFront for the tree of a program |
| **memory** | runs, decisions and failed attempts as records that can be searched. "Has this been computed, with which result?" is asked before computing | dat |
| **fast feedback** | only affected procedures and tests run again, results come from the cache | fo, ffc, fortsched |
| **messages to act on** | place, rule, cause, possible repair as one record, at most the first errors that matter | FortFront, fortcheck, fo |
| **less to guess** | contracts state what a procedure promises, and a tool proves or tests it. A small language leaves fewer ways to be wrong | fortcheck, fortfuzz, standard |
| **output that is always valid** | a local model may choose only words that the grammar allows at this place. The grammar comes from the standard and is there already | fortgram, fortai |
| **the same operations as a person** | documents, plots and tables are changed by named operations with undo, not by looking at pictures of a window | forthost, FortUI, Forty |
| **several attempts** | each in its own branch, compared by tests, one is kept | `fortstor`, fo, scheduler in fortsched |
| **nothing paid twice** | an answer of a model is a value with the key model, settings and complete input. Repeating a run or a test costs nothing | `fortstor`, Forty |
| **price before the work** | time, money and tokens in one cost model. It also chooses between a small local and a large external model | fortsched, dat |
| **evidence** | a report names the hashes of runs and data behind each number, and they can be run again | dat, tx |
| **private data stays** | models in Fortran on own machines, for search first | fortai |

## Retrieval

Finding passages for a question (retrieval-augmented generation, RAG) has a [design](https://github.com/lazy-fortran/fortos/blob/main/design/STORE.md#search). Our difference to a separate vector database:

- **Never out of date without a word.** Index and data have the same named state. A changed piece is indexed again like a changed source file, only this piece.
- **Relations are exact for code.** Who calls this procedure, what uses this type: the front end knows it, no similarity is needed.
- **One question combines** columns, relations, words and meaning.
- **It is measured.** Each project has a list of real questions with known passages. A method stays only if it improves the share found or needs fewer words.

Words, names and relations come first. Vectors follow if they improve the measured result. A [study of code search](https://arxiv.org/abs/2611.20455) supports this order: much of the lead
of vectors comes from weak word search in the comparison. If a model first adds likely names from the code to the question, word search is as good in all Python tests. The best result
there combines both, so vectors are measured against a word search over whole files with such names, and are added to it rather than replacing it. With the same model, an agent found the right files about equally
often with plain `grep`, a word index or vectors. Search saves words and time, but it does not replace a better model.

## Network

- **A page from the web becomes a value** with address and time. A quotation can then be checked later, and a repeated run reads the same page. The [search engine](ARCHITECTURE.md#first-service) keeps every version of a page, so an agent quotes hash and passage instead of an address that changes.
- **Connections belong to the job**: a list of permitted names, a limit of bytes, a record. The program sees no password: the service that opens the connection adds it.
- **Waiting is cheap.** Many slow answers of models and servers arrive in the one queue of the [system interface](https://github.com/lazy-fortran/fortstd/blob/main/SYSTEM.md).

The parts are HTTP in [fortweb](https://github.com/lazy-fortran/fortweb), the network group of fortstd, and later TLS in `fortcrypt`.

## Order

1. Messages as records and evidence by hash, in FortFront, fo and dat.
2. Search by words, names and relations over code, notes and runs, with the lists of questions. Forty and other agents reach it through MCP.
3. Answers of models and pages as values, so that runs of agents can be repeated.
4. Branches and several attempts, with their price.
5. Output bound to the grammar, vectors for search, both with a local model and only if a measurement on
   [lfortran-bench](https://github.com/lazy-fortran/lfortran-bench) or the lists of questions shows a gain.

Everything works without a model.
