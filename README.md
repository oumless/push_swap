*This project has been created as part of the 42 curriculum by ourhoutt, admobhid.*

## Description

`push_swap` is a systems and algorithms project in C that sorts a list of integers in ascending order on `stack_a` using an auxiliary stack (`stack_b`) and a restricted set of stack operations (`sa`, `sb`, `ss`, `pa`, `pb`, `ra`, `rb`, `rr`, `rra`, `rrb`, `rrr`), while minimizing the total number of moves.

The repository provides:
- **Mandatory program (`push_swap`)**: Parses and validates integer arguments, computes a disorder metric, selects an appropriate sorting algorithm based on input size and disorder, outputs the instruction sequence to stdout, and supports optional benchmarking output.
- **Bonus program (`checker`)**: Reads instructions from standard input via `get_next_line` (flattened into `gnl/`), validates and executes them on the stacks, and prints `OK`, `KO`, or `Error`.
- **Bundled dependencies**: `libft/` (`libft.a`), `ft_printf/` (`libftprintf.a`), and `gnl/` (including multi-file-descriptor bonus support).

## Instructions

### Compilation

All sources are compiled with `cc -Wall -Wextra -Werror` and formatted for 42 Norminette compliance.

```bash
make          # Build push_swap
make bonus    # Build checker
make clean    # Remove object files
make fclean   # Remove object files, static libraries, and binaries
make re       # Full clean rebuild
```

### Usage Examples

```bash
# Sort a short list of integers
./push_swap 3 2 5 1 4

# Generate 100 unique values, print move count, and verify with checker
ARG=$(shuf -i 1-500 -n 100 | tr '\n' ' ')
./push_swap ${=ARG} | tee >(wc -l) | ./checker ${=ARG}

# Verify zero memory leaks on both binaries
valgrind --leak-check=full --error-exitcode=42 ./push_swap 5 4 3 2 1 > /dev/null
valgrind --leak-check=full --error-exitcode=42 ./checker 5 4 3 2 1 < /dev/null
```

## Algorithms & Technical Justification

- **Disorder Metric (`disorder.c`)**: Quantifies how far `stack_a` is from sorted order prior to reporting or selecting a strategy, making benchmark comparisons explicit against inversion density.
- **Simple Sort (`algos/simple_sort.c`)**: Targets very small stacks (such as 2–5 elements). Direct conditional swaps and rotations avoid chunking or bit-pass overhead, keeping operation counts near theoretical minimums.
- **Medium Sort (`algos/medium_sort.c`)**: Uses a chunk/range-based push-and-extract strategy for mid-sized inputs. Partitioning values into bounded windows cuts worst-case rotation travel compared to repeated full-stack scans while remaining straightforward to trace and free.
- **Complex Sort (`algos/complex_sort.c`, `algos/radix_pass.c`)**: Normalizes values to indices and applies radix-style passes so move counts scale predictably on larger inputs (100 and 500 elements) without relying on raw `INT_MIN`/`INT_MAX` ranges.
- **Bonus `checker` & `gnl/` (`bonus/`, `gnl/`)**: Flattening `get_next_line` into the repository prevents submodule checkout failures during grading, while strict instruction validation and cleanup guarantee `Error` on invalid input and clean memory teardown.

## Team Contributions

- **admobhid**: Input parsing and validation (`INT_MIN`/`INT_MAX`, duplicates, non-numeric/empty arguments), `main/` orchestration (`main.c`, `main_utils*.c`, `input_flags.c`, `stack_validation.c`), complex sorting (`algos/complex_sort.c`, `algos/radix_pass.c`), and benchmarking (`benchmark.c`).
- **ourhoutt**: Stack operations (`operations/`), stack utilities (`utils/`), simple and medium sorting algorithms (`algos/simple_sort.c`, `algos/medium_sort.c`), disorder calculation (`disorder.c`), bonus `checker` (`bonus/`), and `gnl/` integration.

## Resources

- GNU Make Manual and POSIX/C documentation (`man 3 malloc`, `man 2 read`, `man 1 valgrind`).
- 42 `push_swap` subject and Norminette reference.

### AI Usage

AI tools were used as a support resource during review and submission prep not to write the core algorithms.