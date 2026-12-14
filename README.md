# Function-Process-Creation-Execution-and-Synchronization

This repository contains practical laboratory exercises completed as part of the Operating Systems coursework. The exercises focus on C programming concepts, function classification, process creation, parallel execution, process isolation, and synchronization in Linux.

## Repository Structure

```text
.
├── Lab 5/
│   ├── Output.txt
│   ├── nanr.c
│   ├── nayr.c
│   ├── yanr.c
│   └── yayr.c
│
├── Lab 6/
│   ├── Output.txt
│   └── process_approach.c
│
└── README.md
```

---

# Lab 5: Classification of C Functions by Arguments and Return Values

### Objective

To understand how C functions are classified based on two properties: whether they accept input arguments and whether they return a value to the calling function.

The laboratory demonstrates four different function types and their roles in modular programming, data passing, and program execution.

### Topics Covered

- Function declaration and definition.
- Function arguments and parameters.
- Return types and return values.
- The `void` keyword.
- Function calls and execution flow.
- Data passing between functions.
- Modular programming in C.

### Source Files

The laboratory implements four categories of C functions:

| Source File | Function Type | Description |
|---|---|---|
| `nanr.c` | No Arguments, No Return | Performs an operation without accepting parameters or returning a value. |
| `nayr.c` | No Arguments, With Return | Generates or retrieves a value without accepting external arguments. |
| `yanr.c` | With Arguments, No Return | Accepts parameters and performs an operation without returning a value. |
| `yayr.c` | With Arguments, With Return | Accepts parameters, processes them, and returns a result. |

### Compilation and Execution

Navigate to the Lab 5 directory:

```bash
cd "Lab 5"
```

**1. No Arguments, No Return**

```bash
gcc nanr.c -o nanr
./nanr
```

**2. No Arguments, With Return**

```bash
gcc nayr.c -o nayr
./nayr
```

**3. With Arguments, No Return**

```bash
gcc yanr.c -o yanr
./yanr
```

**4. With Arguments, With Return**

```bash
gcc yayr.c -o yayr
./yayr
```

### Function Classification Overview

| Function Type | Arguments | Return Value |
|---|---|---|
| Type 1 | No | No |
| Type 2 | No | Yes |
| Type 3 | Yes | No |
| Type 4 | Yes | Yes |

### Key Concepts

- `void` as a return type indicates that a function does not return a value.
- An empty parameter list or `void` parameter list indicates that no arguments are passed.
- The `return` statement terminates function execution and can pass a value back to the caller.
- Functions with arguments allow data to be passed into a function.
- Functions with return values allow processed results to be reused elsewhere in a program.

---

# Lab 6: Function, Process Creation, Execution and Synchronization

### Objective

To understand the fundamental lifecycle of processes in an operating system, focusing on process creation using `fork()`, independent child process execution, parallel processing, and synchronization using `wait()`.

### Topics Covered

- Process creation using `fork()`.
- Parent and child processes.
- Process duplication and isolation.
- Parallel and asynchronous execution.
- Process identification using `pid_t`.
- Process termination.
- Process synchronization using `wait()`.
- Operating system CPU scheduling.

### Source File

| Source File | Description |
|---|---|
| `process_approach.c` | Creates three child processes using `fork()`. Each child performs a separate addition operation, while the parent waits for all children to finish before terminating. |

### Compilation and Execution

Navigate to the Lab 6 directory:

```bash
cd "Lab 6"
```

Compile the program:

```bash
gcc process_approach.c -o process_approach
```

Execute the program:

```bash
./process_approach
```

### Important Header Files

| Header File | Purpose |
|---|---|
| `stdio.h` | Provides standard input/output functions such as `printf()`. |
| `unistd.h` | Provides system calls such as `fork()`. |
| `sys/wait.h` | Provides functions such as `wait()` for process synchronization. |

### Important Functions and System Calls

**1. fork()**

Creates a new child process by duplicating the calling process. The return value determines whether execution is occurring in the parent or child process.

**2. wait(NULL)**

Suspends the parent process until one of its child processes terminates. Using three separate `wait(NULL)` calls ensures that all three children finish before the parent continues.

**3. return 0**

Terminates the child process after completing its assigned calculation, preventing it from continuing into subsequent process creation statements.

### Process Execution Overview

The program creates three independent child processes:

| Process | Operation | Expected Result |
|---|---|---|
| Child 1 | 10 + 5 | 15 |
| Child 2 | 50 + 25 | 75 |
| Child 3 | 100 + 200 | 300 |

The parent process waits for all three child processes to complete their calculations before displaying the final completion message.

### Process Synchronization

The program uses three `wait(NULL)` statements to synchronize the parent with its child processes.

This ensures that the parent does not terminate before all three child processes have completed their execution.

The operating system's CPU scheduler determines the execution order of the child processes. Therefore, their output may appear in a different order across multiple executions.

---

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| C Programming Language | Implementing functions and process management programs. |
| GCC | Compiling C source files into executable programs. |
| Linux | Environment for compiling and executing laboratory programs. |
| Terminal | Executing programs and observing their output. |
| `fork()` | Creating child processes. |
| `wait()` | Synchronizing parent and child processes. |
| Git | Version control and source code management. |
| GitHub | Hosting and managing the laboratory repository. |

## Overall Learning Outcomes

After completing these laboratory exercises, the following concepts were explored:

1. Understanding the four classifications of C functions based on arguments and return values.
2. Implementing reusable functions using different parameter and return configurations.
3. Understanding the role of function arguments, return values, and the `void` keyword.
4. Understanding process creation and duplication using `fork()`.
5. Differentiating between parent and child processes.
6. Exploring independent and asynchronous process execution.
7. Understanding process isolation and process termination.
8. Implementing process synchronization using `wait()`.
9. Understanding how the operating system schedules multiple processes.

## Author

**Operating Systems – Practical Laboratory Work**

This repository contains the C source code and corresponding output records for the laboratory exercises.
