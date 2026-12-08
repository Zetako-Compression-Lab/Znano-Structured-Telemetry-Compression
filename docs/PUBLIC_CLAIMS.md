# ZNano Public Claims

This document separates claims that are currently supportable from claims that should remain internal or qualified until stronger evidence exists.

## ZNano v4 — December 2026

| Claim | Measured scope | Evidence |
|---|---|---|
| 43.46% fewer compressed bytes than NanoV3.1 | 17 structured telemetry batches, 6,052 → 3,422 bytes with codec headers and before transport framing. Both versions restored all 17 batches and all 344 individual frames. | [Comparison](benchmarks/2026-12-01-nanov31-vs-znano-v4/README.md) |
| 7.70× faster decoding and 2.00× the encoding time compared with NanoV3.1 | Sum of per-batch median times for the 17 batches on Apple M4. The NanoV3.1 timing includes its API's hexadecimal conversions. | [CPU timing](benchmarks/2026-12-01-nanov31-vs-znano-v4/README.md#cpu-timing) |
| 107,869 exact batch round trips | The four tested application datasets measured 58.9% reduction for satellite telemetry, 38.0% for drone telemetry, 84.3% for smart metering and 79.5% for maritime AIS. Each figure uses that dataset's original binary byte count. | [Application benchmarks](benchmarks/2026-12-01-znano-v4/README.md) |
| 2,392 bytes of Mini codec code and 216 B encode / 168 B decode peak stack | Cortex-M0 Thumb build tested in emulation. Stack includes the caller, and the application supplies its own buffers. | [Cortex-M0 footprint](benchmarks/2026-12-04-znano-v4-hardware/README.md#arm-cortex-m0) |
| 235,560 cases with zero mismatches against the reference checks | Full and Mini C codecs executed on a RISC-V soft core on a physical Trenz FPGA board. The separate October reports document RTL simulation and formal verification. | [FPGA board run](benchmarks/2026-12-04-znano-v4-hardware/README.md#fpga-board-run) |

The percentages use two baselines. The 43.46% comparison uses the compressed NanoV3.1 length. The application percentages use the original byte lengths documented for each dataset. The board report documents validation and footprint evidence. Its results do not include a board throughput or power measurement.

## Safe claims

The following table covers the August host benchmark and the integration scope of the documented SDK paths.

| Claim | Status | Scope |
|---|---|---|
| Lossless encode/decode | Verified | 10 structured rerun rows + 4 incompressible rerun rows with SHA-256 match in the 15 August 2026 host rerun |
| Stream decode mode | Verified | Benchmarks use decode-all stream mode |
| Multiple concatenated frames | Verified | 6, 10, 20, and 40-frame cases depending on dataset in the 15 August 2026 host rerun |
| SHA-256 integrity validation | Verified | Normalized input and decoded output are compared |
| Compression on verified structured telemetry | Calculated | 23.46% to 90.85% reduction in the 15 August 2026 host rerun |
| Average compression on verified structured telemetry | Calculated | 56.32% mean, 58.14% median in the 15 August 2026 host rerun |
| Host encode/decode timing | Measured | macOS Darwin 25.5.0 arm64 CLI rerun |
| Host RSS delta upper bound | Calculated | Up to 64 KB in the 15 August 2026 host rerun |
| Random-access frame selection | Integration capability | A selected frame can be decoded from a multi-frame stream without first reconstructing every preceding frame |
| Payload scrambling | Integration capability | Optional deterministic reversible scrambling of the encoded payload |
| Scrambling overhead | Integration contract | One additional byte in the encoded stream when scrambling is enabled |
| V1 frame-size bound | Integration contract | 1 to 4095 hex characters per frame |
| V1 stream-length bound | Integration contract | Input and encoded streams up to 65535 hex characters |
| Optimized MCU SDK path uses no dynamic allocation | Verified from implementation scan | Applies specifically to the optimized MCU SDK path, not every legacy source path |
| MCU target builds exist | Verified | Cortex-M0/M0+, M3, M4 soft-float, M4F hard-float |
| MCU archive footprint | Measured | Around 3.2 KB total for global encode+decode archives, depending on target |
| MCU RAM | Target-dependent estimate/profile | Not a direct runtime board measurement |
| MCU stack | Static profile evidence | 80 B max single function on M0, 56 B on M3/M4 for current harness; not runtime peak |
| Incompressible payload integrity | Verified | 4/4 deterministic pseudo-random controls round-trip in the 15 August 2026 host rerun |
| Incompressible payload expansion | Measured | Expansion observed; reduction from -105.74% to -2.76% in the 15 August 2026 host rerun |

## Recommended public wording

- **“ZNano was verified lossless on 10 structured telemetry rerun rows and 4 incompressible control rows using SHA-256 checks of normalized decoded output in the 15 August 2026 host rerun.”**
- **“Across SHA-verified structured telemetry rows in the 15 August 2026 host rerun, observed size reduction ranged from 23.46% to 90.85%, with a 56.32% mean reduction.”**
- **“The public benchmark set covers water metering, electricity metering, GNSS telemetry, and thermal energy metering payloads.”**
- **“Fresh host CLI benchmarks were run on macOS arm64 with 30 measured runs per row after 5 warmups.”**
- **“ZNano supports selective frame decoding within a multi-frame compressed stream without requiring every preceding frame to be reconstructed first.”**
- **“ZNano offers optional reversible payload scrambling with one byte of stream overhead; scrambling is not encryption and is not a security control.”**
- **“The optimized MCU SDK path uses fixed internal buffers and no dynamic allocation; exact runtime RAM remains target and integration dependent.”**
- **“SDK build artifacts exist for Cortex-M0/M0+, Cortex-M3, Cortex-M4 soft-float, and Cortex-M4F hard-float.”**
- **“Incompressible deterministic control payloads round-trip correctly but may expand, so strict no-expansion transport requirements need an explicit wrapper or bypass policy.”**

## Claims to avoid for now

Do **not** publish the following as unconditional product claims:

- “Lossless on every structured benchmark row.” The August host benchmark verified 10 of 17 structured rows. The December v4 campaigns report their own exact recovery counts.
- “Random access makes frames independently corruption tolerant.” Random access is an addressing capability, not an error-resilience guarantee.
- “ZNano scrambling encrypts the payload” or any presentation of scrambling as a security, privacy or compliance control.
- “ZNano provides spread spectrum”, processing gain, link-budget improvement, extended radio range, or physical-layer gain from payload scrambling.
- Any description of the scrambling seed as a cryptographic key or key space.
- “MCU RAM is exactly X bytes.” Current values are static/profile evidence, not runtime board measurements.
- “No dynamic allocation anywhere in the repository.” Historical/legacy host paths include allocations.
- “Never expands incompressible data.” The fresh control rerun shows expansion.
- “MCU throughput is X MB/s” or “MCU cycles are X.” No target cycle/timer benchmark is currently published.
- “Cortex-M4 is X times faster than Cortex-M0.” Build support exists, but per-target runtime performance is not measured in the current evidence set.
- “Encoded output is bit-identical across repeated runs.” Decoded integrity and timing variance are measured, but repeated encoded-output identity is not explicitly logged.

## Stronger claims require

Before strengthening the public language, add:

1. target-board runtime timing and cycle measurements;
2. target-board runtime RAM and peak stack measurements;
3. explicit repeated encoded-output identity logging if deterministic encoded bytes are to be claimed;
4. completion of the expanded structured rerun with all publication rows SHA-256 validated;
5. measured selective-frame decode timing and working-memory comparison;
6. measured scrambling timing impact across representative device profiles;
7. a product-level bypass/fallback policy if ZNano should guarantee that transmitted output is never larger than input.

## Publication discipline

The public repository distinguishes between:

- **measured benchmark results**;
- **calculated metrics derived from those measurements**;
- **integration-contract properties**;
- **implementation observations that apply only to a named SDK path**;
- **future measurements or claims that remain explicitly pending**.

Refer to each benchmark by its date, build, input and test environment. Report MCU emulation, physical soft-core execution, RTL simulation and CPU measurements with their individual scopes.
