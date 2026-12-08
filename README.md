# elastic-needle

![CI](https://img.shields.io/github/actions/workflow/status/kpraneethk2003508/elastic-needle/ci.yml?branch=main&label=CI) ![Rust](https://img.shields.io/badge/rust-1.70+-DEA584) ![License](https://img.shields.io/github/license/kpraneethk2003508/elastic-needle?color=blue) ![Version](https://img.shields.io/badge/version-1.7.0-green)

elastic-needle is a Rust command-line tool for high-throughput text transformation. It reads files, trims whitespace, adds line numbers, and writes formatted output. Powered by Clap for argument parsing, Rayon for parallelism, and Serde for structured config. Includes unit tests and assert_cmd integration tests.

## Features

- Single static binary with no runtime dependencies
- Integration tests with assert_cmd and predicates
- Verbose mode with timing (Instant::now/elapsed) and line count
- Stdin support: `cat file.txt | elastic-needle --output -`
- Clap derive macros for ergonomic CLI arguments (--input, --output, --verbose)

## Prerequisites

- Rust 1.70 or higher (stable toolchain)
- Cargo (included with Rust)

## Installation

```bash
cargo install elastic_needle
# or from source
git clone https://github.com/kpraneethk2003508/elastic-needle.git
cd elastic-needle && cargo build --release
```

## Usage

```bash
# Process a file with default settings
elastic_needle --input file.txt --output result.txt

# With verbose output and line numbering
elastic_needle -v --input file.txt
# => Processed 42 lines
# => Done in 1.23ms

# Process from stdin
cat file.txt | elastic_needle --output -
```

## Project Structure

```
elastic-needle/
├── src/main.rs
├── tests/integration_test.rs
├── Cargo.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
cargo test
# with output
cargo test -- --nocapture
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the MIT -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 maria smith.
