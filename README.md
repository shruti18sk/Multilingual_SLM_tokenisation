<p align="center">
  <img src="assets/h_title.png" alt="Multilingual Small LLMs: Tokenization Efficiency across Hindi, Korean and English" width="100%">
</p>

<p align="center">
  <a href="https://colab.research.google.com/github/shruti18sk/Multilingual_SLM_tokenisation/blob/main/multilingual_slm_tokenisation.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a>
  <a href="token_ratio.csv"><img src="https://img.shields.io/badge/Download-token__ratio.csv-1F3A5F" alt="Download token_ratio.csv"></a>
  <img src="https://img.shields.io/badge/Stage_1-Tokenization-2ea44f" alt="Stage 1: Tokenization">
  <img src="https://img.shields.io/badge/Stage_2-Quantization_(planned)-lightgrey" alt="Stage 2: Quantization planned">
</p>

<img src="assets/h_summary.png" alt="Summary" width="100%">

| | |
|---|---|
| **What** | How many more tokens do Hindi and Korean need than English in small language models? |
| **How** | 300 parallel sentences from FLORES-200, 3 small-model tokenizers (Qwen2.5-1.5B, SmolLM2-1.7B, TinyLlama-1.1B-Chat) |
| **Why it matters** | More tokens means more compute, memory and latency per sentence, which hurts on-device use. |
| **Next** | Study how 8-bit and 4-bit quantization affects quality, memory and speed for each language. |

> [!IMPORTANT]
> **Key finding:** Hindi needs **4.4-5.1x** more tokens than English in all three models, while Korean ranges from **1.71x** (Qwen2.5) to **4.83x** (SmolLM2).

Early-stage experiments for a research study on optimising multilingual small language models (SLMs) for resource-constrained devices. This repo covers **Stage 1: tokenization efficiency**. Stage 2 (quantization) is planned.

<img src="assets/h_motivation.png" alt="Motivation" width="100%">

Small LLMs are attractive for on-device use, but the number of tokens needed to encode the same sentence varies a lot by language. More tokens means more compute, memory and latency per sentence. This repo measures that gap for Hindi and Korean relative to English.

<img src="assets/h_method.png" alt="Method" width="100%">

| Item | Details |
|---|---|
| **Data** | FLORES-200 devtest, first 300 parallel sentences in English (`eng_Latn`), Hindi (`hin_Deva`), Korean (`kor_Hang`) |
| **Models** | Qwen2.5-1.5B, SmolLM2-1.7B, TinyLlama-1.1B-Chat (tokenizers only) |
| **Primary metric** | **Parity ratio** = tokens(language) / tokens(English) per sentence, averaged, with 95% bootstrap CI (2000 resamples) |
| **Secondary metrics** | **Bytes per token** (UTF-8 bytes / tokens; higher = more efficient) and **fertility** (tokens per whitespace word) |

> Fertility is not comparable across languages (Korean spacing differs), so it is reported as secondary.

<img src="assets/h_results.png" alt="Results (n = 300)" width="100%">

### **Parity ratio (tokens relative to English)**

| Model | Hindi parity (95% CI) | Korean parity (95% CI) |
|---|---|---|
| Qwen2.5-1.5B | 4.40x (4.30-4.51) | **1.71x** (1.68-1.75) |
| TinyLlama-1.1B-Chat | 4.55x (4.45-4.66) | 3.23x (3.16-3.30) |
| SmolLM2-1.7B | **5.09x** (4.98-5.22) | **4.83x** (4.73-4.94) |

<p align="center">
  <img src="results/parity_plot.png" alt="Tokenization parity on FLORES-200" width="720">
</p>

### **Bytes per token (higher = more efficient)**

| Model | English | Hindi | Korean |
|---|---|---|---|
| Qwen2.5-1.5B | 4.76 | 2.77 | 3.41 |
| TinyLlama-1.1B-Chat | 4.19 | 2.36 | 1.59 |
| SmolLM2-1.7B | 4.69 | 2.36 | **1.19** |

<p align="center">
  <img src="results/bytes_per_token_plot.png" alt="Tokenizer efficiency by language" width="720">
</p>

### **Full results (from `token_ratio.csv`)**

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

Raw file: [`token_ratio.csv`](token_ratio.csv)

<details>
<summary><b>5-sentence pilot vs final run (click to open)</b></summary>

<br>

| Model | Korean (pilot) | Korean (FLORES, n=300) | Hindi (pilot) | Hindi (FLORES, n=300) |
|---|---|---|---|---|
| Qwen2.5-1.5B | 1.86x | 1.71x | 4.76x | 4.40x |
| TinyLlama-1.1B-Chat | 3.64x | 3.23x | 5.18x | 4.55x |
| SmolLM2-1.7B | 5.50x | 4.83x | 5.86x | 5.09x |

The pilot overestimated the ratios by about 8-13%; the model ranking stayed the same.

</details>

<img src="assets/h_korean.png" alt="Korean Tokenization Example" width="100%">

The same sentence, tokenized by each model:

- **EN:** `He built a WiFi door bell, he said.`
- **KO:** `그는 무선 도어벨(Wi-Fi doorbell)을 만들었다고 말했다.`

<p align="center">
  <img src="assets/korean_tokens_qwen.png" alt="Qwen2.5-1.5B tokens for the Korean sentence" width="100%">
</p>

<p align="center">
  <img src="assets/korean_token_counts.png" alt="Token counts for the same Korean sentence in three tokenizers" width="100%">
</p>

| Model | Tokens | What happens |
|---|---|---|
| Qwen2.5-1.5B | 20 | Most Hangul syllables are single tokens |
| TinyLlama-1.1B-Chat | 38 | Some syllables stay whole, others are split into bytes |
| SmolLM2-1.7B | 55 | Most of the Korean text is split into byte-level pieces |

Tokens shown as `�` in the notebook are partial UTF-8 bytes. A Hangul character takes 3 bytes, and when a tokenizer has no merge for it, the character is split into several byte tokens that cannot be decoded on their own. The full token lists for all three models are printed in the notebook.

<img src="assets/h_observations.png" alt="Observations" width="100%">

1. Hindi needs roughly **4.4-5.1x** more tokens than English across all three models.
2. Korean varies strongly by tokenizer: from **1.71x** (Qwen2.5) to **4.83x** (SmolLM2).
3. SmolLM2 on Korean has about **1.19 bytes/token**, and the example sentence shows byte-level splitting. This is consistent with frequent byte-level fallback, but the fallback rate over the full dataset has not been measured yet.
4. Qwen2.5 handles Korean better (3.41 bytes/token) than Hindi (2.77 bytes/token), so coverage differs by language even within one model.

<img src="assets/h_related.png" alt="Related Work" width="100%">

- Petrov et al. (2023): [arXiv:2305.15425](https://arxiv.org/abs/2305.15425)

<img src="assets/h_limitations.png" alt="Limitations" width="100%">

- Only 3 languages and 3 small models; tokenizer vocabulary size and training data were not controlled for.
- FLORES text is Wikipedia/news style; results may differ for conversational text.
- The first 300 devtest sentences were used (not randomly sampled).
- The Korean example is a single sentence; it illustrates the effect but does not measure it.
- Tokenization cost only; no model quality evaluation yet.

<img src="assets/h_next.png" alt="Next Steps" width="100%">

- [ ] Add more tokenizers (e.g. Gemma, Llama-3.2) and measure byte-fallback rates over the full set
- [ ] Quantization (FP16 vs 8-bit vs 4-bit): perplexity (bits-per-byte), memory and speed per language
- [ ] Downstream accuracy on Hindi/Korean benchmarks

<img src="assets/h_run.png" alt="Run It" width="100%">

Click the **Open In Colab** button at the top, or open `multilingual_slm_tokenisation.ipynb` in Google Colab. Dependencies: `requirements.txt`.
