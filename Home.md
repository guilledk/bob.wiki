Welcome to the bob wiki!

###How does bob work?

Bob is simple:

1. it reads the "config.b" (or other build file if specified).
2. it detects all the source files in the specified source path.
3. if it detects there was a previous build it checks if the sources changed.
4. if one source didn't change it won't be recompiled.
5. creates the compiler and linker commands and executes them.

#Files
###Build config file
This file describes the build. Keywords and their corresponding variables are separated with '|'.
A comment line must start with '#'.

{keyword}|{value}

#####The required keywords are:

######SRC_PATH (at least one)

This keyword specifies were are the source files in the proyect, it can be used any number of times.

######MAIN_SRC

This keyword points to the source file containing the main() function.

######INC_PATH (at least one)

This keyword adds an include path, it can be used any number of times.

######OBJ_PATH

This keyword specifies the object files output path.

######EXE_PATH

This keyword specifies the compiled executable output path.

#####Optional keywords:

######VCVARSALL

This keyword points to the "vcvarsall.bat" file that comes with Microsoft's Visual C++ Compiler & Linker. Its not required but its recommended to have it set, without executing that file bob won't be able to compile or link anything!.

Since this [commit](https://github.com/Darthkpo/bob/commit/925842cf7e80ca4d9f05165dcf1f0c111f58dc6f) if vcvarsall is not set, bob will try to find it using an environment variable that comes with Visual Studio, if it fails, it will print an error message but continue the execution.

######AD_PARAM

This keyword specifies aditional options to be pased to the compiler.

######LIB_PATH

This keyword adds a library path, were .lib files are located it, can be used any number of times.

######LIB

This keyword adds a library , a .lib file, it can be used any number of times.

######SUB_SYS

This keyword specifies the subsytem the aplication is targeted to. For more info and a list of available subsystems see this [link](https://msdn.microsoft.com/en-us/library/fcc1zstk.aspx).

######TARGET_ARCH

This keyword specifies the target architecture for the compiler, the valid architectures are:

* x86 (default)
* x64
* arm
* x86_arm
* x64_arm
* x86_amd64
* amd64_x86

###Change file

This file shouldn't be modified by anyone other than bob. It's stores previous build source file names and hashes to compare and change for changes.

{source name}|{hash}

#Arguments

######-ch path\to\change_file.cf
Use specified change file.

######-c path\to\build_file.b
Use specified build config file.

######-f
Ignore change file and build all sources.

######-d debug_mode
Sets the debug mode, this controls how many debug messages will be printed.

* all:    prints a lot of messages.

* medium: default option, only prints warnings and fatal errors.

* none:   only fatal errors.
