# Assembly

A collection of small personal programming experiments from 2023 exploring
x64 assembly language and interoperability with C and C++.

## Background

I developed these examples out of personal interest in low-level programming, computer architecture,
memory management and the interaction between high-level programming languages and processor instructions.

The experiments use Microsoft's Macro Assembler (MASM) and the Windows x64 calling convention.

## Projects

| Project | Description |
|---|---|
| AssyTesting | Returning an integer from an assembly function to C++. |
| AsmArray | Initialising an array using assembly and comparing the implementation with C++. |
| AsmRead | Reading standard input through an assembly function called from C. |

## Development environment

- Microsoft Visual Studio 2022
- Desktop development with C++
- Microsoft Macro Assembler (MASM)
- Windows x64

## Known limitations

- Some functions do not correctly preserve non-volatile registers required by the Windows x64 calling convention.
- The array initialisation function does not safely handle zero-length arrays.
- The call to `fgetc` does not allocate the required stack shadow space.
- End-of-file and error handling are incomplete.
- No automated tests are included.

## References

- [Creel – Modern x64 Assembly](https://www.youtube.com/watch?v=rxsBghsrvpI)
- [Intel – Introduction to x64 Assembly](https://www.intel.com/content/dam/develop/external/us/en/documents/introduction-to-x64-assembly-181178.pdf)
- [University of Virginia – x86 Assembly Guide](https://www.cs.virginia.edu/~evans/cs216/guides/x86.html)
- [Wikibooks – x86 Assembly](https://en.wikibooks.org/wiki/X86_Assembly)
- [Microsoft – x64 calling convention](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention)
- [Microsoft – MASM for x64](https://learn.microsoft.com/en-us/cpp/assembler/masm/masm-for-x64-ml64-exe)

## Project status

This is a historical hobby project, preserved as an example of my earlier programming experiments and personal interests.

It is not actively maintained. The examples contain known technical errors and should not be treated as reference implementations.

Generated build artefacts and local development environment files were removed in December 2026 before archiving.
The original source code and its known limitations have been preserved.
