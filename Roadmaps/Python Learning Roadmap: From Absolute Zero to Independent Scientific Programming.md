# Python Learning Roadmap: From Absolute Zero to Independent Scientific Programming

> **Purpose:** This is a self-contained study roadmap and curriculum, not a Python textbook. It tells you what to learn, in what order, how to practise, what to build, and how to prove readiness before moving on.
>
> **Target learner:** Undergraduate physics/science student with no prior programming experience.
>
> **Language/version:** Modern Python 3.10+. Use the standard library first; introduce third-party scientific libraries only after the prerequisites in this roadmap.
>
> **Study load:** Approximately 8–10 hours per week.
>
> **Rule:** Do not use external courses, videos, books, or websites as prerequisites. Use this roadmap as your plan. Consult Python’s technical reference only when you need exact syntax details.

---

## Table of Contents

- [0. How to Use This Roadmap](#0-how-to-use-this-roadmap)
- [1. Master Progress Tracker](#1-master-progress-tracker)
- [2. Study Schedule Overview](#2-study-schedule-overview)
- [Phase 1: Programming and Computing Foundations](#phase-1-programming-and-computing-foundations)
- [Phase 2: Python Fundamentals](#phase-2-python-fundamentals)
- [Phase 3: Control Flow and Computational Thinking](#phase-3-control-flow-and-computational-thinking)
- [Phase 4: Data Structures](#phase-4-data-structures)
- [Phase 5: Functions and Modular Programming](#phase-5-functions-and-modular-programming)
- [Phase 6: Files, Exceptions, and Debugging](#phase-6-files-exceptions-and-debugging)
- [Phase 7: Object-Oriented Programming](#phase-7-object-oriented-programming)
- [Phase 8: Essential Computer Science Concepts](#phase-8-essential-computer-science-concepts)
- [Phase 9: Scientific Python Ecosystem](#phase-9-scientific-python-ecosystem)
- [Phase 10: Mathematics and Numerical Computing](#phase-10-mathematics-and-numerical-computing)
- [Phase 11: Python for Physics](#phase-11-python-for-physics)
- [Phase 12: Software Engineering and Professional Practices](#phase-12-software-engineering-and-professional-practices)
- [Phase 13: Independent Programming Projects](#phase-13-independent-programming-projects)
- [Final Completion Criteria](#final-completion-criteria)

---

## 0. How to Use This Roadmap

### 0.1 Study Cycle for Every Module

For each module, follow this cycle:

1. **Concept study:** Understand why the concept exists, what problem it solves, and how it works.
2. **Guided practice:** Type small examples yourself. Do not copy-paste.
3. **Independent exercise:** Solve a new problem without looking at an example.
4. **Debugging practice:** Deliberately cause and fix common errors.
5. **Explanation checkpoint:** Explain the concept aloud or in writing in your own words.
6. **Mini-assessment:** Complete the module checkpoint without notes.
7. **Revision:** Revisit the module after 3–7 days.

### 0.2 Weekly Time Allocation

| Activity                  | Hours per week |
| ------------------------- | --------------:|
| Conceptual study          | 2–3            |
| Guided coding practice    | 2–3            |
| Independent exercises     | 2–3            |
| Project work and revision | 1–2            |
| **Total**                 | **8–10**       |

### 0.3 Non-Negotiable Rules

- Do not advance because you have “read” a topic. Advance only when you can **write, debug, and explain** code independently.
- Keep a **learning log** as a Markdown file: date, topic, code attempted, errors, fixes, and what you still do not understand.
- Every phase ends with a **phase project** and a **completion checklist**.
- A phase is complete only when all completion checkboxes are ticked and the phase project is assessed at **3/4 or higher** on the phase rubric.
- Prefer simple, readable code over clever code.
- Do not introduce a third-party library until its prerequisites are complete.

### 0.4 General Assessment Rubric

| Level | Description                                                               |
| -----:| ------------------------------------------------------------------------- |
| 0     | Cannot explain or reproduce the concept.                                  |
| 1     | Can follow an example but cannot solve a new problem.                     |
| 2     | Can solve simple problems with help or references.                        |
| 3     | Can solve new problems independently and explain the solution.            |
| 4     | Can solve unfamiliar problems, test edge cases, and improve the solution. |

---

## 1. Master Progress Tracker

- [ ] Phase 1 complete
- [ ] Phase 2 complete
- [ ] Phase 3 complete
- [ ] Phase 4 complete
- [ ] Phase 5 complete
- [ ] Phase 6 complete
- [ ] Phase 7 complete
- [ ] Phase 8 complete
- [ ] Phase 9 complete
- [ ] Phase 10 complete
- [ ] Phase 11 complete
- [ ] Phase 12 complete
- [ ] Phase 13 complete
- [ ] Final independent scientific project complete and reproducible

---

## 2. Study Schedule Overview

| Phase | Weeks  | Focus                               | Approx. hours | Completion milestone                  |
| ----- | ------:| ----------------------------------- | -------------:| ------------------------------------- |
| 1     | 1–2    | Computing and Python environment    | 16–20         | Environment report and first script   |
| 2     | 3–6    | Python fundamentals                 | 32–40         | Unit-conversion calculator            |
| 3     | 7–10   | Control flow and algorithms         | 32–40         | Menu-driven numerical tool            |
| 4     | 11–13  | Data structures                     | 24–30         | Measurement data organiser            |
| 5     | 14–17  | Functions and modules               | 32–40         | Physics formula toolkit               |
| 6     | 18–20  | Files, exceptions, debugging        | 24–30         | CSV cleaner with validation           |
| 7     | 21–24  | Object-oriented programming         | 32–40         | Oscillator class project              |
| 8     | 25–28  | Essential computer science          | 32–40         | Algorithm comparison report           |
| 9     | 29–36  | Scientific Python ecosystem         | 64–80         | Scientific library mini-suite         |
| 10    | 37–42  | Mathematics and numerical computing | 48–60         | Numerical methods toolkit             |
| 11    | 43–50  | Python for physics                  | 64–80         | Computational physics mini-suite      |
| 12    | 51–54  | Software engineering practices      | 32–40         | Refactored reproducible project       |
| 13    | 55–62+ | Independent projects                | 64–80+        | Advanced scientific computing project |

**Total:** approximately 62 weeks, 496–620 hours. This is realistic for 8–10 hours per week. Do not compress Phases 2–6; weak fundamentals cause most later failures.

---

## Phase 1: Programming and Computing Foundations

### Phase Objectives

Understand what programming is, how computers execute instructions, how Python fits into the computing stack, and how to install and run Python code in a clean environment.

### Prerequisites

None.

### Modules and Topics

| Module                                 | Topics and subtopics                                                                                     | Learning objectives                                                                |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 1.1 What programming is                | Instructions, algorithms, data, state, input–process–output; programs as precise procedures              | Explain programming as problem decomposition and instruction specification.        |
| 1.2 How computers execute instructions | CPU, RAM, storage, fetch–decode–execute idea; memory as numbered storage; program and data               | Describe what happens when a program runs at a high level.                         |
| 1.3 Programming languages              | High-level vs low-level languages; source code; syntax; semantics; compilers vs interpreters             | Distinguish compiled and interpreted execution.                                    |
| 1.4 Python and its ecosystem           | What Python is; interpreter; standard library vs third-party packages; packages and imports              | Explain why Python is used in science and what a library is.                       |
| 1.5 Operating systems and files        | Files, directories, paths, extensions; absolute vs relative paths; working directory                     | Navigate files and identify paths correctly.                                       |
| 1.6 Terminal and command line          | Shell prompt; current directory; listing files; changing directory; running commands; arguments          | Use basic terminal operations without fear.                                        |
| 1.7 Installing and running Python      | Python installation; `python --version`; interactive interpreter; running a `.py` script; exit behaviour | Install Python and run code both interactively and from a file.                    |
| 1.8 Editors, IDEs, and notebooks       | Text editor vs IDE; syntax highlighting; running scripts; Jupyter Notebook cells; notebook vs script     | Choose an appropriate tool and explain the difference between notebook and script. |
| 1.9 Packages and environments          | `pip` concept; package installation; virtual environment concept; why isolation matters                  | Explain why dependency management will matter later.                               |

### Learning Sequence

1. What programming is → 2. How computers execute code → 3. Languages, compilers, interpreters → 4. Python and its ecosystem → 5. Operating systems, files, paths → 6. Terminal basics → 7. Install and run Python → 8. Editor/IDE/Jupyter → 9. Packages and environments.

### Expected Competencies

- Explain the difference between source code, interpreter, and program output.
- Open a terminal, identify the current directory, list files, and run a Python script.
- Create, save, and run a `.py` file.
- Use the interactive interpreter for quick checks.
- Create and run a simple Jupyter Notebook cell.
- Explain what a package is and why virtual environments are used.

### Practical Exercises

1. Write and run a script that prints your name, course, and a short statement about why you are learning Python.
2. Run the same output in interactive mode.
3. Create a folder structure for the course and save a script inside it.
4. Use the terminal to move into that folder and run the script.
5. Create a notebook with three cells: a text cell, a code cell, and a Markdown cell.
6. Deliberately introduce a simple syntax error and record the error message in your learning log.

### Phase Project: Personal Python Environment Report

Create a Markdown report containing: Python version, editor/IDE used, how to run a script, how to open the interactive interpreter, folder structure for your course, and three screenshots or text excerpts showing a successful script run. The report must explain what each tool does.

### Common Difficulties

- Confusing the terminal with Python itself.
- Not understanding the working directory.
- Confusing a notebook cell with a script file.
- Thinking an IDE is the same thing as Python.
- Not knowing where files were saved.

### Assessment Criteria

| Criterion                   | Passing evidence                                                   |
| --------------------------- | ------------------------------------------------------------------ |
| Computing concepts          | Correctly explains CPU, RAM, interpreter, source code, and package |
| Environment                 | Runs Python from terminal and from a file                          |
| Files and paths             | Creates and locates files without assistance                       |
| Notebook/script distinction | Explains when to use each                                          |
| Debugging                   | Reads a simple syntax error and fixes it                           |

### Completion Requirements

- [ ] I can explain programming, interpreter, compiler, CPU, RAM, and file path in my own words.
- [ ] I have installed Python and verified the version.
- [ ] I can run a `.py` script from the terminal.
- [ ] I can create and run a Jupyter Notebook.
- [ ] I can create a course folder and navigate to it.
- [ ] I have completed the environment report.

---

## Phase 2: Python Fundamentals

### Phase Objectives

Build fluency with Python’s basic syntax, data types, expressions, variables, operators, and input/output. Develop the habit of reading error messages.

### Prerequisites

Phase 1 complete.

### Modules and Topics

| Module                         | Topics and subtopics                                                                       | Learning objectives                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| 2.1 Syntax and indentation     | Statements, expressions, indentation blocks, comments, line structure                      | Write syntactically valid Python and explain indentation. |
| 2.2 Variables and assignment   | Names, assignment, reassignment, object references at beginner level                       | Use variables to store and update values.                 |
| 2.3 Numbers                    | `int`, `float`, arithmetic operators, precedence, integer division, modulo, exponentiation | Perform and explain numeric calculations.                 |
| 2.4 Strings                    | String literals, concatenation, repetition, indexing, slicing, length, methods, f-strings  | Manipulate and format text.                               |
| 2.5 Booleans and comparisons   | `True`, `False`, comparison operators, equality vs assignment                              | Evaluate boolean expressions correctly.                   |
| 2.6 Logical operators          | `and`, `or`, `not`; truth tables; precedence                                               | Combine conditions correctly.                             |
| 2.7 Type conversion            | `int()`, `float()`, `str()`, `bool()`; conversion errors                                   | Convert types deliberately and explain failures.          |
| 2.8 Input and output           | `input()`, `print()`, separators, f-strings; input is always text                          | Read input, convert it, and produce formatted output.     |
| 2.9 Expressions and statements | Expression evaluation; assignment statements; operator precedence                          | Distinguish expressions from statements.                  |
| 2.10 Basic errors              | `SyntaxError`, `NameError`, `TypeError`, `ValueError`; reading a traceback                 | Identify the line and cause of common beginner errors.    |

### Learning Sequence

2.1 → 2.2 → 2.3 → 2.4 → 2.5 → 2.6 → 2.7 → 2.8 → 2.9 → 2.10, with daily short coding drills.

### Expected Competencies

- Write scripts using variables, numbers, strings, booleans, and input/output.
- Predict the result of arithmetic and boolean expressions.
- Use f-strings for clear output.
- Convert input text into numbers safely.
- Read a traceback and identify the failing line and error type.

### Practical Exercises

1. Write a program that converts Celsius to Fahrenheit and back.
2. Write a program that computes the area and circumference of a circle from a radius.
3. Write a program that takes a name and age and prints a formatted sentence.
4. Predict outputs of 20 short expressions involving precedence, modulo, and logical operators; then test them.
5. Deliberately cause `NameError`, `TypeError`, and `ValueError`; record and fix each.
6. Write a program that computes a physics formula such as kinetic energy and prints units.

### Phase Project: Unit-Conversion Calculator

Build a command-line program that converts between at least five unit pairs: Celsius/Fahrenheit, metres/feet, kilograms/pounds, joules/calories, and degrees/radians. It must ask the user for a value, convert it, print a clear result, and handle invalid numeric input without crashing.

### Common Difficulties

- Using `=` where `==` is needed.
- Forgetting that `input()` returns a string.
- Integer division vs float division.
- Operator precedence mistakes.
- Confusing variable names with string contents.
- Ignoring the last line of a traceback.

### Assessment Criteria

| Criterion    | Passing evidence                                         |
| ------------ | -------------------------------------------------------- |
| Data types   | Correctly chooses `int`, `float`, `str`, `bool`          |
| Expressions  | Predicts and tests arithmetic/boolean results            |
| Input/output | Converts input and formats output correctly              |
| Errors       | Fixes three common error types independently             |
| Code clarity | Uses meaningful variable names and comments where needed |

### Completion Requirements

- [ ] I can write and run a script using variables, numbers, strings, booleans, and input/output.
- [ ] I can predict expression results before running code.
- [ ] I can fix `SyntaxError`, `NameError`, `TypeError`, and `ValueError`.
- [ ] I have completed the unit-conversion calculator.
- [ ] I can explain the difference between `=` and `==`.

---

## Phase 3: Control Flow and Computational Thinking

### Phase Objectives

Use conditions and loops to control program flow; decompose problems into algorithms; use counters and accumulators; write pseudocode before coding.

### Prerequisites

Phase 2 complete.

### Modules and Topics

| Module                        | Topics and subtopics                                                             | Learning objectives                              |
| ----------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------ |
| 3.1 Conditional execution     | `if`, `elif`, `else`; nested conditions; indentation; boolean conditions         | Choose between alternatives correctly.           |
| 3.2 Boolean logic in programs | Combining conditions; truth tables; avoiding contradictory conditions            | Write correct compound conditions.               |
| 3.3 `for` loops               | Iteration over sequences; `range()`; loop variables; loop body                   | Repeat operations predictably.                   |
| 3.4 `while` loops             | Condition-controlled loops; updating loop variables; avoiding infinite loops     | Use while loops when iteration count is unknown. |
| 3.5 Loop control              | `break`, `continue`, `else` on loops at beginner level                           | Control loop termination deliberately.           |
| 3.6 Nested loops              | Loop inside loop; row/column thinking; complexity awareness                      | Trace and use nested iteration.                  |
| 3.7 Counters and accumulators | Counting, summing, products, maxima/minima, running totals                       | Build common loop patterns.                      |
| 3.8 Algorithmic thinking      | Problem decomposition; pseudocode; flowcharts where useful; input–process–output | Design a solution before coding.                 |
| 3.9 Basic algorithms          | Linear search, simple sum/product, simple validation loop                        | Implement small algorithms independently.        |

### Learning Sequence

3.1 → 3.2 → 3.3 → 3.4 → 3.5 → 3.6 → 3.7 → 3.8 → 3.9.

### Expected Competencies

- Write conditional logic for multi-branch decisions.
- Use `for` and `while` loops appropriately.
- Trace loop execution by hand.
- Use counters and accumulators.
- Write pseudocode for a problem before coding.
- Avoid infinite loops and off-by-one errors.

### Practical Exercises

1. Write a program that classifies a number as positive, negative, or zero.
2. Write a program that prints the first `n` even numbers.
3. Compute the sum and average of numbers entered by a user until a sentinel value is entered.
4. Find the maximum value in a sequence entered by the user.
5. Write a multiplication table using nested loops.
6. Write pseudocode for a simple menu-driven calculator, then implement it.
7. Write a number-guessing game with limited attempts.

### Phase Project: Menu-Driven Numerical Tool

Build a command-line menu that offers: sum of first `n` integers, factorial of `n`, prime check, and average of user-entered numbers. It must validate input, loop until the user chooses exit, and use functions only if already introduced; otherwise use clean loop blocks.

### Common Difficulties

- Indentation errors.
- Infinite `while` loops because the loop variable is not updated.
- Off-by-one errors with `range()`.
- Confusing `break` and `continue`.
- Writing code before understanding the algorithm.
- Nested loop tracing confusion.

### Assessment Criteria

| Criterion     | Passing evidence                                  |
| ------------- | ------------------------------------------------- |
| Conditions    | Correct multi-branch decisions                    |
| Loops         | Correct `for` and `while` loops; no infinite loop |
| Tracing       | Correctly predicts loop output                    |
| Decomposition | Writes pseudocode before implementation           |
| Debugging     | Fixes off-by-one and indentation errors           |

### Completion Requirements

- [ ] I can write `if`/`elif`/`else` logic independently.
- [ ] I can choose between `for` and `while`.
- [ ] I can trace nested loops by hand.
- [ ] I can use counters and accumulators correctly.
- [ ] I have completed the menu-driven numerical tool.
- [ ] I can explain an algorithm in pseudocode before coding it.

---

## Phase 4: Data Structures

### Phase Objectives

Store, access, iterate, and choose appropriate built-in data structures: lists, tuples, dictionaries, sets, and nested collections.

### Prerequisites

Phase 3 complete.

### Modules and Topics

| Module                          | Topics and subtopics                                               | Learning objectives                                      |
| ------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------- |
| 4.1 Lists                       | Creation, indexing, slicing, mutation, methods, iteration          | Store ordered mutable collections.                       |
| 4.2 Tuples                      | Creation, indexing, immutability, unpacking, use for fixed records | Use immutable sequences appropriately.                   |
| 4.3 Dictionaries                | Key–value pairs, lookup, insertion, update, iteration, methods     | Model labelled data.                                     |
| 4.4 Sets                        | Unique elements, membership, union/intersection, iteration         | Remove duplicates and test membership.                   |
| 4.5 Indexing and slicing        | Positive/negative indices, slices, out-of-range errors             | Access subsequences correctly.                           |
| 4.6 Mutability and immutability | Mutable vs immutable objects; references; copying basics           | Predict when changes affect other variables.             |
| 4.7 Nested data structures      | Lists of lists, dictionaries of lists, lists of dictionaries       | Represent structured scientific records.                 |
| 4.8 Comprehensions              | List comprehensions; dictionary comprehensions; readability limits | Build collections concisely without sacrificing clarity. |
| 4.9 Choosing data structures    | Ordered vs keyed vs unique; lookup cost intuition; readability     | Select the simplest suitable structure.                  |

### Learning Sequence

4.1 → 4.2 → 4.3 → 4.4 → 4.5 → 4.6 → 4.7 → 4.8 → 4.9.

### Expected Competencies

- Create and manipulate lists, tuples, dictionaries, and sets.
- Iterate over collections and access elements by index or key.
- Store tabular measurement records as lists of dictionaries or lists of lists.
- Explain mutability and avoid accidental shared references.
- Use comprehensions for simple transformations.

### Practical Exercises

1. Store a list of measured temperatures; compute min, max, mean.
2. Store student records as dictionaries; filter by a condition.
3. Remove duplicates from a list using a set.
4. Build a 2D list representing a small matrix; access rows and columns.
5. Build a list of dictionaries for experimental trials: trial number, value, uncertainty.
6. Convert a list of Celsius values to Fahrenheit using a comprehension.
7. Explain why modifying a nested list may affect another variable.

### Phase Project: Measurement Data Organiser

Create a program that stores a list of experimental measurements as dictionaries with `trial`, `value`, and `uncertainty`. It must add records, print all records, compute mean value, find the maximum, filter records above a threshold, and remove duplicates by trial number.

### Common Difficulties

- Index out of range.
- Modifying a list while iterating over it.
- Confusing dictionary keys and values.
- Thinking tuples can be modified.
- Shallow copy vs independent copy confusion.
- Overusing comprehensions and reducing readability.

### Assessment Criteria

| Criterion         | Passing evidence                                 |
| ----------------- | ------------------------------------------------ |
| Lists and tuples  | Correct indexing, slicing, mutation/immutability |
| Dictionaries      | Correct key lookup and update                    |
| Sets              | Correct uniqueness and membership operations     |
| Nested structures | Correctly stores and retrieves records           |
| Choice            | Justifies data structure choice                  |

### Completion Requirements

- [ ] I can use lists, tuples, dictionaries, and sets independently.
- [ ] I can index and slice sequences correctly.
- [ ] I can explain mutability and immutability.
- [ ] I can build and process nested data structures.
- [ ] I have completed the measurement data organiser.
- [ ] I can choose a suitable data structure for a simple problem.

---

## Phase 5: Functions and Modular Programming

### Phase Objectives

Write reusable functions, understand parameters and return values, manage scope, use recursion carefully, and organise programs into modules.

### Prerequisites

Phase 4 complete.

### Modules and Topics

| Module                       | Topics and subtopics                                                                            | Learning objectives                                            |
| ---------------------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 5.1 Functions                | Purpose; `def`; calling; arguments; return values; docstrings at beginner level                 | Decompose programs into reusable units.                        |
| 5.2 Parameters and arguments | Positional arguments; keyword arguments; default parameters; argument order                     | Call functions correctly and design clear interfaces.          |
| 5.3 Return values            | `return`; returning multiple values; `None`; early returns                                      | Return results instead of only printing.                       |
| 5.4 Scope and lifetime       | Local vs global scope; variable lifetime; avoiding global state                                 | Predict name resolution.                                       |
| 5.5 Lambda functions         | Anonymous functions; when useful; readability limits                                            | Use lambda only for short, clear operations.                   |
| 5.6 Recursion                | Base case; recursive case; call stack intuition; recursion vs iteration                         | Write simple recursive functions and avoid infinite recursion. |
| 5.7 Built-in functions       | `len`, `sum`, `min`, `max`, `sorted`, `enumerate`, `zip`, `map`, `filter` at introductory level | Use standard functions effectively.                            |
| 5.8 Modules and imports      | `import`; `from ... import`; standard library modules; module namespace                         | Use modules to organise code.                                  |
| 5.9 Custom modules           | Creating a `.py` module; importing it; `if __name__ == "__main__"`                              | Split a program into files.                                    |

### Learning Sequence

5.1 → 5.2 → 5.3 → 5.4 → 5.5 → 5.6 → 5.7 → 5.8 → 5.9.

### Expected Competencies

- Define functions with clear parameters and return values.
- Avoid unnecessary global variables.
- Write recursive solutions for simple problems.
- Use built-in functions to simplify code.
- Create and import a custom module.
- Organise a small program across multiple files.

### Practical Exercises

1. Write functions for area, volume, kinetic energy, and density.
2. Write a function that returns both mean and standard deviation of a list.
3. Write a recursive factorial and a recursive Fibonacci; compare with iterative versions.
4. Write a function with default parameters for unit conversion.
5. Create a `conversions.py` module and import it into a main script.
6. Write a function that validates numeric input and returns `None` on failure.

### Phase Project: Physics Formula Toolkit

Create a multi-file package with modules for mechanics, thermodynamics, and unit conversion. Each function must have a docstring, clear parameters, and return values. Include a main script that demonstrates each function and handles invalid inputs.

### Common Difficulties

- Printing inside a function instead of returning a value.
- Confusing local and global variables.
- Mutable default arguments.
- Recursion without a base case.
- Circular imports and import errors.
- Using lambda where a named function is clearer.

### Assessment Criteria

| Criterion       | Passing evidence                                           |
| --------------- | ---------------------------------------------------------- |
| Function design | Clear parameters, returns, and docstrings                  |
| Scope           | Correctly uses local variables; avoids unnecessary globals |
| Recursion       | Correct base and recursive cases                           |
| Modules         | Creates and imports custom modules                         |
| Reuse           | Avoids duplicated code                                     |

### Completion Requirements

- [ ] I can define functions with parameters and return values.
- [ ] I can explain local and global scope.
- [ ] I can write simple recursive functions safely.
- [ ] I can create and import a custom module.
- [ ] I have completed the physics formula toolkit.
- [ ] I can refactor repeated code into functions.

---

## Phase 6: Files, Exceptions, and Debugging

### Phase Objectives

Read and write files, work with CSV and JSON, handle exceptions, validate input, and debug systematically using tracebacks and tests.

### Prerequisites

Phase 5 complete.

### Modules and Topics

| Module                   | Topics and subtopics                                                                  | Learning objectives                     |
| ------------------------ | ------------------------------------------------------------------------------------- | --------------------------------------- |
| 6.1 File handling        | Opening files; text mode; reading; writing; closing; `with` statement                 | Read and write text files safely.       |
| 6.2 Paths                | Relative vs absolute paths; pathlib basics; file extensions                           | Locate files reliably.                  |
| 6.3 CSV files            | Reading rows; writing rows; headers; parsing numeric fields                           | Import and export tabular data.         |
| 6.4 JSON files           | JSON structure; loading; dumping; nested data                                         | Store structured records.               |
| 6.5 Exceptions           | `try`, `except`, `else`, `finally`; specific exception types                          | Handle predictable failures gracefully. |
| 6.6 Raising exceptions   | `raise`; custom error messages; when to fail fast                                     | Signal invalid conditions clearly.      |
| 6.7 Debugging            | Reading tracebacks; print debugging; inspecting variables; isolating minimal examples | Find and fix errors systematically.     |
| 6.8 Common Python errors | `FileNotFoundError`, `KeyError`, `IndexError`, `ZeroDivisionError`, `ValueError`      | Recognise and fix common failures.      |
| 6.9 Testing behaviour    | Manual test cases; edge cases; input validation; simple assertions                    | Test programs beyond the happy path.    |

### Learning Sequence

6.1 → 6.2 → 6.3 → 6.4 → 6.5 → 6.6 → 6.7 → 6.8 → 6.9.

### Expected Competencies

- Read and write text, CSV, and JSON files.
- Use `with` to manage files.
- Catch specific exceptions and give useful messages.
- Read a traceback and locate the cause.
- Validate user input and test edge cases.

### Practical Exercises

1. Write a program that writes 10 measured values to a text file and reads them back.
2. Read a CSV file with columns `trial,value,uncertainty`; compute the mean.
3. Save a list of dictionaries to JSON and load it again.
4. Handle missing files and malformed numeric fields without crashing.
5. Deliberately cause `KeyError`, `IndexError`, and `ZeroDivisionError`; fix each.
6. Write a function that validates a positive number and raises `ValueError` otherwise.

### Phase Project: CSV Measurement Cleaner

Create a program that reads a CSV file of measurements, validates each row, skips or reports invalid rows, computes summary statistics, writes a cleaned CSV, and writes a JSON summary. It must handle missing files and bad numeric values with clear error messages.

### Common Difficulties

- Forgetting to close files or not using `with`.
- Confusing relative and absolute paths.
- Catching all exceptions and hiding bugs.
- Not converting CSV strings to numbers.
- Misreading traceback direction.
- Testing only valid input.

### Assessment Criteria

| Criterion  | Passing evidence                                  |
| ---------- | ------------------------------------------------- |
| File I/O   | Reads/writes text, CSV, JSON correctly            |
| Exceptions | Catches specific exceptions; does not hide errors |
| Debugging  | Uses traceback to locate and fix errors           |
| Validation | Handles invalid input and edge cases              |
| Testing    | Provides manual test cases and expected results   |

### Completion Requirements

- [ ] I can read and write text, CSV, and JSON files.
- [ ] I can use `try`/`except` appropriately.
- [ ] I can read a traceback and identify the failing line.
- [ ] I can validate input and test edge cases.
- [ ] I have completed the CSV measurement cleaner.
- [ ] I can explain why catching every exception is often bad practice.

---

## Phase 7: Object-Oriented Programming

### Phase Objectives

Understand when and how to use classes and objects to model scientific entities and organise larger programs, without overusing OOP.

### Prerequisites

Phase 6 complete.

### Modules and Topics

| Module                            | Topics and subtopics                                               | Learning objectives                         |
| --------------------------------- | ------------------------------------------------------------------ | ------------------------------------------- |
| 7.1 Procedural vs OOP             | Functions and data vs objects with state and behaviour             | Choose an appropriate paradigm.             |
| 7.2 Classes and objects           | Class definition; instantiation; attributes; methods               | Create simple classes.                      |
| 7.3 Constructors and `self`       | `__init__`; instance attributes; `self` meaning                    | Initialise objects correctly.               |
| 7.4 Instance and class attributes | Shared vs per-object data; pitfalls                                | Avoid shared mutable class attributes.      |
| 7.5 Encapsulation                 | Private-by-convention attributes; properties at introductory level | Protect object state reasonably.            |
| 7.6 Inheritance                   | Base and derived classes; overriding; `super()`                    | Reuse behaviour where appropriate.          |
| 7.7 Polymorphism                  | Common interfaces; method overriding; duck typing                  | Write code that works with related objects. |
| 7.8 Composition                   | “Has-a” vs “is-a”; using objects inside objects                    | Prefer composition when appropriate.        |
| 7.9 Special methods               | `__str__`, `__repr__`, `__len__`, comparison basics                | Make objects behave predictably.            |
| 7.10 Appropriate use              | When OOP helps; when functions are simpler                         | Avoid unnecessary class hierarchies.        |

### Learning Sequence

7.1 → 7.2 → 7.3 → 7.4 → 7.5 → 7.6 → 7.7 → 7.8 → 7.9 → 7.10.

### Expected Competencies

- Define classes with constructors and methods.
- Create and use objects with clear state.
- Use inheritance and composition appropriately.
- Implement `__str__` and `__repr__`.
- Decide when a function is simpler than a class.

### Practical Exercises

1. Create a `Particle` class with position, velocity, mass, and a method to update position.
2. Create an `Oscillator` class with amplitude, frequency, and a method returning displacement at time `t`.
3. Create a `Measurement` class with value and uncertainty and a method to format output.
4. Create a base `Oscillator` class and derived `DampedOscillator` class.
5. Use composition: a `Simulation` class containing a list of `Particle` objects.
6. Implement `__repr__` for a class and test it in the interpreter.

### Phase Project: Oscillator Class Project

Build a small program with classes for `Oscillator`, `DampedOscillator`, and `Simulation`. The simulation stores multiple oscillators, advances time, and prints or saves positions. Include a short written justification of where OOP helped and where a function would have been simpler.

### Common Difficulties

- Forgetting `self`.
- Confusing class attributes with instance attributes.
- Overusing inheritance.
- Writing classes that only contain data with no behaviour.
- Misunderstanding `__init__` return value.
- Making everything global.

### Assessment Criteria

| Criterion               | Passing evidence                              |
| ----------------------- | --------------------------------------------- |
| Class design            | Clear state and behaviour                     |
| Constructor             | Correct use of `self` and instance attributes |
| Inheritance/composition | Appropriate choice and correct implementation |
| Special methods         | Useful `__str__`/`__repr__`                   |
| Judgement               | Explains when OOP is unnecessary              |

### Completion Requirements

- [ ] I can define a class with attributes and methods.
- [ ] I can explain `self` and `__init__`.
- [ ] I can use inheritance and composition appropriately.
- [ ] I can implement special methods.
- [ ] I have completed the oscillator class project.
- [ ] I can justify when OOP is or is not useful.

---

## Phase 8: Essential Computer Science Concepts

### Phase Objectives

Understand practical computer science concepts that improve programming ability: complexity, searching, sorting, data representation, references, iterators, generators, recursion analysis, and code quality.

### Prerequisites

Phase 7 complete.

### Modules and Topics

| Module                               | Topics and subtopics                                                                                 | Learning objectives                                 |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| 8.1 Algorithms and complexity        | Input size; growth rates; Big-O intuition; time vs space                                             | Estimate how algorithms scale.                      |
| 8.2 Searching                        | Linear search; binary search; sorted-input requirement                                               | Implement and compare search algorithms.            |
| 8.3 Sorting                          | Selection sort; insertion sort; bubble sort; using `sorted`; stability concept at introductory level | Implement basic sorts and explain their trade-offs. |
| 8.4 Data representation              | Binary basics; integers; floating-point representation; text encoding at high level                  | Explain why numbers are not exact.                  |
| 8.5 Memory and references            | Objects; references; identity; mutability consequences                                               | Predict aliasing and mutation effects.              |
| 8.6 Iterators and generators         | Iterable vs iterator; `iter`/`next`; generator functions; lazy evaluation                            | Write and use simple generators.                    |
| 8.7 Functional concepts              | Pure functions; side effects; map/filter/reduce idea; immutability benefits                          | Recognise functional style and its limits.          |
| 8.8 Recursion analysis               | Base case; recursion depth; call stack; when recursion is appropriate                                | Analyse simple recursive algorithms.                |
| 8.9 Software architecture basics     | Separation of concerns; interfaces; modules; dependencies                                            | Organise programs into clear parts.                 |
| 8.10 Readability and maintainability | Naming; function size; comments; duplication; simplicity                                             | Improve code quality deliberately.                  |

### Learning Sequence

8.1 → 8.2 → 8.3 → 8.4 → 8.5 → 8.6 → 8.7 → 8.8 → 8.9 → 8.10.

### Expected Competencies

- Explain Big-O intuitively for simple loops and searches.
- Implement linear search, binary search, and basic sorts.
- Explain floating-point representation and rounding limitations.
- Predict reference/aliasing behaviour.
- Write a simple generator.
- Refactor code for readability.

### Practical Exercises

1. Implement linear search and binary search; count comparisons.
2. Implement insertion sort and selection sort; test on small lists.
3. Time or count operations for list membership vs set membership.
4. Demonstrate floating-point rounding with `0.1 + 0.2`.
5. Create two variables referencing the same list and show mutation effects.
6. Write a generator that yields squares of numbers.
7. Refactor a long function into smaller functions with clear names.

### Phase Project: Algorithm Comparison Report

Create a notebook or Markdown report comparing linear search, binary search, set membership, insertion sort, and Python’s `sorted`. Include code, test data, operation counts or timings, and a written explanation of when each is appropriate.

### Common Difficulties

- Thinking Big-O is exact timing.
- Using binary search on unsorted data.
- Believing floats are exact.
- Confusing references with copies.
- Overusing recursion.
- Writing clever but unreadable code.

### Assessment Criteria

| Criterion         | Passing evidence                        |
| ----------------- | --------------------------------------- |
| Complexity        | Correct intuitive explanation of growth |
| Searching/sorting | Correct implementations and comparisons |
| Representation    | Explains floating-point and references  |
| Generators        | Writes and uses a simple generator      |
| Code quality      | Refactors for clarity                   |

### Completion Requirements

- [ ] I can explain Big-O intuitively for simple algorithms.
- [ ] I can implement linear and binary search.
- [ ] I can implement at least two basic sorting algorithms.
- [ ] I can explain floating-point rounding and references.
- [ ] I can write a simple generator.
- [ ] I have completed the algorithm comparison report.

---

## Phase 9: Scientific Python Ecosystem

### Phase Objectives

Learn the core scientific Python libraries in a safe order: NumPy, Matplotlib, SciPy, Pandas, and SymPy. For each library, understand its purpose, prerequisites, essential concepts, and practical competencies.

### Prerequisites

Phases 1–8 complete. In particular: functions, lists, dictionaries, files, exceptions, OOP basics, and basic complexity intuition.

### Module 9A: NumPy

**Purpose:** Efficient numerical arrays and vectorised computation.

**Prerequisites:** Phase 4 data structures, Phase 5 functions, Phase 8 floating-point representation.

| Topic                   | Subtopics                                                             | Competency                     |
| ----------------------- | --------------------------------------------------------------------- | ------------------------------ |
| Arrays                  | `ndarray`; creation from lists; `arange`, `linspace`, `zeros`, `ones` | Create and inspect arrays      |
| Shapes and dimensions   | `shape`, `ndim`, `size`, reshaping                                    | Understand array structure     |
| Indexing and slicing    | Basic indexing; slicing; boolean masks                                | Select array subsets           |
| Vectorisation           | Elementwise operations; avoiding Python loops                         | Write efficient numerical code |
| Broadcasting            | Shape compatibility; scalar and array operations                      | Predict broadcast results      |
| Mathematical operations | Elementwise functions; aggregates; axes                               | Compute numerical results      |
| Linear algebra          | Matrix multiplication; determinants; solving systems                  | Use NumPy for matrix work      |
| Random numbers          | Random generator; uniform/normal samples; seeding                     | Reproducible simulations       |
| Statistics              | Mean, standard deviation, percentiles                                 | Summarise arrays               |

**Learning sequence:** array creation → shape → indexing → vectorisation → broadcasting → aggregates → linear algebra → random → statistics.

**Applications:** numerical tables, matrices, simulation state arrays, measurement arrays.

### Module 9B: Matplotlib

**Purpose:** Scientific visualisation.

**Prerequisites:** NumPy basics.

| Topic                    | Subtopics                                    | Competency                         |
| ------------------------ | -------------------------------------------- | ---------------------------------- |
| Basic plots              | `plot`; line plots; data series              | Plot functions and measurements    |
| Scatter plots            | Markers; labels; comparison of datasets      | Visualise relationships            |
| Histograms               | Bins; frequency; distribution shape          | Inspect data distributions         |
| Multiple plots           | Subplots; multiple lines; legends            | Build clear multi-panel figures    |
| Labels and titles        | Axis labels; units; titles; legends; limits  | Produce publication-quality labels |
| Customisation            | Line styles; colours; markers; annotations   | Improve readability                |
| Scientific visualisation | Function plots; experimental data; residuals | Visualise scientific results       |

**Learning sequence:** line → scatter → labels/legends → subplots → histogram → customisation → scientific figures.

### Module 9C: SciPy

**Purpose:** Scientific algorithms built on NumPy.

**Prerequisites:** NumPy; basic calculus and numerical methods readiness.

| Topic                     | Subtopics                                           | Competency                      |
| ------------------------- | --------------------------------------------------- | ------------------------------- |
| Numerical integration     | `quad`; integrand functions; error estimates        | Integrate functions numerically |
| Numerical differentiation | Finite differences; derivative approximations       | Estimate derivatives            |
| Root finding              | `brentq`; bracketing; initial guesses               | Solve equations numerically     |
| Optimisation              | `minimize`; objective functions; constraints basics | Find minima                     |
| Interpolation             | `interp1d`; linear/cubic interpolation              | Fill gaps in data               |
| Linear algebra            | Matrix decompositions; solving systems              | Use SciPy linear algebra        |
| Differential equations    | `solve_ivp`; initial value problems                 | Solve ODEs numerically          |

**Learning sequence:** integration → differentiation → root finding → interpolation → optimisation → linear algebra → ODEs.

### Module 9D: Pandas

**Purpose:** Tabular experimental data handling.

**Prerequisites:** NumPy basics; CSV/file handling.

| Topic                 | Subtopics                                              | Competency                |
| --------------------- | ------------------------------------------------------ | ------------------------- |
| Series and DataFrames | Creation; indexing; columns; dtypes                    | Represent tabular data    |
| Import/export         | `read_csv`; `to_csv`; missing values                   | Load and save datasets    |
| Cleaning              | Missing values; duplicates; type conversion            | Clean experimental data   |
| Selection/filtering   | Column selection; boolean filters; `loc`/`iloc` basics | Query datasets            |
| Grouping/statistics   | `groupby`; mean; count; describe                       | Summarise experiments     |
| Export                | Processed tables; summary tables                       | Save reproducible outputs |

**Learning sequence:** DataFrame creation → read CSV → inspect → select/filter → clean → statistics → export.

### Module 9E: SymPy

**Purpose:** Symbolic mathematics.

**Prerequisites:** Python basics; algebra and calculus concepts.

| Topic                   | Subtopics                              | Competency                 |
| ----------------------- | -------------------------------------- | -------------------------- |
| Symbols and expressions | `symbols`; expressions; simplification | Build symbolic expressions |
| Differentiation         | `diff`; higher derivatives             | Differentiate symbolically |
| Integration             | `integrate`; definite/indefinite       | Integrate symbolically     |
| Limits                  | `limit`; one-sided limits              | Compute limits             |
| Equation solving        | `solve`; systems basics                | Solve symbolic equations   |
| Expression manipulation | Substitution; factoring; expansion     | Transform expressions      |

**Learning sequence:** symbols → expressions → simplify → differentiate → integrate → limits → solve.

### Expected Competencies

- Use NumPy arrays instead of lists for numerical computation.
- Vectorise simple calculations.
- Produce clear scientific plots with labels and units.
- Use SciPy for integration, root finding, interpolation, and simple ODEs.
- Load, clean, filter, and summarise CSV data with Pandas.
- Use SymPy for symbolic differentiation, integration, and equation solving.

### Practical Exercises

1. NumPy: compute mean and standard deviation of an array; create a matrix and solve a linear system.
2. Matplotlib: plot `sin(x)` and `cos(x)` with labels and legend.
3. SciPy: integrate a function; find a root; interpolate a small dataset.
4. Pandas: load a CSV of measurements, clean missing values, compute grouped means.
5. SymPy: differentiate and integrate a polynomial symbolically; solve a quadratic equation.
6. Combined: load data with Pandas, compute with NumPy, plot with Matplotlib.

### Phase Project: Scientific Library Mini-Suite

Create a notebook or multi-file project with five sections: NumPy numerical array analysis, Matplotlib function plots, SciPy integration/root finding, Pandas experimental data cleaning, and SymPy symbolic derivation. Each section must include code, output, and a short explanation of when that library is appropriate.

### Common Difficulties

- Treating NumPy arrays like Python lists.
- Broadcasting shape errors.
- Plotting without labels or units.
- Using SciPy functions without understanding inputs.
- Pandas indexing confusion.
- SymPy expressions vs numerical values.
- Installing libraries without understanding environments.

### Assessment Criteria

| Criterion      | Passing evidence                                              |
| -------------- | ------------------------------------------------------------- |
| NumPy          | Correct array creation, indexing, vectorisation, broadcasting |
| Matplotlib     | Clear labelled plots and subplots                             |
| SciPy          | Correct use of at least four scientific routines              |
| Pandas         | Correct loading, cleaning, filtering, summarising             |
| SymPy          | Correct symbolic differentiation/integration/solving          |
| Library choice | Explains when each library is appropriate                     |

### Completion Requirements

- [ ] I can use NumPy arrays and vectorisation.
- [ ] I can create labelled scientific plots.
- [ ] I can use SciPy for integration, root finding, interpolation, and ODEs.
- [ ] I can load and clean tabular data with Pandas.
- [ ] I can use SymPy for symbolic mathematics.
- [ ] I have completed the scientific library mini-suite.
- [ ] I can explain the purpose of each library.

---

## Phase 10: Mathematics and Numerical Computing

### Phase Objectives

Connect Python to mathematical and numerical methods: floating-point precision, numerical errors, differentiation, integration, root finding, interpolation, linear algebra, eigenvalues, and ODEs.

### Prerequisites

Phase 9 NumPy/SciPy; calculus; basic linear algebra.

### Modules and Topics

| Topic                                   | Mathematical prerequisite     | Python prerequisite | Practical competency                   |
| --------------------------------------- | ----------------------------- | ------------------- | -------------------------------------- |
| Numerical vs analytical solutions       | Basic calculus                | Functions, NumPy    | Compare exact and approximate results  |
| Floating-point representation           | None beyond basic arithmetic  | Python floats       | Explain rounding and machine precision |
| Numerical precision and rounding errors | Basic algebra                 | NumPy               | Demonstrate error accumulation         |
| Numerical stability                     | Basic calculus                | SciPy/NumPy         | Recognise unstable algorithms          |
| Numerical differentiation               | Derivatives                   | Functions, NumPy    | Implement finite differences           |
| Numerical integration                   | Definite integrals            | SciPy, NumPy        | Use trapezoid/Simpson/`quad`           |
| Root finding                            | Continuous functions          | SciPy               | Use bisection/`brentq`                 |
| Interpolation                           | Functions and data            | SciPy/NumPy         | Interpolate and assess error           |
| Linear algebra                          | Matrices, vectors             | NumPy               | Solve systems, multiply matrices       |
| Eigenvalues/eigenvectors                | Linear algebra                | NumPy               | Compute and interpret eigenpairs       |
| ODEs                                    | Differential equations basics | SciPy `solve_ivp`   | Solve initial value problems           |
| Computational modelling                 | Algebra/calculus              | All above           | Build a simple model and validate it   |

### Learning Sequence

Numerical vs analytical → floating-point → precision/rounding → stability → differentiation → integration → root finding → interpolation → linear algebra → eigenvalues → ODEs → modelling.

### Expected Competencies

- Explain why numerical results are approximate.
- Implement finite-difference derivatives and basic numerical integration.
- Use root-finding and interpolation correctly.
- Solve linear systems and compute eigenvalues.
- Solve simple ODEs with `solve_ivp`.
- Validate numerical results against analytical cases.

### Practical Exercises

1. Compare analytical and numerical derivative of `sin(x)`.
2. Integrate a polynomial and a Gaussian numerically; compare with exact values.
3. Find the root of a nonlinear equation.
4. Interpolate noisy data and plot residuals.
5. Solve a 2×2 and 3×3 linear system.
6. Compute eigenvalues of a symmetric matrix.
7. Solve `dy/dt = -k y` numerically and compare with exponential solution.

### Phase Project: Numerical Methods Toolkit

Build a reusable module with functions for numerical derivative, trapezoidal integration, root finding, interpolation, linear-system solving, and ODE solving. Include a test script comparing each method against an analytical case and a short report on error behaviour.

### Common Difficulties

- Assuming numerical results are exact.
- Choosing poor step sizes.
- Confusing interpolation with extrapolation.
- Misinterpreting eigenvalues.
- Using ODE solvers without checking units and initial conditions.
- Ignoring numerical instability.

### Assessment Criteria

| Criterion      | Passing evidence                                                    |
| -------------- | ------------------------------------------------------------------- |
| Precision      | Explains floating-point and rounding errors                         |
| Methods        | Correct implementation/use of derivative, integration, root finding |
| Linear algebra | Correct matrix operations and eigenvalue interpretation             |
| ODEs           | Correct initial value problem solution and validation               |
| Error analysis | Compares numerical and analytical results                           |

### Completion Requirements

- [ ] I can explain numerical approximation and rounding error.
- [ ] I can compute numerical derivatives and integrals.
- [ ] I can find roots and interpolate data.
- [ ] I can solve linear systems and compute eigenvalues.
- [ ] I can solve simple ODEs numerically.
- [ ] I have completed the numerical methods toolkit.
- [ ] I validate numerical results against analytical cases.

---

## Phase 11: Python for Physics

### Phase Objectives

Apply Python, NumPy, SciPy, Matplotlib, Pandas, and numerical methods to physics problems, data analysis, uncertainty, modelling, Monte Carlo, Fourier analysis, and signal processing.

### Prerequisites

Phases 9 and 10; introductory mechanics, electromagnetism, thermodynamics, and mathematical methods.

### Application Map

| Application              | Physics concepts                 | Mathematics                 | Python/libraries              | Expected implementation               |
| ------------------------ | -------------------------------- | --------------------------- | ----------------------------- | ------------------------------------- |
| Motion in 1D             | Position, velocity, acceleration | Derivatives, integration    | NumPy, Matplotlib             | Simulate and plot motion              |
| Projectile motion        | Kinematics, gravity              | Quadratic equations, ODEs   | NumPy, SciPy, Matplotlib      | Simulate trajectory with/without drag |
| Harmonic oscillator      | Restoring force, frequency       | ODEs, trigonometry          | SciPy `solve_ivp`, Matplotlib | Solve and plot oscillation            |
| Damped oscillator        | Damping, decay                   | ODEs, exponentials          | SciPy, NumPy                  | Compare damping regimes               |
| Driven oscillator        | Resonance, forcing               | ODEs, periodic functions    | SciPy, Matplotlib             | Simulate response vs frequency        |
| Coupled oscillators      | Coupling, normal modes           | Linear algebra, eigenvalues | NumPy, SciPy                  | Simulate coupled masses               |
| Newtonian mechanics      | Forces, momentum                 | Vectors, ODEs               | NumPy, SciPy                  | Integrate equations of motion         |
| Electric/magnetic fields | Fields, forces, potential        | Vector calculus basics      | NumPy, Matplotlib             | Compute and visualise fields          |
| Gravitational systems    | Gravitation, orbits              | ODEs, vectors               | SciPy, NumPy                  | Simulate simple orbits                |
| Thermodynamic data       | Temperature, heat, statistics    | Statistics, fitting         | Pandas, NumPy, Matplotlib     | Analyse experimental data             |
| Measurement uncertainty  | Error, precision                 | Error propagation           | NumPy, Pandas                 | Compute and report uncertainty        |
| Curve fitting            | Models and parameters            | Least squares, regression   | SciPy `curve_fit`, Matplotlib | Fit experimental data                 |
| Statistical analysis     | Distributions, mean, variance    | Statistics                  | NumPy, Pandas, SciPy          | Summarise and test data               |
| Monte Carlo              | Random processes                 | Probability                 | NumPy                         | Simulate and estimate                 |
| Fourier analysis         | Frequencies, spectra             | Fourier series/transform    | NumPy FFT, Matplotlib         | Compute and interpret spectra         |
| Signal processing        | Noise, filtering                 | Frequency domain            | NumPy, SciPy                  | Basic filtering and analysis          |

### Learning Sequence

1D motion → projectile → harmonic oscillator → damped → driven → coupled → Newtonian systems → fields/gravitation → thermodynamic data → uncertainty/error propagation → curve fitting → statistics → Monte Carlo → Fourier → signal processing.

### Expected Competencies

- Translate a physics problem into variables, equations, and numerical steps.
- Choose analytical vs numerical methods appropriately.
- Simulate simple mechanical systems with ODE solvers.
- Analyse experimental data with uncertainties and curve fitting.
- Use Monte Carlo methods for probabilistic estimates.
- Interpret Fourier spectra and basic filtered signals.
- Validate models against limiting cases and units.

### Practical Exercises

1. Simulate 1D constant-acceleration motion and compare with analytical solution.
2. Projectile motion with and without linear drag; plot trajectories.
3. Solve harmonic oscillator and check period against `2π/ω`.
4. Compare underdamped, critically damped, and overdamped oscillators.
5. Simulate coupled oscillators and inspect normal-mode behaviour.
6. Compute electric field along an axis for point charges.
7. Fit a linear and quadratic model to experimental data; plot residuals.
8. Propagate uncertainty through a simple formula.
9. Estimate π by Monte Carlo.
10. Compute FFT of a sum of sine waves and identify frequencies.

### Phase Project: Computational Physics Mini-Suite

Create a multi-module project containing at least five applications: projectile motion, damped oscillator, experimental data analysis with uncertainty and curve fitting, Monte Carlo estimation, and Fourier analysis of a synthetic signal. Each module must include input parameters, computation, plots, validation against an analytical or limiting case, and a short report.

### Common Difficulties

- Unit inconsistencies.
- Confusing analytical and numerical solutions.
- Poor ODE solver settings.
- Misinterpreting uncertainty and error propagation.
- Overfitting data.
- Misreading FFT frequencies and sampling.
- Plotting without physical labels.

### Assessment Criteria

| Criterion                | Passing evidence                              |
| ------------------------ | --------------------------------------------- |
| Physics translation      | Correct variables, equations, units           |
| Numerical implementation | Correct ODE/integration/fitting               |
| Data analysis            | Correct uncertainty and statistical treatment |
| Visualisation            | Clear plots with units and labels             |
| Validation               | Compares with analytical/limiting cases       |
| Interpretation           | Explains physical meaning of results          |

### Completion Requirements

- [ ] I can simulate 1D motion and projectile motion.
- [ ] I can solve harmonic, damped, and driven oscillator problems.
- [ ] I can analyse experimental data with uncertainty and curve fitting.
- [ ] I can perform a Monte Carlo simulation.
- [ ] I can compute and interpret a Fourier spectrum.
- [ ] I have completed the computational physics mini-suite.
- [ ] I validate results against analytical or limiting cases.

---

## Phase 12: Software Engineering and Professional Practices

### Phase Objectives

Make scientific code reproducible, readable, testable, and maintainable: style, documentation, type hints, testing, Git, virtual environments, dependencies, project structure, and profiling.

### Prerequisites

Phases 9–11; at least one working scientific project.

### Modules and Topics

| Module                    | Topics                                                        | Learning objectives                 |
| ------------------------- | ------------------------------------------------------------- | ----------------------------------- |
| 12.1 Code organisation    | Modules, packages, separation of concerns                     | Organise a project into clear parts |
| 12.2 Naming and PEP 8     | Naming conventions, formatting, imports, line length          | Write consistent readable code      |
| 12.3 Documentation        | Docstrings; module/function docs; README concept              | Document purpose and usage          |
| 12.4 Type hints           | Function annotations; basic typing; static checking concept   | Make interfaces clearer             |
| 12.5 Testing              | Unit tests; assertions; test cases; edge cases                | Test functions independently        |
| 12.6 Git fundamentals     | Repository; commits; history; branches basics                 | Track changes and recover versions  |
| 12.7 Virtual environments | Creating/activating environments; isolation                   | Reproduce dependencies              |
| 12.8 Package management   | `pip`; requirements files; dependency pinning basics          | Record and install dependencies     |
| 12.9 Project structure    | Source layout; data/output folders; notebooks vs scripts      | Structure reproducible projects     |
| 12.10 Reproducibility     | Fixed seeds; documented parameters; scripts over manual steps | Re-run results reliably             |
| 12.11 Performance         | Profiling; vectorisation; avoiding premature optimisation     | Improve code where it matters       |

### Learning Sequence

12.1 → 12.2 → 12.3 → 12.4 → 12.5 → 12.6 → 12.7 → 12.8 → 12.9 → 12.10 → 12.11.

### Expected Competencies

- Refactor a scientific project into modules.
- Write docstrings and a README.
- Add type hints to public functions.
- Write and run unit tests for numerical functions.
- Use Git commits meaningfully.
- Create and use a virtual environment.
- Record dependencies in a requirements file.
- Profile code and improve obvious bottlenecks.

### Practical Exercises

1. Refactor a previous project into at least three modules.
2. Add docstrings to every public function.
3. Add type hints to function signatures.
4. Write five unit tests for numerical functions.
5. Initialise a Git repository and make at least five meaningful commits.
6. Create a virtual environment and install NumPy/SciPy/Matplotlib/Pandas.
7. Write a requirements file.
8. Profile a loop-heavy calculation and vectorise it.

### Phase Project: Reproducible Refactored Scientific Project

Take the Computational Physics Mini-Suite and refactor it into a reproducible project with: `README.md`, source folder, tests folder, requirements file, virtual environment instructions, Git history, documented parameters, and one command/script that reproduces the main results.

### Common Difficulties

- Treating notebooks as the only project form.
- Not recording dependencies.
- Committing generated data or secrets.
- Writing tests that only check the happy path.
- Over-optimising before profiling.
- Using vague commit messages.

### Assessment Criteria

| Criterion       | Passing evidence                              |
| --------------- | --------------------------------------------- |
| Structure       | Clear source/tests/data separation            |
| Documentation   | README and docstrings explain usage           |
| Testing         | Unit tests cover normal and edge cases        |
| Version control | Meaningful Git history                        |
| Reproducibility | Environment and dependencies recorded         |
| Performance     | Profiling evidence and justified optimisation |

### Completion Requirements

- [ ] I can organise a project into modules.
- [ ] I follow consistent naming and formatting.
- [ ] I write docstrings and a README.
- [ ] I can write basic unit tests.
- [ ] I can use Git for version control.
- [ ] I can create a virtual environment and requirements file.
- [ ] I have completed the reproducible refactored project.

---

## Phase 13: Independent Programming Projects

### Phase Objectives

Integrate all previous phases by completing independent projects at beginner, intermediate, and advanced levels. The goal is independent problem-solving, not copying solutions.

### Prerequisites

Phases 1–12 complete, or Phases 1–11 plus Phase 12 in parallel for advanced projects.

---

### Beginner Projects

For each project: problem statement, prerequisites, objectives, concepts/tools, development stages, outputs, testing criteria, extensions.

#### B1. Mathematical Calculator

- **Problem statement:** Build a command-line calculator for arithmetic, powers, roots, trigonometric functions, and simple statistics.
- **Prerequisites:** Phases 2–3.
- **Objectives:** Practise input validation, conditionals, loops, and functions.
- **Concepts/tools:** `input`, `float`, `if`, `while`, functions, `math`.
- **Stages:** menu → input parsing → operations → validation → loop until exit.
- **Outputs:** working CLI calculator with error messages.
- **Testing:** invalid numbers, division by zero, unknown menu choice.
- **Extensions:** history of calculations; unit-aware output.

#### B2. Unit Conversion Program

- **Problem statement:** Convert between physical units with a menu and validation.
- **Prerequisites:** Phases 2–4.
- **Objectives:** Use dictionaries for conversion factors and functions for conversion logic.
- **Concepts/tools:** dictionaries, functions, input validation.
- **Stages:** define units → conversion functions → menu → tests.
- **Outputs:** reliable converter for at least 10 conversions.
- **Testing:** zero, negative values where invalid, unknown units.
- **Extensions:** temperature offsets; save conversion history.

#### B3. Basic Numerical Equation Solver

- **Problem statement:** Solve linear and quadratic equations and simple root-finding by bisection.
- **Prerequisites:** Phases 3–5; basic algebra.
- **Objectives:** Translate formulas and algorithms into functions.
- **Concepts/tools:** functions, conditionals, loops, `math`.
- **Stages:** quadratic solver → bisection → validation → tests.
- **Outputs:** solver with clear output and edge-case handling.
- **Testing:** no real roots, zero coefficients, bracket failure.
- **Extensions:** Newton–Raphson method.

#### B4. Mathematical Function Visualizer

- **Problem statement:** Plot selected mathematical functions with user-chosen range.
- **Prerequisites:** Phase 9 Matplotlib/NumPy basics.
- **Objectives:** Use arrays, vectorisation, and labelled plots.
- **Concepts/tools:** NumPy, Matplotlib, functions.
- **Stages:** function menu → array generation → plot → labels/legend.
- **Outputs:** clear plots for at least five functions.
- **Testing:** invalid range, singularities, empty data.
- **Extensions:** derivative overlay; multiple functions.

---

### Intermediate Projects

#### I1. Projectile Motion Simulator

- **Problem statement:** Simulate projectile motion with optional linear air drag; compare with analytical no-drag case.
- **Prerequisites:** Phases 9–10; kinematics.
- **Objectives:** Implement ODE solving, plot trajectories, validate limiting case.
- **Concepts/tools:** NumPy, SciPy `solve_ivp`, Matplotlib.
- **Stages:** no-drag analytical → numerical no-drag → drag model → plots → validation.
- **Outputs:** trajectory plots, range comparison, parameter report.
- **Testing:** zero gravity limit; zero drag matches analytical; unit checks.
- **Extensions:** quadratic drag; launch angle sweep.

#### I2. Harmonic Oscillator Simulator

- **Problem statement:** Simulate undamped harmonic motion and compare period and amplitude.
- **Prerequisites:** Phase 10 ODEs.
- **Objectives:** Translate `m x'' = -k x` into first-order system; validate period.
- **Concepts/tools:** SciPy `solve_ivp`, NumPy, Matplotlib.
- **Stages:** equation setup → solver → plot → period check → energy check.
- **Outputs:** position/velocity plots and period error.
- **Testing:** different masses/spring constants; energy conservation.
- **Extensions:** phase-space plot.

#### I3. Damped Oscillator Simulator

- **Problem statement:** Simulate underdamped, critically damped, and overdamped cases.
- **Prerequisites:** I2.
- **Objectives:** Compare damping regimes and decay behaviour.
- **Concepts/tools:** ODE solver, parameter sweeps, plotting.
- **Stages:** model → regime selection → plots → decay comparison.
- **Outputs:** comparative plots and regime classification.
- **Testing:** critical damping behaviour; long-time decay.
- **Extensions:** fit decay envelope.

#### I4. Experimental Data Analysis Program

- **Problem statement:** Load a CSV dataset, clean it, compute statistics, propagate uncertainty, and plot results.
- **Prerequisites:** Phase 9 Pandas/Matplotlib; Phase 11 uncertainty.
- **Objectives:** Build a reproducible data-analysis pipeline.
- **Concepts/tools:** Pandas, NumPy, Matplotlib, CSV.
- **Stages:** load → clean → validate → statistics → plots → export summary.
- **Outputs:** cleaned CSV, summary table, plots, report.
- **Testing:** missing values, duplicates, bad numeric rows.
- **Extensions:** grouped analysis by trial condition.

#### I5. Curve-Fitting Application

- **Problem statement:** Fit linear and nonlinear models to experimental data and report residuals and parameter uncertainty.
- **Prerequisites:** Phase 10 least squares; Phase 11 curve fitting.
- **Objectives:** Use `curve_fit`, assess fit quality, avoid overfitting.
- **Concepts/tools:** SciPy `curve_fit`, NumPy, Matplotlib.
- **Stages:** load data → model definition → fit → residuals → report.
- **Outputs:** fitted parameters, uncertainties, residual plots.
- **Testing:** synthetic data with known parameters; poor model comparison.
- **Extensions:** weighted fitting; model selection.

---

### Advanced Projects

#### A1. Numerical Differential Equation Solver

- **Problem statement:** Build a reusable ODE solver toolkit for first-order systems with configurable parameters and validation.
- **Prerequisites:** Phases 10–12.
- **Objectives:** Design reusable numerical software with tests and documentation.
- **Concepts/tools:** SciPy `solve_ivp`, NumPy, unit tests, modules.
- **Stages:** interface design → solver wrapper → validation → tests → example problems.
- **Outputs:** module, tests, examples, README.
- **Testing:** known analytical solutions; invalid inputs; convergence checks.
- **Extensions:** adaptive step comparison; event detection.

#### A2. Monte Carlo Simulation

- **Problem statement:** Estimate a physical or mathematical quantity by Monte Carlo and report uncertainty.
- **Prerequisites:** Phase 11 Monte Carlo; statistics.
- **Objectives:** Use random sampling, reproducibility, convergence analysis.
- **Concepts/tools:** NumPy random generator, statistics, Matplotlib.
- **Stages:** model → sampling → convergence study → uncertainty estimate → report.
- **Outputs:** estimate, uncertainty, convergence plot, seed documentation.
- **Testing:** known analytical case; different seeds; sample-size scaling.
- **Extensions:** variance reduction.

#### A3. Computational Physics Project

- **Problem statement:** Choose a physics system such as coupled oscillators, orbit, or field calculation; model it numerically and validate it.
- **Prerequisites:** Phases 10–12; physics background.
- **Objectives:** Integrate modelling, numerical methods, visualisation, and validation.
- **Concepts/tools:** NumPy, SciPy, Matplotlib, tests.
- **Stages:** literature-free model derivation from known physics → numerical formulation → implementation → validation → report.
- **Outputs:** code, plots, validation report, limitations.
- **Testing:** limiting cases, conservation laws, convergence.
- **Extensions:** parameter sweep or interactive parameters.

#### A4. Scientific Data Analysis Application

- **Problem statement:** Build an end-to-end analysis application for a realistic experimental dataset.
- **Prerequisites:** Phases 9–12.
- **Objectives:** Clean, analyse, visualise, fit, and report data reproducibly.
- **Concepts/tools:** Pandas, NumPy, SciPy, Matplotlib, tests, README.
- **Stages:** data audit → cleaning → analysis → fitting → visualisation → report.
- **Outputs:** reproducible pipeline and final report.
- **Testing:** malformed rows, missing data, reproducible outputs.
- **Extensions:** command-line arguments; configuration file.

#### A5. Complete Scientific Computing Project

- **Problem statement:** Combine multiple libraries and numerical methods in one coherent project with reproducible structure.
- **Prerequisites:** Phase 12 complete.
- **Objectives:** Demonstrate independent scientific programming at a professional beginner level.
- **Concepts/tools:** NumPy, SciPy, Pandas, Matplotlib, SymPy where appropriate, tests, Git, virtual environment.
- **Stages:** proposal → design → implementation → validation → documentation → reproducibility check.
- **Outputs:** repository with README, source, tests, requirements, results, and report.
- **Testing:** unit tests, validation against analytical/known results, clean rerun.
- **Extensions:** performance profiling; alternative model comparison.

### Phase 13 Completion Requirements

- [ ] I completed at least two beginner projects.
- [ ] I completed at least two intermediate projects.
- [ ] I completed at least one advanced project with tests and documentation.
- [ ] I can explain every part of my code without copying.
- [ ] I can reproduce my results from a clean environment.
- [ ] I have documented limitations and validation checks.

---

## Final Completion Criteria

You are ready to consider yourself an independent beginner-to-intermediate scientific Python programmer when all of the following are true:

- [ ] You can write, debug, and explain Python programs using variables, control flow, data structures, functions, files, exceptions, and basic OOP.
- [ ] You can use NumPy, Matplotlib, SciPy, Pandas, and SymPy appropriately.
- [ ] You can implement numerical differentiation, integration, root finding, interpolation, linear algebra, and ODE solving.
- [ ] You can analyse experimental data with uncertainty, statistics, and curve fitting.
- [ ] You can simulate at least three physics systems and validate them against analytical or limiting cases.
- [ ] You can structure a reproducible project with modules, tests, documentation, Git, virtual environments, and requirements files.
- [ ] You can complete an advanced scientific computing project independently.
- [ ] You can explain why your code works, where it may fail, and how you tested it.

> **Final rule:** Do not mark the roadmap complete because you finished reading. Mark it complete only when you can independently build, test, explain, and reproduce a scientific Python project.
