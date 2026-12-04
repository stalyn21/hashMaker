# hashMaker: how long it takes to find a proof-of-work nonce

**[Versión en español](README.es.md)**

> **Archived.** A course exercise from May 2020, kept as it was written. The code still compiles and runs, but the measurements have the problems listed in [Known issues](#known-issues), so the graphs should not be read as a benchmark.

In a proof-of-work blockchain, a block is accepted when its hash starts with a given number of zeros (the *difficulty*). The only way to get there is to keep changing a field of the block, the *nonce*, and hash again. This exercise ran that search with three different hash functions and timed it at difficulties 1 to 5.

## The three programs

| Folder | Hash function | What the search changes | Difficulty |
|---|---|---|---|
| [`bruteForce/`](bruteForce/code) | Teaching hash written by Prof. Oscar Chang for the course (20 hex digits, not cryptographic) | One random printable character at a random position of a 20-character nonce field | Leading hex zeros; fixed at 5 in the code |
| [`keccak/`](keccak) | Keccak-256 | A counter (`nonce = 1, 2, 3…`) | Leading hex zeros; grows by one every 3 blocks |
| [`setTransaction/`](setTransaction) | The hashing algorithm of [Rytisgit/Hashing](https://github.com/Rytisgit/Hashing) | A counter, over 5 sets of transactions | Leading `0` characters in a 64-symbol alphabet |

All three are brute-force searches: what really changes between them is the cost of each hash function and how likely each hash is to start with zeros.

## Build and run

Each program is built and run from its own folder (Linux, g++):

```bash
cd bruteForce/code && g++ -O2 bruteForce.cpp -o bruteForce && ./bruteForce   # reads blockchain_0.txt
cd keccak && g++ -O2 *.cpp -o keccak && ./keccak
cd setTransaction && g++ -O2 setTransaction.cpp -o setTransaction && ./setTransaction
```

Checked in 2026 with GCC 16: all three compile without warnings and run. `bruteForce` and `keccak` finish in about 10 seconds; `setTransaction` keeps mining for many minutes (stop it with Ctrl+C). Some of the program output is in Spanish.

## Results from 2020

The times were typed by hand into [`images/graphic.py`](images/graphic.py), which draws the graphs (about 10 runs per difficulty, average, logarithmic scale).

| Brute force | Keccak | Set Transaction |
|---|---|---|
| ![Brute force](images/bruteForce.png) | ![Keccak](images/keccak.png) | ![Set Transaction](images/setTransaction.png) |

![The three together](images/comparativeAlgorithms.png)

## Known issues

Found when the repository was reviewed in 2026. The code and data were left as they were.

**In the data (`images/graphic.py`):**
- Brute force, difficulty 4: `4,000` was meant to be `4.000`, but in Python it is two values, `4` and `0`. That row has 11 values instead of 10, and its average is 4.065 s instead of 4.472 s.
- Brute force and Keccak at difficulty 1 share 5 identical times (0.001236, 0.000148, 0.001646, 0.000633, 0.000332): likely copied from one row to the other.
- Set Transaction, difficulties 2 and 3: the last value of both rows is `0.06745`, the last value of difficulty 1. At difficulty 3 it sits next to values of 20–300 s, so it looks like a filler.

**In the measurements:**
- In `keccak/main.cpp`, `t0` is reset for every block, so the time printed for each difficulty is that of a single block, not of the three.
- The difficulties are not comparable: one leading zero is 1 chance in 16 for a hex hash and 1 in 64 for the Set Transaction alphabet.
- Each program times something different (printing included in some), with a single process and `clock()`.

**In the code:**
- `bruteForce` prints `noce: ` with no value: the nonce is kept in a `char[1]` without a terminating zero, which is also undefined behavior.

## Authors

Developed by **Stalyn Chancay**, **Bryan Chamorro** and **Jaime Astudillo** for the course taught by **Prof. Oscar Chang, PhD**, in 2020.

## Third-party code

Most of the code was adapted from other people's work:

| Files | Origin | License |
|---|---|---|
| `bruteForce/code/` | Course material by Prof. Oscar Chang (April 2020), modified by the authors | Not stated |
| `keccak/keccak.cpp`, `keccak/keccak.h` | [Stephan Brumme's hash library](https://create.stephan-brumme.com/hash-library/), changed by peakstack | zlib-style, see the file header |
| `keccak/block.*`, `keccak/blockchain.*`, `keccak/main.cpp` | [peakstack/Simple-Blockchain](https://github.com/peakstack/Simple-Blockchain), adapted | MIT |
| `setTransaction/` | [Rytisgit/Hashing](https://github.com/Rytisgit/Hashing) and [Rytisgit/BlockChain](https://github.com/Rytisgit/BlockChain) by Rytis Petronis, adapted | Not stated |

Because part of the code has no stated license, this repository does not add one: each file keeps the terms of its original author.

## References

The links collected during the course are in [`info/links.txt`](info/links.txt). Keccak specification: [keccak.team](https://keccak.team/keccak_specs_summary.html).
