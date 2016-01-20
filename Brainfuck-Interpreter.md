**Brainfuck Interpreter** is a Java program that directly executes Brainfuck source code; parse the source code and perform its behavior directly.

Some feaut

**Dynamic Memory Allocation**

It allocates memory dynamically when the cell value increased or decreased.

_For example:_

The Interpreter doesn't allocate memory, when you run this code below.

`>>>`

However, when you run this code below, it expands the memory size to 4 bytes.

`>>>+`


Each memory cell 8-bit unsigned char, and initially set to 0 (zero).

Each
**Features:**
* Unsigned char (8-bit) cells
* Each cell initially set to zero
* Wrapping cells
* Allocate memory dynamically
* Support 8 Brainfuck and debug commands

**Usage:**