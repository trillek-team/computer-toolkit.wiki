smlrc (SmallerC core) would generate a valid VASM assembly file for each C file, so you would only need to generate object files with vasm and link with vlink

Example :

```
 cpp hello.c > hello.cp
 smlrc-tr3200 hello.cp hello.asm
 vasm-tr3200 -dotdir -Fvobj -o hello.o hello.asm
 vlink hello.o -brawbin1 -o hello.bin -M > hello.map
```

Note that smlrc not calls to the assembler/linker or the C preprocesor. This would be fixed on the future when smlcc (SmallerC compiler driver) get the necessary code to work with vasm/vlink and TR3200.