# Process Management

## 1. Introduction

This project is part of the Operating Systems course (CSE233) at Alamein International University.

It demonstrates basic Linux process management using C and system calls. It also explains how the linker and loader work when compiling and running programs.

The project covers process creation, background processes, stopping and resuming processes, linking multiple C files, and checking shared libraries.

## 2. Project Structure

The repository is organized as follows:

```text
cse233-assignment2/
├── screenshots/          # Screenshots of compiling and running the programs
├── Answers.txt           # Answers and explanations for the lab exercises
├── LICENSE               # MIT License
├── Makefile              # Commands to compile and clean the programs
├── README.md             # Project documentation
├── commands.ipynb        # Google Colab notebook containing Linux commands
├── file1.c               # Contains the hello() function
├── file2.c               # Calls hello() from file1.c
├── process_creation.c    # Demonstrates process creation using fork()
└── simple_program.c      # Simple C program used to inspect shared libraries
```

Each file is included to demonstrate a specific concept from Lab 5.

## 3. Project Demo

The project includes the following exercises:

- **Exercise 1:** Creating processes using `fork()`.
- **Exercise 2:** Starting processes in the background using `&`.
- **Exercise 3:** Finding and stopping processes using `ps` and `kill`.
- **Exercise 4:** Pausing and resuming processes using `-STOP` and `-CONT`.
- **Exercise 5:** Linking multiple C files using GCC.
- **Exercise 6:** Inspecting shared libraries using `ldd`.

Screenshots of compiling and running the programs are included in the project.

## 4. Installation for Users

To use this project, you need a Linux environment with GCC installed.

Install GCC using:

```bash
sudo apt update
sudo apt install gcc
```

Clone the repository:

```bash
git clone https://github.com/basmalasamir/os_assignment2/
```
Navigate to the project directory:
```bash
cd os_assignment2
```
## 5. Execution Environment

This project was implemented and tested using **Google Colab**, a free, cloud-based platform provided by Google.

Google Colab provides a Linux-based environment that allows users to:
- Run Linux terminal commands without installing Linux locally.
- Write, compile, and execute C programs using GCC.
  
All the commands and C programs in this lab were tested using the Google Colab environment.

## 6. Installation for Contributors

To compile and run the examples, use the provided Makefile.

Build all programs:

```bash
make
```

Run each program using its executable name.

For example:

```bash
./process_creation
./output_program
./simple_program
```
To compile and run all programs:

```bash
make run
```
To remove generated executable files:

```bash
make clean
```

You can also modify the source files and rebuild the programs using the Makefile.

## 7. Known Issues

- The project is designed for Linux-based systems.
- The `fork()` system call is not available natively on Windows.
- Background process IDs may differ between executions.
- The output order of parent and child processes is not guaranteed.

## 8. License

This project is licensed under the MIT License. See the `LICENSE` file for more details.
