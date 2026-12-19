# GPU Benchmarks

Real-world llama.cpp / LLM benchmark notes from our homelab (Dell R740 + assorted cards).
One file per benchmark; newest first.

| Bench | Date | Hardware | Notes |
|---|---|---|---|
| [Muse Glimmer 1.5 30B INT4](bench-muse-glimmer-1-5-v100.md) | 2026-12-19 | Tesla V100-32GB (sm_70) | pp ~865 tok/s; decode 40 raw, **56–72 with DFlash drafter**; 131K ctx fits one card |

Reference points measured on the same rig family: NemoChonk Nano Q4_K_M on 2×V100 (prefill ~680, decode 42 at 185K depth); Muse Glimmer same pack on AMD via Vulkan (decode ~45, prefill ~800).
