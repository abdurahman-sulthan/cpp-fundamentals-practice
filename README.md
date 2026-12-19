# My First Repo — C++ Fundamentals

![Language](https://img.shields.io/badge/Language-C%2B%2B-0D1117?style=for-the-badge&logo=cplusplus&logoColor=D4AF37&labelColor=161B22)
![Focus](https://img.shields.io/badge/Focus-Control%20Flow%20%26%20I%2FO-0D1117?style=for-the-badge&labelColor=161B22&color=D4AF37)

My introductory C++ practice repository from Computer Science studies at **Universiti Teknologi Malaysia (UTM)**. It explores core C++ console input/output, data types, conditional branching, and control-flow syntax.

---

## Project Structure

```text
My_First_Repo/
├── mohammed.cpp   # Interactive CGPA conditional evaluator & control-flow reference notes
└── README.md      # Project documentation
```

## What's Inside (`mohammed.cpp`)

- **Console I/O:** Reads a user's CGPA (`double`) from standard input (`std::cin`) and prints feedback (`std::cout`).
- **Conditional Branching:** Demonstrates `if`, `else if`, and `else` decision logic.
- **Control-Flow Reference Notes:** Includes commented templates for `switch` statements and `for`, `while`, and `do-while` loops for quick syntax review.

## How to Compile & Run

### Prerequisites
- A C++ compiler such as `g++` (GCC) or `clang++`

### Build & Execute
```bash
# Clone the repository
git clone https://github.com/abdurahman-sulthan/My_First_Repo.git
cd My_First_Repo

# Compile the program
g++ mohammed.cpp -o cgpa_checker

# Run (Linux / macOS)
./cgpa_checker

# Run (Windows)
cgpa_checker.exe
```

## Example Usage

```text
Enter your CGPA: 3.75
you are good
```

---

*Built by [Abdurahman Sulthan](https://github.com/abdurahman-sulthan) — Computer Science Student at UTM.*
