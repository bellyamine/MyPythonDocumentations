# Python Learning Roadmap: From Absolute Zero to Scientific Computing

**For:** an undergraduate physics student with no programming background, on Linux Mint.  
**Pace:** 8–10 hours per week (planned at 9).  
**Length:** 64 study weeks plus 6 flex weeks, about 16 months and 575 hours.  
**Suggested start:** Monday 4 January 2027.  
**Cost:** every required resource is free.  
**Resources checked:** 29 December 2026.

This is a study plan, not a textbook. It tells you what to study, where, in what order, what to build, and what you must be able to do before moving on.

## Contents

- How to Use This Roadmap

  - The one rule
  - Knowledge levels
  - Weekly routine (9 hours)
  - Rules that make you independent
  - Assessment protocol

- Resources

  - The five primary resources
  - Narrow supplements (gap fillers only)
  - Evaluation of FYPLC
  - What you deliberately skip
  - Coverage gaps and how they are handled
  - Currency and version notes
  - How the links were verified

- Linux Mint Setup

- Study Map and Timeline

  - Why this duration

- Weekly Schedule

  - Stage A. Foundations (weeks 1–8)
  - Stage B. Core programming (weeks 9–19)
  - Stage C. Advanced Python and computer science (weeks 20–29)
  - Stage D. Scientific stack and data (weeks 30–39)
  - Stage E. Numerical methods (weeks 40–48)
  - Stage F. Physics simulation and performance (weeks 49–57)
  - Stage G. Capstone (weeks 58–64)

- Phase Guide

  - Phase 1: Programming and Computing Foundations
  - Phase 2: Python Fundamentals
  - Phase 3: Control Flow and Computational Thinking
  - Phase 5: Functions and Modular Programming
  - Phase 4: Python Data Structures
  - Phase 6: Files, Exceptions and Debugging
  - Phase 7: Intermediate and Advanced Python
  - Phase 8: Essential Computer Science Concepts
  - Phase 9: Scientific Python Ecosystem
  - Phase 10: Numerical Methods and Scientific Computing
  - Phase 11: Python for Physics
  - Phase 12: Software Engineering and Professional Practices

- Phase 13: Independent Projects

  - Beginner projects
  - Intermediate projects
  - Advanced projects

- Completion Standard

- Progress Tracking

  - Gate record
  - Projects
  - Weeks

## How to Use This Roadmap

### The one rule

Follow the weekly schedule. Each row names the exact material and the work to do. The phase chapters explain why the material matters and how you are assessed. If a row and a phase chapter seem to differ, the row decides the timing and the phase chapter decides the pass standard.

### Knowledge levels

| Mark  | Level       | Meaning                                                                                               |
| ----- | ----------- | ----------------------------------------------------------------------------------------------------- |
| **E** | Essential   | Required to pass the phase.                                                                           |
| **R** | Recommended | Do it in the scheduled week. It may be postponed to a flex week, but not dropped before the capstone. |
| **O** | Optional    | Never needed to complete this roadmap.                                                                |

### Weekly routine (9 hours)

| Block                 | Time  | What you do                                                                                     |
| --------------------- | ----- | ----------------------------------------------------------------------------------------------- |
| Retrieval warm-up     | 0.5 h | Re-solve, from an empty file, one exercise you did two weeks ago.                               |
| Study                 | 2.5 h | Read the listed sections. Type every example yourself and predict its output before running it. |
| Exercises             | 3.5 h | Solve the listed exercises without looking at solutions.                                        |
| Assignment or project | 2 h   | Do the week’s independent task.                                                                 |
| Review                | 0.5 h | Update your error log, commit your work, tick the tracker.                                      |

Split this into three or four sessions. Short, frequent sessions work better than one long day.

### Rules that make you independent

2. **No AI-written code** in exercises, projects or assessments, and turn off editor autocomplete assistants such as Copilot. After an assessment you may use an AI tool to discuss your solution.
4. **The 30-minute rule.** When stuck: restate the problem, solve a tiny case by hand, write pseudocode, print intermediate values. Only after 30 minutes read a hint or solution. Then close it, wait a day, and solve the problem again from scratch.
6. **Error log.** Keep `error_log.md` with four columns: error, cause, fix, how to prevent it.
8. **Predict first.** Before running a numerical program, write down what you expect: units, sign, order of magnitude, limiting cases. This is your physics training applied to code.
10. **Falling behind.** Never skip an assessment to catch up. Use a flex week, or let the whole schedule slide.

### Assessment protocol

Every assessment uses the same rules.

- Start from empty files, with a timer. You may read official documentation. No course notes, no old solutions, no AI, no web search.
- **Knowledge checkpoint:** answer each question aloud or in writing in two or three sentences, then check against the source sections. Pass at 80% or more.
- **Practical test:** a task passes only if the program runs from a fresh terminal and gives correct results for every stated check, including edge cases.
- **If you fail:** note which skill failed, redo those sections and exercises, wait at least three days, and take a variant of the test (change the data, the numbers and the story).

## Resources

### The five primary resources

| ID  | Resource                                                                                                                                               | Role in this roadmap                                                                                                               | Cost                                | Status                       |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ---------------------------- |
| R1  | [Python Programming MOOC, University of Helsinki](https://programming-26.mooc.fi/)                                                                     | The core course: all language fundamentals, data structures, files, errors, OOP, functional tools. Automatically tested exercises. | Free                                | Essential                    |
| R2  | [TU Delft FYPLC, Python for Physicists](https://contemporary-physicslab.github.io/FYPLC/) ([source](https://github.com/Contemporary-Physicslab/FYPLC)) | Physics bridge: NumPy, loading and fitting data, measurement uncertainty. Notebooks 1–3 serve as skill checks.                     | Free                                | Essential                    |
| R3  | [Scientific Python Lectures](https://lectures.scientific-python.org/)                                                                                  | NumPy, Matplotlib, SciPy, SymPy, advanced constructs, debugging, optimization.                                                     | Free                                | Essential                    |
| R4  | [Python Programming and Numerical Methods, Berkeley](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/Index.html)                      | Numerical methods, floating point, complexity, ODEs, Fourier analysis.                                                             | Free online (print edition is paid) | Essential                    |
| R5  | [Research Software Engineering with Python, Alan Turing Institute](https://alan-turing-institute.github.io/rse-course/)                                | Testing, project structure, dependencies, documentation, software design.                                                          | Free                                | Essential (selected modules) |

**Why these five.** R1 is a complete self-study course with hundreds of checked exercises, which a beginner needs more than anything else. R2 is your chosen physics course and is strongest where R1 is silent: data and uncertainty. R3 is the community-written guide to the libraries. R4 connects numerical mathematics to code at undergraduate level. R5 teaches the habits that make research code trustworthy.

### Narrow supplements (gap fillers only)

| ID  | Supplement                                                                                                                                                  | Gap it fills                                                                 | Where used                     |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------ |
| S1  | [Crash Course Computer Science](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo) videos 6, 7, 8, 11, 18, 19, 20                    | CPU, memory, storage, languages, operating systems                           | Phase 1 only                   |
| S2  | [Software Carpentry: The Unix Shell](https://swcarpentry.github.io/shell-novice/) and [Version Control with Git](https://swcarpentry.github.io/git-novice/) | Terminal and Git                                                             | Phases 1 and 12                |
| S3  | [pandas Getting Started tutorials](https://pandas.pydata.org/docs/getting_started/index.html)                                                               | pandas is barely covered by R1–R4                                            | Phase 9                        |
| S4  | Official documentation: [Python](https://docs.python.org/3/), [PEP 8](https://peps.python.org/pep-0008/)                                                    | Virtual environments, dataclasses, type hints, style                         | Reference, specific pages only |
| S5  | [Mark Newman, *Computational Physics*: programs and data](https://websites.umich.edu/~mejn/cp/programs.html)                                                | Real physics data sets (data only; the book itself is paid and not required) | Phase 11 projects              |

Do not add other courses. If an explanation does not click, re-read it, run smaller examples, and check the official documentation for that one function.

### Evaluation of FYPLC

I read the current [course repository](https://github.com/Contemporary-Physicslab/FYPLC) (last updated December 2026). It is well suited to you, and it stays in the plan. It was designed as a 32-hour minor course inside a physics lab, so it cannot be your only Python source.

| Notebook                                                                                                                                                           | What it gives you                                           | How this roadmap uses it                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------- |
| [1 Python Basics](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%201/Notebook%201%20Python%20Basics.ipynb)                     | Types, lists, tuples, NumPy first look, input, errors       | Setup reading in week 3; post-test as a check in week 8 |
| [2 Functions](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%202/Notebook%202%20Functions.ipynb)                               | Functions, imports, scope, first plotting                   | Post-test in week 19; plotting section in week 32       |
| [3 Program Flow](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%203/Notebook%203%20Program%20Flow%20Control.ipynb)             | Conditionals, loops, `range`, `break`                       | Post-test in week 19                                    |
| [4 Scientific Computing](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%204/Notebook%204%20Scientific%20Computing.ipynb)       | NumPy arrays, views and copies, vectorization, Monte Carlo  | **Studied fully** (week 30)                             |
| [5 Data in Python](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%205/Notebook%205%20Data%20in%20Python.ipynb)                 | Saving, loading, plotting, least-squares fitting, residuals | **Studied fully** (week 34)                             |
| [6 Measurement Uncertainty](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%206/Notebook%206%20Measurement%20uncertainty.ipynb) | Statistics, distributions, propagation, weighted fits       | **Studied fully** (weeks 35–36)                         |
| [Example exams 1–3](https://github.com/Contemporary-Physicslab/FYPLC/tree/main/content/python/Example%20exam)                                                      | Realistic mixed tasks                                       | Assessment in week 39                                   |

**Gaps found in notebooks 1–6:** computer and terminal basics; dictionaries and sets; serious string processing; general file handling and exception handling; classes and OOP; recursion and algorithms; testing; pandas; SymPy; most of SciPy; most numerical methods. R1, R3, R4, R5 and S1–S3 fill these.

### What you deliberately skip

| Material                                                                | Why                                                         |
| ----------------------------------------------------------------------- | ----------------------------------------------------------- |
| R1 Parts 13–14 (Pygame)                                                 | Game programming is outside your goal. Optional afterwards. |
| R2 Notebook 7 (GUIs), its Git and Pixi pages                            | Not needed; Git comes from S2 and environments from `venv`. |
| R3 “The Python language” chapters                                       | Duplicates R1.                                              |
| R4 Chapters 1–5 and 7, except sections named in this plan               | Duplicates R1.                                              |
| R4 Chapters 13 and 25; R3 image processing, scikit-learn, C interfacing | Optional later directions.                                  |

### Coverage gaps and how they are handled

| Topic                                 | Gap                                     | Handling                                                                                                                                |
| ------------------------------------- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Sets                                  | Not taught in the R1 sections used here | R4 2.5                                                                                                                                  |
| `zip`, `enumerate`                    | Little or nothing in R1                 | [Looping techniques](https://docs.python.org/3/tutorial/datastructures.html#looping-techniques) (S4)                                    |
| Dataclasses                           | Not in R1                               | [dataclasses documentation](https://docs.python.org/3/library/dataclasses.html) (S4)                                                    |
| Merge sort, insertion sort            | R4 teaches quicksort only               | Independent assignment in week 26, with the [Sorting HOWTO](https://docs.python.org/3/howto/sorting.html) for Python’s built-in sorting |
| Space complexity                      | Only brief treatment                    | Measurement task in week 26                                                                                                             |
| Markov chain Monte Carlo (Metropolis) | No free primary source in this set      | **Optional** and not assessed. Basic Monte Carlo is fully covered.                                                                      |
| Physics theory                        | These are programming resources         | Your university physics courses and textbooks. Each project states the model it needs.                                                  |
| Partial differential equations        | Outside the scope                       | Optional after the capstone                                                                                                             |

### Currency and version notes

- **R1 runs as yearly editions.** The links here point to the verified 2026 edition, which closes for submissions at the end of 2026. Do not start exercises in it. A 2027 edition is expected at `programming-27.mooc.fi`, but **I could not verify that it is open yet**. You first need it in week 4 (25 January). Use the same part numbers there. If it is still unavailable, read the [2026 pages](https://programming-26.mooc.fi/), solve the exercises locally with your own test inputs, and submit once the new edition opens.
- **Python version.** Linux Mint 27 ships a newer Python (3.14) than Mint 22.x (3.12). Either is fine. If a course tool fails on 3.14, check the course’s support page before changing your system Python. Never replace the system Python.
- **R4 was written in 2020.** Older function names may fail. Use `scipy.integrate.trapezoid` and `simpson` if `trapz` or `simps` raises an error, `numpy.trapezoid` instead of `np.trapz`, and prefer `np.random.default_rng()` for new random-number code (R2 also uses the older `np.random` functions, which still work).
- **R5 was last updated in 2024.** Its principles hold; some tool versions and continuous-integration examples are dated.
- The old `scipy-lectures.org` site is outdated. Use only `lectures.scientific-python.org`.

### How the links were verified

Chapter, section and exercise names were checked against the current source repositories of R1, R2, R3, R5, S2 and S3, and against the published table of contents of R4. Individual web addresses were largely built from those file paths, and not every one was opened in a browser. If one breaks, open the resource’s home page and find the section by the title given here.

## Linux Mint Setup

Do this in week 3, after your first terminal lessons. Until then, check only that `python3 --version` prints a version number.

```bash
sudo apt update
sudo apt install python3-venv python3-pip git
mkdir -p ~/learning-python
cd ~/learning-python
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab jupyterlab-myst ipywidgets ipympl numpy scipy matplotlib pandas sympy pytest
```

- Run `source ~/learning-python/.venv/bin/activate` at the start of each session. Do not use `sudo pip`.
- Install Visual Studio Code with the official `.deb` package ([Linux instructions](https://code.visualstudio.com/docs/setup/linux)). Add the **Python**, **Jupyter** and **TestMyCode** extensions, and follow the [MOOC.fi setup guide](https://www.mooc.fi/en/installation/vscode/).
- Download the [FYPLC files](https://github.com/Contemporary-Physicslab/FYPLC/archive/refs/heads/main.zip) into `~/learning-python/fyplc`. FYPLC suggests the Pixi tool; you do not need it, because your virtual environment already has the libraries.
- Start notebooks with `jupyter lab`.

**Folder layout for your own work**

```text
~/learning-python/
├── mooc/          exercises downloaded by TestMyCode
├── fyplc/         TU Delft notebooks
├── practice/      week01/, week02/, ...
├── projects/      one folder (and Git repository) per project
├── assessments/   dated folders
└── error_log.md
```

## Study Map and Timeline

**Study order:** Phase 1 → 2 → 3 → 5 → 4 → 6 → 7 → 8 → 9 → 11 (measurement and data) → 10 → 11 (simulation) → capstone. Phase 12 runs alongside from week 3, and Phase 13 projects are spread through the whole plan.

| Stage                         | Weeks  | Hours   | Phases           | Gate or deliverable      | What you can do afterwards                       |
| ----------------------------- | ------ | ------- | ---------------- | ------------------------ | ------------------------------------------------ |
| A. Foundations                | 1–8    | 72      | 1, 2, start of 3 | Gate A, B1               | Write small interactive programs                 |
| B. Core programming           | 9–19   | 99      | 3, 4, 5, 6       | Gate B, B2               | Write multi-file programs that handle data files |
| C. Advanced Python and CS     | 20–29  | 90      | 7, 8, 12         | Gate C, B3               | Design, test and package a program               |
| D. Scientific stack and data  | 30–39  | 90      | 9, 11            | Gates D1, D2; B4, I1, I2 | Analyse your lab data with uncertainties         |
| E. Numerical methods          | 40–48  | 81      | 9, 10            | Gate E                   | Implement and verify numerical methods           |
| F. Simulation and performance | 49–57  | 81      | 10, 11           | I3–I5, A1, A2            | Simulate physical systems                        |
| G. Capstone                   | 58–64  | 63      | 13               | A3–A5, final assessment  | Solve new scientific problems independently      |
| **Total**                     | **64** | **576** |                  |                          |                                                  |

### Why this duration

- R1 alone is a two-course university sequence (10 ECTS in total, roughly 270 nominal hours). This plan omits its game-programming parts and uses about 19 weeks for it, plus gates and projects. Your mathematical background should make the early parts faster, while debugging and design take the usual time.
- R2 is about 32 contact hours; here it also gets practice and assessment time.
- Numerical methods, simulation and fourteen projects need most of the remaining year, because understanding comes from implementing and testing.
- Six **flex weeks** are extra (70 weeks, about 16 months). Use them for university exams, illness or a failed gate. Suggested places: after Gates A, B, C, D2, E and before the capstone.
- With 10 hours a week you finish somewhat sooner; with 8, later. Never shorten the plan by skipping exercises or assessments.

## Weekly Schedule

Each week is 9 hours. **Time** is written as study + exercises + assignment and review, in hours. Add or remove up to one hour as needed. “All exercises” means every programming exercise in the listed sections; you may miss at most 10% in Parts 1–7. A number like 3.2 means Part 3, section 2 of R1. “CCS” is S1. The retrieval warm-up from the weekly routine is in addition to the revision topic shown.

### Stage A. Foundations (weeks 1–8)

| Week | Focus and goal                        | Study                                                                                                                                                                                                                                                                                                                                                                                                      | Exercises                     | Assignment                                      | Revise              | Time (h) | You can now                  |
| ---- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ----------------------------------------------- | ------------------- | -------- | ---------------------------- |
| 1    | Computer basics; first terminal steps | [CCS 6, 7, 8, 11](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo); [Shell 1](https://swcarpentry.github.io/shell-novice/01-intro.html), [2](https://swcarpentry.github.io/shell-novice/02-filedir.html)                                                                                                                                                                          | Shell 1–2 challenges          | Draw the path of a program through the machine  | Start error log     | 3+3+3    | navigate folders             |
| 2    | OS, storage, files; pipes             | [CCS 18–20](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo); [Shell 3](https://swcarpentry.github.io/shell-novice/03-create.html), [4](https://swcarpentry.github.io/shell-novice/04-pipefilter.html); [Python ecosystem](https://lectures.scientific-python.org/intro/intro.html)                                                                                               | Shell 3–4 challenges          | `computing_notes.md`                            | Paths, week 1       | 3+4+2    | manage files without a mouse |
| 3    | Set up Python; Phase 1 assessment     | Setup; [venv](https://docs.python.org/3/tutorial/venv.html); [R1 4.1](https://programming-26.mooc.fi/part-4/1-vscode); [FYPLC 1](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%201/Notebook%201%20Python%20Basics.ipynb) opening; Shell [5](https://swcarpentry.github.io/shell-novice/05-loop.html)–[7](https://swcarpentry.github.io/shell-novice/07-find.html) (R) | Run one script in three ways  | Build folder layout; Phase 1 assessment         | Shell commands      | 3+3+3    | run Python on Linux          |
| 4    | Output, input, variables              | [R1 1.1](https://programming-26.mooc.fi/part-1/1-getting-started), [1.2](https://programming-26.mooc.fi/part-1/2-information-from-the-user), [1.3](https://programming-26.mooc.fi/part-1/3-more-about-variables)                                                                                                                                                                                           | All exercises in 1.1–1.3      | Print a formatted lab header from inputs        | Terminal and `venv` | 3+4+2    | write input–output programs  |
| 5    | Arithmetic, conditionals; Git         | [R1 1.4](https://programming-26.mooc.fi/part-1/4-arithmetic-operations), [1.5](https://programming-26.mooc.fi/part-1/5-conditional-statements); [Git 1–4](https://swcarpentry.github.io/git-novice/01-basics.html)                                                                                                                                                                                         | All exercises in 1.4–1.5      | First repository; kinematics calculator, part 1 | Types and f-strings | 3+4+2    | convert types; commit work   |
| 6    | Branching and logic                   | [R1 2.1](https://programming-26.mooc.fi/part-2/1-programming-terminology), [2.2](https://programming-26.mooc.fi/part-2/2-else-elif), [2.3](https://programming-26.mooc.fi/part-2/3-combining-conditions)                                                                                                                                                                                                   | All exercises in 2.1–2.3      | Finish kinematics calculator                    | Operator precedence | 3+4+2    | express decisions            |
| 7    | `while` loops; computational thinking | [R1 2.4](https://programming-26.mooc.fi/part-2/4-simple-loops), [3.1](https://programming-26.mooc.fi/part-3/1-loops-with-conditions); [Git 5–7](https://swcarpentry.github.io/git-novice/05-history.html)                                                                                                                                                                                                  | All exercises; 3 trace tables | Number-guessing game; push to remote            | Boolean expressions | 3+4+2    | write terminating loops      |
| 8    | **Gate A** and project B1             | [FYPLC 1](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%201/Notebook%201%20Python%20Basics.ipynb) post-test                                                                                                                                                                                                                                                           | Redo 5 weakest exercises      | **B1 calculator**; Gate A (Phase 2)             | Weeks 4–7           | 1+2+6    | build a robust small program |

### Stage B. Core programming (weeks 9–19)

| Week | Focus and goal                   | Study                                                                                                                                                                                                                                                                                                                                                                                                                                               | Exercises                           | Assignment                                 | Revise              | Time (h) | You can now               |
| ---- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ------------------------------------------ | ------------------- | -------- | ------------------------- |
| 9    | Strings                          | [R1 3.2](https://programming-26.mooc.fi/part-3/2-working-with-strings)                                                                                                                                                                                                                                                                                                                                                                              | All exercises in 3.2                | Caesar cipher                              | Loop conditions     | 3+4+2    | index and slice           |
| 10   | Nested loops; first functions    | [R1 3.3](https://programming-26.mooc.fi/part-3/3-more-loops), [3.4](https://programming-26.mooc.fi/part-3/4-defining-functions)                                                                                                                                                                                                                                                                                                                     | All exercises                       | Primes, Euclid and `exp(x)` series         | Pseudocode method   | 3+4+2    | decompose a problem       |
| 11   | Return values; lists             | [R1 4.2](https://programming-26.mooc.fi/part-4/2-more-functions), [4.3](https://programming-26.mooc.fi/part-4/3-lists)                                                                                                                                                                                                                                                                                                                              | All exercises                       | `kinematics.py` with 5 functions           | `break`, nesting    | 3+4+2    | return and reuse results  |
| 12   | `for`, formatting, slicing       | [R1 4.4](https://programming-26.mooc.fi/part-4/4-definite-iteration), [4.5](https://programming-26.mooc.fi/part-4/5-print-statement-formatting), [4.6](https://programming-26.mooc.fi/part-4/6-strings-and-lists)                                                                                                                                                                                                                                   | All exercises                       | Lab statistics program; Phase 3 assessment | `print` vs `return` | 3+4+2    | process sequences         |
| 13   | Nested lists and references      | [R1 5.1](https://programming-26.mooc.fi/part-5/1-more-lists), [5.2](https://programming-26.mooc.fi/part-5/2-references); [R4 3.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter03.04-Lambda-Functions.html)                                                                                                                                                                                                              | All exercises; 5 reference diagrams | Matrix multiplication; document functions  | Slicing             | 3+4+2    | avoid aliasing bugs       |
| 14   | Dictionaries, tuples, sets       | [R1 5.3](https://programming-26.mooc.fi/part-5/3-dictionary), [5.4](https://programming-26.mooc.fi/part-5/4-tuple); [R4 2.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter02.05-Data-Structure-Sets.html); [looping](https://docs.python.org/3/tutorial/datastructures.html#looping-techniques)                                                                                                                          | All exercises; 3 R4 set problems    | Lab equipment inventory                    | Lists               | 3+4+2    | choose a structure        |
| 15   | Text and CSV files               | [R1 6.1](https://programming-26.mooc.fi/part-6/1-reading-files), [6.2](https://programming-26.mooc.fi/part-6/2-writing-files); [pathlib](https://docs.python.org/3/library/pathlib.html)                                                                                                                                                                                                                                                            | All exercises                       | Word-frequency report to file              | Dictionaries        | 3+4+2    | persist data              |
| 16   | Exceptions, scope, debugging     | [R1 6.3](https://programming-26.mooc.fi/part-6/3-errors), [6.4](https://programming-26.mooc.fi/part-6/4-scope-of-variables); [R4 10.1](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter10.01-Error-Types.html), [10.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter10.03-Try-Except.html), [10.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter10.05-Debugging.html) | All exercises; 3 tracebacks         | Pendulum data logger                       | File paths          | 3+4+2    | debug systematically      |
| 17   | Modules, randomness, dates, JSON | [R1 7.1](https://programming-26.mooc.fi/part-7/1-modules), [7.2](https://programming-26.mooc.fi/part-7/2-randomness), [7.3](https://programming-26.mooc.fi/part-7/3-times-and-dates), [7.4](https://programming-26.mooc.fi/part-7/4-data-processing)                                                                                                                                                                                                | All exercises                       | Merge two CSV files into a JSON summary    | Exceptions          | 3+4+2    | use the standard library  |
| 18   | Own modules, type hints          | [R1 7.5](https://programming-26.mooc.fi/part-7/5-creating-modules), [7.6](https://programming-26.mooc.fi/part-7/6-more-features)                                                                                                                                                                                                                                                                                                                    | All exercises; refactor week 8      | Plan and start B2                          | Scope               | 2+3+4    | organize a program        |
| 19   | **Gate B** and project B2        | [FYPLC 2](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%202/Notebook%202%20Functions.ipynb), [3](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%203/Notebook%203%20Program%20Flow%20Control.ipynb) post-tests                                                                                                                                                              | Post-test tasks                     | **B2 converter**; Gate B (Phases 4–6)      | Weeks 9–18          | 0+3+6    | write multi-file programs |

### Stage C. Advanced Python and computer science (weeks 20–29)

| Week | Focus and goal                           | Study                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Exercises                     | Assignment                                                                      | Revise       | Time (h) | You can now                 |
| ---- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------- | ------------ | -------- | --------------------------- |
| 20   | Classes and objects                      | [R1 8.1–8.5](https://programming-26.mooc.fi/part-8/1-objects-and-methods)                                                                                                                                                                                                                                                                                                                                                                                                              | At least 80% of Part 8        | `Vector2D` class                                                                | Modules      | 3+4+2    | define classes              |
| 21   | References, composition, encapsulation   | [R1 9.1–9.6](https://programming-26.mooc.fi/part-9/1-objects-and-references); [dataclasses](https://docs.python.org/3/library/dataclasses.html)                                                                                                                                                                                                                                                                                                                                        | At least 80% of Part 9        | Particle system                                                                 | Aliasing     | 3+5+1    | compose objects             |
| 22   | Inheritance and special methods          | [R1 10.1](https://programming-26.mooc.fi/part-10/1-class-hierarchies), [10.2](https://programming-26.mooc.fi/part-10/2-access-modifiers), [10.3](https://programming-26.mooc.fi/part-10/3-oo-programming-techniques)                                                                                                                                                                                                                                                                   | At least 80% of these         | Extend `Vector2D` with operators                                                | Constructors | 3+4+2    | overload operators          |
| 23   | Larger programs; comprehensions          | [R1 10.4](https://programming-26.mooc.fi/part-10/4-application-development), [11.1](https://programming-26.mooc.fi/part-11/1-list-comprehensions), [11.2](https://programming-26.mooc.fi/part-11/2-more-comprehensions)                                                                                                                                                                                                                                                                | At least 80%                  | Refactor inventory with classes                                                 | Dictionaries | 3+4+2    | structure an application    |
| 24   | Recursion and binary search              | [R1 11.3](https://programming-26.mooc.fi/part-11/3-recursion), [11.4](https://programming-26.mooc.fi/part-11/4-more-recursion-examples); [R4 6.1](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter06.01-Recursive-Functions.html), [6.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter06.02-Divide-and-Conquer.html)                                                                                                                | R1 exercises; 3 R4 problems   | Quicksort from your own pseudocode                                              | Loops        | 3+4+2    | think recursively           |
| 25   | Functional tools and advanced constructs | [R1 12.1–12.3](https://programming-26.mooc.fi/part-12/1-functions-as-arguments); [R4 3.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter03.05-Functions-as-Arguments-to-Functions.html); [R3 constructs](https://lectures.scientific-python.org/advanced/advanced_python/index.html); 12.4 (O)                                                                                                                                                               | At least 80% of 12.1–12.3     | Timing decorator; context manager                                               | Classes      | 3+4+2    | pass functions around       |
| 26   | Complexity, numbers, sorting             | [R4 8.1–8.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter08.01-Complexity-and-Big-O.html), [9.1–9.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter09.01-BaseN-and-Binary.html); [Sorting HOWTO](https://docs.python.org/3/howto/sorting.html)                                                                                                                                                                                   | 3 problems per R4 chapter     | Merge and insertion sort timing; compare `sys.getsizeof` for growing containers | Recursion    | 3+4+2    | estimate cost and precision |
| 27   | Testing and the debugger                 | [R5 5.0](https://alan-turing-institute.github.io/rse-course/html/module05_testing_your_code/05_00_introduction.html), [5.1](https://alan-turing-institute.github.io/rse-course/html/module05_testing_your_code/05_01_how_to_test.html), [5.2](https://alan-turing-institute.github.io/rse-course/html/module05_testing_your_code/05_02_testing_frameworks.html), [5.5](https://alan-turing-institute.github.io/rse-course/html/module05_testing_your_code/05_05_using_a_debugger.html) | Lesson examples               | Tests for `Vector2D` and `kinematics.py`                                        | Exceptions   | 3+3+3    | test numerical code         |
| 28   | Clean code and project structure         | [R5 6.0–6.5](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_00_libraries.html), [7.1–7.6](https://alan-turing-institute.github.io/rse-course/html/module07_construction_and_design/07_01_comments.html); [Git 8–9](https://swcarpentry.github.io/git-novice/08-collab.html)                                                                                                                                                                     | Lint and refactor one program | Restructure B2; requirements file                                               | Git          | 4+2+3    | ship a reproducible project |
| 29   | **Gate C** and project B3                | [R4 19.1–19.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter19.01-Root-Finding-Problem-Statement.html)                                                                                                                                                                                                                                                                                                                                                      | Mixed Parts 8–12 review       | **B3 equation solver**; Gate C (Phases 7, 8, 12)                                | Weeks 20–28  | 1+2+6    | solve a problem end to end  |

### Stage D. Scientific stack and data (weeks 30–39)

| Week | Focus and goal                  | Study                                                                                                                                                                                                                                                                                                                                          | Exercises                     | Assignment                              | Revise                | Time (h) | You can now                   |
| ---- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | --------------------------------------- | --------------------- | -------- | ----------------------------- |
| 30   | NumPy I                         | [FYPLC 4](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%204/Notebook%204%20Scientific%20Computing.ipynb); [R3 arrays](https://lectures.scientific-python.org/intro/numpy/array_object.html)                                                                                                               | All notebook 4 exercises      | Monte Carlo π with arrays               | Lists vs references   | 3+4+2    | index arrays                  |
| 31   | NumPy II                        | [R3 operations](https://lectures.scientific-python.org/intro/numpy/operations.html), [advanced](https://lectures.scientific-python.org/intro/numpy/advanced_operations.html); [exercises](https://lectures.scientific-python.org/intro/numpy/exercises.html)                                                                                   | Three exercise sets           | Vectorize particle system               | Views and copies      | 3+4+2    | broadcast and vectorize       |
| 32   | Matplotlib                      | [R3 Matplotlib](https://lectures.scientific-python.org/intro/matplotlib/index.html); [FYPLC 2](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%202/Notebook%202%20Functions.ipynb) plotting; [R4 12.1–12.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter12.01-2D-Plotting.html) | Reproduce 3 plot types        | Four-panel physics figure               | Array shapes          | 3+4+2    | make scientific figures       |
| 33   | **Gate D1** and project B4      | Review weeks 30–32                                                                                                                                                                                                                                                                                                                             | Module 9A and 9B assessments  | **B4 visualization**                    | Testing               | 0+3+6    | explore functions numerically |
| 34   | Loading and fitting data        | [FYPLC 5](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%205/Notebook%205%20Data%20in%20Python.ipynb); [SciPy curve fitting](https://lectures.scientific-python.org/intro/scipy/index.html)                                                                                                                | All notebook 5 exercises      | Fit a data set and inspect residuals    | Plotting              | 3+4+2    | fit a model                   |
| 35   | Uncertainty and propagation     | [FYPLC 6](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%206/Notebook%206%20Measurement%20uncertainty.ipynb), start to “Fitting”                                                                                                                                                                           | Matching notebook 6 exercises | Error budget for g                      | Mean, variance, files | 4+4+1    | quantify uncertainty          |
| 36   | Weighted fits and residuals     | [FYPLC 6](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%206/Notebook%206%20Measurement%20uncertainty.ipynb), “Fitting” onward                                                                                                                                                                             | Rest of notebook 6            | Start I1 measurements                   | Curve fitting         | 3+4+2    | judge a fit                   |
| 37   | pandas I                        | [S3 1–6](https://pandas.pydata.org/docs/getting_started/intro_tutorials/01_table_oriented.html)                                                                                                                                                                                                                                                | Repeat operations on new data | I1 data loading                         | CSV handling          | 3+4+2    | summarize tables              |
| 38   | pandas II and statistics        | [S3 7–8](https://pandas.pydata.org/docs/getting_started/intro_tutorials/07_reshape_table_layout.html); 9–10 (O); [R3 statistics](https://lectures.scientific-python.org/packages/statistics/index.html)                                                                                                                                        | Merge and test two data sets  | I2 design; I1 analysis                  | Uncertainties         | 3+3+3    | compare data sets             |
| 39   | **Gate D2**, projects I1 and I2 | [FYPLC example exams](https://github.com/Contemporary-Physicslab/FYPLC/tree/main/content/python/Example%20exam)                                                                                                                                                                                                                                | Example exams 1–3, timed      | **I1** and **I2**; module 9D assessment | Weeks 34–38           | 0+3+6    | deliver a lab analysis        |

### Stage E. Numerical methods (weeks 40–48)

| Week | Focus and goal                  | Study                                                                                                                                                                                                                                                                                                                                                    | Exercises              | Assignment                                        | Revise          | Time (h) | You can now                     |
| ---- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------- | --------------- | -------- | ------------------------------- |
| 40   | Taylor series; root finding     | [R4 18.1–18.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter18.01-Expressing-Functions-with-Taylor-Series.html), [19.1–19.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter19.01-Root-Finding-Problem-Statement.html); [SciPy roots](https://lectures.scientific-python.org/intro/scipy/index.html) | 3 problems per chapter | `numlib.roots` with tests                         | Floating point  | 4+3+2    | bound truncation error          |
| 41   | Numerical differentiation       | [R4 20.1–20.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter20.01-Numerical-Differentiation-Problem-Statement.html)                                                                                                                                                                                                           | 3 problems             | `numlib.diff`; error plot                         | Taylor series   | 3+4+2    | measure order of accuracy       |
| 42   | Numerical integration           | [R4 21.1–21.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter21.01-Numerical-Integration-Problem-Statement.html); [SciPy quadrature](https://lectures.scientific-python.org/intro/scipy/index.html)                                                                                                                            | 3 problems             | `numlib.integrate`; convergence plot              | Differentiation | 3+4+2    | integrate reliably              |
| 43   | Linear systems                  | [R4 14.1–14.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter14.01-Basics-of-Linear-Algebra.html); 14.6 (R)                                                                                                                                                                                                                    | 3 problems             | Gaussian elimination against `numpy.linalg.solve` | Matrices, NumPy | 4+3+2    | solve linear systems            |
| 44   | Eigenproblems                   | [R4 15.1, 15.2, 15.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter15.01-Eigenvalues-and-Eigenvectors-Problem-Statement.html); [SciPy linalg](https://lectures.scientific-python.org/intro/scipy/index.html)                                                                                                                  | 3 problems             | Power method; principal axes of inertia           | Linear systems  | 4+3+2    | find eigenmodes                 |
| 45   | Interpolation and least squares | [R4 17.1–17.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter17.01-Interpolation-Problem-Statement.html), [16.1, 16.2, 16.4, 16.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter16.01-Least-Squares-Regression-Problem-Statement.html)                                                              | 3 problems per chapter | Compare spline and fit on noisy data              | Uncertainty     | 4+4+1    | choose interpolation or fitting |
| 46   | SymPy                           | [R3 SymPy](https://lectures.scientific-python.org/packages/sympy.html)                                                                                                                                                                                                                                                                                   | All chapter exercises  | Module 9E assignment and assessment               | Taylor series   | 3+4+2    | check algebra by computer       |
| 47   | Optimization                    | [R3 optimization](https://lectures.scientific-python.org/advanced/mathematical_optimization/index.html), selected sections; [SciPy optimization](https://lectures.scientific-python.org/intro/scipy/index.html)                                                                                                                                          | 3 synthetic exercises  | Minimize a potential energy                       | Root finding    | 4+3+2    | minimize with judgement         |
| 48   | **Gate E** and consolidation    | Review error analysis                                                                                                                                                                                                                                                                                                                                    | Verification notebook  | Gate E (Phase 10, 9C so far)                      | Weeks 40–47     | 1+3+5    | defend a numerical result       |

### Stage F. Physics simulation and performance (weeks 49–57)

| Week | Focus and goal                 | Study                                                                                                                                                                                                                                                                                                                     | Exercises                                                                                              | Assignment                               | Revise                     | Time (h) | You can now                |
| ---- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------- | -------------------------- | -------- | -------------------------- |
| 49   | ODEs I                         | [R4 22.1–22.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter22.01-ODE-Initial-Value-Problem-Statement.html)                                                                                                                                                                                    | 3 problems                                                                                             | Fall with drag; start I3                 | Reduction of order (maths) | 4+3+2    | write an integrator        |
| 50   | ODEs II                        | [R4 22.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter22.05-Predictor-Corrector-Methods.html), [22.6](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter22.06-Python-ODE-Solvers.html); [SciPy IVPs](https://lectures.scientific-python.org/intro/scipy/index.html)     | 3 problems                                                                                             | **I3 projectile**                        | Stability                  | 3+2+4    | use adaptive solvers       |
| 51   | Oscillators                    | [R4 22.7](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter22.07-Advanced-Topics.html) (O); review 22.2–22.6                                                                                                                                                                                       | Energy and envelope checks                                                                             | **I4** and **I5**                        | ODE methods                | 1+2+6    | test conservation          |
| 52   | Driven, coupled, gravity       | [R4 15.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter15.04-Eigenvalues-and-Eigenvectors-in-Python.html); [22.6](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter22.06-Python-ODE-Solvers.html)                                                                       | Resonance sweep; normal modes                                                                          | Coupled oscillators and one orbit        | Eigenvalues                | 1+3+5    | analyse coupled systems    |
| 53   | ODE library                    | [R4 23.1–23.3, 23.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter23.01-ODE-Boundary-Value-Problem-Statement.html) (R); [R5 6.4](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_04_packaging.html)                                                      | Convergence tests                                                                                      | **A1 solver library**                    | Packaging, testing         | 2+2+5    | publish reusable code      |
| 54   | Fourier and signals            | [R4 24.1–24.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter24.01-The-Basics-of-waves.html); [SciPy FFT, signal](https://lectures.scientific-python.org/intro/scipy/index.html)                                                                                                                | 3 problems; analyse [Newman sound and sunspot data](https://websites.umich.edu/~mejn/cp/programs.html) | Spectrum and filter report               | Complex numbers            | 4+3+2    | read a spectrum            |
| 55   | Monte Carlo and thermodynamics | [FYPLC 4](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%204/Notebook%204%20Scientific%20Computing.ipynb) Monte Carlo; [FYPLC 6](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%206/Notebook%206%20Measurement%20uncertainty.ipynb) distributions | Decay and speed distributions                                                                          | **A2 Monte Carlo**; cooling fit          | Statistics                 | 2+3+4    | quantify statistical error |
| 56   | Electromagnetic fields         | [R3 Matplotlib](https://lectures.scientific-python.org/intro/matplotlib/index.html) contour and quiver; [R4 20.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter20.02-Finite-Difference-Approximating-Derivatives.html)                                                                         | Dipole and line charges                                                                                | Verify E = −∇V numerically               | `meshgrid`, broadcasting   | 2+3+4    | visualize fields           |
| 57   | Debugging and performance      | [R3 debugging](https://lectures.scientific-python.org/advanced/debugging/index.html), [optimizing](https://lectures.scientific-python.org/advanced/optimizing/index.html); [R4 8.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter08.03-The-Profiler.html)                                      | Profile two programs                                                                                   | Speed up one with proof of equal results | Complexity                 | 4+3+2    | optimize with evidence     |

### Stage G. Capstone (weeks 58–64)

| Week | Focus and goal              | Study                                                                                                                                      | Exercises                 | Assignment                 | Revise             | Time (h) | You can now                |
| ---- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------- | -------------------------- | ------------------ | -------- | -------------------------- |
| 58   | Physics simulation I        | Review R4 22 and R1 Part 8                                                                                                                 | Two-body checks           | **A3**, stages 1–3         | Verlet method      | 1+1+7    | build from a specification |
| 59   | Physics simulation II       | [R3 optimizing](https://lectures.scientific-python.org/advanced/optimizing/index.html)                                                     | Conservation tests        | Finish **A3**              | Profiling          | 1+1+7    | validate a simulation      |
| 60   | Data application            | [argparse](https://docs.python.org/3/howto/argparse.html); review S3                                                                       | Error-path tests          | **A4**                     | pandas, exceptions | 1+1+7    | automate an analysis       |
| 61   | Capstone: design            | [R5 6.6](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_06_software_development.html); review SymPy | Test plan first           | A5 proposal and stages 1–2 | SymPy              | 2+1+6    | plan a project             |
| 62   | Capstone: build             | References as needed                                                                                                                       | Unit tests                | A5 stages 3–5              | FFT, ODEs          | 0+1+8    | integrate libraries        |
| 63   | Capstone: verify and report | [R5 6.5](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_05_documentation.html)                      | Fresh-clone test          | A5 stages 6–7              | Uncertainty        | 1+1+7    | communicate results        |
| 64   | **Final assessment**        | No new material                                                                                                                            | 6-hour unfamiliar problem | Completion checklist       | Error log          | 0+0+9    | work independently         |

## Phase Guide

Phases are numbered by subject. You study them in the order shown in the study map. Phase 5 comes before Phase 4 because R1 introduces functions before lists and dictionaries.

### Phase 1: Programming and Computing Foundations

**Weeks 1–3.** Why it matters: you cannot reason about a program without a simple picture of the machine that runs it, and you cannot work on Linux efficiently without the terminal.

**Objectives.** By the end you can:

2. Explain in your own words what a program is, and how CPU, RAM and storage cooperate when it runs.
4. Distinguish high-level from low-level languages, and interpreters from compilers.
6. Navigate, create, move and delete files with the terminal using absolute and relative paths.
8. Create a virtual environment and run Python interactively, as a script and in a notebook.

**Prerequisites:** none. **Primary resources:** S1 for concepts, S2 for the shell.

| Step | Topics and subtopics                                                  | Level | Exact material                                                                                                                                                                                               |
| ---- | --------------------------------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1    | Memory and CPU; fetch, decode, execute                                | E     | [S1 videos 6, 7, 8](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo)                                                                                                                |
| 2    | Programming languages; low and high level; compilers and interpreters | E     | [S1 video 11](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo)                                                                                                                      |
| 3    | What the shell is; files, directories, paths                          | E     | [Shell 1](https://swcarpentry.github.io/shell-novice/01-intro.html), [Shell 2](https://swcarpentry.github.io/shell-novice/02-filedir.html)                                                                   |
| 4    | Operating systems, storage, file systems                              | E     | [S1 videos 18, 19, 20](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo)                                                                                                             |
| 5    | Creating and managing files; pipes and filters                        | E     | [Shell 3](https://swcarpentry.github.io/shell-novice/03-create.html), [Shell 4](https://swcarpentry.github.io/shell-novice/04-pipefilter.html)                                                               |
| 6    | Loops, scripts, searching                                             | R     | [Shell 5](https://swcarpentry.github.io/shell-novice/05-loop.html), [Shell 6](https://swcarpentry.github.io/shell-novice/06-script.html), [Shell 7](https://swcarpentry.github.io/shell-novice/07-find.html) |
| 7    | Python and its ecosystem; packages and libraries                      | E     | [Python ecosystem chapter](https://lectures.scientific-python.org/intro/intro.html)                                                                                                                          |
| 8    | Installing tools, `venv`, `pip`                                       | E     | Setup, [venv tutorial](https://docs.python.org/3/tutorial/venv.html)                                                                                                                                         |
| 9    | Interpreter, scripts, editor, debugger basics                         | E     | [R1 4.1](https://programming-26.mooc.fi/part-4/1-vscode)                                                                                                                                                     |
| 10   | Jupyter notebooks and the kernel                                      | E     | [FYPLC notebook 1](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%201/Notebook%201%20Python%20Basics.ipynb), opening sections on Python and Jupyter                      |

**Exercises**

- *Comprehension:* draw the path of a program from a file on disk to execution, naming each component.
- *Application:* every challenge in Shell 1–4.
- *Independent:* using only the terminal, build the folder layout from the setup section.
- *Challenge:* write a shell script that creates a dated folder for a new week of study.

**Assignment:** write a one-page `computing_notes.md` explaining CPU, RAM, storage, operating system, interpreter, terminal, path, environment and package.

**Project:** none.

**Expected competencies:** you can find any file, run a program in three ways, and say which Python your terminal is using.

**Common difficulties:** confusing the shell prompt (`$`) with the Python prompt (`>>>`); running a command from the wrong directory; installing packages outside the virtual environment; notebook cells run out of order.

**Assessment (30 minutes, week 3)**

- *Knowledge checkpoint:* RAM versus storage; interpreter versus compiler; absolute versus relative path; what a virtual environment isolates.
- *Practical test:* from the terminal only, create a three-level project tree, move and rename files, create and activate an environment, and run a one-line script that prints your Python version.

**Progress when:** the checkpoint is at least 80% and every practical step succeeds without looking up `cd`, `ls`, `mkdir`, `cp`, `mv` or `rm`.

### Phase 2: Python Fundamentals

**Weeks 4–6, assessed in week 8.** Why it matters: every later program is made of values, types, expressions and names.

**Objectives.** By the end you can:

2. Predict the value and type of an expression that mixes `int`, `float`, `str` and `bool`.
4. Write programs that read input, convert types, compute and print formatted output.
6. Read a traceback and fix syntax, name, type and value errors.

**Prerequisites:** Phase 1. **Primary resource:** R1 Parts 1 and 2.

| Step | Topics and subtopics                                                             | Level | Exact material                                                              |
| ---- | -------------------------------------------------------------------------------- | ----- | --------------------------------------------------------------------------- |
| 1    | Output, statements in sequence, arithmetic, comments                             | E     | [R1 1.1](https://programming-26.mooc.fi/part-1/1-getting-started)           |
| 2    | Input, variables, assignment                                                     | E     | [R1 1.2](https://programming-26.mooc.fi/part-1/2-information-from-the-user) |
| 3    | Integers, floats, strings, f-strings                                             | E     | [R1 1.3](https://programming-26.mooc.fi/part-1/3-more-about-variables)      |
| 4    | Operators, precedence, type conversion                                           | E     | [R1 1.4](https://programming-26.mooc.fi/part-1/4-arithmetic-operations)     |
| 5    | Booleans, comparisons, indentation, `if`                                         | E     | [R1 1.5](https://programming-26.mooc.fi/part-1/5-conditional-statements)    |
| 6    | Vocabulary: statement, block, expression, function, data type, syntax, debugging | E     | [R1 2.1](https://programming-26.mooc.fi/part-2/1-programming-terminology)   |
| 7    | `else`, `elif`                                                                   | E     | [R1 2.2](https://programming-26.mooc.fi/part-2/2-else-elif)                 |
| 8    | `and`, `or`, `not`; nesting                                                      | E     | [R1 2.3](https://programming-26.mooc.fi/part-2/3-combining-conditions)      |

**Exercises**

- *Comprehension:* for ten expressions of your own, predict value and type before running them.
- *Application:* all R1 Part 1 and sections 2.1–2.3 exercises.
- *Independent:* rewrite `part01-30_quadratic_formula` from memory and extend it to negative discriminants.
- *Challenge:* solve `part02-14_gift_tax_calculator`, then test every bracket boundary.

**Assignment:** a kinematics calculator that reads initial speed and constant acceleration and time, then prints displacement and final speed with units.

**Expected competencies:** you write a 20–40 line program without copying, and you can explain every line.

**Common difficulties:** `=` versus `==`; `input()` returns text; integer versus true division; indentation; operator precedence in physics formulas such as `1/2*a`.

**Assessment (60 minutes, week 8, part of Gate A)**

- *Knowledge checkpoint:* why `"3" + "4"` differs from `3 + 4`; what `//` and `%` do; when `elif` differs from a second `if`.
- *Practical test:* (a) convert a number of seconds into hours, minutes and seconds; (b) classify a real quadratic’s roots, including `a = 0`; (c) fix a given file of your own old code into which you inserted five errors a week earlier.

**Progress when:** all three tasks pass and you completed at least 90% of the R1 exercises listed above.

### Phase 3: Control Flow and Computational Thinking

**Weeks 7–12.** Why it matters: loops and conditions turn a formula into an algorithm. This is where programming becomes problem solving.

**Objectives.** By the end you can:

2. Choose correctly between `for` and `while` and state why each loop terminates.
4. Use counters, accumulators, nested loops, `break` and `continue`.
6. Turn a word problem into numbered pseudocode or a flowchart before writing code.
8. Trace a 15-line loop by hand in a variable table.

**Prerequisites:** Phase 2. **Primary resource:** R1 Parts 2–4.

| Step | Topics and subtopics                            | Level | Exact material                                                          |
| ---- | ----------------------------------------------- | ----- | ----------------------------------------------------------------------- |
| 1    | `while`, helper variables, debugging prints     | E     | [R1 2.4](https://programming-26.mooc.fi/part-2/4-simple-loops)          |
| 2    | Loop conditions: initialize, test, update       | E     | [R1 3.1](https://programming-26.mooc.fi/part-3/1-loops-with-conditions) |
| 3    | String indexing, slicing, searching             | E     | [R1 3.2](https://programming-26.mooc.fi/part-3/2-working-with-strings)  |
| 4    | `break`, `continue`, nested loops, accumulators | E     | [R1 3.3](https://programming-26.mooc.fi/part-3/3-more-loops)            |
| 5    | `for` and `range()` (taught with lists)         | E     | [R1 4.4](https://programming-26.mooc.fi/part-4/4-definite-iteration)    |

**Computational thinking method** (apply to every problem from now on): state inputs and outputs, solve a small case by hand, decompose into steps, write pseudocode, code one step, test, repeat. Algorithms, pseudocode and decomposition are practised through this method. A flowchart is **R**: draw one whenever a problem has three or more branches.

**Exercises**

- *Comprehension:* trace tables for three loops before running them.
- *Application:* all R1 exercises in 2.4, 3.1–3.3 and 4.4.
- *Independent:* prime tester; greatest common divisor by Euclid’s algorithm; running mean without storing the data.
- *Challenge:* sum the series for `exp(x)` until the next term is below a tolerance, and compare with `math.exp`.

**Assignment:** number-guessing game in which the computer guesses your number by halving the interval. Count the guesses and explain the maximum.

**Expected competencies:** you can decompose an unfamiliar problem and write a working loop without trial-and-error guessing.

**Common difficulties:** off-by-one errors; infinite loops (stop with `Ctrl+C`); resetting an accumulator inside the loop; starting to type before understanding the problem.

**Assessment (60 minutes, week 12)**

- *Knowledge checkpoint:* when a `while` loop is required; what `range(2, 11, 3)` produces; what `break` leaves in a nested loop.
- *Practical test:* (a) print a triangle pattern with nested loops; (b) find the smallest `n` whose harmonic sum exceeds a given value; (c) pseudocode, then code, a longest-run-of-equal-characters finder.

**Progress when:** 3 of 3 tasks pass and your pseudocode for (c) existed before the code.

### Phase 5: Functions and Modular Programming

**Weeks 10–11, 13 and 16–19.** Why it matters: functions are how you name, test and reuse an idea. A physics model should be a function, not a block of pasted lines.

**Objectives.** By the end you can:

2. Write functions that take arguments and *return* results, and explain why returning differs from printing.
4. Use positional, keyword and default arguments correctly.
6. Predict variable scope and side effects.
8. Split a program into modules with a `__main__` guard.

**Prerequisites:** Phase 3 (steps 1–4). **Primary resource:** R1.

| Step | Topics and subtopics                              | Level | Exact material                                                                                                                                                                                                         |
| ---- | ------------------------------------------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Defining and calling; parameters and arguments    | E     | [R1 3.4](https://programming-26.mooc.fi/part-3/4-defining-functions)                                                                                                                                                   |
| 2    | Return values, composition, types of arguments    | E     | [R1 4.2](https://programming-26.mooc.fi/part-4/2-more-functions)                                                                                                                                                       |
| 3    | Formatted output                                  | E     | [R1 4.5](https://programming-26.mooc.fi/part-4/5-print-statement-formatting)                                                                                                                                           |
| 4    | Lambda expressions (first look)                   | R     | [R4 3.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter03.04-Lambda-Functions.html)                                                                                                          |
| 5    | Local and global variables                        | E     | [R1 6.4](https://programming-26.mooc.fi/part-6/4-scope-of-variables)                                                                                                                                                   |
| 6    | Modules, imports, built-in and standard functions | E     | [R1 7.1](https://programming-26.mooc.fi/part-7/1-modules), [7.2](https://programming-26.mooc.fi/part-7/2-randomness), [7.3](https://programming-26.mooc.fi/part-7/3-times-and-dates)                                   |
| 7    | Your own modules, type hints, `__main__`          | E     | [R1 7.5](https://programming-26.mooc.fi/part-7/5-creating-modules)                                                                                                                                                     |
| 8    | Default and variable numbers of parameters        | E     | [R1 7.6](https://programming-26.mooc.fi/part-7/6-more-features)                                                                                                                                                        |
| 9    | Functions as arguments                            | E     | [R4 3.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter03.05-Functions-as-Arguments-to-Functions.html), [R1 12.1](https://programming-26.mooc.fi/part-12/1-functions-as-arguments) (week 25) |

Recursion is treated in Phase 8.

**Exercises**

- *Comprehension:* predict the output of four short programs about scope.
- *Application:* all R1 exercises in the sections above; FYPLC [notebook 2](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%202/Notebook%202%20Functions.ipynb) and [3](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%203/Notebook%203%20Program%20Flow%20Control.ipynb) post-tests in week 19.
- *Independent:* a module `kinematics.py` with five documented functions, imported by a separate script.
- *Challenge:* a function that receives another function `f` and returns a table of its values.

**Assignment:** refactor your week 8 kinematics calculator so that input, computation and output live in separate functions.

**Expected competencies:** your programs are collections of short functions that you can test one by one.

**Common difficulties:** `print` instead of `return`; relying on global variables; mutable default arguments; naming your file `math.py` or `random.py` and shadowing the library.

**Assessment (week 19, Gate B):** write a module with three functions plus a script that uses it. Each function has a docstring and correct results on five inputs you list in advance. No global variables.

**Progress when:** Gate B tasks pass.

### Phase 4: Python Data Structures

**Weeks 11–14.** Why it matters: the choice of container decides how simple and how fast a program is.

**Objectives.** By the end you can:

2. Select a list, tuple, dictionary or set and justify the choice.
4. Explain mutability and predict what happens when two names refer to one list.
6. Process nested structures such as a list of dictionaries.

**Prerequisites:** Phase 3 and Phase 5 steps 1–2. **Primary resource:** R1 Parts 4 and 5.

| Step | Topics and subtopics               | Level | Exact material                                                                                                                                          |
| ---- | ---------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Lists and list methods             | E     | [R1 4.3](https://programming-26.mooc.fi/part-4/3-lists)                                                                                                 |
| 2    | Iterating over lists               | E     | [R1 4.4](https://programming-26.mooc.fi/part-4/4-definite-iteration)                                                                                    |
| 3    | Slicing; string immutability       | E     | [R1 4.6](https://programming-26.mooc.fi/part-4/6-strings-and-lists)                                                                                     |
| 4    | Nested lists and matrices          | E     | [R1 5.1](https://programming-26.mooc.fi/part-5/1-more-lists)                                                                                            |
| 5    | References, copies, side effects   | E     | [R1 5.2](https://programming-26.mooc.fi/part-5/2-references)                                                                                            |
| 6    | Dictionaries                       | E     | [R1 5.3](https://programming-26.mooc.fi/part-5/3-dictionary)                                                                                            |
| 7    | Tuples                             | E     | [R1 5.4](https://programming-26.mooc.fi/part-5/4-tuple)                                                                                                 |
| 8    | Sets                               | E     | [R4 2.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter02.05-Data-Structure-Sets.html)                                        |
| 9    | `zip`, `enumerate`                 | E     | [Looping techniques](https://docs.python.org/3/tutorial/datastructures.html#looping-techniques)                                                         |
| 10   | List and dictionary comprehensions | E     | [R1 11.1](https://programming-26.mooc.fi/part-11/1-list-comprehensions), [11.2](https://programming-26.mooc.fi/part-11/2-more-comprehensions) (week 23) |

**Exercises**

- *Comprehension:* draw name-to-object diagrams for five aliasing examples.
- *Application:* all R1 exercises in 4.3, 4.4, 4.6 and Part 5.
- *Independent:* word-frequency counter; matrix multiplication with plain lists.
- *Challenge:* `part05-07_sudoku_grid` and `part05-13_transpose_matrix` without notes.

**Assignment:** an inventory of laboratory equipment as a list of dictionaries with search, sort and summary functions.

**Expected competencies:** you choose structures deliberately and never modify a caller’s data by accident.

**Common difficulties:** `b = a` does not copy; `[[0]*3]*3` repeats one row; changing a list while looping over it; missing dictionary keys.

**Assessment (week 19, Gate B):** (a) table of which structure fits six scenarios, with reasons; (b) group measurement records by sensor and return count, mean, minimum and maximum without libraries; (c) explain and fix a given aliasing bug.

**Progress when:** all three pass.

### Phase 6: Files, Exceptions and Debugging

**Weeks 15–16.** Why it matters: real data arrives in files and is often imperfect.

**Objectives.** By the end you can:

2. Read and write text, CSV and JSON files using paths that work from any directory.
4. Handle expected errors with specific `except` clauses and reject invalid input with clear messages.
6. Locate a bug with the debugger instead of guessing.

**Prerequisites:** Phases 4 and 5. **Primary resource:** R1 Part 6.

| Step | Topics and subtopics                      | Level | Exact material                                                                                                                                                                                                   |
| ---- | ----------------------------------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Reading text and CSV files                | E     | [R1 6.1](https://programming-26.mooc.fi/part-6/1-reading-files)                                                                                                                                                  |
| 2    | Writing and appending; CSV output         | E     | [R1 6.2](https://programming-26.mooc.fi/part-6/2-writing-files)                                                                                                                                                  |
| 3    | File paths                                | E     | [pathlib documentation](https://docs.python.org/3/library/pathlib.html), “Basic use” only                                                                                                                        |
| 4    | Input validation, exceptions, raising     | E     | [R1 6.3](https://programming-26.mooc.fi/part-6/3-errors)                                                                                                                                                         |
| 5    | Error types and tracebacks                | E     | [R4 10.1](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter10.01-Error-Types.html), [10.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter10.03-Try-Except.html) |
| 6    | Debugging method and debugger             | E     | [R4 10.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter10.05-Debugging.html), [R1 4.1](https://programming-26.mooc.fi/part-4/1-vscode)                                                |
| 7    | JSON and data processing                  | E     | [R1 7.4](https://programming-26.mooc.fi/part-7/4-data-processing) (week 17)                                                                                                                                      |
| 8    | Testing by hand with a written case table | E     | This phase’s assignment; automated tests come in week 27                                                                                                                                                         |

**Exercises**

- *Comprehension:* annotate three tracebacks: error type, failing line, root cause.
- *Application:* all R1 exercises in 6.1–6.3.
- *Independent:* a log parser that skips bad lines and reports how many it skipped and why.
- *Challenge:* find a planted logic bug using only breakpoints and stepping.

**Assignment:** a pendulum data logger that validates entries, appends them to CSV and prints a summary after restarting.

**Expected competencies:** your program never crashes on bad user data and never hides a programming error.

**Common difficulties:** bare `except:`; wrong working directory; overwriting with mode `w`; leftover newline characters; numbers read as strings.

**Assessment (week 19, Gate B):** read a damaged CSV file, write the valid rows to a new file and a JSON error report. Define ten test cases first, including a missing file and an empty file.

**Progress when:** all ten cases behave as you predicted.

### Phase 7: Intermediate and Advanced Python

**Weeks 20–25.** Why it matters: scientific libraries are built from objects, and you must read their documentation and use them confidently.

**Objectives.** By the end you can:

2. Design a small class with a constructor, methods, controlled attributes and a readable string form.
4. Choose between composition and inheritance and justify it.
6. Use comprehensions, generators, context managers and simple decorators.

**Prerequisites:** Phases 2–6. **Primary resources:** R1 Parts 8–12, then R3.

| Step | Topics and subtopics                                                                          | Level | Exact material                                                                                                                                                                                                                                                                                                                                       |
| ---- | --------------------------------------------------------------------------------------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Objects, classes, constructors, attributes, methods                                           | E     | [R1 8.1](https://programming-26.mooc.fi/part-8/1-objects-and-methods), [8.2](https://programming-26.mooc.fi/part-8/2-classes-and-objects), [8.3](https://programming-26.mooc.fi/part-8/3-defining-classes), [8.4](https://programming-26.mooc.fi/part-8/4-defining-methods), [8.5](https://programming-26.mooc.fi/part-8/5-more-examples-of-classes) |
| 2    | References to objects; composition                                                            | E     | [R1 9.1](https://programming-26.mooc.fi/part-9/1-objects-and-references), [9.2](https://programming-26.mooc.fi/part-9/2-objects-as-attributes)                                                                                                                                                                                                       |
| 3    | Encapsulation, private methods, class attributes                                              | E     | [R1 9.3](https://programming-26.mooc.fi/part-9/3-encapsulation), [9.4](https://programming-26.mooc.fi/part-9/4-scope-of-methods), [9.5](https://programming-26.mooc.fi/part-9/5-class-attributes), [9.6](https://programming-26.mooc.fi/part-9/6-more-examples-with-classes)                                                                         |
| 4    | Dataclasses                                                                                   | E     | [dataclasses documentation](https://docs.python.org/3/library/dataclasses.html), introduction and first example                                                                                                                                                                                                                                      |
| 5    | Inheritance, polymorphism, special methods, iterators                                         | R     | [R1 10.1](https://programming-26.mooc.fi/part-10/1-class-hierarchies), [10.2](https://programming-26.mooc.fi/part-10/2-access-modifiers), [10.3](https://programming-26.mooc.fi/part-10/3-oo-programming-techniques)                                                                                                                                 |
| 6    | Structuring a larger program                                                                  | E     | [R1 10.4](https://programming-26.mooc.fi/part-10/4-application-development)                                                                                                                                                                                                                                                                          |
| 7    | Comprehensions                                                                                | E     | [R1 11.1](https://programming-26.mooc.fi/part-11/1-list-comprehensions), [11.2](https://programming-26.mooc.fi/part-11/2-more-comprehensions)                                                                                                                                                                                                        |
| 8    | Sorting keys, lambdas, generators, `map`, `filter`, `reduce`                                  | E     | [R1 12.1](https://programming-26.mooc.fi/part-12/1-functions-as-arguments), [12.2](https://programming-26.mooc.fi/part-12/2-generators), [12.3](https://programming-26.mooc.fi/part-12/3-functional-programming)                                                                                                                                     |
| 9    | Iterators, decorators, context managers in depth                                              | R     | [R3 Advanced Python Constructs](https://lectures.scientific-python.org/advanced/advanced_python/index.html)                                                                                                                                                                                                                                          |
| 10   | Regular expressions                                                                           | O     | [R1 12.4](https://programming-26.mooc.fi/part-12/4-regular-expressions)                                                                                                                                                                                                                                                                              |
| 11   | Standard library: `math`, `random`, `datetime`, `json`, `pathlib`, `collections`, `itertools` | R     | R1 Part 7, [R3 standard library](https://lectures.scientific-python.org/intro/language/standard_library.html) as reference                                                                                                                                                                                                                           |

**What scientific programming needs.** Essential: simple classes, dataclasses, comprehensions, functions as arguments, `with` blocks. Recommended: inheritance, special methods, generators. Optional: decorator design, class hierarchies, regular expressions.

**Exercises**

- *Comprehension:* draw the objects and references in `part09-04_lunchcard_and_paymentterminal`.
- *Application:* at least 80% of R1 exercises in Parts 8–12.
- *Independent:* a `Vector2D` class with addition, scalar multiplication, norm and equality.
- *Challenge:* a timing decorator and a context manager that temporarily changes the working directory.

**Assignment / project:** a particle system: a `Particle` dataclass and a `System` class (composition) that computes total momentum, kinetic energy and centre of mass.

**Expected competencies:** you read class-based documentation comfortably and write classes only when they make a program clearer.

**Common difficulties:** forgetting `self`; shared class attributes used as instance data; deep inheritance where a function would do; comparing floats with `==` in `__eq__`.

**Assessment (90 minutes, week 29, Gate C)**

- *Knowledge checkpoint:* class versus instance; composition versus inheritance; what `yield` does; what `with` guarantees.
- *Practical test:* model a set of resistors in series and parallel with composition; provide `__str__`; add a generator of equivalent resistances while resistors are added one by one.

**Progress when:** results match hand calculations for three circuits and the knowledge checkpoint is at least 80%.

### Phase 8: Essential Computer Science Concepts

**Weeks 24, 26 and 28.** Why it matters: it tells you why one program takes a second and another an hour, and why `0.1 + 0.2` is not exactly `0.3`.

**Objectives.** By the end you can:

2. Estimate time and memory growth of simple code in Big-O notation and confirm it by measurement.
4. Implement linear search, binary search, merge sort and quicksort.
6. Explain binary integers, floating-point numbers, references and object identity.
8. Write and verify a recursive function with a clear base case.
10. Review code for readability and maintainability using named criteria.

**Prerequisites:** Phases 4, 5 and 7 (classes). **Primary resource:** R4.

| Step | Topics and subtopics                            | Level | Exact material                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ---- | ----------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Recursion                                       | E     | [R1 11.3](https://programming-26.mooc.fi/part-11/3-recursion), [11.4](https://programming-26.mooc.fi/part-11/4-more-recursion-examples), [R4 6.1](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter06.01-Recursive-Functions.html)                                                                                                                                                                                                                                         |
| 2    | Divide and conquer, quicksort                   | E     | [R4 6.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter06.02-Divide-and-Conquer.html)                                                                                                                                                                                                                                                                                                                                                                                   |
| 3    | Searching and sorting                           | E     | [R1 11.3](https://programming-26.mooc.fi/part-11/3-recursion) (binary search), [Sorting HOWTO](https://docs.python.org/3/howto/sorting.html)                                                                                                                                                                                                                                                                                                                                                      |
| 4    | Big-O, why it matters, profiler                 | E     | [R4 8.1](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter08.01-Complexity-and-Big-O.html), [8.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter08.02-Complexity-Matters.html), [8.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter08.03-The-Profiler.html)                                                                                                                                                           |
| 5    | Binary, floating point, round-off               | E     | [R4 9.1](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter09.01-BaseN-and-Binary.html), [9.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter09.02-Floating-Point-Numbers.html), [9.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter09.03-Roundoff-Errors.html)                                                                                                                                                        |
| 6    | Memory, references, identity (`is` versus `==`) | E     | [R1 5.2](https://programming-26.mooc.fi/part-5/2-references), [9.1](https://programming-26.mooc.fi/part-9/1-objects-and-references) revision                                                                                                                                                                                                                                                                                                                                                      |
| 7    | Code conventions, linters, refactoring          | E     | [R5 7.1](https://alan-turing-institute.github.io/rse-course/html/module07_construction_and_design/07_01_comments.html), [7.2](https://alan-turing-institute.github.io/rse-course/html/module07_construction_and_design/07_02_coding_conventions.html), [7.3](https://alan-turing-institute.github.io/rse-course/html/module07_construction_and_design/07_03_linters.html), [7.4](https://alan-turing-institute.github.io/rse-course/html/module07_construction_and_design/07_04_refactoring.html) |
| 8    | Object-oriented design principles               | R     | [R5 7.5](https://alan-turing-institute.github.io/rse-course/html/module07_construction_and_design/07_05_object_oriented_design.html)                                                                                                                                                                                                                                                                                                                                                              |
| 9    | Design patterns                                 | O     | [R5 7.7](https://alan-turing-institute.github.io/rse-course/html/module07_construction_and_design/07_07_design_patterns.html)                                                                                                                                                                                                                                                                                                                                                                     |

**Exercises**

- *Comprehension:* give the Big-O of six code fragments.
- *Application:* R1 recursion exercises and at least three R4 problems from each of Chapters 6, 8 and 9.
- *Independent:* implement merge sort and insertion sort; time them on sizes 10³ to 10⁵ (insertion sort may stop at 2×10⁴) and plot or tabulate the results.
- *Challenge:* memoize a recursive Fibonacci function; compare call counts; estimate the extra memory used.

**Assignment:** a review of one of your own earlier programs: list five weaknesses, refactor, and show that the output is unchanged.

**Expected competencies:** you can predict which part of a program will not scale.

**Common difficulties:** missing base case; counting lines rather than operations; confusing equality and identity; expecting exact decimal arithmetic.

**Assessment (week 29, Gate C):** analyse two algorithms, implement binary search recursively and iteratively, and explain `0.1 + 0.2 != 0.3` using binary representation.

**Progress when:** both implementations pass tests for empty, single-item, first, last and absent values.

### Phase 9: Scientific Python Ecosystem

**Weeks 30–54.** Learn the minimum of each library well and look up the rest. Modules are spread out so that each appears when you need it.

**Phase objectives:** pass the five module assessments below. **Prerequisites for the phase:** Phases 2–8. **Primary resource:** R3, with R2 for physics practice and S3 for pandas.

**Phase-level common difficulties:** writing loops where an array expression is clearer; shape mismatches; views that modify the original array; unlabelled plots; calling a library routine without checking its result or tolerances.

#### Module 9A: NumPy (weeks 30–31)

**Objective:** replace loops with array operations and predict the shape of every result. **Prerequisites:** vectors and matrices.

| Step | Topics                                                                  | Level | Exact material                                                                                                                                                                                                                               |
| ---- | ----------------------------------------------------------------------- | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Arrays, shapes, creation, indexing, slicing, views                      | E     | [R2 notebook 4](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%204/Notebook%204%20Scientific%20Computing.ipynb), [R3 array object](https://lectures.scientific-python.org/intro/numpy/array_object.html) |
| 2    | Elementwise operations, reductions, statistics, broadcasting, reshaping | E     | [R3 operations](https://lectures.scientific-python.org/intro/numpy/operations.html)                                                                                                                                                          |
| 3    | Boolean and integer indexing, loading files                             | E     | [R3 array object](https://lectures.scientific-python.org/intro/numpy/array_object.html) (fancy indexing), [advanced operations](https://lectures.scientific-python.org/intro/numpy/advanced_operations.html)                                 |
| 4    | Random numbers                                                          | E     | R2 notebook 4, “Random numbers” and “Monte Carlo”                                                                                                                                                                                            |
| 5    | Linear algebra                                                          | E     | [R3 SciPy: linear algebra](https://lectures.scientific-python.org/intro/scipy/index.html) (week 44)                                                                                                                                          |
| 6    | Data types in depth, structured arrays                                  | O     | [R3 elaborate arrays](https://lectures.scientific-python.org/intro/numpy/elaborate_arrays.html)                                                                                                                                              |

**Exercises:** all notebook 4 exercises; from [R3 NumPy exercises](https://lectures.scientific-python.org/intro/numpy/exercises.html): array manipulations, data statistics, crude integral approximations; challenge: Mandelbrot set or Markov chain. **Assignment:** vectorize your particle system and time loop against array versions for 10⁵ particles.

**Assessment:** predict the shapes of eight expressions; compute a pairwise distance matrix with broadcasting and no loops. **Progress when:** 7 of 8 shapes are right and the matrix matches a loop version.

#### Module 9B: Matplotlib (week 32)

**Objective:** produce a publication-quality figure that a reader understands without your explanation.

| Step | Topics                                  | Level | Exact material                                                                                                                                                                                                                                             |
| ---- | --------------------------------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Line and scatter plots, labels, legends | E     | [R2 notebook 2](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%202/Notebook%202%20Functions.ipynb) plotting section, [R3 Matplotlib](https://lectures.scientific-python.org/intro/matplotlib/index.html) “Simple plot” |
| 2    | Figures, subplots, axes, ticks          | E     | R3 Matplotlib, “Figures, Subplots, Axes and Ticks”                                                                                                                                                                                                         |
| 3    | Histograms, error bars, saving figures  | E     | [R4 12.1](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter12.01-2D-Plotting.html); R2 notebook 6 (week 35)                                                                                                                         |
| 4    | Contour, image, quiver, 3D              | R     | R3 Matplotlib, “Other Types of Plots”; [R4 12.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter12.02-3D-Plotting.html)                                                                                                           |

**Exercises:** reproduce three of the R3 plot types with your own data. **Assignment:** a four-panel figure of one physical system. **Assessment:** given data and a description, produce the figure in 30 minutes with units, legend and a saved PDF. **Progress when:** every item on that list is present and the figure is readable at A4 size.

#### Module 9C: SciPy (weeks 34, 40, 42, 44, 47, 50, 54)

**Objective:** call the right routine, set sensible tolerances and verify the answer independently. Study each topic only after you have implemented the simple method yourself.

| Topic                     | Level | Exact material                                                                                                                                                                               | Week |
| ------------------------- | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| Curve fitting             | E     | [R3 SciPy](https://lectures.scientific-python.org/intro/scipy/index.html), “Curve fitting”                                                                                                   | 34   |
| Root finding              | E     | R3 SciPy, “Root Finding”; [R4 19.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter19.05-Root-Finding-in-Python.html)                                               | 40   |
| Numerical differentiation | E     | [R4 20.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter20.02-Finite-Difference-Approximating-Derivatives.html) with NumPy (`diff`, `gradient`)                    | 41   |
| Integration               | E     | R3 SciPy, “Quadrature”; [R4 21.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter21.05-Computing-Integrals-in-Python.html)                                          | 42   |
| Linear algebra            | E     | R3 SciPy, “Linear algebra operations”                                                                                                                                                        | 44   |
| Interpolation             | E     | R3 SciPy, “Interpolation”                                                                                                                                                                    | 45   |
| Optimization              | E     | R3 SciPy, “Optimization”; [R3 mathematical optimization](https://lectures.scientific-python.org/advanced/mathematical_optimization/index.html), “Knowing your problem” and “Practical guide” | 47   |
| Differential equations    | E     | R3 SciPy, “Initial Value Problems”; [R4 22.6](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter22.06-Python-ODE-Solvers.html)                                         | 50   |
| FFT and signal processing | E     | R3 SciPy, “Fast Fourier transforms” and “Signal processing”                                                                                                                                  | 54   |

**Exercises:** for each row, solve one problem with a known analytic answer and report the absolute error. **Assignment:** a personal “SciPy verification notebook” collecting those checks. **Assessment:** week 48 (Gate E). **Progress when:** each result agrees with the analytic value within the tolerance you stated beforehand.

#### Module 9D: pandas (weeks 37–38)

**Objective:** import, clean, transform, summarize and export a table of measurements.

| Step | Topics                         | Level | Exact material                                                                                                                                                                                      |
| ---- | ------------------------------ | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Series and DataFrame           | E     | [S3 tutorial 1](https://pandas.pydata.org/docs/getting_started/intro_tutorials/01_table_oriented.html)                                                                                              |
| 2    | Import and export              | E     | [S3 2](https://pandas.pydata.org/docs/getting_started/intro_tutorials/02_read_write.html)                                                                                                           |
| 3    | Selection and filtering        | E     | [S3 3](https://pandas.pydata.org/docs/getting_started/intro_tutorials/03_subset_data.html)                                                                                                          |
| 4    | Plotting and derived columns   | E     | [S3 4](https://pandas.pydata.org/docs/getting_started/intro_tutorials/04_plotting.html), [5](https://pandas.pydata.org/docs/getting_started/intro_tutorials/05_add_columns.html)                    |
| 5    | Summary statistics, grouping   | E     | [S3 6](https://pandas.pydata.org/docs/getting_started/intro_tutorials/06_calculate_statistics.html)                                                                                                 |
| 6    | Reshaping and combining        | R     | [S3 7](https://pandas.pydata.org/docs/getting_started/intro_tutorials/07_reshape_table_layout.html), [8](https://pandas.pydata.org/docs/getting_started/intro_tutorials/08_combine_dataframes.html) |
| 7    | Time series and text           | O     | [S3 9](https://pandas.pydata.org/docs/getting_started/intro_tutorials/09_timeseries.html), [10](https://pandas.pydata.org/docs/getting_started/intro_tutorials/10_text_data.html)                   |
| 8    | Statistical analysis and tests | R     | [R3 Statistics in Python](https://lectures.scientific-python.org/packages/statistics/index.html), “Data representation” and “Hypothesis testing”                                                    |

Data cleaning is practised through the assignment: missing values, wrong types, duplicates, inconsistent units and outliers. Use the pandas reference for `isna`, `dropna`, `astype` and `drop_duplicates`.

**Exercises:** repeat each tutorial’s operations on a second data set. **Assignment:** clean a deliberately damaged copy of your own lab data and log every change in code. **Assessment (week 39):** load, clean, group, summarize and export a new file. **Progress when:** the raw file is untouched and one command reproduces the output.

#### Module 9E: SymPy (week 46)

**Objective:** check analytic work and generate expressions for numerical use. **Prerequisites:** calculus and linear algebra.

| Step | Topics                                       | Level | Exact material                                                                                                      |
| ---- | -------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------- |
| 1    | Symbols, expand, simplify                    | E     | [R3 SymPy](https://lectures.scientific-python.org/packages/sympy.html), “First Steps” and “Algebraic manipulations” |
| 2    | Limits, differentiation, series, integration | E     | R3 SymPy, “Calculus”                                                                                                |
| 3    | Equation solving                             | E     | R3 SymPy, “Equation solving”                                                                                        |
| 4    | Matrices and symbolic differential equations | R     | R3 SymPy, “Linear Algebra”                                                                                          |

**Exercises:** all exercises in the chapter. **Assignment:** derive the small-angle and second-order pendulum expressions and turn them into a numerical function with `lambdify`. **Assessment:** verify five results from your calculus or mechanics course. **Progress when:** each symbolic result is confirmed numerically at three points.

**Phase project:** B4, I1 and I2 in the project sequence.

**Expected competencies:** you choose the right library, predict array shapes, produce clear figures and verify every library result.

**Phase 9 is complete when** all five module assessments and Gates D1, D2 and E are passed.

### Phase 10: Numerical Methods and Scientific Computing

**Weeks 40–50.** Why it matters: most physical models have no closed-form solution, and a computer answer is only useful if you know its error.

**Objectives.** By the end you can:

2. Implement bisection, Newton–Raphson, finite differences, trapezoid and Simpson rules, Euler and Runge–Kutta methods from scratch.
4. Measure a method’s order of accuracy from a log-log error plot.
6. Separate truncation error from round-off error, and recognize instability.
8. Compare every implementation with a library routine and an analytic test case.

**Prerequisites:** Phases 8 and 9 (NumPy, Matplotlib). **Primary resource:** R4 Part 2. For every chapter, also solve at least three of its end-of-chapter problems.

| Step | Topic                                                           | Level | Exact material                                                                                                                                                                                                                                                                                                                                                                       | Mathematics needed first            |
| ---- | --------------------------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------- |
| 0    | Analytic versus numerical; floating point, precision, rounding  | E     | [R4 9.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter09.02-Floating-Point-Numbers.html), [9.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter09.03-Roundoff-Errors.html) (revise)                                                                                                                                              | Scientific notation                 |
| 1    | Taylor series and truncation error                              | E     | [R4 18.1](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter18.01-Expressing-Functions-with-Taylor-Series.html), [18.2](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter18.02-Approximations-with-Taylor-Series.html), [18.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter18.03-Discussion-on-Errors.html) | Derivatives, series                 |
| 2    | Root finding                                                    | E     | [R4 19.1–19.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter19.01-Root-Finding-Problem-Statement.html)                                                                                                                                                                                                                                                    | Continuity, derivative              |
| 3    | Numerical differentiation; noisy data                           | E     | [R4 20.1–20.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter20.01-Numerical-Differentiation-Problem-Statement.html)                                                                                                                                                                                                                                       | Taylor series                       |
| 4    | Numerical integration                                           | E     | [R4 21.1–21.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter21.01-Numerical-Integration-Problem-Statement.html)                                                                                                                                                                                                                                           | Definite integrals                  |
| 5    | Linear systems and matrix computation                           | E     | [R4 14.1–14.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter14.01-Basics-of-Linear-Algebra.html); 14.6 is R                                                                                                                                                                                                                                               | Matrices, linear independence       |
| 6    | Eigenvalues and eigenvectors                                    | E     | [R4 15.1, 15.2, 15.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter15.01-Eigenvalues-and-Eigenvectors-Problem-Statement.html); 15.3 is O                                                                                                                                                                                                                  | Determinants, linear maps           |
| 7    | Interpolation                                                   | E     | [R4 17.1–17.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter17.01-Interpolation-Problem-Statement.html); 17.4–17.5 are O                                                                                                                                                                                                                                  | Polynomials                         |
| 8    | Least squares                                                   | E     | [R4 16.1, 16.2, 16.4, 16.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter16.01-Least-Squares-Regression-Problem-Statement.html)                                                                                                                                                                                                                           | Matrix algebra, partial derivatives |
| 9    | ODE initial-value problems; reduction to first order; stability | E     | [R4 22.1–22.6](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter22.01-ODE-Initial-Value-Problem-Statement.html); 22.7 is O                                                                                                                                                                                                                                    | First- and second-order ODEs        |
| 10   | Boundary-value problems                                         | R     | [R4 23.1–23.3, 23.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter23.01-ODE-Boundary-Value-Problem-Statement.html)                                                                                                                                                                                                                                        | ODEs, linear systems                |

Computational modelling and error analysis run through all steps: state the assumptions, choose units, choose a method, estimate the error, test limiting cases, then interpret.

**Exercises**

- *Comprehension:* derive the error order of forward and central differences on paper.
- *Application:* the chapter problems.
- *Independent:* error-versus-step-size plot for each differentiation and integration method.
- *Challenge:* find the step size at which round-off overtakes truncation error and explain it.

**Assignment / project:** grow a tested package `numlib` with `roots`, `diff`, `integrate`, `linalg` and `ode` modules. It becomes project A1.

**Expected competencies:** you never report a numerical result without an error argument.

**Common difficulties:** the belief that a smaller step is always better; stopping criteria that test only one quantity; inverting a matrix instead of solving the system; extrapolating with an interpolant.

**Assessment (2 hours, week 48, Gate E; ODE part in week 50)**

- *Knowledge checkpoint:* bisection versus Newton; truncation versus round-off; meaning of fourth-order.
- *ODE part (week 50):* implement RK4 for an unseen system, measure its order, and explain why a large step can destroy a solution.
- *Practical test:* given an unseen function, find a root, a derivative and an integral by your own code; fit a data set; compare with SciPy.

**Progress when:** results meet stated tolerances and the measured convergence orders are within 0.2 of theory.

### Phase 11: Python for Physics

**Weeks 34–39 (measurement and data) and 49–59 (simulation).** Why it matters: this is the goal of the whole plan.

**Objectives.** By the end you can turn a physical situation into equations, a verified program, a figure and a written conclusion with uncertainties.

**Prerequisites:** see the table. **Primary resources:** R2 for measurement, R4 for methods, R3 for libraries. The physics theory comes from your courses.

#### Study sequence for measurement and data (all E)

| Step | Topics                                                            | Exact material                                                                                                                                                                       |
| ---- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1    | Saving, loading, plotting, least-squares fitting, residuals       | [R2 notebook 5](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%205/Notebook%205%20Data%20in%20Python.ipynb)                                      |
| 2    | Systematic and random errors, mean, standard error, distributions | [R2 notebook 6](https://github.com/Contemporary-Physicslab/FYPLC/blob/main/content/python/Notebook%206/Notebook%206%20Measurement%20uncertainty.ipynb), up to “Poisson distribution” |
| 3    | Significant figures and error propagation                         | R2 notebook 6, functional and calculus approaches                                                                                                                                    |
| 4    | Weighted fits, residual analysis, linearization                   | R2 notebook 6, “Fitting” and “Residual analysis”                                                                                                                                     |

#### Application map

| Application                    | Mathematics                      | Python concepts and libraries | Method source                                                                                                          | Practical outcome                       | Week      |
| ------------------------------ | -------------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | --------- |
| Experimental measurements      | Statistics                       | Files; NumPy, pandas          | R2 nb 6                                                                                                                | Result table with uncertainties         | 35        |
| Error propagation              | Partial derivatives              | Functions; NumPy              | R2 nb 6                                                                                                                | g from a pendulum with error budget     | 35        |
| Curve fitting                  | Least squares                    | `curve_fit`                   | R2 nb 5–6                                                                                                              | Parameters, covariance, residuals       | 36        |
| Statistical analysis           | Probability, hypothesis tests    | pandas, SciPy                 | [R3 statistics](https://lectures.scientific-python.org/packages/statistics/index.html)                                 | Defensible comparison of two data sets  | 38        |
| Classical mechanics, 1D motion | ODEs                             | Loops, arrays                 | R4 22.1–22.3                                                                                                           | Free fall with drag                     | 49        |
| Projectile motion              | Vectors, ODE systems             | `solve_ivp`, events           | R4 22.5–22.6                                                                                                           | Trajectories with and without drag      | 50        |
| Harmonic oscillator            | Second-order ODEs                | NumPy, Matplotlib             | R4 22.2–22.4                                                                                                           | Energy-drift comparison                 | 51        |
| Damped oscillations            | Exponentials                     | `curve_fit`                   | R4 22.6                                                                                                                | Three damping regimes                   | 51        |
| Driven oscillations            | Resonance                        | Parameter sweeps              | R4 22.6                                                                                                                | Amplitude and phase curves              | 52        |
| Coupled oscillators            | Eigenvalues                      | `scipy.linalg`                | R4 15.4                                                                                                                | Normal modes checked against simulation | 52        |
| Gravitational systems          | Vector ODEs                      | Classes, arrays               | R4 22.5                                                                                                                | Orbits conserving energy                | 52 and 58 |
| Fourier analysis               | Complex numbers, Fourier series  | `scipy.fft`                   | [R4 24.1–24.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter24.01-The-Basics-of-waves.html) | Frequencies identified in real data     | 54        |
| Signal processing              | Sampling theorem                 | `scipy.signal`                | [R3 SciPy](https://lectures.scientific-python.org/intro/scipy/index.html)                                              | Filtered noisy signal                   | 54        |
| Monte Carlo                    | Probability, standard error      | `default_rng`                 | R2 nb 4                                                                                                                | π estimate, decay, random walk          | 55        |
| Thermodynamics                 | Exponential laws, kinetic theory | NumPy, histograms             | R4 22.6; R2 nb 6 distributions                                                                                         | Cooling fit; Maxwell–Boltzmann speeds   | 55        |
| Electromagnetic fields         | Vector calculus, superposition   | `meshgrid`, quiver, contour   | [R3 Matplotlib](https://lectures.scientific-python.org/intro/matplotlib/index.html), R4 20.2                           | Field and potential maps of charges     | 56        |

**Exercises:** each application has four steps: hand estimate, code, check against a limiting case, one-paragraph interpretation. Extend one application per week with a parameter you choose.

**Assignments and projects:** I1–I5 and A2–A3 in the project sequence.

**Expected competencies:** you choose a model, a method and a test without being told.

**Common difficulties:** inconsistent units; degrees passed to functions expecting radians; poor initial guesses in fits; quoting too many digits; a time step larger than the fastest time scale.

**Assessment:** Gate D2 (week 39) for data analysis; project reviews I3–I5 and A3 for simulation.

**Progress when:** every simulation passes a conservation law or analytic comparison, and every measured result carries an uncertainty and a unit.

### Phase 12: Software Engineering and Professional Practices

**Parallel track, weeks 3–57.** Why it matters: research results must be repeatable, checkable and reusable, including by you a year later.

**Objectives.** By the end you can:

2. Keep every project under Git with meaningful commits and a remote copy.
4. Write `pytest` tests for numerical code using tolerances.
6. Recreate a project on a clean machine from its README and requirements file.
8. Measure performance before optimizing.

**Prerequisites:** Phase 1; testing and packaging need Phase 5. **Primary resources:** S2 for Git, R5 for testing and structure, R3 and R4 for debugging and profiling.

| Introduced     | Topics                                                                        | Level | Exact material                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Apply it by                           |
| -------------- | ----------------------------------------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| Week 3         | Virtual environments, package management                                      | E     | [venv tutorial](https://docs.python.org/3/tutorial/venv.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | One environment for coursework        |
| Week 5         | Git: setup, commits, history, ignore                                          | E     | [Git 1](https://swcarpentry.github.io/git-novice/01-basics.html), [2](https://swcarpentry.github.io/git-novice/02-setup.html), [3](https://swcarpentry.github.io/git-novice/03-create.html), [4](https://swcarpentry.github.io/git-novice/04-changes.html), [5](https://swcarpentry.github.io/git-novice/05-history.html), [6](https://swcarpentry.github.io/git-novice/06-ignore.html)                                                                                                                                                                                                                                                                                                                                               | Daily commits                         |
| Week 7         | Remotes                                                                       | E     | [Git 7](https://swcarpentry.github.io/git-novice/07-github.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Private remote repository             |
| Week 8 onward  | PEP 8 and naming                                                              | E     | [PEP 8](https://peps.python.org/pep-0008/): layout, whitespace, naming                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Tidy before each commit               |
| Week 13 onward | Docstrings, comments                                                          | E     | [R5 7.1](https://alan-turing-institute.github.io/rse-course/html/module07_construction_and_design/07_01_comments.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Every function documented             |
| Week 16        | Debugging practice                                                            | E     | [R4 10.5](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter10.05-Debugging.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Debugger before `print` for hard bugs |
| Week 17 onward | Type hints                                                                    | E     | [R1 7.5](https://programming-26.mooc.fi/part-7/5-creating-modules)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Public functions annotated            |
| Week 27        | Unit testing, `pytest`                                                        | E     | [R5 5.0](https://alan-turing-institute.github.io/rse-course/html/module05_testing_your_code/05_00_introduction.html), [5.1](https://alan-turing-institute.github.io/rse-course/html/module05_testing_your_code/05_01_how_to_test.html), [5.2](https://alan-turing-institute.github.io/rse-course/html/module05_testing_your_code/05_02_testing_frameworks.html), [5.5](https://alan-turing-institute.github.io/rse-course/html/module05_testing_your_code/05_05_using_a_debugger.html)                                                                                                                                                                                                                                                | Tests in every later project          |
| Week 28        | Dependencies, requirements files, project structure, packaging, documentation | E     | [R5 6.0](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_00_libraries.html), [6.1](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_01_installing_packages.html), [6.2](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_02_managing_dependencies.html), [6.3](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_03_non_notebook_python.html), [6.4](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_04_packaging.html), [6.5](https://alan-turing-institute.github.io/rse-course/html/module06_software_projects/06_05_documentation.html) | Restructure one project               |
| Week 28        | Branches, collaboration, conflicts                                            | R     | [Git 8](https://swcarpentry.github.io/git-novice/08-collab.html), [9](https://swcarpentry.github.io/git-novice/09-conflict.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | One branch per feature                |
| Week 48 onward | Licensing and citation                                                        | R     | [Git 11](https://swcarpentry.github.io/git-novice/11-licensing.html), [12](https://swcarpentry.github.io/git-novice/12-citation.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | LICENSE in the capstone               |
| Week 57        | Debugging, profiling, optimization                                            | E     | [R3 debugging](https://lectures.scientific-python.org/advanced/debugging/index.html), [R3 optimizing](https://lectures.scientific-python.org/advanced/optimizing/index.html), [R4 8.3](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter08.03-The-Profiler.html)                                                                                                                                                                                                                                                                                                                                                                                                                                               | Profile your slowest simulation       |
| Any time       | Continuous integration, mocking                                               | O     | [R5 module 5](https://alan-turing-institute.github.io/rse-course/html/module05_testing_your_code/05_00_introduction.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Not assessed                          |

**Required project structure from week 28**

```text
project-name/
├── README.md            purpose, installation, how to run, how to verify
├── requirements.txt     dependencies with versions
├── pyproject.toml       from the packaging lesson (A1 and A5)
├── src/package_name/
├── tests/
├── data/raw/            never edited by code
├── data/processed/
└── results/             regenerated by scripts
```

**Reproducibility checklist:** fixed random seeds; no absolute personal paths; raw data untouched; units recorded; one documented command produces every figure and number.

**Exercises**

- *Comprehension:* explain working directory, staging area and commit.
- *Application:* the Git lesson challenges and R5 testing examples.
- *Independent:* write tests for `numlib` before adding a new function.
- *Challenge:* delete your environment and rebuild a project from its files alone.

**Assignment and project:** convert your week 19 program into the structure above (week 28).

**Expected competencies:** another student could run your project without asking you anything.

**Common difficulties:** committing environments or large data; testing only the easy case; optimizing code that is not slow; notebooks that work only in one execution order.

**Assessment (weeks 29 and 64):** clone a project into a new folder, build a fresh environment, run the tests, fix one planted bug with a test that exposes it, and commit.

**Progress when:** this works following only the README.

## Phase 13: Independent Projects

Build each project in its own Git repository. Write the README’s problem statement and test plan **before** the code. A project passes only when all its testing criteria pass. Extensions are optional.

Grade your own work with this rubric, 0–2 points each: correctness, tests, readability, documentation, figure or output quality, explanation of limitations. **Pass: at least 9 of 12, and 2 for correctness.**

### Beginner projects

#### B1: Mathematical calculator (week 8)

- **Problem:** a menu-driven calculator for arithmetic, powers, roots and quadratic equations that never crashes on reasonable input mistakes.
- **Prerequisites and concepts:** R1 Parts 1–2, `while`; input, conversion, conditionals, loops.
- **Learning objectives:** design program flow and handle edge cases.
- **Stages:** (1) pseudocode; (2) one operation; (3) menu loop; (4) edge cases.
- **Output:** interactive terminal program.
- **Tests:** a written table of at least 15 inputs, including division by zero, `a = 0` and a negative discriminant.
- **Extensions:** history of results; complex roots.

#### B2: Unit converter (week 19)

- **Problem:** convert length, mass, time, energy and temperature, driven by data tables rather than long `if` chains.
- **Prerequisites and concepts:** dictionaries, functions, modules, files, exceptions.
- **Learning objectives:** separate data from logic.
- **Stages:** (1) factor tables; (2) conversion functions; (3) temperature offsets; (4) interface; (5) conversion log in CSV.
- **Output:** module plus command-line script.
- **Tests:** A→B→A returns the input within 10⁻⁹ relative error; unknown and incompatible units give clear messages.
- **Extensions:** compound units; units loaded from JSON.

#### B3: Numerical equation solver (week 29)

- **Problem:** find roots of user-chosen functions by bisection and Newton–Raphson.
- **Prerequisites and concepts:** functions as arguments, exceptions; derivative concept. Read [R4 19.1–19.4](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter19.01-Root-Finding-Problem-Statement.html) now.
- **Learning objectives:** implement iterative algorithms with stopping rules.
- **Stages:** (1) bisection; (2) Newton; (3) iteration history; (4) failure detection.
- **Output:** root, residual, iteration count and convergence table.
- **Tests:** `x² = 2` and `cos x = x` (root 0.7390851332) to 10⁻⁸; correct refusal when the bracket has no sign change.
- **Extensions:** secant method.

#### B4: Function visualization (week 33)

- **Problem:** plot chosen functions with their numerical derivative and marked roots.
- **Prerequisites and concepts:** NumPy, Matplotlib, B3.
- **Learning objectives:** vectorize and present results clearly.
- **Stages:** (1) sample; (2) plot; (3) derivative; (4) roots from B3; (5) save.
- **Output:** labelled multi-panel PDF and PNG.
- **Tests:** derivative of `sin` differs from `cos` by less than 10⁻⁴; roots agree with B3.
- **Extensions:** handle discontinuities.

### Intermediate projects

#### I1: Experimental data analysis (week 39)

- **Problem:** measure a quantity yourself (for example g from a pendulum, at least 7 lengths with repeats) and analyse it.
- **Prerequisites and concepts:** FYPLC notebooks 5–6, pandas.
- **Learning objectives:** a complete path from raw data to a result with uncertainty.
- **Stages:** (1) measurement plan; (2) raw CSV; (3) validation; (4) statistics and propagation; (5) figures; (6) conclusion.
- **Output:** script, figures with error bars, one-page report.
- **Tests:** one command reproduces everything; propagation verified by hand for one row; invalid rows are reported.
- **Extensions:** Monte Carlo error propagation.

#### I2: Curve-fitting application (week 39)

- **Problem:** fit linear, exponential, power and damped-sine models to a data file and compare them.
- **Prerequisites and concepts:** least squares, `curve_fit`, functions, pandas.
- **Learning objectives:** choose and judge models.
- **Stages:** (1) loader; (2) model registry; (3) weighted fit; (4) residuals and reduced chi-square; (5) report.
- **Output:** command-line tool producing parameters, uncertainties and plots.
- **Tests:** recovers known parameters of synthetic noisy data within 3 standard errors; handles a failed fit gracefully. Test data: your own, and [Newman’s `millikan.txt`](https://websites.umich.edu/~mejn/cp/programs.html).
- **Extensions:** initial-guess estimation.

#### I3: Projectile motion simulator (weeks 49–50)

- **Problem:** simulate 2D flight with and without quadratic drag.
- **Prerequisites and concepts:** vector ODEs, Euler, RK4, `solve_ivp`, events.
- **Learning objectives:** validate a simulation against analysis.
- **Stages:** (1) analytic drag-free solution; (2) Euler; (3) RK4; (4) `solve_ivp` with ground event; (5) drag; (6) angle sweep.
- **Output:** trajectories and range-versus-angle plot.
- **Tests:** for 20 m/s at 45° with g = 9.81 m/s²: range 40.77 m, flight time 2.883 s, height 10.19 m, each within 0.1%; with drag, mechanical energy never increases.
- **Extensions:** wind; spin.

#### I4: Harmonic oscillator simulator (week 51)

- **Problem:** integrate a mass–spring system and compare integrators.
- **Prerequisites and concepts:** reduction to first order; Euler, RK4, velocity Verlet (implement it from its update equations in your mechanics or computational physics course).
- **Learning objectives:** understand accuracy, stability and conservation.
- **Stages:** (1) analytic solution; (2) three integrators; (3) energy plot; (4) step-size study.
- **Output:** position, phase-space and energy figures.
- **Tests:** with m = 1 kg and k = 4 N/m the period is π s within 0.1%; explicit Euler energy grows by the factor `1 + ω²h²` per step; RK4 error order is 4 ± 0.2.
- **Extensions:** large-angle pendulum.

#### I5: Damped oscillator simulator (week 51)

- **Problem:** reproduce under-, critical and overdamped motion for `x'' + 2γx' + ω₀²x = 0`.
- **Prerequisites and concepts:** I4, fitting.
- **Learning objectives:** connect parameters to behaviour.
- **Stages:** (1) simulate; (2) compare with analytic solutions; (3) parameter sweep; (4) fit the envelope.
- **Output:** regime comparison and fitted damping constant.
- **Tests:** error below 10⁻⁶ against analytic solutions; fitted γ within 1% on noise-free data; damped frequency equals `sqrt(ω₀² − γ²)`.
- **Extensions:** add sinusoidal driving (required work in week 52).

### Advanced projects

#### A1: Numerical differential equation solver (week 53)

- **Problem:** a reusable solver for systems of ODEs with Euler, RK2 and RK4.
- **Prerequisites and concepts:** R4 Chapter 22, NumPy, testing, packaging.
- **Learning objectives:** design a clean interface and verify convergence.
- **Stages:** (1) interface; (2) methods; (3) tests; (4) convergence study; (5) package and document.
- **Output:** installable package with examples.
- **Tests:** observed orders 1, 2 and 4 (each ±0.2); vector systems work; agreement with `solve_ivp`.
- **Extensions:** adaptive step size.

#### A2: Monte Carlo simulation (week 55)

- **Problem:** estimate π, simulate radioactive decay and study a 2D random walk.
- **Prerequisites and concepts:** probability, `default_rng`, vectorization.
- **Learning objectives:** quantify statistical error.
- **Stages:** (1) estimator; (2) repeated trials; (3) error scaling; (4) vectorize; (5) report.
- **Output:** convergence plots with error bars.
- **Tests:** error slope −0.5 ± 0.1 in log-log; half-life recovered within 3 standard errors; mean squared distance after N unit steps agrees with N.
- **Extensions:** importance sampling; Metropolis (self-directed).

#### A3: Computational physics simulation (weeks 58–59)

- **Problem:** a gravitational N-body simulator, starting with Sun and planet.
- **Prerequisites and concepts:** vector ODEs, velocity Verlet, classes, profiling.
- **Learning objectives:** build and validate a multi-component simulation.
- **Stages:** (1) two-body circular orbit; (2) conservation checks; (3) N bodies; (4) vectorize; (5) animate or plot.
- **Output:** orbit figures and conservation report.
- **Tests:** relative energy error below 10⁻⁴ over 100 circular two-body orbits; total momentum constant to round-off; Kepler’s `T² ∝ a³` within 1%.
- **Extensions:** close-encounter softening.

#### A4: Scientific data analysis application (week 60)

- **Problem:** a tool that turns a folder of experiment files into a summary report.
- **Prerequisites and concepts:** pandas, fitting, exceptions, `pathlib`, command-line arguments ([argparse tutorial](https://docs.python.org/3/howto/argparse.html)).
- **Learning objectives:** reusable, robust software for a lab.
- **Stages:** (1) file schema; (2) loading and validation; (3) analysis; (4) figures; (5) command line; (6) tests.
- **Output:** table, figures and a log of rejected data.
- **Tests:** processes at least five files with one command; a broken file is reported and the rest still run.
- **Extensions:** configuration file.

#### A5: Capstone, a complete pendulum laboratory (weeks 61–63)

- **Problem:** how well do theory, simulation and your own measurements of a pendulum agree, including at large amplitude?
- **Prerequisites and concepts:** the whole roadmap; NumPy, SciPy, Matplotlib, pandas, SymPy.
- **Learning objectives:** plan, build, verify and communicate a scientific program independently.
- **Stages:** (1) written proposal and test plan; (2) SymPy small-angle and correction terms; (3) nonlinear simulation; (4) measurements by video or phone sensor; (5) data pipeline and FFT; (6) fit and uncertainties; (7) comparison, tests, README, report.
- **Output:** installable repository, figures, and a report of 4–6 pages.
- **Tests:** at 90° amplitude the simulated period is 1.1803 times the small-angle period (within 0.1%), matching `scipy.special.ellipk`; a fresh clone reproduces all results; every measured value has an uncertainty.
- **Extensions:** air damping or a double pendulum.

## Completion Standard

You have reached the goal when all of the following are true.

- [ ] Every phase is marked *Assessment passed*.
- [ ] All 14 projects pass their testing criteria.
- [ ] The capstone scores at least 10 of 12 on the rubric.
- [ ] **Week 64 final assessment (6 hours, one or two sittings):** given an unfamiliar physics problem with data, you plan, implement, test, plot and explain a solution using official documentation only.

**After completion** (not part of this plan): partial differential equations, a data structures and algorithms course, machine learning (R4 Chapter 25 is a first taste), or a compiled language.

## Progress Tracking

Tick the boxes from left to right as you reach each state. To edit them, open your own copy of this file in a text editor and change `[ ]` to `[x]`. A phase is **complete** only when *Assessment passed* is ticked; finishing the reading is not enough.

**Phase 1. Computing foundations**. Complete means: Week 3 assessment passed.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 2. Python fundamentals**. Complete means: Gate A passed; at least 90% of R1 exercises.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 3. Control flow**. Complete means: Week 12 assessment passed.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 4. Data structures**. Complete means: Gate B data-structure tasks passed.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 5. Functions and modules**. Complete means: Gate B module task passed.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 6. Files, exceptions, debugging**. Complete means: Gate B file task passed with all ten cases.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 7. Intermediate and advanced Python**. Complete means: Gate C passed; at least 80% of R1 Parts 8–12.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 8. Computer science concepts**. Complete means: Gate C algorithm tasks passed.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 9. Scientific ecosystem**. Complete means: Five module assessments and Gates D1, D2, E passed.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 10. Numerical methods**. Complete means: Gate E and week 50 ODE part passed.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 11. Python for physics**. Complete means: Gate D2, I3–I5 and A3 passed.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 12. Software engineering**. Complete means: Clean-rebuild test passed in weeks 29 and 64.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

**Phase 13. Independent projects**. Complete means: All 14 projects and the final assessment passed.

- [ ] Not started
- [ ] In progress
- [ ] Completed (all study and exercises done)
- [ ] Assessment passed

### Gate record

| Gate    | Week | First attempt date | Passed date | Weak skill to revisit |
| ------- | ---- | ------------------ | ----------- | --------------------- |
| Phase 1 | 3    |                    |             |                       |
| A       | 8    |                    |             |                       |
| Phase 3 | 12   |                    |             |                       |
| B       | 19   |                    |             |                       |
| C       | 29   |                    |             |                       |
| D1      | 33   |                    |             |                       |
| D2      | 39   |                    |             |                       |
| E       | 48   |                    |             |                       |
| Final   | 64   |                    |             |                       |

### Projects

- [ ] B1 Calculator: tests pass
- [ ] B2 Unit converter: tests pass
- [ ] B3 Equation solver: tests pass
- [ ] B4 Function visualization: tests pass
- [ ] I1 Experimental data analysis: tests pass
- [ ] I2 Curve fitting: tests pass
- [ ] I3 Projectile motion: tests pass
- [ ] I4 Harmonic oscillator: tests pass
- [ ] I5 Damped oscillator: tests pass
- [ ] A1 ODE solver: tests pass
- [ ] A2 Monte Carlo: tests pass
- [ ] A3 Physics simulation: tests pass
- [ ] A4 Data analysis application: tests pass
- [ ] A5 Capstone: tests pass

### Weeks

**Stage A. Foundations (weeks 1–8)**

- [ ] Week 01: Computer basics; first terminal steps
- [ ] Week 02: OS, storage, files; pipes
- [ ] Week 03: Set up Python; Phase 1 assessment
- [ ] Week 04: Output, input, variables
- [ ] Week 05: Arithmetic, conditionals; Git
- [ ] Week 06: Branching and logic
- [ ] Week 07: `while` loops; computational thinking
- [ ] Week 08: Gate A and project B1

**Stage B. Core programming (weeks 9–19)**

- [ ] Week 09: Strings
- [ ] Week 10: Nested loops; first functions
- [ ] Week 11: Return values; lists
- [ ] Week 12: `for`, formatting, slicing
- [ ] Week 13: Nested lists and references
- [ ] Week 14: Dictionaries, tuples, sets
- [ ] Week 15: Text and CSV files
- [ ] Week 16: Exceptions, scope, debugging
- [ ] Week 17: Modules, randomness, dates, JSON
- [ ] Week 18: Own modules, type hints
- [ ] Week 19: Gate B and project B2

**Stage C. Advanced Python and computer science (weeks 20–29)**

- [ ] Week 20: Classes and objects
- [ ] Week 21: References, composition, encapsulation
- [ ] Week 22: Inheritance and special methods
- [ ] Week 23: Larger programs; comprehensions
- [ ] Week 24: Recursion and binary search
- [ ] Week 25: Functional tools and advanced constructs
- [ ] Week 26: Complexity, numbers, sorting
- [ ] Week 27: Testing and the debugger
- [ ] Week 28: Clean code and project structure
- [ ] Week 29: Gate C and project B3

**Stage D. Scientific stack and data (weeks 30–39)**

- [ ] Week 30: NumPy I
- [ ] Week 31: NumPy II
- [ ] Week 32: Matplotlib
- [ ] Week 33: Gate D1 and project B4
- [ ] Week 34: Loading and fitting data
- [ ] Week 35: Uncertainty and propagation
- [ ] Week 36: Weighted fits and residuals
- [ ] Week 37: pandas I
- [ ] Week 38: pandas II and statistics
- [ ] Week 39: Gate D2, projects I1 and I2

**Stage E. Numerical methods (weeks 40–48)**

- [ ] Week 40: Taylor series; root finding
- [ ] Week 41: Numerical differentiation
- [ ] Week 42: Numerical integration
- [ ] Week 43: Linear systems
- [ ] Week 44: Eigenproblems
- [ ] Week 45: Interpolation and least squares
- [ ] Week 46: SymPy
- [ ] Week 47: Optimization
- [ ] Week 48: Gate E and consolidation

**Stage F. Physics simulation and performance (weeks 49–57)**

- [ ] Week 49: ODEs I
- [ ] Week 50: ODEs II
- [ ] Week 51: Oscillators
- [ ] Week 52: Driven, coupled, gravity
- [ ] Week 53: ODE library
- [ ] Week 54: Fourier and signals
- [ ] Week 55: Monte Carlo and thermodynamics
- [ ] Week 56: Electromagnetic fields
- [ ] Week 57: Debugging and performance

**Stage G. Capstone (weeks 58–64)**

- [ ] Week 58: Physics simulation I
- [ ] Week 59: Physics simulation II
- [ ] Week 60: Data application
- [ ] Week 61: Capstone: design
- [ ] Week 62: Capstone: build
- [ ] Week 63: Capstone: verify and report
- [ ] Week 64: Final assessment

<!-- Link definitions -->
