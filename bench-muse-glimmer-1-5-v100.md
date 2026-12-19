## Muse Glimmer 1.5 30B INT4 on a Tesla V100 (Volta sm_70)

Put the QAD `INT4-Q4_K` GGUF on a 32 GB V100 in a Dell R740 to see if Volta is viable for this model. Numbers, in case they're useful to other V100 owners:

**Setup**: llama.cpp `ef5421c5` (Dec 18 master), CUDA arch 70, `-ngl 99 -fa on`.

`llama-bench` (no drafter):

| test | t/s |
|---|---|
| pp512 | 865.7 ± 24.5 |
| pp2048 | 865.3 ± 4.9 |
| tg128 | 40.3 |
| tg512 | 40.2 |

**Serving with the DFlash drafter** (`-md dflash-…-INT4-Q4_K.gguf --spec-type draft-dflash --spec-draft-n-max 4 -c 131072 --swa-full`):

- decode **56–72 tok/s** in real completions (draft acceptance 53–76%, mean draft len 3.1–4.0)
- VRAM: 26–27 GB used at 131K ctx under load; KV is tiny (~4.4 GB @ 65K with `--swa-full`) — the sliding window is what makes 131K fit on one card
- prefill unchanged (~865), so long agent prompts are the bottleneck on Volta, not decode

**Notes**:
- The drafter roughly doubles usable decode speed — worth the 1.9 GB.
- `reasoning_effort` (low/medium/high/xhigh) is honored by llama.cpp both top-level and via `chat_template_kwargs`; default `xhigh` thinks a lot. There's no non-thinking build — `low` still emits a few hundred chars of reasoning.
- On this build, `--api-key` 401'd even correct `Bearer` keys (header + `X-Api-Key` both), so your mileage may vary; the lane runs keyless on a LAN.

Context: same pack on an AMD card via Vulkan measured ~45 tok/s decode / ~800 prefill, so the V100 is competitive on prefill and only pulls ahead with DFlash.
