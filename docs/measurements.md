# Measurements: Ternary Bonsai 2 9B

One machine (RTX 4070 Ti SUPER 16 GB, CUDA 13.5), December 2026; every session started from `gpu_state PASS`. Materials: English code, multilingual (Russian) code, English prose, Russian prose; 600 tokens per cell; the vendor's sampling chain for thinking mode (temperature 1.0, top_p 0.95, top_k 20, min_p 0, presence penalty 1.0, repetition penalty 1.0 over the last 64 tokens); `n_max 4`, greedy drafts. `tau` = tokens accepted per verification round. The bare target (`--no-draft`) was measured the same way in the same session. Bare target on stock b12345: 130.5 t/s (code, English 131.8, code, multilingual 128.7, prose, English 131.4, prose, multilingual 130.3). Raw tables: `card/tables.json`.

Decode cells of the recommended and the balanced card were re-shot on a clean GPU (16 December 2026, 00:30-01:00) after the first chain had run under a foreign GPU load; the tables hold the clean cells.

## Cards

| Card | Bytes | `tau` (pass 1 / pass 2) | Decode, stock b12345 | Δ pooled | Cells below the bare target |
|---|---:|---|---:|---|---|
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | 1,400,072,096 | 2.79 (2.69 / 2.88) | 151.2 t/s | +16 % | 0 of 8 |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | 1,638,459,296 | 2.80 (2.81 / 2.78) | 146.6 t/s | +12 % | 0 of 8 |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | 1,110,417,312 | 2.62 (2.61 / 2.63) | 145.1 t/s | +11 % | 3 of 8 |

## Every cell, stock b12345

| Card | Pass | Material | `tau` | Acceptance | Decode |
|---|---|---|---|---|---|
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | 2 | code, English | 3.00 | 50.1 % | 155.0 t/s |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | 2 | code, multilingual | 2.72 | 43.0 % | 147.7 t/s |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | 2 | prose, English | 2.56 | 39.1 % | 137.1 t/s |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | 2 | prose, multilingual | 2.49 | 37.2 % | 138.0 t/s |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | 1 | code, English | 3.82 | 70.7 % | 191.8 t/s |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | 1 | code, multilingual | 2.95 | 48.9 % | 162.7 t/s |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | 1 | prose, English | 2.36 | 34.2 % | 138.0 t/s |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | 1 | prose, multilingual | 2.41 | 35.4 % | 139.5 t/s |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | 2 | code, English | 2.93 | 48.3 % | 158.9 t/s |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | 2 | code, multilingual | 2.92 | 48.2 % | 154.4 t/s |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | 2 | prose, English | 2.68 | 42.3 % | 132.4 t/s |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | 2 | prose, multilingual | 2.73 | 43.4 % | 145.2 t/s |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | 1 | code, English | 3.40 | 60.1 % | 175.7 t/s |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | 1 | code, multilingual | 2.64 | 41.2 % | 129.0 t/s |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | 1 | prose, English | 2.56 | 39.1 % | 139.8 t/s |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | 1 | prose, multilingual | 2.53 | 38.5 % | 137.6 t/s |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | 2 | code, English | 3.04 | 51.2 % | 164.4 t/s |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | 2 | code, multilingual | 2.88 | 47.2 % | 162.1 t/s |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | 2 | prose, English | 2.38 | 34.6 % | 138.5 t/s |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | 2 | prose, multilingual | 2.12 | 28.2 % | 127.7 t/s |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | 1 | code, English | 3.54 | 63.7 % | 175.6 t/s |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | 1 | code, multilingual | 2.35 | 33.8 % | 139.1 t/s |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | 1 | prose, English | 2.34 | 33.6 % | 123.4 t/s |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | 1 | prose, multilingual | 2.30 | 32.5 % | 130.3 t/s |

## By material (mean of the cells above)

| Card | code, English | code, multilingual | prose, English | prose, multilingual |
|---|---|---|---|---|
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | `tau` 3.41, 173.4 t/s (+32 %) | `tau` 2.83, 155.2 t/s (+21 %) | `tau` 2.46, 137.6 t/s (+5 %) | `tau` 2.45, 138.8 t/s (+6 %) |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | `tau` 3.17, 167.3 t/s (+27 %) | `tau` 2.78, 141.7 t/s (+10 %) | `tau` 2.62, 136.1 t/s (+4 %) | `tau` 2.63, 141.4 t/s (+8 %) |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | `tau` 3.29, 170.0 t/s (+29 %) | `tau` 2.62, 150.6 t/s (+17 %) | `tau` 2.36, 130.9 t/s (-0 %) | `tau` 2.21, 129.0 t/s (-1 %) |

## Other builds (one cell per material, order of magnitude only)

| Card | Build | Cell | Decode | `tau` |
|---|---|---|---|---|
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | Unsloth's b12966 | code, English | 190.0 t/s | 3.54 |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | Unsloth's b12966 | prose, multilingual | 133.7 t/s | 2.47 |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | mainline b13304 | code, English | 119.4 t/s | 3.13 |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | mainline b13304 | prose, multilingual | 95.2 t/s | 2.37 |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | Unsloth's b12966 | code, English | 164.0 t/s | 3.74 |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | Unsloth's b12966 | prose, multilingual | 126.0 t/s | 2.58 |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | mainline b13304 | code, English | 128.7 t/s | 3.17 |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | mainline b13304 | prose, multilingual | 112.4 t/s | 2.60 |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | Unsloth's b12966 | code, English | 207.3 t/s | 3.70 |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | Unsloth's b12966 | prose, multilingual | 141.7 t/s | 2.44 |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | mainline b13304 | code, English | 156.4 t/s | 3.65 |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | mainline b13304 | prose, multilingual | 107.0 t/s | 2.20 |

## Load facts (as the loader reports them)

| Card | Build | Gates | Target layers on GPU | Draft layers on GPU | VRAM used / free (MiB) | Draft VRAM / host (MiB) | Build id |
|---|---|---|---|---|---|---|---|
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | stock b12345 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 33/33 | 7/7 | 10417 / 5647 | 1006.49 / 318.28 | 12345 (2a4daf0e0) |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | Unsloth's b12966 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 33/33 | 7/7 | 9995 / 6069 | 1006.49 / 318.28 | 12966 (8c5da94e7) |
| `Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` | mainline b13304 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 33/33 | 7/7 | 10632 / 5432 | 1006.49 / 318.28 | 13304 (2dbf557c4) |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | stock b12345 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 33/33 | 7/7 | 11031 / 5033 | 1006.49 / 545.62 | 12345 (2a4daf0e0) |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | Unsloth's b12966 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 33/33 | 7/7 | 10019 / 6045 | 1006.49 / 545.62 | 12966 (8c5da94e7) |
| `Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | mainline b13304 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 33/33 | 7/7 | 10669 / 5395 | 1006.49 / 545.62 | 13304 (2dbf557c4) |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | stock b12345 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 33/33 | 7/7 | 10795 / 5269 | 730.25 / 318.28 | 12345 (2a4daf0e0) |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | Unsloth's b12966 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 33/33 | 7/7 | 9660 / 6404 | 730.25 / 318.28 | 12966 (8c5da94e7) |
| `Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf` | mainline b13304 | VALID: G1=ok G2=ok G3=ok G4=ok G5=na G11=ok G12=ok | 33/33 | 7/7 | 10372 / 5692 | 730.25 / 318.28 | 13304 (2dbf557c4) |

## Lossless (greedy, stock b12345, pair against the bare target)

`Q4_K_M-TQ2_K_Q4_K-DV98304.gguf`:
- NEAR-TIE en-code: общий префикс 725 симв. (~181 токенов), длины 1639/1630
- NEAR-TIE en-code-2: общий префикс 276 симв. (~69 токенов), длины 1535/1501
- NEAR-TIE ru-code: общий префикс 688 симв. (~172 токенов), длины 1360/1443
- NEAR-TIE en-prose: общий префикс 442 симв. (~110 токенов), длины 1715/1736
- NEAR-TIE ru-prose: общий префикс 1605 симв. (~401 токенов), длины 1681/1684
- NEAR-TIE ru-prose-2: общий префикс 449 симв. (~112 токенов), длины 1771/1817
- LOSSLESS: совпало 0/6 []; почти-ничья 6; ранние расхождения 0

`Q4_K_M-TQ4_K_Q4_K-DV98304.gguf`:
- NEAR-TIE en-code: общий префикс 725 симв. (~181 токенов), длины 1639/1630
- NEAR-TIE en-code-2: общий префикс 276 симв. (~69 токенов), длины 1535/1501
- NEAR-TIE ru-code: общий префикс 688 симв. (~172 токенов), длины 1360/1443
- NEAR-TIE en-prose: общий префикс 442 симв. (~110 токенов), длины 1715/1736
- NEAR-TIE ru-prose: общий префикс 1605 симв. (~401 токенов), длины 1681/1684
- NEAR-TIE ru-prose-2: общий префикс 449 симв. (~112 токенов), длины 1771/1817
- LOSSLESS: совпало 0/6 []; почти-ничья 6; ранние расхождения 0

`Q3_K_M-TQ2_K_TQ2_K-DV98304.gguf`:
- NEAR-TIE en-code: общий префикс 725 симв. (~181 токенов), длины 1639/1630
- NEAR-TIE en-code-2: общий префикс 276 симв. (~69 токенов), длины 1535/1501
- NEAR-TIE ru-code: общий префикс 688 симв. (~172 токенов), длины 1360/1443
- NEAR-TIE en-prose: общий префикс 442 симв. (~110 токенов), длины 1715/1736
- NEAR-TIE ru-prose: общий префикс 1605 симв. (~401 токенов), длины 1681/1684
- NEAR-TIE ru-prose-2: общий префикс 449 симв. (~112 токенов), длины 1771/1817
- LOSSLESS: совпало 0/6 []; почти-ничья 6; ранние расхождения 0
