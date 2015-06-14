# VASM & VLINK

## VASM
VASM is a portable and retargetable assembler to create linkable objects in various formats or absolute code. Multiple CPU-, syntax and output-modules can be selected.

Many common directives/pseudo-opcodes are supported (depending on the syntax module) as well as CPU-specific extensions.

The assembler supports optimizations (e.g. choosing the shortest possible branch instruction or addressing mode) and relaxations (e.g. converting a branch to an absolute jump when necessary).

Most syntax modules support macros, include directives, repetitions, conditional assembly and local symbols.

These syntax flavours are supported:

* Standard MIT (GNU-as style) syntax
* Motorola/Freescale 68k syntax
* Old 8-bit style syntax. (WaveAsm compatible, with a few exceptions)

Trillek assembly code matches Old 8-bit style syntax.

Supported output file formats:

* Raw, binary output.
* VOBJ proprietary versatile object format. Use it with VLINK linker.

## VLINK

VLINK is a portable linker which can be configured to support multiple input and output
file formats at once. It even allows to link input files with a different format in a single run
and generate the output file format of your choice from it.

The linker supports linking with objects, object archives (static libraries) and shared objects
or libraries. It can generate an executable file with or without additional information for
dynamic linking, a shared object, or a new object suitable for another linker pass.
Empty sections and other unused data are deleted to achieve a size-optimized output.

# Usage

To, assemble the source text test.asm and create an binary raw file:
```
   vasm-tr3200 test.asm -dotdir -Fbin -o test.bin
```
To, assemble the source text test.asm and create an binary raw file and a list file :
```
   vasm-tr3200 test.asm -dotdir -Fbin -o test.bin -L test.lst
```
## Building an executable from several modules

When building an executable from several assembler sources, you need VLINK linker to link the object modules into the final executable. Assemble your sources:
```
   vasm-tr3200 -dotdir -Fvobj -o test1.o test1.asm
   vasm-tr3200 -dotdir -Fvobj -o test2.o test2.asm
```
Link the objects into the final executable test while stripping all symbol information from it:
```
   vlink test1.o test2.o -brawbin1 -o output.bin -M > test.map
```

# Directives

Built-in macros and instructions are not case sensitive. VASM old 8-bit style syntax supports this macros:
Data and symbol

```
.org <exp> - Sets the base address for the subsequent code.
<symbol> .equ <exp> - Sets symbol on the line to whatever value/expression is supplied.
.data <exp1>[,<exp2>,"<string1>"...] - Encode values into minimally sized memory words in the endianess of the CPU (Bytes).
.db <exp1>[,<exp2>,"<string1>"...] - Same as .data currently.
.dw <exp1>[,<exp2>,"<string1>"...] - Similar to .data , except encode each value as a 16 bit Word.
.dd <exp1>[,<exp2>,"<string1>"...] - Similar to .data, except encode each value as a 32 bit Doubleword.
.ascii "<string>" - Places a single string constant operands into successive bytes of memory in the current section. The string delimiters may be any printable ASCII character.
.asciiz "<string>" - Same that .ascii but places a null character (a 0 byte) at the end of the string.
.blk <exp>[,<fill>] - Insert <exp> zero or <fill> bytes into the current section.
.reserve <exp> - Same that .blk <exp>, 0
.fill <exp> - Same that .blk <exp>, 0
.blk <exp>[,<fill>]
.align <bitcount> - Insert as much zero bytes as required to reach an address where <bit_count> low order bits are zero. For example align 2 would make an alignment to the next 32-bit boundary.
.even - Aligns to an even address. Equivalent to align 1.
```
## Including other files
```
.include <file> - Include source text of <file> at this position. The include file will be searched first in the current directory, then in all paths defined by ‘-I’ or incdir in the order of occurence.
.incbin <file>[,<offset>[,<nbytes>]] - Inserts the binary contents of <file> into the object code at this position. When <offset> is specified, then the given number of bytes will be skipped at the beginning of the file. The optional <nbytes> argument specifies the maximum number of bytes to be read from that file. The file will be searched first in the current directory, then in all paths defined by ‘-I’ or incdir in the order of occurrence.
```
... TODO