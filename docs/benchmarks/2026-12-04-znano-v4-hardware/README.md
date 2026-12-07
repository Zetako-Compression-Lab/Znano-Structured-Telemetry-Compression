# ZNano v4 hardware tests

Zetako ran ZNano v4 on a physical Trenz CR00103 FPGA board on 4 December 2026. This report also includes the code and stack footprint of the Full and Mini codecs on an emulated Arm Cortex-M0.

## Arm Cortex-M0

We compiled the C99 codecs for Cortex-M0 Thumb with `arm-none-eabi-gcc -Os`. The Mini encoder and decoder together occupy **2,392 bytes of codec code**.

| Footprint | Full | Mini |
| --- | ---: | ---: |
| Encoder code | 7,834 B | 1,534 B |
| Decoder code | 1,846 B | 858 B |
| Peak stack, encode | 872 B | 216 B |
| Peak stack, decode or read one payload | 344 B | 168 B |

Peak stack was measured in emulation and includes the caller. The decoder figure is the higher of the whole-batch and single-payload reads. The Full decoder also calls 276 bytes of compiler division routines beyond the codec code listed above. The application supplies its own buffers. The codecs use no heap or static data.

## FPGA board run

Both C codecs ran on a VexRiscv RV32IM soft core implemented in the Lattice Certus-NX LFD2NX-40 FPGA on a Trenz CR00103-03-A board. The full run used on-chip memory at a measured processor clock of 51.21 MHz.

| Test set | Cases | Mismatches |
| --- | ---: | ---: |
| Handcrafted and generated vectors | 113 | 0 |
| Telemetry benchmark files | 16 | 0 |
| Telemetry windows of 1 to 256 payloads | 69,063 | 0 |
| Generated structured inputs and arithmetic edge cases | 60,000 | 0 |
| Damaged compressed streams | 106,368 | 0 |
| **Total** | **235,560** | **0** |

The reference used the same C sources on x86-64. Reference streams were also checked against an independently written Python model of the v4 format. The board run checked encoded lengths and CRC-32 values against the reference, decoded full batches against the original data, and checked individual payload reads. It checked all individual reads for the vectors and 16 telemetry files and sampled reads for the larger sets. It also checked compatibility between Full and Mini streams, return codes on damaged streams, and output-buffer guard bytes.

A second run on the same board at 51.19 MHz covered 5,161 cases with zero mismatches. It exercised both on-chip RAM and HyperRAM, including 16 large batches in HyperRAM. A separate memory check covered the full 8 MB of HyperRAM.

### Compression on the FPGA board

The 16 large batches contained 2,048 payloads each. The Full codec reduced their combined size by **86.5%** and Mini by **70.5%**. Reductions are weighted by raw bytes within each set.

| Test set | Raw bytes | Full output | Full reduction | Mini output | Mini reduction |
| --- | ---: | ---: | ---: | ---: | ---: |
| 16 large batches | 2,002,944 | 271,040 | 86.5% | 591,508 | 70.5% |
| 16 telemetry files | 44,068 | 11,667 | 73.5% | 19,908 | 54.8% |
| 69,063 telemetry windows | 20,724,756 | 6,812,168 | 67.1% | 8,172,569 | 60.6% |
