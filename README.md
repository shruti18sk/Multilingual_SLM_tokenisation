# Multilingual Small LLMs: Tokenization Efficiency across Hindi, Korean and English

Early-stage experiments for a research study on optimising multilingual small language models (SLMs) for resource-constrained devices. This repo currently covers **Stage 1: tokenization efficiency**. Stage 2 (quantization) is planned.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shruti18sk/Multilingual_SLM_tokenisation/blob/main/multilingual_slm_tokenisation.ipynb)

---

# Motivation

Small LLMs are attractive for on-device use, but the number of tokens needed to encode the same sentence varies a lot by language. More tokens means more compute, memory and latency per sentence. This repo measures that gap for Hindi and Korean relative to English.

---

# Method

- **Data:** FLORES-200 devtest, first 300 parallel sentences in English (`eng_Latn`), Hindi (`hin_Deva`) and Korean (`kor_Hang`).
- **Models (tokenizers only):** Qwen2.5-1.5B, SmolLM2-1.7B, TinyLlama-1.1B-Chat.
- **Metrics:**
  - **Parity ratio** = tokens(language) / tokens(English) per sentence, averaged (95% bootstrap CI, 2000 resamples). This is the primary metric.
  - **Bytes per token** and **fertility** (tokens per whitespace word). Fertility is not comparable across languages (Korean spacing differs), so it is reported as secondary.

---

# Results (n = 300)

| Model | Hindi parity (95% CI) | Korean parity (95% CI) |
|---|---|---|
| Qwen2.5-1.5B | 4.40x (4.30-4.51) | 1.71x (1.68-1.75) |
| TinyLlama-1.1B-Chat | 4.55x (4.45-4.66) | 3.23x (3.16-3.30) |
| SmolLM2-1.7B | 5.09x (4.98-5.22) | 4.83x (4.73-4.94) |

![Tokenization parity](results/parity_plot.png)

### Bytes per token (higher = more efficient)

| Model | English | Hindi | Korean |
|---|---|---|---|
| Qwen2.5-1.5B | 4.76 | 2.77 | 3.41 |
| TinyLlama-1.1B-Chat | 4.19 | 2.36 | 1.59 |
| SmolLM2-1.7B | 4.69 | 2.36 | 1.19 |

![Tokenizer efficiency by language](results/bytes_per_token_plot.png)

### Full results (`token_ratio.csv`)

| Model | Lang | Parity | CI low | CI high | Fertility | Bytes/token | Avg tokens |
|---|---|---|---|---|---|---|---|
| Qwen2.5-1.5B | en | 1.00 | 1.00 | 1.00 | 1.32 | 4.76 | 27.53 |
| Qwen2.5-1.5B | hi | 4.40 | 4.30 | 4.51 | 4.76 | 2.77 | 119.05 |
| Qwen2.5-1.5B | ko | 1.71 | 1.68 | 1.75 | 3.13 | 3.41 | 46.49 |
| SmolLM2-1.7B | en | 1.00 | 1.00 | 1.00 | 1.34 | 4.69 | 27.98 |
| SmolLM2-1.7B | hi | 5.09 | 4.98 | 5.22 | 5.59 | 2.36 | 139.58 |
| SmolLM2-1.7B | ko | 4.83 | 4.73 | 4.94 | 8.89 | 1.19 | 132.32 |
| TinyLlama-1.1B-Chat | en | 1.00 | 1.00 | 1.00 | 1.50 | 4.19 | 31.37 |
| TinyLlama-1.1B-Chat | hi | 4.55 | 4.45 | 4.66 | 5.59 | 2.36 | 139.79 |
| TinyLlama-1.1B-Chat | ko | 3.23 | 3.16 | 3.30 | 6.64 | 1.59 | 98.89 |

Raw file: [token_ratio.csv](token_ratio.csv)

### Pilot (5 sentences) vs final run (n = 300)

| Model | Korean (pilot) | Korean (FLORES) | Hindi (pilot) | Hindi (FLORES) |
|---|---|---|---|---|
| Qwen2.5-1.5B | 1.86x | 1.71x | 4.76x | 4.40x |
| TinyLlama-1.1B-Chat | 3.64x | 3.23x | 5.18x | 4.55x |
| SmolLM2-1.7B | 5.50x | 4.83x | 5.86x | 5.09x |

### Korean tokenization example

Sentence: `그는 무선 도어벨(Wi-Fi doorbell)을 만들었다고 말했다.` (EN: `He built a WiFi door bell, he said.`)

| Model | Tokens |
|---|---|
| Qwen2.5-1.5B | 20 |
| TinyLlama-1.1B-Chat | 38 |
| SmolLM2-1.7B | 55 |

Qwen2.5-1.5B tokens:

```
['그', '는', ' 무', '선', ' 도', '어', '벨', '(W', 'i', '-Fi', ' door', 'bell', ')', '을', ' 만들', '었다', '고', ' 말', '했다', '.']
```

---

# Related Work

- Petrov et al. (2023), https://arxiv.org/abs/2305.15425

---

# Observations

- Hindi needs roughly 4.4-5.1x more tokens than English across all three models.
- Korean varies strongly by tokenizer: from 1.71x (Qwen2.5) to 4.83x (SmolLM2).
- SmolLM2 on Korean has ~1.19 bytes/token, and the example sentence above shows byte-level splitting. This suggests frequent byte-level fallback, but the rate over the full dataset has not been measured yet.
- An earlier 5-sentence pilot overestimated the ratios by about 8-13%; the model ranking stayed the same.

Full numbers: [token_ratio.csv](token_ratio.csv).

---

# Limitations

- Only 3 languages and 3 small models; tokenizer vocabulary size and training data were not controlled for.
- FLORES text is Wikipedia/news style; results may differ for conversational text.
- The first 300 devtest sentences were used (not randomly sampled).
- Tokenization cost only; no model quality evaluation yet.

---

# Next steps

- Add more tokenizers (e.g. Gemma, Llama-3.2) and check byte-fallback rates.
- Quantization (FP16 vs 8-bit vs 4-bit): perplexity (bits-per-byte), memory and speed per language.
- Downstream accuracy on Hindi/Korean benchmarks.

---

# Run it

Open `multilingual_slm_tokenisation.ipynb` in Google Colab. Dependencies: `requirements.txt`.
