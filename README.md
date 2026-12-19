# cpp-fundamentals-practice

![Primary Language: C++](https://img.shields.io/badge/Language-C%2B%2B-0F172A?style=for-the-badge&logo=cplusplus&logoColor=38BDF8&labelColor=1E293B)
![Focus: Control Flow and Console I/O](https://img.shields.io/badge/Focus-Control%20Flow%20%26%20Console%20I%2FO-0F172A?style=for-the-badge&labelColor=1E293B&color=38BDF8)
![Project Status: Beginner Practice](https://img.shields.io/badge/Status-Beginner%20Practice-0F172A?style=for-the-badge&labelColor=1E293B&color=94A3B8)
![License: MIT](https://img.shields.io/badge/License-MIT-0F172A?style=for-the-badge&labelColor=1E293B&color=38BDF8)

## Project Overview

This is a beginner **C++** practice repository created while learning core programming fundamentals as a Software Engineering student at **Universiti Teknologi Malaysia (UTM)**.

It contains [`abdurahman_sulthan.cpp`](./abdurahman_sulthan.cpp), an introductory console program exploring user input/output, basic CGPA conditional branching, and commented control-flow syntax notes.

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
├── abdurahman_sulthan.cpp   # Original beginner C++ source file (preserved for self-improvement)
├── .gitignore               # Ignores compiled binaries, build artifacts, and temporary files
├── LICENSE                  # MIT License
└── README.md                # Project documentation
```

## Compiling and Running

### Prerequisites
- A C++ compiler such as `g++` (GCC) or `clang++` (on Fedora Linux: `sudo dnf install gcc-c++`)

### Build & Execute
```bash
# Clone the repository
git clone https://github.com/abdurahman-sulthan/cpp-fundamentals-practice.git
cd cpp-fundamentals-practice

# Compile with warnings enabled
g++ -Wall -Wextra abdurahman_sulthan.cpp -o cgpa_checker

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
- Practice version control hygiene (`.gitignore`, open-source licensing, clear commits, and documentation) with Git and GitHub.

## Known Limitations & Planned Improvements

This repository reflects beginner coursework practice rather than a finished software product. The original [`abdurahman_sulthan.cpp`](./abdurahman_sulthan.cpp) file is intentionally preserved unmodified as a learning baseline and currently has the following limitations to address in future updates:

- **CGPA Range Validation:** Does not currently enforce valid CGPA bounds (e.g., `0.00` to `4.00`).
- **Incomplete Conditional Logic:** Evaluates `cgpa > 3` and `cgpa == 2`, leaving other valid numeric values (such as `2.5` or `3.0`) to fall into the generic `else` branch.
- **Unused Variable:** Declares `int m = 0;` without using it.
- **Input Validation:** Does not yet handle non-numeric input errors on `std::cin`.

## License

This repository is licensed under the [MIT License](./LICENSE).

---

*Maintained by [Abdurahman Sulthan](https://github.com/abdurahman-sulthan) (`A. Al-Sharabi`) — Software Engineering Student at UTM.*
