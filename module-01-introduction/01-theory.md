# Module 1 - Theory Notes

## What is a Program?

A program is a sequence of instructions executed by a computer in order to solve a problem.

Computers can only perform simple operations such as:

* Addition
* Subtraction
* Multiplication
* Division

Complex tasks are solved by combining many simple operations.

---

# Natural Languages vs Programming Languages

## Natural Language

Languages used by humans.

Examples:

* English
* Spanish
* French

Characteristics:

* Evolve naturally
* Can be ambiguous

---

## Machine Language

The language directly understood by a computer.

Characteristics:

* Very simple
* Hardware dependent
* Difficult for humans to read

---

## High-Level Programming Language

A language designed to be readable and writable by humans.

Examples:

* Python
* Java
* JavaScript
* C#

Python is a high-level programming language.

---

# Components of a Language

## Alphabet

Symbols allowed by the language.

Examples:

* Letters
* Numbers
* Special characters

---

## Lexis

The vocabulary of a language.

Python examples:

* print
* if
* for
* while

---

## Syntax

Rules that define how instructions must be written.

Correct:

```python
print("Hello")
```

Incorrect:

```python
print("Hello"
```

---

## Semantics

Defines whether an instruction makes sense.

A program may have correct syntax and still produce incorrect results.

---

# Source Code

A program written in a high-level language.

Example:

```python
print("Hello World")
```

---

# Source File

A file containing source code.

Examples:

* main.py
* app.py
* calculator.py

---

# Compilation vs Interpretation

## Compilation

Process:

Source Code → Compiler → Machine Code

Advantages:

* Faster execution
* User does not need compiler
* Source code is hidden

Disadvantages:

* Compilation takes time
* Different executables may be required for different systems

---

## Interpretation

Process:

Source Code → Interpreter → Execution

Advantages:

* Immediate execution
* Portable

Disadvantages:

* Slower execution
* Interpreter required

Python is an interpreted language.

---

# What Does the Interpreter Do?

Execution cycle:

1. Read
2. Check
3. Execute

If an error is found:

Read → Check → Error → Stop

---

# Python Overview

Python is:

* Interpreted
* High-level
* Object-oriented
* Dynamically typed
* General-purpose

Creator:

Guido van Rossum

Python was named after:

Monty Python's Flying Circus

---

# Python 2 vs Python 3

Python 2:

* Legacy version
* Still exists in old systems

Python 3:

* Current version
* Recommended for all new projects

Important:

Python 2 and Python 3 are not compatible.

---

# Python Implementations

## CPython

Official implementation.

Written in C.

Maintained by the Python Software Foundation (PSF).

---

## Jython

Python implemented in Java.

Useful for Java environments.

---

## PyPy

Alternative Python implementation focused on performance and experimentation.

---

# Installing Python

Official website:

https://www.python.org/downloads/

Recommended version:

Python 3

Windows users should enable:

Add Python to PATH

---

# IDLE

Integrated Development and Learning Environment.

Includes:

* Editor
* Console
* Basic debugging tools

---

# First Program

```python
print("Hisssssss...")
```

Output:

```text
Hisssssss...
```

---

# Errors

## Syntax Error

Example:

```python
print("Hello"
```

Cause:

Missing closing parenthesis.

---

## EOF Error

EOF = End Of File

Occurs when Python reaches the end of a file while still expecting more code.

---

## Name Error Example

```python
prnt("Hello")
```

Cause:

Python cannot recognize the name.
