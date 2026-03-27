# Caliptra Entropy Source

NIST SP 800-90B compliant entropy source from the [CHIPS Alliance Caliptra Root of Trust](https://github.com/chipsalliance/caliptra-rtl).

## Features

- **Output**: 384-bit entropy seeds for CSRNG
- **Health tests**: 5 parallel NIST SP 800-90B tests (RepCnt, RepCntS, Adaptive Proportion, Markov, Bucket)
- **Conditioning**: SHA-3 (Keccak) for FIPS-compliant entropy compression
- **Modes**: FIPS (SHA-3 conditioned), Bypass (raw), FW Override (software-injected)
- **Bus**: AHB-Lite slave (64-bit data, 32-bit address)
- **RNG input**: 4-bit raw entropy from AST RNG
- **Alerts**: Recovery (health test failures) and fatal (integrity errors)
- **Interrupts**: 4 (entropy_valid, health_test_failed, observe_fifo_ready, fatal_err)
- **Security**: Sparse FSM encoding, redundant counters, bus integrity checking

## Architecture

```
entropy_src (AHB-Lite wrapper)
├── entropy_src_core (processing pipeline)
│   ├── entropy_src_repcnt_ht (repetitive count per-bit)
│   ├── entropy_src_repcnts_ht (repetitive count symbol)
│   ├── entropy_src_adaptp_ht (adaptive proportion)
│   ├── entropy_src_markov_ht (Markov transition)
│   ├── entropy_src_bucket_ht (histogram/bucket)
│   ├── entropy_src_main_sm (20-state pipeline FSM)
│   ├── SHA-3 conditioning (via KMAC)
│   └── entropy_src_watermark_reg / cntr_reg (monitoring)
└── entropy_src_reg_top (register interface)
```

## Upstream

Extracted from [chipsalliance/caliptra-rtl](https://github.com/chipsalliance/caliptra-rtl) `src/entropy_src`. See `upstream.yaml` for commit tracking.

## License

Apache-2.0 — see [LICENSE](LICENSE).
