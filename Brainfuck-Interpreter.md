# What is Brainfuck Interpreter?
**Brainfuck Interpreter** is a Java program that directly executes [Brainfuck](./What-is-Brainfuck) source code; parse the source code and perform its behavior directly.

# Usage

`java -jar BrainJuck.jar interpreter [-debug] source_file`

**source_file** - Full path to Brainfuck source code file.

_For example:_

`java -jar BrainJuck.jar interpreter /examples/Copyright.bf`

**-debug** - Enables debug command # (hash / number sign), and also prints out executing stats at the end of the program.

_For example:_

`java -jar BrainJuck.jar interpreter -debug /examples/Copyright.bf`

# Some Features

### Cell Type

It uses 8-bit unsigned char memory cell, which are initially set to 0 (zero)

_For example:_

`+.`

It outputs ASCII 1 (one) to the console.

### Cell Wrapping

Interpreter wraps the cell value to back 0 (zero) when larger than 8-bit (2<sup>8</sup> − 1 = 255) and wraps back to 255 (two hundred fifty five) when the cell value is less than 0 (zero)
_For example:_

`--.`

It outputs ASCII 254 (two hundred fifty four) "■" (black square) to the console.

### Dynamic Memory Allocation

It allocates memory dynamically when the cell value is increased or decreased.

_For example:_

The Interpreter doesn't allocate memory, when you run this code below.

`>>>`

However, it expands the memory size to 4 bytes, when you run this code below;

`>>>+`

Each memory cell 8-bit unsigned char, and initially set to 0 (zero).