# Push Swap

> An adaptive stack-sorting program developed as part of the **42 Common Core** curriculum.

[![42 Project](https://img.shields.io/badge/42-Project-000000?style=flat-square&logo=42)](https://42.fr/)
![Language](https://img.shields.io/badge/language-C-blue?style=flat-square)
![Build](https://img.shields.io/badge/build-Makefile-brightgreen?style=flat-square)

Push Swap sorts a sequence of unique integers using two stacks and a restricted set of operations. The goal is not only to produce a correct result, but to generate the shortest practical sequence of instructions.

This implementation adds an adaptive strategy layer that measures how disordered the input is and selects an appropriate sorting approach automatically.

## Table of Contents

- [How It Works](#how-it-works)
- [Key Features](#key-features)
- [Available Operations](#available-operations)
- [Sorting Strategies](#sorting-strategies)
- [Adaptive Selection](#adaptive-selection)
- [Project Architecture](#project-architecture)
- [Build and Run](#build-and-run)
- [Command-Line Options](#command-line-options)
- [Checking the Result](#checking-the-result)
- [Benchmark Mode](#benchmark-mode)
- [Input Validation](#input-validation)
- [Project Structure](#project-structure)
- [Example Performance](#example-performance)
- [What I Learned](#what-i-learned)
- [Contributors](#contributors)
- [Educational Notice](#educational-notice)

## How It Works

The program starts with all integers in stack `a`, while stack `b` is empty.

```text
Initial state

stack a          stack b
┌───────┐        ┌───────┐
│   4   │        │       │
│   1   │        │       │
│   3   │        │       │
│   2   │        │       │
└───────┘        └───────┘
```

It then prints a sequence of legal instructions to standard output. Applying those instructions must leave stack `a` sorted in ascending order and stack `b` empty.

```mermaid
flowchart LR
    A[Command-line input] --> B[Validation and parsing]
    B --> C[Linked-list stack creation]
    C --> D[Disorder calculation]
    D --> E{Strategy selector}
    E -->|Small input| F[Specialized small sort]
    E -->|Low disorder| G[Simple sort]
    E -->|Medium disorder| H[Chunk sort]
    E -->|High disorder| I[Binary radix sort]
    F --> J[Operation stream]
    G --> J
    H --> J
    I --> J
```

## Key Features

- Two-stack sorting using the complete Push Swap instruction set
- Adaptive algorithm selection based on the input's inversion ratio
- Specialized constant-size routines for two to five values
- Chunk-based sorting for medium-disorder inputs
- Binary radix sorting for highly disordered inputs
- Optional manual strategy selection from the command line
- Built-in benchmark reporting with per-operation statistics
- Support for separate arguments and one quoted argument string
- Validation for duplicates, malformed values, and integer overflow
- Dynamic stack implementation using linked lists
- Compilation configured with `-Wall -Wextra -Werror`

## Available Operations

| Instruction | Effect |
|---|---|
| `sa` | Swap the first two elements of stack `a` |
| `sb` | Swap the first two elements of stack `b` |
| `ss` | Perform `sa` and `sb` simultaneously |
| `pa` | Push the first element of `b` onto `a` |
| `pb` | Push the first element of `a` onto `b` |
| `ra` | Rotate stack `a` upward |
| `rb` | Rotate stack `b` upward |
| `rr` | Perform `ra` and `rb` simultaneously |
| `rra` | Reverse-rotate stack `a` |
| `rrb` | Reverse-rotate stack `b` |
| `rrr` | Perform `rra` and `rrb` simultaneously |

## Sorting Strategies

### Small Sort

Inputs containing up to five values use dedicated routines:

- Two values: one conditional swap
- Three values: direct handling of all possible orderings
- Four values: move the minimum to `b`, sort three, then restore it
- Five values: move the minimum to `b`, sort four, then restore it

These fixed-size cases avoid unnecessary general-purpose processing.

### Simple Sort

The simple strategy applies a stack-compatible bubble sort. It is mainly useful for small or nearly sorted inputs and has quadratic worst-case behavior.

### Medium Sort

The medium strategy:

1. Creates a sorted copy of the input.
2. Assigns each stack node a normalized index.
3. Divides the index range into chunks.
4. Pushes matching values from `a` to `b`.
5. Rotates lower-half chunk values inside `b` to improve placement.
6. Restores values to `a` from the highest index downward.

The implementation uses a chunk size of `15` for inputs up to 100 values and `35` for larger inputs.

### Complex Sort

The complex strategy uses least-significant-bit binary radix sort over normalized indexes.

For each bit:

- Values with a `0` bit are pushed to stack `b`.
- Values with a `1` bit are rotated in stack `a`.
- All values in `b` are pushed back to `a`.

Because indexes range from `0` to `n - 1`, negative values and large integer gaps do not affect the radix logic.

## Adaptive Selection

The default mode calculates the proportion of inverted pairs:

```text
disorder = inverted pairs / total pairs
```

It then selects a strategy using these rules:

| Input condition | Selected strategy |
|---|---|
| 2–5 values | Specialized small sort |
| Disorder below 20% | Simple sort |
| Disorder from 20% to below 50% | Medium chunk sort |
| Disorder of 50% or more | Binary radix sort |

This allows the program to avoid treating a nearly sorted sequence the same way as a random one.

## Project Architecture

The core data structures are linked-list stacks:

```c
typedef struct s_node
{
    int             value;
    int             index;
    struct s_node   *next;
}   t_node;

typedef struct s_stack
{
    t_node  *top;
    t_node  *bottom;
    int     size;
    char    name;
}   t_stack;
```

Each node stores its original integer value and a normalized index used by the medium and complex strategies. Each stack tracks its top, bottom, size, and name.

## Build and Run

### Requirements

- A C compiler such as `cc`, `gcc`, or `clang`
- GNU Make
- A compatible Libft source tree inside `libft/`
- A Unix-like operating system

> The Makefile expects Libft to build as `libft/libft.a`.

### Clone

```bash
git clone https://github.com/qusai-r03/Push_Swap.git
cd Push_Swap
```

### Compile

```bash
make
```

This creates the executable:

```text
push_swap
```

### Cleanup

```bash
make clean     # Remove object files
make fclean    # Remove object files and the executable
make re        # Rebuild the project from scratch
```

### Run

Numbers can be passed as separate arguments:

```bash
./push_swap 4 67 3 87 23
```

Or as a single quoted string:

```bash
./push_swap "4 67 3 87 23"
```

Example:

```bash
./push_swap 2 1 3
```

Output:

```text
sa
```

## Command-Line Options

Options must appear before the numbers.

```text
./push_swap [options] <integers>
```

| Option | Description |
|---|---|
| `--adaptive` | Select the strategy automatically; this is the default |
| `--simple` | Force the simple bubble-based strategy |
| `--medium` | Force the chunk-based strategy |
| `--complex` | Force the binary radix strategy |
| `--bench` | Print disorder, selected strategy, and operation statistics |

Examples:

```bash
./push_swap --adaptive 8 3 7 1 6 2 5 4
./push_swap --medium "8 3 7 1 6 2 5 4"
./push_swap --complex 42 -8 17 0 91 -25
./push_swap --bench --adaptive 8 3 7 1 6 2 5 4
```

## Checking the Result

The repository includes the Linux checker executable `checker_os`.

```bash
ARG="4 67 3 87 23"
./push_swap $ARG | ./checker_os $ARG
```

Expected result:

```text
OK
```

`KO` means the generated instructions did not sort the sequence correctly.

You can also count the number of generated operations:

```bash
ARG="4 67 3 87 23"
./push_swap $ARG | wc -l
```

For a random set of 100 unique integers:

```bash
ARG=$(shuf -i 0-999 -n 100 | tr '\n' ' ')
./push_swap $ARG | ./checker_os $ARG
./push_swap $ARG | wc -l
```

## Benchmark Mode

Benchmark mode records the total number of operations and the count of each instruction type.

```bash
./push_swap --bench --adaptive 8 3 7 1 6 2 5 4
```

Sorting instructions are written to standard output, while benchmark information is written to standard error. This keeps the operation stream compatible with the checker.

To save both separately:

```bash
./push_swap --bench --adaptive 8 3 7 1 6 2 5 4 \
    > operations.txt 2> benchmark.txt
```

The report includes:

```text
[bench] disorder: 42.85%
[bench] strategy: Adaptive / O(n√n)
[bench] total_ops: ...
[bench] sa: ... sb: ... ss: ... pa: ... pb: ...
[bench] ra: ... rb: ... rr: ... rra: ... rrb: ... rrr: ...
```

## Input Validation

The program rejects:

- Duplicate integers
- Values outside the signed 32-bit integer range
- Tokens containing invalid characters
- A sign without digits
- Unknown command-line options
- Allocation failures

Invalid input produces:

```text
Error
```

on standard error.

Valid boundaries include:

```text
-2147483648
2147483647
```

## Project Structure

```text
Push_Swap/
├── includes/
│   └── push_swap.h
├── libft/
│   └── ...                         # Libft dependency
├── src/
│   ├── algorithm/
│   │   ├── complex/
│   │   │   └── complex_sort.c      # Binary radix sort
│   │   ├── medium/
│   │   │   ├── medium_utils.c
│   │   │   └── sort_medium.c       # Chunk-based sorting
│   │   ├── simple/
│   │   │   ├── simple_big_5number.c
│   │   │   ├── sort_three.c
│   │   │   ├── sort_four.c
│   │   │   └── sort_five.c
│   │   └── disorder.c              # Inversion-ratio calculation
│   ├── argument/
│   │   ├── process_argument.c
│   │   ├── stack_linked.c
│   │   └── string_argument.c
│   ├── main/
│   │   ├── benchmark.c
│   │   ├── parse_options.c
│   │   └── push_swap.c
│   └── operation/
│       ├── push_a_b.c
│       ├── rotate_a_b.c
│       ├── rotrotate_a_b.c
│       └── swap_a_b.c
├── Makefile
├── checker_os
├── args.txt
└── bench.txt
```

## Example Performance

One recorded run for 500 values produced:

```text
[bench] disorder: 49.28%
[bench] strategy: Adaptive / O(n√n)
[bench] total_ops: 6082
[bench] sa: 0 sb: 0 ss: 0 pa: 500 pb: 500
[bench] ra: 3236 rb: 937 rr: 0 rra: 0 rrb: 909 rrr: 0
```

This is a sample measurement, not a guaranteed result. Operation counts vary with the input order and selected strategy.

## What I Learned

This project strengthened my understanding of:

- Linked-list data structures
- Stack manipulation and invariants
- Algorithm selection and trade-offs
- Rank normalization
- Binary radix sorting
- Chunk-based sorting
- Input parsing and overflow protection
- Memory allocation and cleanup in C
- Makefile-based project organization
- Measuring algorithm behavior through operation counts

## Contributors

- **Qusai Alrawabdeh** (`qalrawab`) — [GitHub](https://github.com/qusai-r03) · [LinkedIn](https://www.linkedin.com/in/qusai-alrawabdeh-50183830a/)
- **mowaidat** — 42 project contributor

## Educational Notice

This project was created for educational and demonstration purposes as part of the 42 curriculum. Students currently working on Push Swap are encouraged to build their own implementation and use this repository only as a reference after completing the project independently.
