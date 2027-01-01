# rsemu-ir

[![CI](https://github.com/rsemu/rsemu-ir/actions/workflows/ci.yml/badge.svg)](https://github.com/rsemu/rsemu-ir/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/rsemu-ir.svg)](https://crates.io/crates/rsemu-ir)
[![docs.rs](https://img.shields.io/docsrs/rsemu-ir)](https://docs.rs/rsemu-ir)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

The rsemu emulator's CPU-independent intermediate representation for translated guest code.

Part of [rsemu](https://github.com/rsemu/rsemu), a multiplatform emulator in
pure Rust built bottom-up on a generic framework. rsemu is split into one
crate per family (CPU cores, device families, buses, host frontends), each in
its own repository under [github.com/rsemu](https://github.com/rsemu), so a
program can depend on exactly the parts it runs. `rsemu` itself is the CLI and
browser frontend over all of them.

## Using it

```toml
[dependencies]
rsemu-ir = "0.2"
```

Use `BlockBuilder` to emit typed instructions. This block adds two
integer operands and returns to the dispatcher. The verifier checks
the block before a backend consumes it.

```rust
use rsemu_ir::{BlockBuilder, Const, Opcode, Type, verify};

fn main() {
    let mut block = BlockBuilder::new(0x1000, 0);
    let a = block.imm(Type::I64, Const::Int(7));
    let b = block.imm(Type::I64, Const::Int(5));
    let sum = block.binary(Opcode::ADD, Type::I64, a, b);
    block.exit_tb();

    let block = block.finish();
    verify(&block).expect("valid IR");
    assert_eq!(block.type_of(sum), Some(Type::I64));
}
```

The default features are `ir` and `std`. For a `no_std` build with
`alloc`, disable default features and enable `ir`.

## Measuring portable execution

The CPU frontends expose `Interp` as the `jit` engine. Run these commands
in the corresponding CPU repositories to measure it on real instruction
streams. Keep the instruction count and scheduler budget fixed when
comparing builds.

```sh
# rsemu-cpu-x86
cargo bench --all-features --bench x86_dispatch -- --compare --insns 2000000 --reps 3
# rsemu-cpu-arm
cargo bench --all-features --bench arm32_dispatch -- --engine jit --insns 2000000 --reps 3
cargo bench --all-features --bench a64_dispatch -- --tables core --engines jit --insns 2000000 --reps 3
```

On x86 and AArch64 these commands check the final state against the
CPU interpreter. For AArch32 compare each row's instruction count,
cycles per instruction and fingerprint across builds.

## Developing

Clone [rsemu-dev](https://github.com/rsemu/rsemu-dev) and run these commands
from its root.

```sh
./clone-all.sh
cd crates/rsemu-ir
cargo test --all-features
```

The script checks out the crates side by side and writes
`crates/.cargo/config.toml`. Run Cargo inside the crate directory to use
the local dependencies. Each checkout has its own Git history.

See [the project guidelines](https://github.com/rsemu/rsemu/blob/master/CLAUDE.md)
for design rules, source provenance and commit conventions.

## License

MIT. See [LICENSE](LICENSE).
