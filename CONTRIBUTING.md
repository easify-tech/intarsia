# Contributing to Intarsia

Thank you for your interest in Intarsia. Bug reports, ideas,
documentation, and code are all welcome.

By taking part, you agree to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Before you start

- **Vulnerabilities:** do not open a public issue. Follow the
  [Security Policy](SECURITY.md).
- **Small changes**, such as bug fixes, tests, and documentation: open
  a pull request directly.
- **Significant changes:** open an issue first, so that the approach
  can be agreed on before you invest time in it. The
  [governance document](GOVERNANCE.md#decision-making) defines which
  changes are significant.

## Reporting bugs

Search the existing issues first. If the bug is new, include:

- the version or commit, and your platform;
- what you did, what you expected, and what happened instead;
- the smallest example that reproduces the problem;
- relevant logs or error messages.

Use synthetic data and remove credentials and personal information.

## Suggesting features

Start with the problem rather than the solution: what you are trying
to achieve and why it is not possible today. Mention the alternatives
you have considered.

## Development setup

You need Git and a stable [Rust](https://rustup.rs/) toolchain with
rustfmt and Clippy. From the repository root, run:

```sh
cargo run -p intarsia-cli
```

The [project layout](README.md#project-layout) describes where the code
lives.

## Making changes

- Keep each pull request focused on one change.
- Write code, comments, and documentation in English.
- Use comments to explain reasons and limits, not to restate the code.
- Add a test for every bug fix and new behavior. The test should fail
  without the change.
- Use neutral, synthetic data in tests and examples.
- Support performance claims with measurements that others can
  reproduce.
- Explain why a new dependency is needed.
- Update the documentation when behavior changes.
- Add user-visible changes to the `Unreleased` section of the
  [changelog](CHANGELOG.md).

Run these checks before submitting:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Submitting a pull request

In the description, explain:

- what changes, and why;
- how you tested it;
- known limitations and breaking changes, if any;
- the related issue, if there is one.

Write commit subjects in the imperative mood, for example
`Reject empty document IDs`.

A maintainer reviews the change and may ask for adjustments. Reviews
are done on a best-effort basis, and not every proposal can be
accepted.

## License

Unless you explicitly state otherwise, any contribution you
intentionally submit to the project is licensed under the
[Apache License 2.0](LICENSE), without additional terms or conditions.

Submit only work that you have the right to contribute. You are
responsible for everything you submit, including code written with the
help of tools.
