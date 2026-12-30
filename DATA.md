# Data in memory

Rules for the layout of data in all projects, from the kernel to the office programs, and what they change. [STORAGE.md](STORAGE.md) covers data on disks.
Each number below was measured in December 2026 on one core of a Ryzen 9 5950X, unless another source is named.

## Limits of speed

| Limit | Sign | Remedy |
|---|---|---|
| computing | the time per byte is far above that of a copy | several values in one number, vector instructions, less precision, constants moved out of the loop |
| bandwidth | the time grows faster than the data as soon as they leave the cache | finish a small part completely, write it once |
| waiting for memory | many small records far apart, chains of links | the fields that a loop reads stand next to each other |

One example of each:

| Work | Before | After |
|---|---|---|
| translucent colour over 1920 x 1080, translated by ffc | 44.9 ms, one channel at a time | 5.9 ms, four channels in one 64-bit integer, same result |
| eight translucent layers over 3840 x 2160, eight copies at once, so that each has about 4 MB of cache | 105 to 119 ms, layer after layer | 36 to 39 ms, tile after tile |
| choice of the next process in FortOS | 32 records, 13,304 bytes apart, for one number each | 32 numbers in two cache lines, planned |

Tiles gain nothing while everything fits into the cache: the same eight layers over 1920 x 1080 on an idle processor take 3.6 ms by layers and 3.9 ms by tiles. So each change is measured with little cache as well.

## Rules

1. **Start from the loop.** The loop that runs most often decides the layout. Fields that it does not read leave its record.
2. **Numbers instead of addresses.** Records refer to each other by position in an array. The same data then lie in common memory, go to a file or over a network without a translation.
3. **One array for each kind.** A loop over one kind needs no branch per element.
4. **Arrays of fields** (SoA) if a loop reads few fields of many elements: boxes, states, points. **Arrays of records** (AoS) if it reads all fields of one element: a shape to paint, an operation of the compiler, a pixel.
5. **Texts in one buffer** with position and length. No allocation for each element.
6. **No allocation in a repeated loop.** Memory of the last picture, message or procedure is used again.
7. **The smallest type that holds the value.** Colours and coverage 8 bits, positions 16 bits relative to a start, weights 8 bits. A reduced precision states its largest error, and a test checks it.
8. **What did not change is not computed.** Every result has a number or a hash of its inputs.
9. **One writer for each cache line** as soon as several cores work.
10. **Measured.** A change of layout lands with the time before and after. One without a gain is dropped.

## Changes

| Project | Today | New | Step |
|---|---|---|---|
| [fortos](https://github.com/lazy-fortran/fortos), processes | one record of 13,304 bytes for each process, 12,000 of them for the tables of its spaces. Each turn goes through all records several times | state of all processes in an array of its own, a set of waiting processes for each reason, tables of spaces apart | [D3](https://github.com/lazy-fortran/fortos/blob/main/ROADMAP.md#d3-memory-and-queues-kernel) |
| fortos, queues | bytes are copied into the kernel and out again | ring in common memory, the kernel only wakes a sleeping partner | [D3](https://github.com/lazy-fortran/fortos/blob/main/ROADMAP.md#d3-memory-and-queues-kernel) |
| [fortgfx](https://github.com/lazy-fortran/fortgfx), painter | each shape is tried for each part of the picture, colours as real numbers, one pixel at a time | elements sorted into rows of tiles, integers, whole rows, hidden parts left out | [G1 to G3](https://github.com/lazy-fortran/fortgfx/blob/main/PLAN.md) |
| fortgfx, letters | 152 bytes for each letter, 4 bytes for each pixel of its shape | runs with 8 bytes for each letter, 1 byte for each pixel | [G4](https://github.com/lazy-fortran/fortgfx/blob/main/PLAN.md) |
| [fortui](https://github.com/lazy-fortran/fortui), nodes | one record for all kinds with 51 fields, among them 7 allocated ones, copied when it is added | short record for all, special fields in one array for each kind, texts in one buffer | [L](https://github.com/lazy-fortran/fortui/blob/main/PLAN.md) |
| [fortback](https://github.com/lazy-fortran/fortback), operations | records of 24 bytes in one array, good for reading in order. Values have no number | the same array, values numbered, blocks and uses in arrays beside it | [B1](https://github.com/lazy-fortran/fortback/blob/main/PLAN.md) |
| [fortfront](https://github.com/lazy-fortran/fortfront), tree and names | nodes in one array with positions, names in one buffer. Symbols have about 60 fields | tree stays. Fields that only declarations need leave the symbol, if the time for ffc itself falls | after B4 |
| [fortstor](https://github.com/lazy-fortran/fortstor) | contents by hash in sealed packs, maps in sorted pages, never changed in place | stays. Time for a search in the index measured with little cache | with its step 3 |
| [fortsched](https://github.com/lazy-fortran/fortsched), tasks | record with allocated texts for each task | texts in one buffer, states in an array of their own, if 10,000 waiting tasks show a gain | with its next change |
