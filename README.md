# Descriptive Statistics | C++ File-Based Analyzer

A small C++ program demonstrating file input, vectors, insertion sort and basic descriptive statistics.

## What it implements

- Read a count followed by a sequence of integers from a text file.
- Maintain an original and a sorted vector.
- Calculate minimum, maximum, arithmetic mean, median and sum.
- Select statistics through an interactive menu.

## Source layout

- [`Statistics_program.cpp`](Statistics_program.cpp) — File parsing, insertion-sort implementation, calculations and menu.

## Getting started

Requires a C++17-compatible compiler. From the repository root:

```bash
g++ -std=c++17 "Statistics_program.cpp" -o stats
./stats
```

Create `numbers.txt` with `5 8 2 9 4 7`, then enter that filename when prompted. The first number is the count.

## Scope and limitations

Use a valid non-empty input file. Mode is not implemented. The current sort is an instructional implementation and requires correction/validation before relying on sorted statistics.
