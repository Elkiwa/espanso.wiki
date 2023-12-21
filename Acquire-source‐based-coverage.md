1. `cargo install grcov`
2. `rustup component add llvm-tools-preview`
3. Check rustc and LLVM version with `rustc --verbose --version`
```PowerShell
> rustc --verbose --version
rustc 1.76.0-nightly (3f28fe133 2023-12-18)
binary: rustc
commit-hash: 3f28fe133475ec5faf3413b556bf3cfb0d51336c
commit-date: 2023-12-18
host: x86_64-pc-windows-msvc
release: 1.76.0-nightly
LLVM version: 17.0.6
```
4. Ensure that `RUSTFLAGS` environment variable is set up:
`RUSTFLAGS="-C instrument-coverage"`
5. `cargo build` (#TODO: `cargo make build-binary`) 
6. Ensure each test runs gets its own profile information by defining the `LLVM_PROFILE_FILE` environment variable (%p will be replaced by the process ID, and %m by the binary signature):
`LLVM_PROFILE_FILE="coverage-%p-%m.profraw"`
7. `cargo test` (#TODO: `cargo make test-binary`)
- You will see `.profraw` files has been generated in current working directory. This contains the profiling information that grcov will parse, alongside with your binaries.
- (Windows) You may have to change `espanso-clipboard\build.rs` line 34 to `if cfg!(feature = "avoid-gdi") {` for test failure.
8. generate LCOV output
```PowerShell
grcov . -s . --binary-path ./target/debug/ -t lcov --branch --ignore-not-existing -o ./target/debug/lcov.info
```
9. generate HTML report
- lcov 
```Bash
genhtml -o ./target/debug/coverage/ --show-details --highlight --ignore-errors source --legend ./target/debug/lcov.info
```
- Without lcov: [Issue: html report differs from lcov report](https://github.com/mozilla/grcov/issues/1103#issuecomment-1703821479)
```PowerShell
grcov . -s . --binary-path ./target/debug/ -t html --branch --ignore-not-existing -o ./target/debug/coverage/
```

10. #TODO: Upload LCOV output to Codecov
# References 
- [How to generate source-based coverage for a Rust project](https://github.com/mozilla/grcov#example-how-to-generate-source-based-coverage-for-a-rust-project)
- [rustc - instrument coverage](https://doc.rust-lang.org/rustc/instrument-coverage.html)