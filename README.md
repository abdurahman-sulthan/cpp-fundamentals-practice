# cpp-fundamentals-practice

![Language](https://img.shields.io/badge/Language-C%2B%2B-0F172A?style=for-the-badge&logo=cplusplus&logoColor=38BDF8&labelColor=1E293B)
![Focus](https://img.shields.io/badge/Focus-Control%20Flow%20%26%20Console%20I%2FO-0F172A?style=for-the-badge&labelColor=1E293B&color=38BDF8)
![Status](https://img.shields.io/badge/Status-Beginner%20Practice-0F172A?style=for-the-badge&labelColor=1E293B&color=94A3B8)

## Project Overview

This is a beginner **C++** practice repository created while learning core programming fundamentals as a Software Engineering student at **Universiti Teknologi Malaysia (UTM)**.

It contains `mohammed.cpp`, an introductory console program exploring user input/output, basic CGPA conditional branching, and commented control-flow syntax notes.

## Features

- **Console Input & Output:** Prompts the user for a numeric CGPA (`double`) using `std::cin` and prints basic feedback via `std::cout`.
- **Conditional Branching:** Demonstrates elementary `if`, `else if`, and `else` decision logic.
- **Control-Flow Study Notes:** Includes commented syntax templates for `switch`, `for`, `while`, and `do-while` constructs.

## Technologies Used

- **Language:** C++ (`<iostream>`)
- **Compiler:** GCC (`g++`) or Clang (`clang++`)
- **Version Control:** Git & GitHub

## Project Structure

```text
cpp-fundamentals-practice/
├── mohammed.cpp   # Original beginner C++ source file (preserved for iterative self-improvement)
└── README.md      # Project documentation
```

## Compiling and Running

### Prerequisites
- A C++ compiler such as `g++` (GCC) or `clang++`

### Build & Execute
```bash
# Clone the repository
git clone https://github.com/abdurahman-sulthan/cpp-fundamentals-practice.git
cd cpp-fundamentals-practice

# Compile
g++ mohammed.cpp -o cgpa_checker

# Run (Linux / macOS)
./cgpa_checker

# Run (Windows)
cgpa_checker.exe
```

### Example Usage
```text
Enter your CGPA: 3.75
you are good
```

## Learning Objectives

- Practice basic C++ program structure (`#include <iostream>`, `int main()`, `return 0`).
- Work with fundamental data types (`int`, `double`) and console I/O.
- Practice conditional branching (`if`, `else if`, `else`) and review loop/switch syntax.
- Practice managing and documenting code with Git and GitHub.

## Known Limitations & Planned Improvements

This repository reflects early coursework practice rather than a finished application. The original `mohammed.cpp` file is intentionally preserved as a learning baseline and currently has the following known limitations to improve in future updates:

- **CGPA Range Validation:** Does not currently enforce valid CGPA bounds (e.g., `0.00` to `4.00`).
- **Incomplete Conditional Logic:** Evaluates `cgpa > 3` and `cgpa == 2`, leaving other valid numeric values (such as `2.5` or `3.0`) to fall into the generic `else` branch.
- **Unused Variable:** Declares `int m = 0;` without using it.
- **Input Validation:** Does not yet handle non-numeric input errors on `std::cin`.

---

*Maintained by [Abdurahman Sulthan](https://github.com/abdurahman-sulthan) (`A. Al-Sharabi`) — Software Engineering Student at UTM.*
