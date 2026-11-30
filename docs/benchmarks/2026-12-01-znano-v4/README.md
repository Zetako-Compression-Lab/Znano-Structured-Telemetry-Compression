# ZNano v4 application benchmarks

On December 1, 2026, ZNano v4 compressed and decoded 107,869 batches of satellite, drone, metering and maritime telemetry. Every decoded batch matched its input byte for byte.

## Satellites

**58.9% fewer bytes** across 303,493 observations from nine OPS-SAT telemetry channels. The 51,448 batches took 7,445,534 bytes in their original binary format and 3,059,781 bytes with ZNano v4. Both totals include the telemetry schema and batch headers.

## Drones

**38.0% fewer bytes** across 312,622 readings from KIOS and Carnegie Mellon University (CMU). The 52,190 batches took 90,570,550 bytes before compression and 56,123,740 bytes with ZNano v4. The combined percentage weights each dataset by its original byte size.

| Dataset | Readings | Raw bytes | ZNano v4 bytes |
| --- | ---: | ---: | ---: |
| KIOS, all 32 fields | 54,726 | 10,184,508 | 4,738,547 |
| CMU, all 28 fields with exact decimal values | 257,896 | 80,386,042 | 51,385,193 |

## Smart metering

**84.3% fewer bytes** across 268 readings from HYDRUS water meters, LANDIS+GYR electricity meters and SHARKY heat meters. The 13 original batches took 16,356 bytes before compression and 2,576 bytes with ZNano v4. These figures measure payload sizes before transport framing.

## Maritime

**79.5% fewer bytes** across 20,000 Automatic Identification System (AIS) messages from the Danish vessel tracking dataset. The 4,218 batches took 5,388,065 bytes in the original binary format and 1,105,199 bytes with ZNano v4. Both totals include the schema and batch envelopes.

## How the figures were measured

The benchmark used the full ZNano v4 encoder and decoder in their default configuration. For each application, the average reduction is `100 × (1 − total compressed bytes / total raw bytes)`. The reference is the original binary representation of the readings.

The satellite, drone and maritime replays kept the original batch boundaries. Each batch had six slots. In partial batches, the encoder input repeated the last valid reading to fill the remaining slots. The drone raw byte counts include those padded slots. Satellite and maritime raw byte counts include only valid records plus framing. The meters kept their original batch sizes.

The machine-readable results contain byte counts and reconstruction checks for each corpus, along with the SHA-256 fingerprints of the codec sources and the executable used for cross-checks. [Download results (JSON)](results.json)
