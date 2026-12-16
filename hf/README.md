---
license: apache-2.0
library_name: llama.cpp
pipeline_tag: text-generation
base_model: prism-ml/Ternary-Bonsai-2-9B-gguf
base_model_relation: adapter
tags:
- gguf
- llama.cpp
- llama-cpp
- dflash
- dflash2
- speculative-decoding
- draft-model
- ternary
- bonsai
- prismml
- hadamard
- multilingual
- qwen3.5
- 9B
---

# DFlash2 draft for Ternary Bonsai 2 9B on llama.cpp and its forks

<div align="center"><sub>No sponsor, no funding: this project runs on likes alone. If this card helped, tap <b>♥</b> on the Hub.</sub></div>

**A DFlash2 draft model adapted to draft for [Ternary Bonsai 2 9B](https://huggingface.co/prism-ml/Ternary-Bonsai-2-9B-gguf), bringing speculative decoding to the ternary target on unpatched llama.cpp while preserving the target's outputs.**

Because the fix lives in the card and not in the engine, nothing in it is specific to one build: the card is made for llama.cpp and for the builds derived from it, and none of them needs a patch of its own. It loads and drafts on stock llama.cpp (b12345), on the mainline build b13304 and on Unsloth's build `b12966-mix-034de92` (and the `PTQ1_0` file of the target on main13304) (see [Running on other builds](#running-on-other-builds)).

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)
[![llama.cpp](https://img.shields.io/badge/runtime-llama.cpp%20%2B%20forks-green)](https://github.com/ggml-org/llama.cpp)
[![GGUF](https://img.shields.io/badge/format-GGUF-lightgrey)](https://huggingface.co/docs/hub/gguf)
[![Target](https://img.shields.io/badge/target-Ternary%20Bonsai%202%209B-orange)](https://huggingface.co/prism-ml/Ternary-Bonsai-2-9B-gguf)
[![Code](https://img.shields.io/badge/build%20code-GitHub-black)](https://github.com/vmfu/DFlash2-Ternary-Bonsai-2-9B-llama.cpp)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhuggingface.co%2Fapi%2Fmodels%2FARRANCORE%2FDFlash2-Ternary-Bonsai-2-9B-llama.cpp&query=%24.downloads&label=downloads&color=yellow)](https://huggingface.co/ARRANCORE/DFlash2-Ternary-Bonsai-2-9B-llama.cpp?tab=downloads)

Draft backbone: **Ternary-Bonsai-2-9B-DFlash2 (vendor draft, 6 layers)** by [Prism ML](https://huggingface.co/prism-ml/Ternary-Bonsai-2-9B-gguf) (about 0.8B parameters) · Target: **Ternary Bonsai 2 9B, Q2_0** by [Prism ML](https://huggingface.co/prism-ml) · Runtime: **llama.cpp**, stock (tested on b12345 and b13304) and derived builds (tested on Unsloth's `b12966-mix-034de92`) · Build code and measurements: [GitHub](https://github.com/vmfu/DFlash2-Ternary-Bonsai-2-9B-llama.cpp) · [Model page](https://huggingface.co/ARRANCORE/DFlash2-Ternary-Bonsai-2-9B-llama.cpp)

## The problem

Ternary Bonsai 2 9B is a *Hadamard-latent* model: llama.cpp loads its token embedding table rotated and every weight that reads the residual stream folded (`prism.hadamard`, version 1 here). The target restores the primal basis inside its own graph, right after the embedding lookup.

![The target graph, the broken draft and the adapted draft](diagrams/problem.svg)

A DFlash2 draft has no embedding table and no output head of its own. It borrows both from the target and uses them as they are. On a Hadamard-latent target that means rotated embedding rows and a folded head, so every drafted token is rejected. On this target the vendor's own DFlash2 card needs the PrismML fork (its README says so); on stock llama.cpp a borrowing draft reads rotated embedding rows and a folded head, so every drafted token is rejected — measured as 0 of 4,772 on the sibling Bonsai 2 27B.

There are two independent gaps, as on every `prism.hadamard` target measured so far: fixing only the embedding still yields zero acceptance, because the borrowed head is folded. The fix is the same as for the Bonsai 2.5 and Bonsai 2 27B cards: ship both tables in the primal basis inside the card.

## Which targets need this card

Not every model tagged *Hadamard* needs an adapted draft. The test is in the GGUF header of the target (`prism.hadamard.*` keys), and it has three outcomes:

| What the header says | What a borrowing draft sees | Needs this card? |
|---|---|---|
| `prism.hadamard.version = 1`, `inverse_weight_names` holds `token_embd.weight`, and `output.weight` is in `weight_names` | rotated embedding rows **and** a folded head | **yes — both tables** (block size 4096) |
| `prism.hadamard.version = 2` with `tied_output = true` (no `output.weight` in the file) | rotated embedding rows; the head *is* the rotated table | **yes — an embedding table and a head of its own**  |
| only block weights folded (`weight_names` without the tables, no `inverse_weight_names`) | primal tables, usable as they are | no — a stock full-vocabulary draft works |

Fixing only the embedding is not enough on a target of the first kind: the borrowed head stays folded and acceptance stays at zero. The fix lives in the card, never in the engine: the two tensors are optional in the DFlash architecture, so a card that carries them in the primal basis loads on stock llama.cpp and on the builds derived from it.

## What is in this repository

2 adapted draft cards. Each one is the target's own DFlash2 draft body (the one the vendor ships for it, re-quantized to 4 bits or below) plus two tensors in the primal basis: `token_embd.weight` and `output.weight`, unwrapped from this target's tables. Both are optional tensors of the DFlash architecture, so llama.cpp uses them instead of borrowing. The variants differ in the table quantizations and in the size of the draft vocabulary; the body is the same in all of them.

| File | Embedding table | Head table | Size | Draft vocabulary | Draft in VRAM | Draft in host RAM | Window on a 16 GB GPU* |
|---|---|---|---|---|---|---|---|
| `DFlash2-Ternary-Bonsai-2-9B-llama.cpp-Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` (recommended) | Q2_K (318 MiB) | Q4_K, 98,304 rows (216 MiB) | 1.30 GiB | 98,304 tokens¹ | 1006 MiB | 318 MiB | not measured* |
| `DFlash2-Ternary-Bonsai-2-9B-llama.cpp-Q4_K_M-TQ4_K_Q4_K-DV98304.gguf` | Q4_K (546 MiB) | Q4_K, 98,304 rows (216 MiB) | 1.53 GiB | 98,304 tokens¹ | 1006 MiB | 546 MiB | not measured* |

\* window sizes were not measured for this target. VRAM free after load at the test context with a q8_0 cache: 5647 MiB with the compact card, 5033 MiB with the balanced card; the bare target takes about 3,644 MiB.

¹ The cards marked so carry a **reduced draft vocabulary**: the head has 98,304 rows and a `d2t` table maps them to the target's token ids (the list published by kristobalus for Bonsai 2, Apache 2.0; the tokenizers of Qwen3.5 and Qwen3.8 share it). A token outside this list is never drafted. Long material with rare tokens was not measured.

SHA-256:

```
39f21437d2fc9572ce30ceb99a1194f3a2659ed4ef4da96fc2fcb57065944d7b  ...-Q4_K_M-TQ2_K_Q4_K-DV98304.gguf
67335a7bb6cb61c577806205841347a935269860111e8c91b303a4d5952c5335  ...-Q4_K_M-TQ4_K_Q4_K-DV98304.gguf
```

## What takes memory

A draft card has three parts, and two of them occupy VRAM:

| Part | Where it lives | Why |
|---|---|---|
| Draft body: 6 layers and the candidate selector, about 800 MiB | VRAM | Runs on the GPU at every draft step |
| Head (`output.weight`) | VRAM | Read in full at every draft step; its size sets the VRAM cost and the window |
| Embedding (`token_embd.weight`) | Host memory (pinned) | One row is read per token, so llama.cpp keeps it out of VRAM; it counts against system RAM only |

Per card, as reported by the server at load time:

| Card | Draft body, VRAM | Head, VRAM | Embedding, host RAM | VRAM total | Host RAM total |
|---|---|---|---|---|---|
| Compact (Q4_K body, Q2_K embedding, Q4_K head on 98,304 tokens) — recommended | 790 MiB | 216 MiB | 318 MiB | 1006 MiB | 318 MiB |
| Balanced (Q4_K body, Q4_K embedding, Q4_K head on 98,304 tokens) | 790 MiB | 216 MiB | 546 MiB | 1006 MiB | 546 MiB |

For reference: the target alone takes 3,644 MiB of VRAM (the `Q2_0` file; the `PTQ1_0` file of this target loaded on mainline b13304 but stayed in system memory and decoded at about 1 t/s on our machine, so we did not use it).

## Quick start

Requirements: a llama.cpp build, stock or derived, with the Hadamard activation runtime (release [b11556](https://github.com/ggml-org/llama.cpp/releases/tag/b11556) or newer, which the Q2_0 target needs anyway) and DFlash2 draft support. Tested on stock b12345, Unsloth's `b12966-mix-034de92`, mainline b13304, CUDA 13.5, RTX 4070 Ti SUPER 16 GB. The `Q2_0` file is the one that runs on stock llama.cpp (release b11556 or newer); `PTQ1_0` needs a build from 14 December 2026 or newer, `PQ2_0` only the PrismML fork.

Use the **base** target file, `Ternary-Bonsai-2-9B-Q2_0.gguf`.

```bash
huggingface-cli download ARRANCORE/DFlash2-Ternary-Bonsai-2-9B-llama.cpp \
    DFlash2-Ternary-Bonsai-2-9B-llama.cpp-Q4_K_M-TQ2_K_Q4_K-DV98304.gguf --local-dir .
huggingface-cli download prism-ml/Ternary-Bonsai-2-9B-gguf Ternary-Bonsai-2-9B-Q2_0.gguf --local-dir .
```

```bash
llama-server -m Ternary-Bonsai-2-9B-Q2_0.gguf \
  --model-draft DFlash2-Ternary-Bonsai-2-9B-llama.cpp-Q4_K_M-TQ2_K_Q4_K-DV98304.gguf \
  --spec-type draft-dflash --spec-draft-n-max 4 --spec-draft-p-min 0 --spec-draft-n-cpu-moe 0 \
  -fa on -b 1024 -np 1 -jinja --metrics \
  -c 8192 -ctk q8_0 -ctv q8_0 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 --presence-penalty 1.0 --repeat-penalty 1.0 \
  --host 127.0.0.1 --port 1234
```

The server reads the reduced vocabulary from the card's `d2t` tensor and logs `DFlash using d2t mapping (draft_vocab_size = 98304)`; no extra flag is needed.

For the largest window, drop `-c` and the q8 cache flags and add `-ctk q4_0 -ctv q4_0 -ub 256 --spec-draft-n-ubatch 64`; the server then picks the context that fits. Check the log (run with `-lv 4`) for `offloaded all layers`: with a window that does not fit, the server silently moves layers to the CPU and decode collapses.

Sampling follows the vendor's recommended thinking-mode chain (temperature 1.0, top_p 0.95, top_k 20, min_p 0, presence_penalty 1.0, repetition_penalty 1.0 over the last 64 tokens); llama.cpp defaults to `min_p 0.05`, pass `--min-p 0`.

## How it works

The target stores an embedding row rotated and restores it in its graph as `h = signs ⊙ (H z)`, where `H` is the normalized Sylvester–Walsh–Hadamard transform applied per block of 4096 along the last axis and `signs` is a ±1 vector of the embedding width. The folded head obeys the same relation along its input axis: `W_primal[i, v] = signs[i] · (H W_folded)[i, v]`. The card was built from the `prism.hadamard` metadata of the target file; the build checks the unwrapping algebraically before writing (re-wrapping the unwrapped rows gives the stored rows with cosine 1.0000000, the head relation holds with cosine 1.000000), and the result is checked on the lane: with greedy decoding the pair reproduces the bare target's text (see [Lossless](#lossless)).

![From the target's tables to the validated card](diagrams/pipeline.svg)

Everything is offline. The target file is not modified. The build code is in the [GitHub repository](https://github.com/vmfu/DFlash2-Ternary-Bonsai-2-9B-llama.cpp) (`dflash_adapt.build`); the exact inputs of every card are recorded in its `card/build.json`.

## Tokens per verification round

A draft card is judged by **`tau`**: the number of tokens the target emits per verification round. 1.00 means no speculation. `tau` is a property of the draft and of the material, not of the GPU, and it is the quantity to compare between draft cards. Its ceiling is `n_max + 1`: 5 for these cards (`n_max 4`). The share of drafted tokens that gets accepted is not comparable between drafts with different `n_max`, so it is not the headline number.

The vendor ships no MTP head for this target that would run on stock llama.cpp (its `-MTP` files are `PQ2_0`, PrismML fork only), so the reference here is the bare target (`--no-draft`) and the cards are compared with each other. All rows come from one session, same prompts, same sampling chain, two server restarts per configuration.

| Configuration | Code, English | Code, multilingual | Prose, English | Prose, multilingual | All cells |
|---|---|---|---|---|---|
| Bare target (no speculation) | – | – | – | – | 1.00 |
| Compact (Q4_K body, Q2_K embedding, Q4_K head on 98,304 tokens) | 3.41 (n=2, 3.00–3.82) | 2.83 (n=2, 2.72–2.95) | 2.46 (n=2, 2.36–2.56) | 2.45 (n=2, 2.41–2.49) | **2.79** (n=8) |
| Balanced (Q4_K body, Q4_K embedding, Q4_K head on 98,304 tokens) | 3.17 (n=2, 2.93–3.40) | 2.78 (n=2, 2.64–2.92) | 2.62 (n=2, 2.56–2.68) | 2.63 (n=2, 2.53–2.73) | **2.80** (n=8) |

**Mean decode speed of the same cells (t/s, RTX 4070 Ti SUPER, stock b12345, 8k context):**

| Bare target | Compact | Balanced |
|---|---|---|
| 130.5 | 151.2 | 146.6 |

What this says:

- **Compact (Q4_K body, Q2_K embedding, Q4_K head on 98,304 tokens):** `tau` 2.79 (restarts 2.69 / 2.88), decode 151.2 t/s = +16 % against the bare target; at least +10 % decode in 2 of 4 materials; 0 of 8 cells below the target. Decode by material against the bare target: code, english +32 %; code, multilingual +21 %; prose, english +5 %; prose, multilingual +6 %. `tau` by material: code, english 3.41; code, multilingual 2.83; prose, english 2.46; prose, multilingual 2.45.
- **Balanced (Q4_K body, Q4_K embedding, Q4_K head on 98,304 tokens):** `tau` 2.80 (restarts 2.81 / 2.78), decode 146.6 t/s = +12 % against the bare target; at least +10 % decode in 2 of 4 materials; 0 of 8 cells below the target. Decode by material against the bare target: code, english +27 %; code, multilingual +10 %; prose, english +4 %; prose, multilingual +8 %. `tau` by material: code, english 3.17; code, multilingual 2.78; prose, english 2.62; prose, multilingual 2.63.
- **Smaller against larger:** the recommended card is the smallest one whose `tau` stays within 3 % of the best passing card (best 2.80, recommended 2.79); the other published variant is there for a different taste in table quantization.
- `tau` moves a lot between sampled runs (prose with thinking on sits near 2), so single cells mean little: read the agreement between the two restarts.

Decode speed follows from `tau` and from round costs that depend on the GPU and on the engine build, the decode tables above are one machine's numbers; in passing, on stock b12345 a verification round of the recommended card cost about 2.4 single-token steps of this target (`tau` 2.79 bought +16 % decode), so a draft pays only when `tau` is above that mark.

## Tested with

The tables of these cards are the target's own `token_embd.weight` and `output.weight`, unwrapped (byte-identical in every file that keeps them). Files that carry these tables unchanged can take the cards as they are:

| File | Same tables | Checked on a lane |
|---|---|---|
| `prism-ml/Ternary-Bonsai-2-9B-gguf/Ternary-Bonsai-2-9B-Q2_0.gguf` | yes (reference) | these cards' numbers |
| `suryatmodulus/Ternary-Bonsai-2-9B-gguf` and `zenlm/zen6-nano-9b` — byte-identical mirrors of the vendor `Q2_0` file (same SHA-256) | byte-identical | no (not lane-tested) |
| `webbrain-one/openbonsai-qwen-3.5-9b`, `korokoboom/Bonsai-2-9b-Shakespeare-SFT` — same tables by SHA-256 of the raw tensors, `PTQ1_0` files (mainline from 14 December 2026); not lane-tested | by SHA-256 | no (not lane-tested) |

Not covered: `Ternary-Bonsai-2-4B`/`-2B` (version-2 targets with tied heads — separate cards), `Ternary-Bonsai-2.5` and Bonsai 2 27B (other families).

## Running on other builds

Nothing in the card is specific to one engine. Each build below loaded the pair with every layer of the target and of the draft on the GPU and reported the draft as initialized. VRAM free after load at the test context with a q8_0 cache, as the loader reports it:

| Build | Compact | Balanced |
|---|---|---|
| stock b12345 | 5647 MiB | 5033 MiB |
| Unsloth's `b12966-mix-034de92` | 6069 MiB | 6045 MiB |
| mainline b13304 | 5432 MiB | 5395 MiB |

One probe per material on the newer builds (temperature 1.0, 600 tokens, thinking on; a single cell, so for the order of magnitude only):

| Build | Compact: code EN / prose RU | Balanced: code EN / prose RU |
|---|---|---|
| Unsloth's `b12966-mix-034de92` | 190.0/133.7 t/s (`tau` 3.54/2.47) | 164.0/126.0 t/s (`tau` 3.74/2.58) |
| mainline b13304 | 119.4/95.2 t/s (`tau` 3.13/2.37) | 128.7/112.4 t/s (`tau` 3.17/2.60) |

## Lossless

The draft never changes what the target computes. With greedy decoding on 6 prompts the pair and the bare target walked together for 69–401 tokens on every prompt and parted only at a near-tie — a position where the target scores several tokens almost equally and the batched verification settles on the other one (no early divergences, no mismatches). This is the same class as the published Bonsai 2 27B and Bonsai 2.5 cards (exact on some prompts, near-tie later on the rest). All published variants gave the same result.

## Limitations and gotchas

- **The gain is not guaranteed: it depends on `tau`.** A draft pays only when `tau` exceeds the cost of a round; watch `tau` in `/metrics` on your own material. With thinking on, prose sits near that mark (2.36–3.82 for the recommended card).
- **Cards with a reduced vocabulary draft from 98,304 tokens only.** Tokens outside the list are never proposed; long material was not measured.
- **A window that does not fit fails silently.** Newer llama.cpp servers fit layers to free memory: check the `offloaded … layers` line in the log (run with `-lv 4`).
- **Use `--spec-draft-n-max 4 --spec-draft-p-min 0`** (the cards' profile).
- **Other builds derived from llama.cpp are untested.** The cards ask nothing of them beyond DFlash2 draft support and the Hadamard runtime; reports are welcome.
- **Do not switch `enable_thinking` between requests of one conversation** — the chat template changes from its first token, which costs a full re-prefill.
- The first request after a server start is slower.
- All numbers come from one machine in one session (December 2026). Treat them as a starting point, not as a settled result.

## Acknowledgements

- **[Prism ML](https://huggingface.co/prism-ml)** for [Ternary Bonsai 2 9B](https://huggingface.co/prism-ml/Ternary-Bonsai-2-9B-gguf), its DFlash2 draft, the prism.hadamard format and its llama.cpp runtime ([PrismML-Eng](https://github.com/PrismML-Eng)). Created using Bonsai by Prism ML.
- **[Inco AI](https://huggingface.co/incoai)** for [DFlash 2](https://inco.ai/blog/dflash2/), and Jian Chen, Yesheng Liang and Zhijian Liu for the original DFlash paper.
- **[Qwen](https://huggingface.co/Qwen)** (Alibaba Cloud) for Qwen3.5, the ancestor of the target.
- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** contributors for the runtime, gguf-py and llama-quantize, which encoded the tables.
- **kristobalus** for the draft vocabulary order used by the reduced-vocabulary cards (Apache 2.0).

## License

Apache 2.0. The draft body derives from the vendor's DFlash2 card in [prism-ml/Ternary-Bonsai-2-9B-gguf](https://huggingface.co/prism-ml/Ternary-Bonsai-2-9B-gguf) (Apache 2.0); the added tables are derived from the same file (see its NOTICE.txt for upstream attribution); the draft vocabulary order derives from `kristobalus/Ternary-Bonsai-2-27B-DFlash2-dv98304-GGUF` (Apache 2.0). See `NOTICE.txt`.
