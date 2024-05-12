# EVM System

## Registers

EVM has several different registers with different uses.

* PC: the program counter
* DSP: the data stack pointer
* RSP: the return stack pointer
* r0-r4: general purpose registers
* r5: index register (warning, if you do not reset this, it may affect some instructions)
* lo, hi: memory pointers. The address pointed to is in the form HI-LO
* flags: contains the equals flag, the greater than flag, and the running flag

## Memory

There are three memory portions.

* Code: Loaded by the user and also contains data used by the program.
* Data: Internal memory used for holding data and keeping the stack.
* Return: Memory reserved for holding return values from subroutines.

Note that these are currently not mapped together, therefore you cannot address code memory using an instruction for addressing data memory, for example.

## Instructions

There are currently 31 instructions, however there may be more or less in the future. A list of the instructions along with their opcodes are in `src/instr.h`, while you can see brief descriptions of each in `src/instr.c`.

Instructions typically have a maximum of two 8-bit arguments, therefore making an instruction a minimum of 1 byte and a maximum of three. An instruction will take a program cycle for each byte.

Some instructions which involve indexing memory will use r5 as an offset, therefore it is most likely desirable to keep this register set to 0 so that you can avoid any confusion with addressing.

## Subroutines

Any time a subroutine is called, the next address is pushed to the stack and the pc is set right away to the value of HI-LO, as a normal jump function. When `ret` is used, this pushed value is simply loaded to the hi and lo registers, therefore you must manually `jmp` to the return address.

## Input and output

Currently there is a PUTC register located at address 0 of data memory where any value placed is printed to the screen via `printf("%c")`. Therefore, any raw value placed here will be outputted.

The same is currently planned for GETC, at the address after. However, the addresses for these two registers is due to change since it is right at the beginning of the data stack.