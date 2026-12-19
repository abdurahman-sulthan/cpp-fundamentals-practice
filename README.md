# My First Repo — C++ Fundamentals

![Language](https://img.shields.io/badge/Language-C%2B%2B-0F172A?style=for-the-badge&logo=cplusplus&logoColor=38BDF8&labelColor=1E293B)
![Focus](https://img.shields.io/badge/Focus-Control%20Flow%20%26%20Console%20I%2FO-0F172A?style=for-the-badge&labelColor=1E293B&color=38BDF8)
![Stage](https://img.shields.io/badge/Stage-Beginner%20Practice-0F172A?style=for-the-badge&labelColor=1E293B&color=94A3B8)

---

## Project Overview

This is my introductory **C++** practice repository created while learning core programming fundamentals as a Software Engineering student at **Universiti Teknologi Malaysia (UTM)**.

The repository contains `mohammed.cpp`, a beginner console program that takes a user's CGPA as input, evaluates it with conditional statements, and includes commented reference notes on standard C++ control-flow constructs.

## Features

- **Interactive Console Input & Output:** Prompts the user for a numeric CGPA value (`double`) using `std::cin` and prints feedback via `std::cout`.
- **Conditional Branching:** Demonstrates `if`, `else if`, and `else` decision logic based on the entered value.
- **Control-Flow Reference Notes:** Preserves commented syntax templates for `switch` statements as well as `for`, `while`, and `do-while` loops for quick study reference.

## Technologies Used

- **Language:** C++ (Standard I/O Library `<iostream>`)
- **Compiler:** GCC (`g++`) or Clang (`clang++`)
- **Version Control:** Git & GitHub

## Project Structure

```text
My_First_Repo/
├── mohammed.cpp   # Original C++ CGPA branching program & control-flow study notes
└── README.md      # Project documentation
```

## Instructions for Compiling and Running the Code

### Prerequisites
- A C++ compiler such as `g++` (GCC) or `clang++`

### Compile & Run
```bash
# 1. Clone the repository
git clone https://github.com/abdurahman-sulthan/My_First_Repo.git
cd My_First_Repo

# 2. Compile the source file
g++ mohammed.cpp -o cgpa_checker

# 3. Run the executable (Linux / macOS)
./cgpa_checker

# 3. Run the executable (Windows)
cgpa_checker.exe
```

### Example Output
```text
Enter your CGPA: 3.75
you are good
```

## Learning Objectives

- Practice basic C++ program structure (`#include <iostream>`, `int main()`, `return 0`).
- Understand fundamental variables and data types (`int`, `double`).
- Apply conditional logic (`if`, `else if`, `else`) to handle user input.
- Familiarize with C++ looping and branching syntax (`switch`, `for`, `while`, `do-while`).
- Practice managing and documenting a source-code repository with Git and GitHub.

---

*Maintained by [Abdurahman Sulthan](https://github.com/abdurahman-sulthan) (`A. Al-Sharabi`) — Software Engineering Student at UTM.*
