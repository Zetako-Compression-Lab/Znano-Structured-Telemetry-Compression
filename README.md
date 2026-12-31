# ZNano

ZNano v4 compresses structured sensor readings on embedded devices. It lets a receiver recover the original readings byte for byte. To size a deployment, compare the compressed batch with the radio payload limit and measure encoding time and memory on the target device.

[Product page](https://zetako.ai/products/znano) · [Test a payload](https://zetako.ai/demo#znano) · [Interpret the measurements](https://zetako.ai/reference/znano) · [Request a quote](https://zetako.ai/contact?topic=znano) · [Cite the results](CITATION.cff)

This repository documents ZNano benchmarks, hardware validation and integration. Earlier generations appear in the evidence under the names NanoV3 and ZHex.

[December v4 results](#december-2026-results--znano-v4) · [Earlier validation](#earlier-validation) · [Integration model](#integration-model) · [Public claims](docs/PUBLIC_CLAIMS.md)

## December 2026 results — ZNano v4

### 4 December · Cortex-M0 and FPGA validation

The ZNano v4 Mini encoder and decoder total **2,392 bytes of code** in the Arm Cortex-M0 build tested in emulation. On a physical Trenz CR00103 FPGA board, both C codecs ran on a RISC-V soft core and matched the reference in **235,560 test cases**. [Read the hardware test results](docs/benchmarks/2026-12-04-znano-v4-hardware/README.md)

### 1 December · NanoV3.1 vs ZNano v4

On 17 telemetry batches, ZNano v4 used **43.46% fewer compressed bytes** than NanoV3.1. On an Apple M4, v4 decoded **7.70× faster** and took **2.00× as long to encode**. Both versions recovered all 344 frames exactly. [Comparison, per-batch data and methodology](docs/benchmarks/2026-12-01-nanov31-vs-znano-v4/README.md)

### 1 December · Application benchmarks

ZNano v4 reduced the byte count by 58.9% on satellite telemetry, 38.0% on drone telemetry, 84.3% on smart meters and 79.5% on maritime AIS messages. All 107,869 batches decoded byte for byte. [Read the December 2026 results and methodology](docs/benchmarks/2026-12-01-znano-v4/README.md)

## Earlier validation

The October FPGA reports cover RTL simulation, mapping and formal proofs. The December FPGA board run above executed the C codecs on a RISC-V soft core. Each report defines the system and behavior it tested.

### FPGA RTL simulation — October 2026

In October 2026, RTL simulation matched the C reference on **156 application transactions** with zero failures. The **17 original telemetry batches** compressed from **22,132 to 6,052 bytes** (72.65% weighted reduction on this supplied set). Exploratory Yosys mappings were completed for **Artix-7 and Gowin GW2A**.

These are **pre-hardware engineering results**: no FPGA board execution, timing closure, Fmax, or power measurements are claimed. The hardware decoder is not yet implemented in RTL.

**[Read the ZNano FPGA engineering report →](docs/FPGA_PREHARDWARE_2026-10-15.md)**

### Configurable FPGA encoder — October 2026 update

The configurable encoder evaluation included a **4 KiB compact encoder** (versus 32 KiB general frame memory), **11.66% fewer simulated cycles** across the 17 original telemetry lots, and **74,412 passing simulation transactions** across six configurations. The measured compression on those lots remains **72.65% weighted reduction**, with identical encoded outputs in the executed regressions.

Exploratory Artix-7 and Gowin mappings show **87.5% fewer frame-memory blocks** for the compact configuration. These results do **not** establish physical clock speed, power, or board readiness; some formal verification jobs remain incomplete due to solver timeouts.

**[Read the configurable FPGA encoder evaluation →](docs/FPGA_CONFIGURABLE_ENCODER_2026-10-15.md)**

### FPGA formal verification — October 2026

The configurable ZNano FPGA encoder has completed a decomposed formal campaign with **174/174 positive proof jobs passing**: **132 unbounded safety proofs** and **42 bounded transaction partitions**. Two intentionally faulty controls produced expected counterexamples. A fresh **936-transaction simulation replay** matched retained results; the prior 74,412-transaction regression remains separate evidence.

The proofs are **scope-limited**, not universal end-to-end equivalence. Some broader obligations remain open, and no physical FPGA timing, power, or board measurements are claimed.

**[Read the formal verification update →](docs/FPGA_FORMAL_VERIFICATION_2026-10-15.md)**

### FPGA formal verification on real telemetry frames — October 2026

The real-telemetry campaign extended scoped formal verification to **all five supplied telemetry message-width profiles** and frames of **6–40 messages**. **144/144 selected positive proof jobs passed** (68 unbounded safety jobs and 76 bounded local lemmas), alongside **3,150 passing RTL simulation transactions** on 175 real-data prefixes. Compact-fast required **11.218% fewer simulated cycles** than reference RTL on the 175 continuous-traffic cases, with identical encoded output.

The contracts are compositional and scope-limited; an integrated classification proof still times out, and no top-level C-to-RTL equivalence theorem or physical FPGA performance is claimed.

**[Read the real-telemetry formal verification report →](docs/FPGA_REAL_TELEMETRY_FORMAL_2026-10-15.md)**

### ESP32-C3 / QEMU embedded benchmark (October 2026)

In a controlled ESP-IDF / QEMU experiment on **six synthetic structured-telemetry workloads**, ZNano completed **270/270 exact round trips** and reached **76.79% byte reduction** on the tested regular-industrial 256-record batch. The linked encoder + decoder contributed **3,757 B of flash** and requested **zero dynamic memory allocations** in this test.

These are **emulated-target, workload-specific results**, not physical-board timing, energy, Wi-Fi/BLE, or customer-data-average claims. The supporting raw evidence package is not yet published in this repository.

**[Read the full ESP32-C3 benchmark report →](docs/ESP32C3_QEMU_REPORT.md)**

### Historical host benchmark — August 2026

| Metric | Published evidence |
|---|---:|
| Structured rows with exact SHA-256 recovery | **10 / 17** |
| SHA-verified incompressible control rows | **4 / 4 pass** |
| Verified structured reduction range | **23.46% – 90.85%** |
| Verified structured mean reduction | **56.32%** |
| Verified structured median reduction | **58.14%** |
| Host encode mean | **1.407 ms** |
| Host decode mean | **1.537 ms** |
| Max host RSS delta in the rerun | **64 KB** |
| MCU SDK targets represented in build artifacts | **Cortex-M0/M0+, M3, M4, M4F** |

The 15 August benchmark used **Darwin 25.5.0 arm64**, with **30 measured runs after 5 warmups** per encode/decode command. The reduction range, mean and median use the ten structured rows with exact SHA-256 recovery. [Read the August benchmark](docs/BENCHMARKS_2026-08-15.md).

## Benchmark visuals

The telemetry and footprint charts below accompany the earlier host and MCU SDK validation.

### Verified structured reduction by device

![ZNano verified structured reduction](assets/znano-verified-reduction.svg)

### Verified host throughput by device

![ZNano verified host throughput](assets/znano-verified-throughput.svg)

### Validation coverage

![ZNano validation coverage](assets/znano-validation-coverage.svg)

### MCU footprint snapshot

![ZNano MCU footprint](assets/znano-mcu-footprint.svg)

## Devices represented in the public evidence set

| Device | Domain | Public benchmark evidence |
|---|---|---|
| **HYDRUS-F06-006-WATER** | Water metering | Structured telemetry, multi-frame streams |
| **LANDIS+GYR E450** | Electricity metering | Structured telemetry, multi-frame streams |
| **NEO-M8-FW3** | GNSS / positioning | GNSS telemetry, multi-frame streams |
| **SHARKY-775-159** | Thermal energy metering | Heat-meter telemetry, multi-frame streams |

Current benchmark evidence and publication guardrails live under [`docs/`](docs/). Obsolete root-level benchmark narratives have been removed from the current branch to avoid mixing historical placeholders with the measured evidence set.

## Technology lineage: Ripple → ZNano

ZNano's origins predate the current device-agnostic benchmark suite.

An early generation of the technology was developed as a **customer-specific gas-meter telemetry POC for Ripple Metering**. That codec was designed around one known metering workload and was successfully integrated into the target environment.

The research that followed focused on a larger question: whether the principles proven on that specific workload could evolve into a reusable lossless codec that was no longer dependent on one customer, one meter, or one fixed telemetry format.

That transition — from **custom metering codec** to **device-agnostic structured-telemetry compression** — is the core technology lineage that led to ZNano.

The preserved Ripple real-data regression set still provides useful historical evidence: two functioning ZHex-lineage implementations complete **5/5 valid round-trips** on the five real/realtime cases, with **63.48% average reduction** on that historical dataset.

- [`docs/RIPPLE_TO_ZNANO.md`](docs/RIPPLE_TO_ZNANO.md) — historical POC and evolution from customer-specific to device-agnostic compression
- [`docs/RIPPLE_ZHEX_LEGACY_BENCHMARK.md`](docs/RIPPLE_ZHEX_LEGACY_BENCHMARK.md) — real-data historical regression results

The public history intentionally documents outcomes and engineering evolution without disclosing the proprietary compression mechanism.

## August host benchmark and established SDK evidence

- **Lossless round-trip** on the 10 structured rerun rows whose normalized decoded output matches the input SHA-256.
- **Lossless round-trip** on all 4 deterministic incompressible control cases in the August rerun.
- **Concatenated multi-frame processing** with 6, 10, 20, and 40-frame cases depending on dataset.
- **Decode-all stream mode** using `d 0` in the benchmark path.
- **Host timing and RSS behavior** for the CLI binary used in the August rerun.
- **SDK build artifacts and footprint measurements** for Cortex-M0/M0+, Cortex-M3, Cortex-M4 soft-float, and Cortex-M4F hard-float.
- The optimized MCU SDK implementation path is documented as using **fixed internal buffers and no dynamic allocation**; this statement does not apply to every historical/legacy source path.

## Random-access decoding

ZNano supports **random-access decoding** within a multi-frame compressed stream: an application can request one frame without first reconstructing every frame that precedes it.

Practical uses include:

- extracting one meter reading from a stored compressed batch;
- re-reading or retransmitting one frame from an addressable device log;
- decoding into a single-frame output buffer instead of rebuilding the complete stream.

Random access is an addressing capability, not a loss-tolerance feature. The compressed stream must be available in randomly readable storage or already buffered before selective decoding is requested.

The December comparison verifies individual frame recovery. Its timing figures cover encoding and decoding whole batches.

## Payload scrambling

ZNano provides an optional **payload scrambling** mode for the encoded representation. The transformation is deterministic and reversible, and the information required for reversal travels with the stream.

Typical reasons to enable it are reducing immediately visible repeated value patterns and making compressed payloads less readable during casual inspection.

**Scrambling is not encryption.** It provides no confidentiality, integrity, authentication, privacy, or compliance guarantee. It does not alter radio modulation, improve link budget or range, or provide error correction.

The current integration contract adds **one byte of stream overhead** when scrambling is enabled. Timing impact will be published from measured reruns rather than estimated.

## Important engineering boundaries

ZNano's public documentation deliberately distinguishes between **measured**, **calculated**, and **estimated / target-dependent** metrics.

- Historical validation artifacts containing failed rows are retained in the engineering documentation and are **excluded from current verified public claims**. The headline results in this README use only the SHA-verified passing evidence set.
- Incompressible pseudo-random payloads round-trip correctly in the fresh rerun but can **expand**. Applications that require a strict “never larger than input” transport guarantee need an explicit wrapper/bypass policy.
- Host CLI timing is **not** MCU runtime performance.
- Host RSS delta is **not** direct MCU RAM measurement.
- Static stack figures are profile artifacts, **not runtime peak stack measurements**.
- Bit-identical repeated encoded output has not yet been explicitly logged, so this repository does not use that as a public determinism claim.
- Payload scrambling is **not a security control**.
- Random access does **not** imply independent corruption containment or packet-loss resilience.

## MCU footprint snapshot

Measured rebuilt SDK archive totals:

| Target | Global encode + decode | Encode only | Decode only |
|---|---:|---:|---:|
| Cortex-M0/M0+ | 3295 B | 1603 B | 1039 B |
| Cortex-M3 | 3201 B | 1567 B | 1019 B |
| Cortex-M4 soft-float | 3205 B | 1567 B | 1023 B |
| Cortex-M4F hard-float | 3213 B | 1567 B | 1023 B |

Static profile harness values reported for the current evidence set:

| CPU | Flash approx | Static RAM approx | Max single-function stack |
|---|---:|---:|---:|
| Cortex-M0 | 2835 B | 428 B | 80 B |
| Cortex-M3 | 2459 B | 428 B | 56 B |
| Cortex-M4 | 2483 B | 428 B | 56 B |

These values describe the profiled build/harness and exclude caller-owned integration buffers where applicable.

## Integration model

```mermaid
flowchart LR
    A[Structured telemetry frames] --> B[ZNano encode]
    B --> C[Compressed stream]
    C --> D[Radio / network / storage]
    D --> E[ZNano decode]
    E --> F[Restored original stream]
    F --> G[Application parser / integrity check]
```

For random access, scrambling, size limits, evidence classification, CLI behavior, and the embedded SDK model, see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Documentation

- [December v4 comparison](docs/benchmarks/2026-12-01-nanov31-vs-znano-v4/README.md) — byte counts, CPU timings and exact frame recovery
- [December v4 application benchmarks](docs/benchmarks/2026-12-01-znano-v4/README.md) — four tested applications and machine-readable results
- [December v4 embedded validation](docs/benchmarks/2026-12-04-znano-v4-hardware/README.md) — Cortex-M0 emulation and physical FPGA soft-core execution
- [`docs/BENCHMARKS_2026-08-15.md`](docs/BENCHMARKS_2026-08-15.md) — historical host CLI benchmark
- [`docs/RIPPLE_TO_ZNANO.md`](docs/RIPPLE_TO_ZNANO.md) — origins in the Ripple gas-meter telemetry POC and evolution toward the current device-agnostic model
- [`docs/RIPPLE_ZHEX_LEGACY_BENCHMARK.md`](docs/RIPPLE_ZHEX_LEGACY_BENCHMARK.md) — historical real-data Ripple regression benchmark
- [`docs/PUBLIC_CLAIMS.md`](docs/PUBLIC_CLAIMS.md) — claims that are currently supportable and claims to avoid
- [`docs/MCU_PROFILE.md`](docs/MCU_PROFILE.md) — target builds, footprint, RAM/stack interpretation, and QEMU functional evidence
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — public integration and evidence model

## Public vs. private

**Public in this repository**

- benchmark methodology and evidence
- publication-safe metrics
- charts and architecture diagrams
- integration-oriented documentation
- known limitations and validation boundaries
- technology-lineage documentation that does not expose the proprietary codec mechanism

**Private / controlled distribution**

- proprietary compression core source
- protected release binaries and SDK releases
- internal test harnesses and sensitive datasets
- customer-specific integrations
- release engineering and CI/CD

## Commercial evaluation

For technical evaluation, licensing, or integration discussions:

**Zetako S.à r.l. — Luxembourg**  
[ZNano product information](https://zetako.ai/products/znano) ·
**contact@zetako.ai**

---

© Zetako. Proprietary technology. Public documentation in this repository does not grant rights to reproduce, reverse engineer, or redistribute the ZNano implementation.
