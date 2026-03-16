# nesly-assembler

日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

javascript assembler for 6502 asm

> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

A JavaScript assembler for 6502 assembly code.

## nodeNES

This is a slimmed down version of [nodeNes](https://github.com/gutomaia/nodeNES) by [gutomaia](https://github.com/gutomaia/). Guto did all the fancy work. I wanted something that was easier to use in some of the nesly projects I have going though.
This is a slimmed down version of [nodeNES](https://github.com/gutomaia/nodeNES) by [gutomaia](https://github.com/gutomaia/). Guto did all the fancy work. This version is easier to use in some of the nesly projects.

## Features

- 6502 assembler in JavaScript
- Supports various addressing modes
- Includes directives for NES cartridge headers

## Requirements

- Node.js

## Usage

Install the package:

```
npm install nesly-assembler
```

Use the assembler in your code:

```javascript
import Compiler from 'nesly-assembler';

const compiler = new Compiler();
const code = compiler.openFile('example.s');
const bin = compiler.nesCompiler(code);
compiler.writeFile('example.nes', bin);
```

Or use the command-line tool:

```
npx nesly-assembler example/example.s example/example.nes
```

## License
This project is licensed under the [MIT License](LICENSE).
