# nesly-assembler

> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

[
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
](https://opensource.org/licenses/MIT)

A 6502 assembler written in JavaScript for creating Nintendo Entertainment System (NES) ROMs. It runs on the Deno runtime and provides a simple command-line interface to compile assembly source into a runnable `.nes` file.

This project is a streamlined version of [nodeNES](https://github.com/gutomaia/nodeNES) by [gutomaia](https://github.com/gutomaia/).

## Features

-   **6502 Assembly:** Compiles standard 6502 assembly language, including all official opcodes and addressing modes.
-   **iNES ROM Format:** Generates `.nes` files with a proper iNES header, ready to be loaded by an emulator.
-   **Assembler Directives:** Supports essential directives for defining ROM layout (`.inesprg`, `.ineschr`), memory organization (`.bank`, `.org`), and data inclusion (`.db`, `.incbin`).
-   **Command-Line Interface:** Provides a simple CLI for assembling source files.
-   **Deno Powered:** Written in modern JavaScript (ES Modules) and runs on the Deno runtime.

## Requirements

-   [Deno](https://deno.land/) (v1.x or later)

## Getting Started

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/emkay/nesly-assembler.git
    cd nesly-assembler
    ```

2.  **Assemble an example ROM:**
    The repository includes example projects. You can compile `kawakudari.asm` using the following command:

    ```bash
    deno run --allow-read --allow-write cli.js example/kawakudari.asm kawakudari.nes
    ```
    This will create `kawakudari.nes` in the root directory, which can be run in any standard NES emulator.

## CLI Usage

The assembler is run from the command line, specifying an input source file and an optional output file path.

### Syntax
```bash
deno run --allow-read --allow-write cli.js <inputFile> [outputFile]
```

### Arguments
-   `inputFile`: The path to the 6502 assembly source file (e.g., `example/movingsprite.asm`).
-   `outputFile` (Optional): The name for the output `.nes` file. Defaults to `out.nes`.

### Options
-   `-i, --input-file [value]`: Alternative way to specify the input file.
-   `-o, --output-file`: Alternative way to specify the output file.

## Supported Directives

The assembler supports several directives for controlling the ROM layout and defining data.

| Directive | Description |
| :--- | :--- |
| `.inesprg <n>` | Sets the number of 16KB PRG-ROM banks. |
| `.ineschr <n>` | Sets the number of 8KB CHR-ROM banks. |
| `.inesmap <n>` | Sets the iNES mapper number. |
| `.inesmir <n>` | Sets the mirroring type (0=horizontal, 1=vertical). |
| `.bank <n>` | Switches to the specified memory bank for code/data output. |
| `.org <addr>` | Sets the program counter to a specific address (e.g., `$C000`). |
| `.db <byte1>, ...` | Defines a sequence of bytes. `.byte` is an alias. |
| `.dw <word1>, ...` | Defines a sequence of 16-bit words (little-endian). `.word` is an alias. |
| `.incbin "<file>"` | Includes a raw binary file directly into the ROM (e.