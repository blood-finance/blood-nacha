# `blood-nacha` — Agent & Contributor Guide

Strict 94-byte US ACH NACHA batch file parser, validator, and generator (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_nacha.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `aba.blood` — ABA 9-digit routing number checksum validator
- `types.blood` — NACHA Record 1/5/6/7/8/9 structs and typed errors
- `codec.blood` — Exact 94-byte fixed-width parser/encoder with entry-hash, debit/credit totals, and blocking factor 10
- `nacha_tests.blood / bench_tests.blood` — Roundtrip, control-total, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and zero floats.
- Enforce exact 94-character records, ABA checksums, modulo-10^10 entry hashes, and exact batch/file control totals.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
