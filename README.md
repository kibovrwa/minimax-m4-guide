# MiniMax M4 API quick-start

Independent notes for calling **MiniMax M4** after the 3 December 2026 release. This repository is not affiliated with MiniMax. Numbers below come from MiniMax's official blog, platform docs, the MiniMax-AI/MiniMax-M4 technical report, and the OpenRouter / Vercel AI Gateway model listings. This is not a benchmark run.

Longer endpoint, pricing, and setup notes: [minimaxm4.org/minimax-m4-api](https://minimaxm4.org/minimax-m4-api).

## Model facts

| Item | Value |
| --- | --- |
| Platform model ID | `MiniMax-M4` |
| OpenRouter / Vercel AI Gateway ID | `minimax/minimax-m4` |
| Released | 3 December 2026 |
| Total parameters | 2.74 trillion |
| Active parameters per token | 66 billion |
| Context window | 1,000,000 tokens |
| Architecture | Natively multimodal Mixture-of-Experts |
| Attention | 68 layers, all MSA2 (MiniMax Sparse Attention 2) |
| List price (platform) | $0.80 / 1M input, $3.10 / 1M output, $0.05 / 1M cached input |
| Reasoning | Always on. Official docs use `reasoning_effort` (OpenAI-compatible) or `output_config.effort` (Anthropic-compatible). Levels: `low`, `medium`, `high`, `xhigh`, `max`. Default is `max`. |
| Open weights | Announced as open-weight; weights are not downloadable yet. The official GitHub repo says they will be released soon, after safety review. |

Send `MiniMax-M4` when the base URL is the MiniMax platform. Send `minimax/minimax-m4` only on OpenRouter or Vercel AI Gateway.

A rough cost check from the list prices, not a measured run: 100,000 input tokens plus 5,000 output tokens is `$0.80 × 0.1 + $3.10 × 0.005 = $0.0955`, before cache hits. M3.1-Flash and M3 remain available on the same platform (different rates).

## 1. MiniMax API (OpenAI-compatible)

Official docs: `https://platform.minimax.io/docs/guides/text-generation`

- OpenAI-compatible `base_url`: `https://api.minimax.io/v1`
- Chat Completions URL: `https://api.minimax.io/v1/chat/completions`
- Anthropic-compatible `base_url` (the docs call this the recommended path): `https://api.minimax.io/anthropic`

Get an API key from the MiniMax platform (M Plan users use a Subscription Key). Put it in `MINIMAX_API_KEY`. Do not commit the key.

### curl

```bash
curl https://api.minimax.io/v1/chat/completions \
  -H "Authorization: Bearer $MINIMAX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MiniMax-M4",
    "reasoning_effort": "max",
    "messages": [
      {"role": "user", "content": "List three risks in this diff."}
    ]
  }'
```

### Python

```python
# pip install openai
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["MINIMAX_API_KEY"],
    base_url="https://api.minimax.io/v1",
)

resp = client.chat.completions.create(
    model="MiniMax-M4",
    reasoning_effort="max",
    messages=[{"role": "user", "content": "List three risks in this diff."}],
)
print(resp.choices[0].message.content)
```

The official docs also show an Anthropic-compatible call at `https://api.minimax.io/anthropic/v1/messages`, with `output_config: {"effort": "max"}` and a required `max_tokens` field.

## 2. OpenRouter

OpenRouter lists MiniMax as the provider, with a 1.0M context, reasoning that stays on, and native image and video understanding. Use your OpenRouter key in `OPENROUTER_API_KEY`.

### curl

```bash
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "minimax/minimax-m4",
    "messages": [
      {"role": "user", "content": "List three risks in this diff."}
    ]
  }'
```

### Python

```python
# pip install openai
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENROUTER_API_KEY"],
    base_url="https://openrouter.ai/api/v1",
)

resp = client.chat.completions.create(
    model="minimax/minimax-m4",
    messages=[{"role": "user", "content": "List three risks in this diff."}],
)
print(resp.choices[0].message.content)
```

Vercel AI Gateway uses the same model string, `minimax/minimax-m4`, and lists tool calling, text plus image input, and a 1M context.

## What this page does not claim

- No independent benchmark scores. Vendor positioning and case studies belong on the official blog and technical report.
- Throughput comparisons in vendor materials (including chip-family claims) are not rerun here.
- Weights are not ready for self-hosting today.

## Sources

- MiniMax official blog: "MiniMax M4: The Intelligence Frontier Under Compute Constraints"
- MiniMax platform docs: model invocation and pricing overview (`platform.minimax.io`)
- MiniMax-AI/MiniMax-M4 GitHub technical report
- OpenRouter model page for `minimax/minimax-m4`
- Vercel AI Gateway model page for `minimax/minimax-m4`

Companion pages: [model specs](https://minimaxm4.org/minimax-m4-model) and the [site home](https://minimaxm4.org/).
