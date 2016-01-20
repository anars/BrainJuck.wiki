# What is it?
**Brainfuck Interpreter** is a Java program that directly executes Brainfuck source code; parse the source code and perform its behavior directly.

# Features

### Cell Type

It uses 8-bit unsigned char memory cell, which are initially set to 0 (zero)

_For example:_

`+.`

It outputs ASCII 1 (one) to console.

### Cell Wrapping

### Dynamic Memory Allocation

It allocates memory dynamically when the cell value is increased or decreased.

_For example:_

The Interpreter doesn't allocate memory, when you run this code below.

`>>>`

However, it expands the memory size to 4 bytes, when you run this code below;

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