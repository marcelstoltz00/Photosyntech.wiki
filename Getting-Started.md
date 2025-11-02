# 🚀 Getting Started 🚀

## Prerequisites

- **C++ Compiler**: Supporting C++11 or later (g++/clang)
- **Make**: Build system
- **CMake**: Version 3.10+ (for TUI components)
- **Git**: For cloning dependencies
- **Optional Tools**:
  - `doxygen` - For generating documentation
  - `gcovr` - For code coverage reports
  - `valgrind` (Linux) or `leaks` (macOS) - For memory leak detection

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/marcelstoltz00/Photosyntech.git
cd Photosyntech
```

### 2. Build and Run Tests
```bash
make test-run
```

This will automatically:
- Download the doctest framework
- Build the project using all available CPU cores
- Run all unit tests (117 tests with 748 assertions)