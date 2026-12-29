<div align="center">

<img src="assets/logo.svg" alt="Intarsia logo" width="480">

# Intarsia

**A multi-source search indexer for building and maintaining<br>
up-to-date search documents.**

[![License](https://img.shields.io/badge/license-Apache_2.0-323338?style=flat-square)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-2024-323338?style=flat-square&logo=rust&logoColor=white)](Cargo.toml)
[![Status](https://img.shields.io/badge/status-experimental-BF8651?style=flat-square)](#status)

[Overview](#overview) ·
[Status](#status) ·
[Getting started](#getting-started) ·
[Development](#development) ·
[Contributing](#contributing)

</div>

## Overview

Search documents often aggregate data from multiple independent
sources. Each source evolves at its own pace, while the search index
needs a unified and up-to-date representation.

Intarsia aims to bridge this gap by assembling document fragments
from multiple sources and keeping the resulting documents up to date
as their underlying data changes.

The name comes from [intarsia](https://en.wikipedia.org/wiki/Intarsia),
the woodworking technique of assembling individual pieces into
a cohesive whole.

## Status

> [!WARNING]
> Intarsia is experimental and not ready for production use.
> Breaking changes are expected.

The project is in its foundation stage. Indexing is not implemented
yet.

## Getting started

### Prerequisites

- A stable [Rust](https://rustup.rs/) toolchain with Rust 2024
  edition support.

### Running locally

From the repository root, run:

```sh
cargo run -p intarsia-cli
```

Expected output:

```text
intarsia 0.1.0
```

## Project layout

| Path                         | Package         | Responsibility         |
|------------------------------|-----------------|------------------------|
| [`apps/cli`](apps/cli)       | `intarsia-cli`  | Command-line interface |
| [`crates/core`](crates/core) | `intarsia-core` | Core indexing logic    |

## Development

Run the following checks before submitting changes:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Contributing

Bug reports, feature proposals, and pull requests are welcome.

For significant changes, open an issue first to discuss the
proposed approach. See the [contributing guide](CONTRIBUTING.md) for
details and [governance](GOVERNANCE.md) for how decisions are made.

All contributors are expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Security

Report security vulnerabilities privately by following the
[Security Policy](SECURITY.md).

Do not disclose vulnerabilities through public issues.

## License

Intarsia is licensed under the
[Apache License 2.0](LICENSE).
