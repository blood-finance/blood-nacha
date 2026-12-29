# Contributing to `blood-nacha`

`blood-nacha` is a pure, deterministic, zero-capability (`caps: []`) US ACH NACHA fixed-width 94-byte record parser, builder, and validator written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Zero floating-point math:** All monetary amounts, entry hashes, and control totals use exact integer cents (`u64`) with explicit overflow and modulo `10^10` bounds.
- **Zero silent truncation on encode:** Every fixed-width text and numeric field validates exact length/range bounds and printable ASCII (`0x20..=0x7E`) before emission.
- **Strict ACH control & linkage verification:** Parser enforces 94-byte line framing, blocking-factor `10` padding lines (`9` × 94), ABA mod-10 routing checksums, service class rules (`200`/`220`/`225`), addenda linkage (`05`/`98`/`99`), and exact Type `8` / Type `9` control totals.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

*(Pass `--allow-empty` to `blood-mutants` on docs-only/test-only PRs.)* Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers resolve cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
