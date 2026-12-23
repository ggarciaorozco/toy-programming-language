
# Toy Programming Language

Toy is a programming language and compiler-front-end project implemented in **C99**. Toy explores the first stages of language processing: lexical analysis, predictive syntax analysis, abstract syntax tree (AST) construction, and formal verification of LL(1) grammars.

> **Project scope:** Toy currently implements a lexer, a recursive-descent parser that builds an AST, and a separate EBNF/LL(1) grammar-analysis utility. It does not currently implement semantic analysis, static type checking, interpretation, or machine-code generation.

## Overview

Toy is designed as a teaching project for compiler construction. Its syntax is intentionally compact and is inspired by languages such as Lua and Ruby: blocks are delimited by keywords rather than braces, and statements do not require semicolons.

The repository contains two command-line programs:

| Executable | Purpose |
|---|---|
| `toy_c` | Tokenizes Toy source code, parses it, and optionally prints the resulting AST. |
| `toy_ll1` | Reads an EBNF-style grammar, expands EBNF constructs, calculates grammar sets, and reports LL(1) conflicts. |

## Key Features

### Language Front End

- Hand-written lexer implemented in C.
- Token recognition with source line and column tracking.
- Recursive-descent parser using one-token lookahead.
- Abstract Syntax Tree representation for expressions, statements, functions, and blocks.
- Operator precedence encoded in the grammar and parser.
- Right-associative exponentiation.
- Error reporting with source position information.
- Arena-based memory management for AST allocations.

### Grammar Analysis

- EBNF grammar input.
- Expansion of optional (`[ ... ]`) and repeated (`{ ... }`) constructs into auxiliary grammar rules.
- Nullable, FIRST, and FOLLOW set calculations.
- Detection of alternatives that share selection symbols and therefore conflict with LL(1) parsing.
- Included corrected and original grammar files to demonstrate conflict analysis.

### Build and Test Support

- C99 build with `gcc` and `make`.
- Strict compiler warnings: `-Wall -Wextra -pedantic`.
- Separate debug build.
- Automated C test suite covering lexer, parser, precedence, grammar analysis, and documentation examples.

## Toy Language at a Glance

### Example Program

```toy
-- Define a function
func sum(a,b)
    ret a+b
end

func main()
    local x := 5
    local y := 3.14

    x := sum(x, 1)

    if x > 0 then
        print x
    else
        println y
    end

    while x > 0 do
        x := x-1
    end

    for i := 1, 10, 2 do
        print i
    end

    ret 0
end main()
```

### Language Constructs

| Construct | Syntax / Notes |
|---|---|
| Program entry point | `func main() ... end main()` |
| Function declaration | `func name(param1,param2) ... end` |
| Local declaration | `local name := expression` |
| Assignment | `name := expression` |
| Function call | `name(arguments)` |
| Conditional | `if condition then ... else ... end` |
| While loop | `while condition do ... end` |
| For loop | `for name := start, end[, step] do ... end` |
| Output | `print expression`, `println expression` |
| Return | `ret` or `ret expression`; return is restricted to the end of a block by the current grammar |
| Comments | `--` through the end of the line |
| Strings | Single-quoted or double-quoted, single-line strings |
| Numbers | Integer and decimal literals |
| Booleans | `true`, `false` |

### Operators and Precedence

From lowest to highest precedence:

1. Logical OR: `or`
2. Logical AND: `and`
3. Equality: `==`, `~=`
4. Relational: `<`, `<=`, `>`, `>=`
5. Addition and subtraction: `+`, `-`
6. Multiplication and division: `*`, `/`
7. Modulo: `%`
8. Unary minus and logical NOT: `-`, `~`
9. Exponentiation: `^` (right-associative)

The current grammar intentionally places `%` at a higher precedence level than `*` and `/`. The words `number`, `string`, and `bool` are reserved tokens in the lexer but are not used for declarations in the current grammar.

## Architecture

The implementation is organized into small C modules.

```text
toy-programming-language/
├── Makefile
├── ARQUITECTURA_C.md
├── include/
│   ├── arena.h
│   ├── ast.h
│   ├── lexer.h
│   ├── ll1.h
│   ├── parser.h
│   ├── set.h
│   └── token.h
├── src/
│   ├── arena.c
│   ├── ast.c
│   ├── lexer.c
│   ├── ll1.c
│   ├── main.c
│   ├── main_ll1.c
│   ├── parser.c
│   ├── set.c
│   └── token.c
├── docs/
├── ejemplos/
├── gramatica/
└── tests/
    └── test_c.c
```

### Processing Pipeline

```text
Toy source file
      |
      v
   Lexer  -----------------> Token stream (--tokens)
      |
      v
 Recursive-descent parser
      |
      v
 Abstract Syntax Tree ----> AST output (--ast)
      |
      v
 Syntax accepted / rejected
```

The grammar-analysis utility is a separate pipeline:

```text
EBNF grammar file
      |
      v
 EBNF reader and expander
      |
      v
 Nullable / FIRST / FOLLOW calculations
      |
      v
 LL(1) conflict detection
      |
      v
 Conflict report and optional set output
```

### Main Modules

| Module | Responsibility |
|---|---|
| `token.c` / `token.h` | Token kinds, token values, keyword lookup, and token descriptions. |
| `lexer.c` / `lexer.h` | Scans source text and produces tokens while tracking line and column. |
| `parser.c` / `parser.h` | Recursive-descent syntax analysis and AST construction. |
| `ast.c` / `ast.h` | AST node definitions, constructors, lists, and AST printing. |
| `arena.c` / `arena.h` | Arena allocator used to manage AST-related memory. |
| `set.c` / `set.h` | Dynamic string-set operations used by grammar analysis. |
| `ll1.c` / `ll1.h` | EBNF parsing/expansion, grammar-set calculations, and conflict detection. |
| `main.c` | CLI entry point for `toy_c`. |
| `main_ll1.c` | CLI entry point for `toy_ll1`. |

## Grammar Design and LL(1) Analysis

The project includes two grammar files:

- `gramatica/toy_gramatica.txt`: the refactored grammar intended to be LL(1).
- `gramatica/toy_gramatica_original.txt`: the original grammar retained for comparison.

The formal grammar documentation describes two sources of ambiguity in the original version:

1. The program structure used alternatives that both began with `func`, so a parser could not choose between them using a single lookahead token.
2. The optional expression in `ret` could overlap with the tokens that begin the following statement.

The revised grammar addresses these issues by factoring the program rule and restricting `ret` to the end of a block:

```ebnf
<Program>  -> "func" <FuncRest>
<FuncRest> -> "main" "(" ")" <Block> "end" "main" "(" ")"
             | ID "(" [ <ParamList> ] ")" <Block> "end" <Program>

<Block> -> { <Statement> } [ <RetStmt> ]
```

The grammar utility can be used to inspect conflicts and print the calculated sets. The exact conflict labels may refer to generated auxiliary rules because EBNF optional and repetition constructs are expanded internally.

## Requirements

- GCC or another C compiler with C99 support.
- GNU Make (or a compatible make implementation).
- On Windows, MinGW-w64/MSYS2 with `gcc` and `mingw32-make` is suitable.

No external runtime libraries are required by the project.

## Build

Run commands from the repository root.

### Linux / macOS

```bash
# Build both command-line tools
make all

# Build and run the test suite
make test

# Build debug versions
make debug

# Remove generated executables
make clean
```

### Windows (PowerShell with MinGW)

```powershell
# Build both command-line tools
mingw32-make all

# Build and run the test suite
mingw32-make test

# Build debug versions
mingw32-make debug

# Remove generated executables
mingw32-make clean
```

The Makefile uses C99 and strict warning flags. On non-Windows platforms, the test target also enables AddressSanitizer and UndefinedBehaviorSanitizer. If the sanitizer runtime is unavailable or cannot be loaded correctly in a particular environment, use the documented Windows-style non-sanitized test build below to run the functional test suite, and investigate sanitizer configuration separately.

## Run the Tools

### 1. Validate a Toy Source File

Linux / macOS:

```bash
./toy_c ejemplos/ok_completo.toy
```

Windows:

```powershell
.\toy_c.exe ejemplos\ok_completo.toy
```

Expected output for a valid source file:

```text
OK
```

### 2. Print the Token Stream

```bash
./toy_c ejemplos/ok_completo.toy --tokens
```

This prints token type, lexeme, line, and column.

### 3. Print the Abstract Syntax Tree

```bash
./toy_c ejemplos/ok_completo.toy --ast
```

This prints the AST representation generated by the parser.

### 4. Check the Corrected Grammar

```bash
./toy_ll1 gramatica/toy_gramatica.txt
```

The corrected grammar is expected to report no conflicts:

```text
ninguno
```

### 5. Inspect the Original Grammar

```bash
./toy_ll1 gramatica/toy_gramatica_original.txt
```

This demonstrates the conflicts in the original grammar.

### 6. Print FIRST and FOLLOW Sets

```bash
./toy_ll1 gramatica/toy_gramatica.txt --sets
```

## Tests

The C test program groups checks into nine test suites:

1. `test_lexer_basicos` — reserved words, operators, literals, and comments.
2. `test_lexer_errores` — invalid characters and malformed literals.
3. `test_parser_ok` — valid minimal and complete programs.
4. `test_parser_invalidos` — invalid syntax cases.
5. `test_precedencia` — expression precedence and associativity.
6. `test_ll1` — grammar sets and LL(1) conflict detection.
7. `test_readme_ejemplo` — parses the Toy example embedded in this README.
8. `test_apendice_gramatica_original` — checks the documented original grammar.
9. `test_afd_especificacion` — checks the documented finite-state automaton specification.

### Reproducing the Test Run Without Sanitizers

If you need to run the functional suite without sanitizer instrumentation (for example, in a Windows MinGW environment), use:

```bash
gcc -Wall -Wextra -std=c99 -pedantic -Iinclude -g -o test_c \
    src/token.c src/lexer.c src/arena.c src/ast.c src/parser.c \
    src/set.c src/ll1.c tests/test_c.c

./test_c
```

The test program prints an `OK` line for each suite and a final success message when all suites pass.

## Current Limitations

The project is a compiler-front-end and grammar-analysis exercise, not a complete executable language implementation. The following are outside the current implementation scope:

- Semantic analysis and symbol-table validation.
- Static type checking (although `number`, `string`, and `bool` are reserved words, typed declarations are not part of the current grammar).
- Runtime execution or interpretation of Toy programs.
- Intermediate representation or machine-code generation.
- IDE integration, syntax highlighting, and a language server.

These are possible future extensions, not features currently provided.

## Documentation

Additional technical documentation is available in the repository:

- `ARQUITECTURA_C.md` — C99 module architecture and implementation notes.
- `docs/gramatica_formal_del_lenguaje_toy.md` — formal grammar and LL(1) design decisions.
- `docs/especificacion_y_diseno_formal_del_lenguaje_toy.md` — token specification and finite-state automaton.
- `docs/gramatica_toy.md` — concise grammar reference.
- `gramatica/` — corrected and original grammar definitions.

## Skills Demonstrated

This project provides practical evidence of work with:

- C99 and modular programming.
- Lexical analysis and finite-state automata.
- Recursive-descent parsing and lookahead.
- Abstract syntax trees and tagged unions.
- EBNF and context-free grammar design.
- Nullable, FIRST, and FOLLOW set calculations.
- LL(1) grammar conflict detection.
- Dynamic data structures and memory management.
- Command-line tooling, build automation, and regression testing.
- Technical documentation.

## Contributing

Contributions should preserve the language specification and include tests for changes to lexical rules, grammar productions, parser behavior, or AST structures.

For a change to the grammar, update the relevant files under `gramatica/` and `docs/`, then run the LL(1) checker and the C test suite.

## Authors and Acknowledgements

Add the verified author and contributor names here before publishing. If this repository originated as a university team assignment or was based on another student's repository, preserve the original authorship, acknowledgements, and course attribution. Do not claim sole authorship of code you did not independently write.

## License

No license file was included in the uploaded project archive. Add a license only after confirming that the project authors have agreed on the license and have the right to distribute the code under it.
