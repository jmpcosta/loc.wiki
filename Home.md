# What is the project?
The Lines of Code project is an open source project written in C++ to provide insights into code written in the project supported programming languages (see bellow for the list of supported languages).
The application can generate reports in several formats either to standard output or to a file.

# What is it for?
The platform independent code will provide, in a first step, statistics for the number of lines of code per file, per programming language and the total number of lines of code of a project or file.

# Supported programming languages
Currently, the following languages are supported:
- ADA
- Algol
- Assembler
- AWK

- BASIC
- Bash
- Batch (DOS)
- Beta
- Bourne
- C / C++ / C# 
- C Shell
- Closure
- Crystal
- D
- Dart
- Eiffel
- Elena
- F#
- Fortran
- Forth
- GO
- Haskell
- Haxe
- HTML
- IDL (OMG)
- Jade
- Java
- JavaScript
- Julia
- Kotlin
- Lisp
- Logo
- Lua
- Make (file)
- ML
- Modula
- Nim
- Objective-C
- OCAML
- ODIN
- Pascal
- Perl
- PHP
- Powershell
- Prolog
- Python
- Ruby
- Rust
- Scala
- Scheme
- SGML
- Simula
- Smalltalk
- SWIFT
- Tcl
- Vala
- XML
- YAML
- Zig

# Report generation
The application can generate reports in the following formats:
- Text
- CSV
- XML

# Current status
The project concept is completed and is now in the implementation phase.

# Supported platforms
All platforms with a C++17 compiler.

# What it provides?
The project deliverable is an executable binary which, when executed with a directory or a file parameter, provides statistics about the discovered code. Executing the application without command line parameters will provide the available options.

# How to build it in Linux?

After cloning the GIT repository to a local directory (let's use `$HOME/repository/loc` for the example bellow):
1. Add LOC_DIR variable to your environment
* Linux

  `LOC_DIR=$HOME/repository/loc; export LOC_DIR`

2. Go to the Release directory
* Linux

  `cd $LOC_DIR/Release`

3. Execute make command

The resulting executable (`loc`) is placed in the Release directory. 

# Documentation
The documentation is still under development and can be found at https://jmpcosta.github.io/loc/index.html.

# Supported baselines
The project requires a C++17 compatible compiler.

# Tested build tools

* In Linux:
1. GCC/Clang supporting C++17 are required (advise is to use the latest available > 8.x)
2. GNU Make version 4.2.1 or above (older versions may be supported but were not tested)

# License
The project license is the MIT license which means that the project can be used as you wish.
However, your contribution is welcome in order to develop it so that others (and yourself) reap the benefits.



