# Changelog

Notable changes to this project. The cards are identified by their SHA-256;
the numbers behind every statement are in [docs/measurements.md](docs/measurements.md).

## [1.0.0] - 2026-12-16

### Added

- Adapted draft card for Ternary Bonsai 2 9B on stock llama.cpp: `DFlash2-Ternary-Bonsai-2-9B-llama.cpp-Q4_K_M-TQ2_K_Q4_K-DV98304.gguf` (recommended).
- Adapted draft card for Ternary Bonsai 2 9B on stock llama.cpp: `DFlash2-Ternary-Bonsai-2-9B-llama.cpp-Q4_K_M-TQ4_K_Q4_K-DV98304.gguf`.
- The draft body is the vendor's own DFlash2 card re-quantized; the two tables are the target's `token_embd.weight` and `output.weight` unwrapped to the primal basis.
- Measured on stock b12345 against the bare target: recommended card `tau` 2.79, decode 151.2 t/s (target 130.5).
- Build code (`dflash_adapt`), tests and the measured numbers (`docs/measurements.md`).
