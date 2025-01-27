Welcome to the Mint specification! This is a rough, work-in-progress draft.

# Introduction

Mint is a stack-based virtual machine designed for small, highly portable programs. It operates on a working stack capable of holding integers, 64 kilobytes of RAM containing both program data and user-defined arrays, as well as a return stack with program data addresses. Compatible data types are signed 8-bit, 16-bit, and 32-bit integers; floats and unsigned integers are not yet supported.

Mint uses a custom bytecode with high-level features such as loops and control flow instructions, intended to simplify the process of writing a compiler.

# Memory

| Type          | Size                             |
| ------------- | -------------------------------- |
| Working stack | 256 B                            |
| Return stack  | 256 B                            |
| RAM           | 64 kB                            |
| Pagefile      | optional, implementation-defined |

The **working stack** allows pushing and popping 32-bit signed integers. The **return stack** contains unsigned 16-bit addresses pointing to program data.

The **RAM** contains a variable number of arrays, allocated on initialization. Arrays can contain signed or unsigned 8-bit, 16-bit, or 32-bit integers, although unsigned integers are not compatible with the working stack and are mainly used for holding addresses.

By default, the RAM contains a number of built-in interfaces as well as the program data itself, all represented by arrays. The remaning memory is available for use by user-defined arrays.

Mint bytecode makes use of **pointers**, unsigned 16-bit integers, to refer to and access array data. The implementation of pointers is not defined by the specification. In the C implementation of Mint, pointers are structures containing an address to the first array element, the length of the array (number of elements), and the number of bytes used by integer elements. A C array of pointers is allocated, and individual pointers can be referred to by their index in the array.

The **pagefile** is optional and can be omitted on exceptionally constrained systems. On host systems with sufficient memory, it's recommended to allocate at least 256 kB. There are no pointers to data in the pagefile and it is intended for storing large amounts of data such as files. Pagefile data can be written to and from the RAM using the PAGE interface.

# Registers

Mint has a handful of registers used for loops and stack management.

| Register | Use             | Bytes |
| -------- | --------------- | ----- |
| PC       | program counter | 2     |
| SP       | stack pointer   | 2     |
| RP       | return pointer  | 2     |
| LI[4]    | loop value      | 4x4   |
| LMax[4]  | loop end value  | 4x4   |
| LA[4]    | loop address    | 2x4   |
| LD       | loop depth      | 1     |

# Instructions

| Opcode   | Value | Use                                                                                                                                                                                                 | Example                     |
| -------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| END_FILE | 0x00  | Marks the end of an executable file. Halts the program.                                                                                                                                             |                             |
| HALT     | 0x01  | Halts the program.                                                                                                                                                                                  |                             |
| NOP      | 0x02  | No operation.                                                                                                                                                                                       |                             |
| END      | 0x11  | Ends an array definition. If the return stack is empty, halts the program. Otherwise, pops an address from the return stack and jumps to it.                                                        |                             |
| CALL     | 0x20  | Pushes the current PC value to the return stack. Pops a pointer and sets the PC to the array's first address.                                                                                       | `(p) -> ()`                 |
| IF       | 0x21  | Pops a stack value. If true, does nothing. If false, jumps to the corresponding ENDIF instruction or *past* the corresponding ELSE instruction if one exists.                                       | `(bool) -> ()`              |
| ELSE     | 0x22  | Jumps to the corresponding ENDIF instruction.                                                                                                                                                       |                             |
| ENDIF    | 0x23  | Does nothing on its own.                                                                                                                                                                            |                             |
| LOOP     | 0x24  | Begins an infinite loop. Increments LD, sets LA[LD] to the following address.                                                                                                                       |                             |
| FOR      | 0x25  | Begins a for loop. Increments LD, sets LA[LD] to the following address. Pops the loop end value, increments it by 1 and stores it in LMax[LD]. Pops the initial loop value and stores it in LI[LD]. | `(end_val, init_val) -> ()` |
| NEXT     | 0x26  | If LI[LD] equals LMax[LD], decrements LD. Else, and jumps to LA[LD].                                                                                                                                |                             |
| REPEAT   | 0x27  | Jumps to LA[LD].                                                                                                                                                                                    |                             |
| BREAK    | 0x28  | Breaks out of a loop, jumping past the corresponding NEXT or REPEAT instruction.                                                                                                                    |                             |
| ADDI     | 0x29  | Pops a value and adds it to LI[LD].                                                                                                                                                                 | `(i) -> ()`                 |
| PUSHI    | 0x2A  | Pops a loop depth value (0-3) and pushes the corresponding loop value.                                                                                                                              | `(ld) -> ()`                |
| LOAD     | 0x30  | Loads a value from RAM given a pointer and index.                                                                                                                                                   | `(p, idx) -> ()`            |
| STORE    | 0x31  | Stores a value in RAM given a pointer and index.                                                                                                                                                    | `(p, idx, val) -> ()`       |
| ADDR     | 0x32  | Pushes the address of the first item of an array.                                                                                                                                                   | `(p) -> (addr)`             |
| SIZE     | 0x33  | Pushes the length of an array.                                                                                                                                                                      | `(p) -> (len)`              |
| BYTES    | 0x34  | Pushes the type of an array in the form of bytes per value.                                                                                                                                         | `(p) -> (bytes)`            |
| POP      | 0x40  | Pops a value off the stack.                                                                                                                                                                         | `(a) -> ()`                 |
| DUP      | 0x41  | Duplicates a value.                                                                                                                                                                                 | `(a) -> (a, a)`             |
| SWAP     | 0x42  | Swaps the two topmost stack items.                                                                                                                                                                  | `(a, b) -> (b, a)`          |
| OVER     | 0x43  | Pushes the second item on the stack.                                                                                                                                                                | `(a, b) -> (a, b, a)`       |
| ROT      | 0x44  | Rotates the three topmost items on the stack.                                                                                                                                                       | `(a, b, c) -> (c, a, b)`    |
| ADD      | 0x60  | Adds two values.                                                                                                                                                                                    | `(a, b) -> (a+b)`           |
| SUB      | 0x61  | Subtracts two values.                                                                                                                                                                               | `(a, b) -> (b-a)`           |
| MUL      | 0x62  | Multiplies two values.                                                                                                                                                                              | `(a, b) -> (a*b)`           |
| DIV      | 0x63  | Performs integer division on two values.                                                                                                                                                            | `(a, b) -> (b/a)`           |
| MOD      | 0x64  | Calculates the modulus of two values.                                                                                                                                                               | `(a, b) -> (b%a)`           |
| EQU      | 0x65  | Equals operation. Pushes 1 if the two topmost items are equal, otherwise pushes 0.                                                                                                                  | `(a, b) -> (a==b)`          |
| GREATER  | 0x66  | Greater-than operation.                                                                                                                                                                             | `(a, b) -> (b>a)`           |
| LESS     | 0x67  | Less-than operation.                                                                                                                                                                                | `(a, b) -> (b<a)`           |
| GEQ      | 0x68  | Greater-or-equal operation.                                                                                                                                                                         | `(a, b) -> (b>=a)`          |
| LEQ      | 0x69  | Less-or-equal operation.                                                                                                                                                                            | `(a, b) -> (b<=a)`          |
| INVERT   | 0x6A  | Bitwise NOT.                                                                                                                                                                                        | `(a) -> (!a)`               |
| AND      | 0x6B  | Bitwise AND.                                                                                                                                                                                        | `(a, b) -> (a&b)`           |
| OR       | 0x6C  | Bitwise OR.                                                                                                                                                                                         | `(a, b) -> (a\|b)`          |
| XOR      | 0x6D  | Bitwise XOR.                                                                                                                                                                                        | `(a, b) -> (a^b)`           |
| SLEFT    | 0x6E  | Left shift operation.                                                                                                                                                                               | `(a, b) -> (b<<a)`          |
| SRIGHT   | 0x6F  | Right shift operation.                                                                                                                                                                              | `(a, b) -> (b>>a)`          |
| POW   | 0x70  | Exponentiation.                                                                                                                                                                              | `(a, b) -> (a**b)`          |
| ABS   | 0x71  | Absolute value.                                                                                                                                                                              | `(a) -> (abs(a))`          |

# Immediate mode registers

| Opcode | Value | Use                                                                                              | Format                                                                                                                                                            |
| ------ | ----- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DEF    | 0x10  | Defines an array. Everything between the definition header and END instruction is stored in RAM. | `DEF [type 1/2/4] [total size (2 bytes)] [initialized size (2 bytes)] [ID (2 bytes)] [number of pointers in array] ... [index of pointer in array (2 bytes)] ...` |
| PUSH8  | 0x12  | Pushes an 8-bit value.                                                                           | `PUSH8 [val]`                                                                                                                                                     |
| PUSH16 | 0x13  | Pushes a 16-bit value.                                                                           | `PUSH16 [val (2 bytes)]`                                                                                                                                          |
| PUSH32 | 0x14  | Pushes a 32-bit value.                                                                           | `PUSH32 [val (4 bytes)]`                                                                                                                                          |

# Interfaces

Interfaces are defined as series of reserved arrays that the Mint virtual machine reads from and writes to in order to handle various forms of input and output. The first array in each interface is known as the function handler.

Each time the program counter is incremented, all function handlers are evaluated. If a value is not zero, an interface operation is performed and the value is set back to zero. Function handler values can be thought of as system calls.

## Null

| Array | Pointer | Size | Type |
| ----- | ------- | ---- | ---- |
| NULL  | 0       | 1    | 8    |

## Page

| Array       | Pointer | Size | Type         |
| ----------- | ------- | ---- | ------------ |
| PAGE_FN     | 1       | 1    | 8            |
| PAGE_RWPTR  | 2       | 1    | 16 (pointer) |
| PAGE_RWSIZE | 3       | 2    | 32           |

| Function   | Value | Use                                                                                                                                                                            |
| ---------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| PAGE_READ  | 1     | Copies data from the pagefile to RAM. Reads PAGE_RWSIZE[1] bytes at pagefile index PAGE_RWSIZE[0] to the array referenced by pointer PAGE_RWPTR starting at the first address. |
| PAGE_WRITE | 2     | Copies data from RAM to the pagefile. Reads PAGE_RWSIZE[1] bytes from the array referenced by pointer PAGE_RWPTR to pagefile index PAGE_RWSIZE[0].                             |

## Terminal

| Array           | Pointer | Size | Type         |
| --------------- | ------- | ---- | ------------ |
| TERMINAL_FN     | 4       | 1    | 8            |
| TERMINAL_ARGS   | 5       | 1    | 16 (pointer) |
| TERMINAL_READC  | 6       | 1    | 8            |
| TERMINAL_WRITEC | 7       | 1    | 8            |

| Function         | Value | Use                                                                                              |
| ---------------- | ----- | ------------------------------------------------------------------------------------------------ |
| TERMINAL_READ    | 1     | Reads a character from standard input and stores it in TERMINAL_READC.                           |
| TERMINAL_WRITE   | 2     | Takes a character stores in TERMINAL_WRITEC and writes it to standard output.                    |
| TERMINAL_GETARG1 | 3     | Gets the first terminal argument and stores it in the array referenced by pointer TERMINAL_ARGS. |
| TERMINAL_GETARG2 | 4     | Gets the second terminal argument.                                                               |
| TERMINAL_GETARG3 | 5     | Gets the third terminal argument.                                                                |
| TERMINAL_GETARG4 | 6     | Gets the fourth terminal argument.                                                               |

## File system

| Array     | Pointer | Size | Type                    |
| --------- | ------- | ---- | ----------------------- |
| FS_FN     | 8       | 1    | 8                       |
| FS_PATH   | 9       | 1    | 16 (pointer)            |
| FS_SOURCE | 10      | 2    | 32 (possibly a pointer) |
| FS_DEST   | 11      | 1    | 32 (possibly a pointer) |

| Function   | Value | Use                                                                                                                                                                                                                                                                                                                                                                                 |
| ---------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FS_READ    | 1     | Opens a file at the path referenced by pointer FS_PATH. Reads FS_SOURCE[1] bytes starting at index FS_SOURCE[0] and stores the read bytes in the array referenced by pointer FS_DEST. If the array length is less than the desired read length, fill the array and set FS_SOURCE[1] to the index of the last read byte in the file.                                                 |
| FS_WRITE   | 2     | Opens a file at the path referenced by pointer FS_PATH. Writes FS_SOURCE[1] bytes from the array referenced by pointer FS_SOURCE[0] to the file.                                                                                                                                                                                                                                    |
| FS_APPEND  | 3     | Opens a file at the path referenced by pointer FS_PATH. Appends FS_SOURCE[1] bytes from the array referenced by pointer FS_SOURCE[0] to the file.                                                                                                                                                                                                                                   |
| FS_READP   | 4     | Opens a file at the path referenced by pointer FS_PATH. Reads FS_SOURCE[1] bytes starting at index FS_SOURCE[0] and stores the read bytes in the pagefile starting at index FS_DEST. If there is not enough space in the pagefile to read the desired number of bytes, fill the pagefile starting at the index and set FS_SOURCE[1] to the index of the last read byte in the file. |
| FS_WRITEP  | 5     | Opens a file at the path referenced by pointer FS_PATH. Writes FS_SOURCE[1] bytes from the pagefile starting at index FS_SOURCE[0] to the file.                                                                                                                                                                                                                                     |
| FS_APPENDP | 6     | Opens a file at the path referenced by pointer FS_PATH. Appends FS_SOURCE[1] bytes from the pagefile starting at index FS_SOURCE[0] to the file.                                                                                                                                                                                                                                    |
| FS_FILELEN | 7     | Opens a file at the path referenced by pointer FS_PATH. Counts the number of bytes in the file and stores it in FS_SOURCE[1].                                                                                                                                                                                                                                                       |
