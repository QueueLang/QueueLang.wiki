# Getting Started with QueueLang

Welcome to QueueLang! This guide will help you get up and running with QueueLang so you can start coding quickly.

## Prerequisites

Before you begin, make sure you have the following installed:

- **C++ Compiler** (e.g., GCC, Clang, or MSVC) for building the language.
- **Python** (for running plugins).
- **QueueLang**: Download the latest release from the [QueueLang releases page](https://github.com/QueueLang/QueueLang/releases).

## Installation

### Step 1: Download QueueLang

Go to the [QueueLang releases page](https://github.com/QueueLang/QueueLang/releases) and download the appropriate version for your operating system.

- **Windows**: Download the `.exe` file.
- **Mac/Linux**: Download the binary or source code (and follow the instructions below to build it).

### Step 2: Install Required Dependencies

For **Mac/Linux** users, if you're building QueueLang from source, make sure you have the required dependencies installed:

#### Mac/Linux

- **C++ Compiler** (e.g., GCC, Clang)
- **Python** (if you want to run Python plugins)

To install the necessary tools, you can use:

# On Ubuntu/Debian:
` sudo apt-get install build-essential python3 `

# On MacOS:
` brew install gcc python3 `

### Step 3: Build QueueLang (Mac/Linux)

If you're building from source, follow these steps:

1. Clone the repository:
   ` git clone https://github.com/QueueLang/QueueLang.git `
   ` cd QueueLang `

2. Build QueueLang:
   ` make `

### Step 4: Running QueueLang

After installation, you can start using QueueLang by running the `queuelang` command in your terminal. Here's how to get started:

#### Running a QueueLang Script

To run a `.ql` script, use the following command:

` queuelang your-file.ql `

This will execute the script and show the output in the terminal.

#### Compiling a QueueLang Script

To compile a `.ql` script into a standalone executable:

` queuelang -compile your-file.ql -o your-file.exe `

For Mac/Linux, the compiled file will have no extension by default:

` queuelang -compile your-file.ql -o your-file `

You can run the compiled file with:

` ./your-file `

#### Working with Packages

You can also compile Python plugin files into a `.qlpkg` package. To do this, use:

` queuelang -compilepkg your-package.py -o your-package.qlpkg `

This `.qlpkg` file can be used during runtime evaluations to extend the functionality of your QueueLang script.

## Next Steps

- Check out the [Basic Syntax](https://github.com/QueueLang/QueueLang/wiki/Basic-Syntax) to learn more about how to write code in QueueLang.
- Explore [Functions and Lambdas](https://github.com/QueueLang/QueueLang/wiki/Functions-and-Lambdas) for advanced code structuring.
- Dive into [Plugins](https://github.com/QueueLang/QueueLang/wiki/Plugins) to extend QueueLang with Python functionality.

If you have any issues, please visit the [QueueLang Community](https://github.com/Quemunnity) for help or submit an issue on GitHub.

---

### Happy Coding with QueueLang! 🎉
