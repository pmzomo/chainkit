# Changelog

All notable changes are listed here. The project follows [Semantic Versioning](https://semver.org/).

## 0.1.1 (2026-12-01)

- `rpc`: `transaction` now reads version 1 transactions (SIMD-0385) as well as legacy and version 0. Before, the
  node refused every version 1 transaction with error -32015, so a payment sent in one could not be read. Found
  by the weekly live test.

## 0.1.0 (2026-11-25)

First public release, extracted from GT Pay.

- `amounts`: exact USDC amounts as integer atomic units; rejects floats, plain integers, scientific notation,
  malformed thousands separators, more than 6 decimals and values above u64.
- `addresses`: strict address parsing, associated token account derivation.
- `instructions`: range-checked transferChecked, createIdempotent, compute budget and memo.
- `transactions`: `TransferPlan`, `build_transfer_message`, `describe_message` with compute budget facts and
  `is_clean`, `transaction_size`.
- `parse`: balance-delta deposit detection (`usdc_delta`, `owner_delta`, `senders`), including closed accounts and
  ignoring failed transactions and other token programs.
- `rpc`: JSON-RPC client with ordered failover, transient error signalling, complete paging (raises instead of
  truncating) and rent queries.
- `pyth`: verified Pyth price read directly from Solana (owner, verification level, feed id, age, confidence).
