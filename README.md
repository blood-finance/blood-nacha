# `blood-nacha`

> **Experimental / Pre-Alpha — Unaudited:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`). Implements a strict **US ACH NACHA fixed-width 94-byte** record parser, builder, and validator covering Record Types `1`, `5`, `6`, `7`, `8`, and `9` plus blocking-factor `10` padding. Not audited for production ACH clearing or settlement; do not transmit production files without independent review and ODFI certification testing.

**`blood-nacha`** is a zero-capability (`caps: []`), zero-float US ACH NACHA fixed-width 94-byte record parser, builder, and validator written in [Blood](https://github.com/anomalyco/blood).

The package declares **`caps: []`** in `package.blood`, uses **zero production `needs { ... }` host services**, and represents all monetary amounts and control totals in **exact integer cents (`u64`)**.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.26 #26b18274`, `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · zero floats · exact integer cents (`u64`) |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint (`{"lexicon": true}`) · **11/11** VM & `-O3` native · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (**64** cases, **8** corpus, **1,387** edges observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **100.00%** (**287/287** viable killed, **0 survived**, **0 unviable**, **0 timeouts**) |
| **Native `-O3` Speed** | `bench_encode_nacha_100_entries`: **5.61 µs/iter** (~17.8M entries/sec) · `bench_parse_nacha_100_entries`: **7.59 µs/iter** (~13.2M entries/sec) |

## Features (`v0.1.0`)

- **Complete 94-byte NACHA record suite (`types.blood`, `codec.blood`):**
  - **Record Type `1` (File Header):** Priority Code (`01`), Immediate Destination (leading space + 9-digit ABA routing with strict mod-10 default via `ParseOptions.strict()` or optional relaxed header check via `ParseOptions.relaxed_header_aba()`), Immediate Origin, `YYMMDD` creation date, optional `HHMM` creation time, File ID Modifier (`A`–`Z`/`0`–`9`), Record Size (`094`), Blocking Factor (`10`), Format Code (`1`), Destination/Origin Names, Reference Code.
  - **Record Type `5` (Batch Header):** Service Class Code (`200` Mixed, `220` CreditsOnly, `225` DebitsOnly), Company Name, Discretionary Data, Company ID, SEC Code (`PPD`, `CCD`, `WEB`, `CTX`, `IAT`, `TEL`, `ARC`, `POP`, `RCK`, `COR`), Entry Description, Descriptive Date, Effective Entry Date (`YYMMDD`), optional Julian Settlement Date (`001`–`366`), Originator Status Code (`0`/`1`/`2`), 8-digit ODFI ID, Batch Number (`1..=9_999_999`).
  - **Record Type `6` (Entry Detail):** Checking & savings credit/debit/prenote/zero-dollar transaction codes (`22`, `23`, `24`, `27`, `28`, `29`, `32`, `33`, `34`, `37`, `38`, `39`), strict 9-digit ABA mod-10 RDFI routing validation, DFI account number, exact `u64` integer cents (`0..=9_999_999_999`), individual ID/name, discretionary data, addenda indicator (`0`/`1`), 15-digit trace number.
  - **Record Type `7` (Addenda):** Addenda Type Codes `05` (Payment Related, enforcing consecutive `0001..=9999` sequence numbers), `98` (Notification of Change / NOC), and `99` (Return), 80-char printable ASCII payload, 4-digit addenda sequence, and 7-digit entry detail sequence strictly matched against the parent entry's trace number.
  - **Record Type `8` (Batch Control) & Record Type `9` (File Control):** Exact verification and deterministic generation of service class match, entry/addenda counts, modulo-`10^10` Entry Hash, overflow-safe 12-digit total debit & credit cents (`<= 999_999_999_999`), company ID / ODFI ID / batch number match, batch count, and block count (`ceil(non_pad_records / 10)`).
- **Strict framing, padding & zero silent truncation:**
  - Enforces exact 94-byte lines (accepting `\n` or `\r\n`, rejecting bare `\r`, blank lines, and non-94-byte lines) and exact blocking-factor `10` padding lines (`'9'` × 94).
  - Enforces service class rules (`220` forbids debits, `225` forbids credits), zero-dollar prenote/remittance rules (`23`/`24`/`28`/`29`/`33`/`34`/`38`/`39`), addenda linkage (`indicator == 1` requires Type `7`; `indicator == 0` forbids orphan Type `7`), printable ASCII (`0x20..=0x7E`), and explicit `FieldTooLong` errors on encode (zero silent truncation).
- **Standalone ABA routing helpers (`aba.blood`):**
  - `validate_aba_routing(routing: str) -> bool` — strict 9-digit ABA mod-10 (`3*d0 + 7*d1 + d2 + 3*d3 + 7*d4 + d5 + 3*d6 + 7*d7 + d8 == 0 mod 10`).
  - `compute_aba_check_digit(routing8: str) -> u8 fails { Error }`.

## Install

```sh
blood pkg add github:blood-finance/blood-nacha@v0.1.0 --name blood_nacha
```

## Quick Example

```blood
namespace demo

pub fn roundtrip_payroll() -> blood_nacha.FileControl fails { blood_nacha.Error } {
    assert blood_nacha.validate_aba_routing("021000021")

    let entry: blood_nacha.EntryDetail = blood_nacha.EntryDetail {
        transaction_code: blood_nacha.TransactionCode.CheckingCredit,
        rdfi_routing: "121000358",
        dfi_account_number: "000123456789",
        amount_cents: 125_000,
        individual_id: "EMP-0001",
        individual_name: "JANE DOE",
        discretionary_data: "",
        trace_number: "021000020000001",
        addenda: [
            blood_nacha.AddendaRecord {
                addenda_type: blood_nacha.AddendaTypeCode.PaymentRelated,
                payment_related_info: "DECEMBER PAYROLL",
                addenda_sequence_number: 1,
                entry_detail_sequence_number: 1,
            },
        ],
    }

    let file: blood_nacha.NachaFile = blood_nacha.NachaFile {
        header: blood_nacha.FileHeader {
            immediate_destination: " 021000021",
            immediate_origin: "1234567890",
            file_creation_date: "261229",
            file_creation_time: "0930",
            file_id_modifier: "A",
            immediate_destination_name: "JPMORGAN CHASE",
            immediate_origin_name: "ACME PAYROLL",
            reference_code: "PAY00001",
        },
        batches: [
            blood_nacha.Batch {
                header: blood_nacha.BatchHeader {
                    service_class: blood_nacha.ServiceClass.CreditsOnly,
                    company_name: "ACME PAYROLL",
                    company_discretionary_data: "",
                    company_id: "1234567890",
                    sec_code: blood_nacha.SecCode.Ppd,
                    company_entry_description: "PAYROLL",
                    company_descriptive_date: "261229",
                    effective_entry_date: "261230",
                    settlement_date: "",
                    originator_status_code: "1",
                    odfi_id: "02100002",
                    batch_number: 1,
                },
                entries: [entry],
                message_auth_code: "",
            },
        ],
    }

    let wire: str = blood_nacha.encode_file(file)?
    let parsed: blood_nacha.ParsedFile = blood_nacha.parse_file(wire)?
    assert parsed.file == file
    parsed.file_control
}
```

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_nacha.bench_encode_nacha_100_entries` | **5,608.7 ns/iter** | 5,767.9 ns/iter | 2.0 MiB | Validate + control hash/totals + encode 100 entries + 10 addenda (120 lines / 11.4 KiB; ~17.8M entries/sec) |
| `blood_nacha.bench_parse_nacha_100_entries` | **7,585.4 ns/iter** | 7,917.7 ns/iter | 2.0 MiB | Full 120-line parse + ABA mod-10 + linkage + Type `8`/`9` control verification (~13.2M entries/sec) |

## Contributing & Security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
