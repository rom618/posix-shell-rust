# posix-shell-rust

A shell written from scratch in Rust, following the
[POSIX.1-2017 shell grammar](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html).
The lexer and the parser are written by hand, with no parser generator.

## Status

Work in progress: the shell parses commands and prints their syntax tree. **It does not execute
them yet.**

| Part | State |
|---|---|
| Lexer: operators, reserved words, quotes | done |
| Parser: lists, pipelines, `if`, `for`, `while`, `until`, `case`, subshells | done |
| Syntax tree printer | done |
| Parser: functions, `{ }` groups, here-documents, arithmetic expansion | to do |
| Reporting incomplete input, such as an `if` without `fi` | to do |
| Execution and built-in commands | to do |

## Quick start

```sh
cargo build
./target/debug/posix-shell-rust -p -c 'if true; then echo hello | cat; fi'
```

prints:

```
if
    command: true
then
    command: echo hello | command: cat
fi
```

It also reads a file or standard input:

```sh
./target/debug/posix-shell-rust -p script.sh
./target/debug/posix-shell-rust -p < script.sh
```

| Flag | Description |
|------|-------------|
| `-c <string>` | Read the commands from a string |
| `-p`, `--pretty-print` | Print the syntax tree (required until execution works) |

## How it works

1. `io_backend` reads lines from a string, a file or standard input.
2. `lexer` turns them into tokens.
3. `parser` builds the syntax tree by recursive descent, one function per grammar rule.
4. `ast/pretty_print` prints the tree.

```
src/
├── ast/            syntax tree and its printer
├── lexer/          tokens
├── parser/         recursive descent parser
├── exec/           execution (to do)
├── io_backend/     input and command-line options
├── variables/      shell variables (to do)
└── main.rs
```

## Tests

`tests/integration` holds the shell scripts for the future execution engine, and `test_suite.py`,
which compares the output with `bash --posix`. They cannot pass until execution works.

## License

MIT, see [LICENSE](LICENSE).
