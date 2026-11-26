# `aoc` — Advent of Code Runner for Onyx

A zero-boilerplate Advent of Code runner package for [Onyx](https://onyxlang.io) powered by compile-time procedure tags (`@aoc.part1`, `@aoc.part2`) and `#package_parameters` (`--param`).

## Features

- **Zero boilerplate**: Tag your part procedures with `@aoc.part1` and `@aoc.part2`, then call `aoc.run()` in `main`.
- **CLI-driven configuration**: Select day, part (`1`, `2`, or `0` for both), test vs. real input, input directory, and benchmarking via Onyx `--param` flags.
- **Flexible input resolution**: Supports part-specific and shared day files, as well as both unpadded (`day1`) and zero-padded (`day01`) filenames.
- **Polymorphic return types**: Return `i32`, `i64`, `u32`, `u64`, or `str` from your solution procedures.
- **Machine-parseable output**: Prints clean `Part <N>: <result>` lines to `stdout` and optional timing information to `stderr`.

## Installation

Add the package to your Onyx project using `onyx pkg`:

```bash
onyx add https://github.com/pigeonowo/aoc_onyx
```

Then load your packages in your solution file (or `#load "../module"` when working directly inside this repository).

## Quick Start

Create a daily solution file (e.g. `src/day1.onyx`):

```onyx
#load "./lib/packages"

use aoc
use core.conv
use core.os
use core.string

main :: () {
    aoc.run();
}

@aoc.part1
(input_file: str) -> i32 {
    contents := os.get_contents(input_file);
    defer delete(&contents);

    total: i32 = 0;
    for line in str.split_iter(contents, '\n') {
        trimmed := str.strip_whitespace(line);
        if trimmed.count == 0 do continue;
        total += cast(i32) conv.parse_int(trimmed);
    }
    return total;
}

@aoc.part2
(input_file: str) -> i64 {
    contents := os.get_contents(input_file);
    defer delete(&contents);

    product: i64 = 1;
    for line in str.split_iter(contents, '\n') {
        trimmed := str.strip_whitespace(line);
        if trimmed.count == 0 do continue;
        product *= conv.parse_int(trimmed);
    }
    return product;
}
```

## Running Solutions

```bash
# Run Day 1, Part 1 using test input
onyx run --param 'aoc.day=1' --param 'aoc.part=1' --param 'aoc.test=true' src/day1.onyx

# Run Day 1, Part 2 using test input
onyx run --param 'aoc.day=1' --param 'aoc.part=2' --param 'aoc.test=true' src/day1.onyx

# Run both parts using real input with timing on stderr
onyx run --param 'aoc.day=1' --param 'aoc.part=0' --param 'aoc.test=false' --param 'aoc.bench=true' src/day1.onyx
```

### Example Output

`stdout`:
```text
Part 1: 725
Part 2: 6000000000
```

`stderr` (when `aoc.bench=true`):
```text
Part 1 elapsed: 35.125us
Part 2 elapsed: 24.094us
```

## Package Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `aoc.day` | `u32` | `1` | Target Advent of Code day (`1`–`25`). |
| `aoc.part` | `u32` | `1` | Part to run: `1`, `2`, or `0` to run both sequentially. |
| `aoc.test` | `bool` | `false` | Use `test_input_*` files when `true`, `input_*` when `false`. |
| `aoc.input_dir` | `str` | `"./inputs"` | Directory containing input files. |
| `aoc.bench` | `bool` | `false` | Print monotonic execution duration to `stderr`. |

## Input File Convention

For a given `day` (`N`) and `part` (`P`), with `prefix` set to `test_input` (when `aoc.test=true`) or `input` (when `aoc.test=false`), the runner checks the following paths in order and uses the first match:

1. `<input_dir>/<prefix>_day<N>_part<P>.txt`
2. `<input_dir>/<prefix>_day0<N>_part<P>.txt` *(when `N < 10`)*
3. `<input_dir>/<prefix>_day<N>.txt`
4. `<input_dir>/<prefix>_day0<N>.txt` *(when `N < 10`)*

If no matching file is found, an error message with the expected path is printed to `stderr` and the process exits with status code `1`.

## Supported Return Types

Tagged procedures must accept `(input_file: str)` and return one of:

- `i32`
- `i64`
- `u32`
- `u64`
- `str`
