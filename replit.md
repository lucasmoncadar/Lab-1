# Lists and Stacks Lab Assignment

## Overview

A C-based laboratory assignment focused on implementing **Lists** and **Stacks** (Abstract Data Types). Students complete exercise stubs in `exercises.c`, and a test suite validates their implementations.

## Project Structure

- **`exercises.c`** — Student implementation file (stubs for list/stack functions)
- **`arraylist.c` / `arraylist.h`** — List ADT implementation
- **`stack.h`** — Stack wrapper around the List ADT
- **`test.c`** — Test suite that validates all exercises
- **`test.sh`** — Shell script that compiles, runs tests, logs results, and optionally pushes to GitHub

## Tech Stack

- **Language:** C (C99/C11)
- **Compiler:** GCC 14
- **Build:** Custom shell script (`test.sh`)
- **No external dependencies**

## Running the Project

The workflow runs `bash test.sh`, which:
1. Detects changes in `exercises.c`
2. Compiles `test.c` with GCC (`gcc -g test.c -Wall -Werror -o a.out`)
3. Runs the test suite and shows pass/fail results
4. Optionally commits and pushes progress to GitHub

## Exercises

Students implement these functions in `exercises.c`:
1. `crea_lista` — Create a list from an array
2. `sumaLista` — Sum all integers in a list
3. `eliminaElementos` — Remove specific elements from a list
4. `copia_pila` — Copy a stack
5. `parentesisBalanceados` — Check balanced parentheses using a stack
