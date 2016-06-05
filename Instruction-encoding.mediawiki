Each instruction consists of an 8-bit opcode in the upper word, and three fields D (upper middle word), A (lower middle word), and B (lower word). Sometimes fields are combined. The following describes the opcodes and fields for each instruction. The list is ordered by opcode.

Operations needed (Italic ones aren't strictly necessary, can be added later)
* Memory
** Load Memory
*** Immediate pointer
*** Register+Immediate
*** Register+Register
*** ''Pop''
** Store Memory
*** Immediate pointer
*** Register+Immediate
*** Register+Register
*** ''Push''
* Move register-register
** Jump (nothing special)
** ''Branch''
* ALU
** Arithmetic
*** Add
*** Subtract
*** Compare (subtract and set flags)
*** ''Multiply''
*** ''Divide''
** Logic
*** AND
*** OR
*** XOR
*** NOT
** Shift
* Skip next instruction (conditional on flags)

== 0x00