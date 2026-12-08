
# GitDigital Eth Hegota Witness

Stateless Ethereum block validation using execution witnesses – built on reth and revm, and designed to run in constrained environments such as zkVMs.

https://img.shields.io/badge/License-Apache%202.0%20OR%20MIT-blue.svg
https://img.shields.io/badge/Rust-1.80%2B-orange
https://img.shields.io/badge/GitHub-GitDigital--Ethereum%2Fgitdigital--eth--hegota--witness-blue

---

## 📖 Introduction

gitdigital-eth-hegota-witness provides types and functions for validating Ethereum blocks without access to a full node’s persistent database. Instead, it relies on pre-generated witness data that proves the specific state accessed during block execution. This is the core primitive that enables stateless clients – nodes that can verify Ethereum blocks without storing the entire historical state.

The library is built on top of reth and revm, and is designed to be no_std compatible for use in constrained environments such as zkVMs. The repository is a fork of paradigmxyz/stateless, maintained by GitDigital-Ethereum.

The name Hegota refers to the upcoming Ethereum upgrade (expected in 2027) that targets stateless clients and leaner nodes, making this work directly relevant to the future of Ethereum scaling and decentralization.

---

### ✨ Features

· Witness‑backed block execution – Execute blocks in-memory using a witness‑backed database (WitnessDatabase).
· Sparse Merkle Patricia trie verification – The execution witness is verified against the parent block’s state root.
· Full consensus validation – Post‑execution consensus checks are performed.
· Post‑state root computation – The resulting state root is compared against the block header.
· no_std compatible – Suitable for zkVM and embedded environments.
· RISC‑V zkVM target – Builds for riscv64im-unknown-none-elf (64‑bit RISC‑V) using a custom target specification.
· Ethereum Foundation test suite support – Run EF blockchain tests with stateless validation.
· Reth validator test suite – Uses tests-zkevm@v21.0.7 execution‑spec fixtures.
· Dual licensing – Apache‑2.0 or MIT.

---

#### 🔬 How It Works

The validation pipeline consists of four stages:

1. Witness verification — The execution witness is verified against the parent block’s state root using a sparse Merkle Patricia trie.
2. Block execution — The block is executed in-memory using a witness‑backed database (WitnessDatabase).
3. Consensus validation — Post‑execution consensus checks are performed.
4. State root computation — The post‑state root is calculated and compared against the block header.

---

##### 🛠 Tech Stack

Layer Technology
Language Rust
Execution Client reth
EVM revm
State Verification Sparse Merkle Patricia trie
Target no_std / RISC‑V zkVM
License Apache‑2.0 OR MIT

---

###### 📋 Prerequisites

· Rust (stable toolchain – see rust-toolchain.toml if present)
· Cargo (comes with Rust)
· For zkVM builds: the custom target specification in targets/riscv64im-unknown-none-elf.json
· For EF tests: additional setup via ./scripts/setup_ef_tests.sh

---

### 🚀 Installation

Clone the repository and build the workspace:

```bash
git clone https://github.com/GitDigital-Ethereum/gitdigital-eth-hegota-witness.git
cd gitdigital-eth-hegota-witness
cargo build --release
```

Because the crate is no_std compatible, it can also be compiled for the custom RISC‑V zkVM target:

```bash
cargo build --target targets/riscv64im-unknown-none-elf.json --release
```

Note: The build temporarily relies on the LLVM lower-atomic pass to lower atomic instructions into non-atomic equivalents.

---

#### 🧑‍💻 Usage

The primary entry point is stateless_validation:

```rust
use stateless::{stateless_validation, ExecutionWitness};

let validation = stateless_validation(
    block,
    witness,
    chain_spec,
    evm_config,
)?;

let block_hash = validation.block_hash;
let output = validation.execution_output;
let block_access_list = validation.block_access_list;
```

The validation result exposes:

· block_hash – The hash of the validated block.
· execution_output – The EVM execution output (receipts, logs, etc.).
· block_access_list – The set of state accesses proven by the witness.

---

##### 🎯 no_std and zkVM Support

The stateless crate is #![no_std] compatible and builds for the 64‑bit RISC‑V target (riscv64im-unknown-none-elf), making it suitable for zkVM environments.

Because upstream dependencies currently require atomics, the build uses the custom target specification provided in:

```
targets/riscv64im-unknown-none-elf.json
```

This target lowers atomic instructions into non‑atomic equivalents using the LLVM lower-atomic pass.

---

###### 🧪 Testing

Running Ethereum Foundation (EF) Blockchain Tests

The repository includes scripts to run the EF blockchain tests with stateless validation:

```bash
# From the repository root:
./scripts/run_ef_tests.sh default
./scripts/run_ef_tests.sh zeth
```

Or manually:

```bash
./scripts/setup_ef_tests.sh
EF_TEST_TRIE=default cargo test -p ef-tests --release --features "asm-keccak ef-tests"
```

Running Stateless Validator Tests

The Reth validator tests use the tests-zkevm@v21.0.7 execution‑spec fixtures, in both blockchain_test and blockchain_test_engine formats. The first run downloads the archive and checks its SHA‑256 checksum; later runs reuse the versioned fixture cache:

```bash
cargo test -p stateless-validator-tests --test host_execution --locked
```

Note: The suite requires every fixture to pass, except the tests listed in KNOWN_FAILURES in testing/stateless-validator/tests/host_execution.rs. The EIP‑7685 and EIP‑7928 tests there fail on upstream alloy‑evm and revm bugs. The EIP‑8025 tests omit code from the witness after the block wrote the same code, and the guest reads code only from the witness. The suite fails once any of them pass.

---

### 📂 Project Structure

```
gitdigital-eth-hegota-witness/
├── .github/                  # CI workflows
├── bin/
│   └── stateless-validator-reth/
├── crates/                   # Core library crates (stateless, ef-tests, etc.)
├── docs/                     # Additional documentation
├── scripts/
│   ├── run_ef_tests.sh
│   └── setup_ef_tests.sh
├── targets/
│   └── riscv64im-unknown-none-elf.json   # Custom zkVM target spec
├── testing/
│   └── stateless-validator/
│       └── tests/
├── AGENTS.md
├── CLAUDE.md
├── Cargo.lock
├── Cargo.toml
├── LICENSE-APACHE
├── LICENSE-MIT
└── README.md
```

The exact directory layout may evolve. Refer to the repository for the most up‑to‑date structure.

---

#### 🤝 Contributing

Contributions are welcome! The upstream project directs contributors to the Telegram group for discussion:

· Telegram (upstream reth/stateless community): https://t.me/paradigm_reth

For this fork, please open an issue or pull request on the GitDigital-Ethereum repository.

---

##### 📄 License

Licensed under either of:

· Apache License, Version 2.0 – see LICENSE-APACHE
· MIT License – see LICENSE-MIT

at your option.

---

###### 🙏 Acknowledgments

· The paradigmxyz/stateless team for the original stateless validation crate, which this repository is based on.
· The reth and revm teams for the execution client and EVM that make this work possible.
· The Ethereum Foundation for the execution‑spec test fixtures (tests-zkevm).
· All contributors to the stateless Ethereum and zkVM ecosystem.

---

### 📚 Resources

· Upstream stateless crate: https://github.com/paradigmxyz/stateless
· reth execution client: https://github.com/paradigmxyz/reth
· revm EVM: https://github.com/bluealloy/revm
· Ethereum Hegota upgrade context – Stateless clients and Verkle trees are expected to reduce node storage requirements by up to 90%.





# stateless

[![CI status](https://github.com/paradigmxyz/stateless/workflows/CI/badge.svg)][gh-ci]
[![Telegram Chat][tg-badge]][tg-url]

**Stateless Ethereum block validation using execution witnesses.**

[gh-ci]: https://github.com/paradigmxyz/stateless/actions/workflows/ci.yml
[tg-badge]: https://img.shields.io/endpoint?color=neon&logo=telegram&label=chat&url=https%3A%2F%2Ftg.sumanjay.workers.dev%2Fparadigm%5Freth
[tg-url]: https://t.me/paradigm_reth

## What is stateless?

`stateless` provides types and functions for validating Ethereum blocks without access to a full node's persistent database. Instead, it relies on pre-generated witness data that proves the specific state accessed during block execution.

It is built on top of [reth](https://github.com/paradigmxyz/reth) and [revm](https://github.com/bluealloy/revm), and is designed to be `no_std` compatible for use in constrained environments such as zkVMs.

## How it works

1. **Witness verification** — The execution witness is verified against the parent block's state root using a sparse Merkle Patricia trie.
2. **Block execution** — The block is executed in-memory using a witness-backed database (`WitnessDatabase`).
3. **Consensus validation** — Post-execution consensus checks are performed.
4. **State root computation** — The post-state root is calculated and compared against the block header.

## Usage

The primary entry point is `stateless_validation`:

```rust
use stateless::{stateless_validation, ExecutionWitness};

let validation = stateless_validation(
    block,
    witness,
    chain_spec,
    evm_config,
)?;

let block_hash = validation.block_hash;
let output = validation.execution_output;
let block_access_list = validation.block_access_list;
```

## `no_std`

The `stateless` crate is `#![no_std]` compatible and builds for the 64-bit RISC-V target (`riscv64im-unknown-none-elf`), making it suitable for use in zkVM environments. Because upstream dependencies currently require atomics, it must be built using the custom target specification provided in `targets/riscv64im-unknown-none-elf.json`.

> **Note:** The build temporarily relies on the LLVM `lower-atomic` pass
> to lower atomic instructions into non-atomic equivalents.

## Running EF tests

To run the Ethereum Foundation blockchain tests with stateless validation:

```bash
# From the repository root:
./scripts/run_ef_tests.sh default
./scripts/run_ef_tests.sh zeth
```

Or manually:

```bash
# From the repository root:
./scripts/setup_ef_tests.sh
EF_TEST_TRIE=default cargo test -p ef-tests --release --features "asm-keccak ef-tests"
```

## Running stateless validator tests

The Reth validator tests use the `tests-zkevm@v21.0.7` execution-spec fixtures,
in both the `blockchain_test` and `blockchain_test_engine` formats.
The first run downloads the archive and checks its SHA-256 checksum.
Later runs reuse the versioned fixture cache.

```bash
cargo test -p stateless-validator-tests --test host_execution --locked
```

The suite requires every fixture to pass, except the tests listed in
`KNOWN_FAILURES` in `testing/stateless-validator/tests/host_execution.rs`.
The EIP-7685 and EIP-7928 tests there fail on upstream alloy-evm and revm bugs.
The EIP-8025 tests omit code from the witness after the block wrote the same code,
and the guest reads code only from the witness.
The suite fails once any of them pass.

## Contributing

Contributions are welcome! Join the conversation in the [Telegram group][tg-url].

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option.
