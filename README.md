# Sudoku SAT Solver
A Python application that reads a Sudoku puzzle from a photo and finds all of its solutions using a SAT solver.

## Features
- Extracts the 9x9 grid from an image (PNG/JPG) with the Gemini API
- Validates the extracted grid and shows clear error messages if recognition fails
- Encodes the puzzle as a SAT problem in CNF form
- Finds every solution with the Glucose3 solver (PySAT)
- Tkinter interface for choosing an image, Matplotlib visualization for each solution

## How It Works
1. **OCR:** The selected image is sent to Gemini, which returns a 9x9 matrix of digits (0 = empty cell). The output is validated.
2. **CNF encoding:** Each (row, column, digit) triple becomes a boolean variable (`81*i + 9*j + n`). The constraints are:
   - Every cell contains at least one and at most one digit
   - Every digit appears at least once in each row, column and 3x3 block
   - The digits read from the image are added as fixed (unit) clauses
3. **Solving:** Glucose3 finds a solution, then a blocking clause excludes it and the search continues until no solutions are left. This lists all solutions for puzzles that have more than one.
4. **Display:** Each solution is drawn in its own Matplotlib window.

## Technologies
Python, PySAT (Glucose3), Google Gemini API, Tkinter, Matplotlib, Pillow

## Limitations
- Results depend on how accurately Gemini reads the image. Clear, straight photos work best.
- Puzzles with many solutions (for example almost empty grids) open one window per solution, which can be crowded.

## About
Developed as a two-person team project for a university course.
Teammate: Sena Nur Mutlu
