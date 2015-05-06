# Overview:
QCC is a superfast C compiler inspired by TinyCC.

# Strategy
QCC uses multiple passes to perform the compilation. Generally, this could make the program slow. However, multiple strategies are used to maintain the speed. The most important strategy is that each pass will usually compress the number of bytes in the input stream by a large factor, which makes all successive passes run faster by that same factor (usually). A few other programming techniques also boost the speed, such as counting all possible loops down to 0 (instead of up to n), and coding switch statements to be as efficient as possible. These may seem like trivial things, but the cumulative speed improvement is noticeable.

Additionally, each instance of the program attempts to allocate 16Mb as a workspace, and then to perform almost all calculations inside that space. This size is small enough that it should not cause page thrashing on most systems, and yet is large enough that any conceivable sourcecode file should fit in it easily. This should also make it easy to run multiple instances of QCC simultaneously, to compile large projects quickly.

# Viewing the Code:
The file with the most important source code is source/qcc.c. It uses #includes to incorporate all the code from all the other files. So if you just want to read the code, that is a good place to start. The two functions at the end (compile() and do_c_compile()) drive the whole compilation process. This file also contains many generic functions that are called from many other files.

* config.h contains #define statements that control compile-time behavior of the code. Specifically, this file selects the target CPU and output file format (eg. ELF) used by the compiler. At the moment, it must be edited by hand -- but there are no working options besides the defaults, so there is no reason to modify it. When options are available, a configure script will be added.
* The qcc.h header file contains all the global declarations and defines.
* main.c contains the program entrypoint, and command line processing logic.
* libc_compat.c contains wrappers that attempt to plaster over differences between all the various operating system, compiler, and libc implementations. All the ugly compiler-specific/os-specific #ifdef statements are buried in this one file.
* cpp.c obviously contains the logic for the preprocessor pass. Beyond processing #directive statements, it also does a minimal amount of tokenization, of escaping special characters, and whitespace and comment suppression.
* token.c does two passes over the input. The first strips all newline characters out (while saving information about where they were), while the second converts every element of the sourcecode into single-byte tokens.
* proto.c sorts the sourcecode into three categories: Prototype information (such as structure definitions) that tell the compiler what to do -- but do not produce any output directly. Global variable declarations, which reserve space in the .bss, .data, or .rodata output sections, but do not output machine code. And functions, which **do** produce machine code.
* format/*.c files each contain code to output one file format. Only one output format can be selected (in config.h) when QCC is compiled. To output multiple formats, you must compile multiple versions of qcc.
* target/*.c files each emit machine language for a single target CPU. Only one CPU target can be selected (in config.h) when QCC is compiled. To support multiple CPUs, you must compile multiple versions of qcc.

# Compilation:
At this time, QCC produces no output. So the only point to compiling it is to singlestep through it and watch the logic run. As mentioned above, the qcc.c file uses includes to incorporate all the other code that it needs. So it is the only file that the compiler needs to access.

An example compilation might look something like:

`cd source

 xcc -I.. qcc.c`


# Discussions
To make quick comments about the code, opening an issue works well. For a more involved discussion, you may prefer to join the [mailing list](http://lists.landley.net/listinfo.cgi/qcc-landley.net).
