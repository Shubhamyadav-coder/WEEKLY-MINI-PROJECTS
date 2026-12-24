# Weekly Mini Projects

A collection of small Python projects built to practice programming concepts by turning them into working applications.

## Current project: Tkinter Calculator

The repository currently contains a desktop calculator implemented in `calculator.py` using Python's built-in `tkinter` GUI toolkit.

### Current functionality

- Basic addition, subtraction, multiplication, and division
- Clear-all (`AC`)
- Sign toggle (`+/-`)
- Percentage conversion (`%`)
- Decimal input
- Button-based graphical interface

This is a beginner learning project, not a scientific calculator or a full expression parser.

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/Shubhamyadav-coder/WEEKLY-MINI-PROJECTS.git
cd WEEKLY-MINI-PROJECTS
```

### 2. Run the calculator

```bash
python calculator.py
```

`tkinter` is included with most standard Python installations. On some Linux distributions, it may need to be installed separately through the operating system's package manager.

## Project structure

```text
WEEKLY-MINI-PROJECTS/
└── calculator.py
```

## Current scope and possible improvements

The current implementation is intentionally small. Useful next improvements include:

- Handle division by zero gracefully.
- Support chained calculations and operator precedence.
- Add keyboard input.
- Improve input-state handling for the `00` button and repeated decimal input.
- Add tests for arithmetic and input behavior.
- Add each future mini-project in its own clearly named file or folder, with a short section in this README.

## Purpose

The goal of this repository is steady, practical Python practice. Projects should stay small enough to finish, but complete enough to run, explain, and improve.
