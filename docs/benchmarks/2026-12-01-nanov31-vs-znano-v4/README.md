# NanoV3.1 vs ZNano v4

On December 1, 2026, ZNano v4 used **43.46% fewer compressed bytes** than NanoV3.1 across the 17 batches in `Bench_Data_Nano`. On an Apple M4, v4 decoded the corpus **7.70× faster** and took **2.00× as long to encode**. Both codecs recovered **344/344 individual frames** exactly.

## Compressed size

| Device | Batches | Raw bytes | NanoV3.1 bytes | ZNano v4 bytes | Fewer bytes vs NanoV3.1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| HYDRUS-F06-006-WATER | 5 | 6,476 | 1,036 | 707 | 31.76% |
| LANDIS_GYR_E450 | 4 | 4,104 | 1,252 | 857 | 31.55% |
| NEO-M8-FW3 | 4 | 5,776 | 1,618 | 846 | 47.71% |
| SHARKY-775-159 | 4 | 5,776 | 2,146 | 1,012 | 52.84% |
| **Total** | **17** | **22,132** | **6,052** | **3,422** | **43.46%** |

ZNano v4 produced a smaller stream on every batch. The largest saving in bytes came from the 40-frame SHARKY batch, which went from 1,053 to 365 bytes. Relative to the raw input, NanoV3.1 saved 72.65% and ZNano v4 saved 84.54%. The 43.46% headline uses NanoV3.1's compressed size as its baseline.

## CPU timing

| Measurement across all 17 batches | NanoV3.1 | ZNano v4 |
| --- | ---: | ---: |
| Encoding time | 83.19 µs | 166.18 µs |
| Decoding time | 152.07 µs | 19.74 µs |
| Encoding throughput | 266 MB/s | 133 MB/s |
| Decoding throughput | 146 MB/s | 1,121 MB/s |

ZNano v4 decoded faster on every batch, with speedups from 4.04× to 14.16×. It also encoded faster on the two HYDRUS batches with 82-byte frames.

Both codecs ran in memory on the same Apple M4, compiled with Apple Clang 21 and `-O3`. For each batch and operation, the harness warmed up both codecs, alternated their measurement order and took the median of nine samples with repeated calls. The times above sum the per-batch medians. Throughput divides the total raw byte count by those times, using decimal MB. The NanoV3.1 timings include the byte-to-hex and hex-to-byte conversions required by its API.

## Exact recovery

| Check | NanoV3.1 | ZNano v4 |
| --- | ---: | ---: |
| Entire batches restored byte for byte | 17/17 | 17/17 |
| Individually extracted frames matching the input | 344/344 | 344/344 |

Both rebuilt command-line tools produced the same compressed streams and full decoded output as their benchmark adapters.

## Versions and byte accounting

- **NanoV3.1** is the corrected `nanov3_fixed` release. The compiled `nanoV3.cpp` matched the release SHA-256 recorded in the build manifest.
- **ZNano v4** used the full encoder and decoder in their default configuration. The timings above measure the CPU implementations.
- Stream sizes include codec headers and exclude transport framing. NanoV3.1 uses two hexadecimal digits per byte. Eight streams had an odd digit count and needed one trailing zero nibble. Full decoding also passed after padding.
- Three HYDRUS batches with 36-byte frames share prefixes. Each batch was measured as supplied.

## Evidence

The CSV contains one row per codec and batch, including compressed sizes, timing samples, extraction counts and SHA-256 fingerprints for the input, compressed stream and decoded output. [Per-batch results (CSV)](results.csv)

The manifest identifies the input files, compiler, build flags and source revisions by fingerprint. Build commands use portable filenames in place of workstation paths. [Build and input provenance (JSON)](provenance.json)
