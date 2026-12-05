Multilingual Small LLMs: Tokenization Efficiency across Hindi, Korean and English

Summary: This project measures how many more tokens Hindi and Korean need compared to English in three small language models (Qwen2.5-1.5B, SmolLM2-1.7B, TinyLlama-1.1B-Chat), using 300 parallel sentences from FLORES-200.
Finding: Hindi needs about 4.4-5.1x more tokens than English in all three models. Korean ranges from 1.71x (Qwen2.5) to 4.83x (SmolLM2); SmolLM2 averages only 1.19 bytes per Korean token (vs 3.41 in Qwen2.5), and an example sentence shows it splitting Hangul into byte-level pieces.
Next: Study how 8-bit and 4-bit quantization affects quality, memory and speed for each language, for on-device use.

Early-stage experiments for a research study on optimising multilingual small language models (SLMs) for resource-constrained devices. This repo currently covers Stage 1: tokenization efficiency. Stage 2 (quantization) is planned.

Motivation

Small LLMs are attractive for on-device use, but the number of tokens needed to encode the same sentence varies a lot by language. More tokens means more compute, memory and latency per sentence. This repo measures that gap for Hindi and Korean relative to English.

Method
Data: FLORES-200 devtest, first 300 parallel sentences in English (eng_Latn), Hindi (hin_Deva) and Korean (kor_Hang).
Models (tokenizers only): Qwen2.5-1.5B, SmolLM2-1.7B, TinyLlama-1.1B-Chat.
Metrics:
Parity ratio = tokens(language) / tokens(English) per sentence, averaged (95% bootstrap CI, 2000 resamples). This is the primary metric.
Bytes per token (UTF-8 bytes divided by tokens; higher means the tokenizer handles the language more efficiently).
Fertility (tokens per whitespace word). Fertility is not comparable across languages (Korean spacing differs), so it is reported as secondary.
Results (n = 300)
Parity ratio (tokens relative to English)
Model	Hindi parity (95% CI)	Korean parity (95% CI)
Qwen2.5-1.5B	4.40x (4.30-4.51)	1.71x (1.68-1.75)
TinyLlama-1.1B-Chat	4.55x (4.45-4.66)	3.23x (3.16-3.30)
SmolLM2-1.7B	5.09x (4.98-5.22)	4.83x (4.73-4.94)

Tokenization parity

Bytes per token
Model	English	Hindi	Korean
Qwen2.5-1.5B	4.76	2.77	3.41
TinyLlama-1.1B-Chat	4.19	2.36	1.59
SmolLM2-1.7B	4.69	2.36	1.19

Tokenizer efficiency by language

Korean tokenization example

The same sentence tokenized by each model:

EN: He built a WiFi door bell, he said.
KO: 그는 무선 도어벨(Wi-Fi doorbell)을 만들었다고 말했다.
Model	Tokens for the Korean sentence	What happens
Qwen2.5-1.5B	20	Most Hangul syllables are single tokens
TinyLlama-1.1B-Chat	38	Some syllables are kept whole, others are split into bytes
SmolLM2-1.7B	55	Most of the Korean text is split into byte-level pieces

Tokens shown as � are partial UTF-8 bytes: a Hangul character takes 3 bytes, and when a tokenizer has no merge for it, the character is split into several byte tokens that cannot be decoded on their own. The full token lists are printed in the notebook.

Related Work

Petrov et al. (2023), Language Model Tokenizers Introduce Unfairness Between Languages: https://arxiv.org/abs/2305.15425

Observations
Hindi needs roughly 4.4-5.1x more tokens than English across all three models.
Korean varies strongly by tokenizer: from 1.71x (Qwen2.5) to 4.83x (SmolLM2).
SmolLM2 on Korean has about 1.19 bytes/token, and the example sentence above shows byte-level splitting. This is consistent with frequent byte-level fallback, but the fallback rate over the full dataset has not been measured yet.
Qwen2.5 handles Korean better (3.41 bytes/token) than Hindi (2.77 bytes/token), so coverage differs by language even within one model.
An earlier 5-sentence pilot overestimated the ratios by about 8-13%; the model ranking stayed the same.

Full numbers: results/token_ratio.csv.

Limitations
Only 3 languages and 3 small models; tokenizer vocabulary size and training data were not controlled for.
FLORES text is Wikipedia/news style; results may differ for conversational text.
The first 300 devtest sentences were used (not randomly sampled).
The Korean example is a single sentence; it illustrates the effect but does not measure it.
Tokenization cost only; no model quality evaluation yet.
Next steps
Add more tokenizers (e.g. Gemma, Llama-3.2) and measure byte-fallback rates over the full set.
Quantization (FP16 vs 8-bit vs 4-bit): perplexity (bits-per-byte), memory and speed per language.
Downstream accuracy on Hindi/Korean benchmarks.
Run it

Open notebooks/multilingual_slm_tokenisation.ipynb in Google Colab. Dependencies: requirements.txt.
