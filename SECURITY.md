# Security Policy (`blood-nacha`)

> **Pre-Alpha / Unaudited:** `blood-nacha` is experimental and has not undergone an independent security, NACHA Operating Rules, or banking compliance audit. Do not transmit production ACH settlement files without independent review and ODFI certification testing.

## Security Scope

High-priority issues for `blood-nacha` include:
- Any parser bypass accepting mismatched Type `8` Batch Control or Type `9` File Control entry counts, entry hashes, debit totals, credit totals, or block counts
- Any silent field truncation or control-character injection on encode (`\r`, `\n`, non-printable ASCII)
- Any ABA mod-10 routing checksum bypass on Entry Detail (`6`) or strict File Header (`1`) records
- Any service class (`220` credits-only / `225` debits-only) or prenote zero-amount enforcement bypass
- Any addenda linkage bypass (missing addenda, orphan addenda, mismatched entry detail sequence number)
- Any integer overflow, underflow, trap, or DoS memory amplification on malformed inputs
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
