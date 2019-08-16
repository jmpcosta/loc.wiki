# What is the project?
The Lines of Code project is an open source project written in C++ to provide insights into code written in the project supported programming languages (currently, C, C++, Java, Bash, Bourne Shell, C Shell).

# What is it for?
The platform independent code will provide, in a first step, statistics for the number of lines of code per file, per programming language and the total number of lines of code of a project or file.

# Current status
The project concept is completed and is now in the implementation phase.

# Supported platforms
All platforms with a C++17 compiler.

# What it provides?
The project deliverable is an executable binary which when executed with a directory or a file parameter, provides statistics about the discovered code.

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

# API documentation
The API documentation is still under development and will be placed under the project **docs** folder.

# Supported baselines
The project requires C++17 compatible compiler.

# Tested build tools

* In Linux:
1. GCC/Clang supporting C++17 are required (advise is to use the latest available > 8.x)
2. GNU Make version 4.2.1 or above (older versions may be supported but were not tested)

# License
The project license is the MIT license which means that the project can be used as you wish.
However, your contribution is welcome in order to develop it so that others (and yourself) reap the benefits.



