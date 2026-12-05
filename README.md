<div align="center">
🌏 Multilingual Small LLMs
Tokenization Efficiency across Hindi, Korean and English

Open In Colab Show Image Show Image Show Image Show Image

</div>
📌 Summary
	
What	How many more tokens do Hindi and Korean need than English in small language models?
How	300 parallel sentences from FLORES-200, 3 small-model tokenizers (Qwen2.5-1.5B, SmolLM2-1.7B, TinyLlama-1.1B-Chat)
Finding	Hindi needs about 4.4-5.1x more tokens than English in all three models. Korean ranges from 1.71x (Qwen2.5) to 4.83x (SmolLM2).
Why it matters	More tokens means more compute, memory and latency per sentence, which hurts on-device use.
Next	Study how 8-bit and 4-bit quantization affects quality, memory and speed for each language.

Early-stage experiments for a research study on optimising multilingual small language models (SLMs) for resource-constrained devices. This repo covers Stage 1: tokenization efficiency. Stage 2 (quantization) is planned.

📑 Contents

Motivation · Method · Results · Korean example · Observations · Limitations · Next steps · Run it

💡 Motivation

Small LLMs are attractive for on-device use, but the number of tokens needed to encode the same sentence varies a lot by language. More tokens means more compute, memory and latency per sentence. This repo measures that gap for Hindi and Korean relative to English.

🔬 Method
Item	Details
Data	FLORES-200 devtest, first 300 parallel sentences in English (eng_Latn), Hindi (hin_Deva), Korean (kor_Hang)
Models	Qwen2.5-1.5B, SmolLM2-1.7B, TinyLlama-1.1B-Chat (tokenizers only)
Primary metric	Parity ratio = tokens(language) / tokens(English) per sentence, averaged, with 95% bootstrap CI (2000 resamples)
Secondary metrics	Bytes per token (UTF-8 bytes / tokens; higher = more efficient) and fertility (tokens per whitespace word)

Fertility is not comparable across languages (Korean spacing differs), so it is reported as secondary.

📊 Results (n = 300)
Parity ratio (tokens relative to English)
Model	Hindi parity (95% CI)	Korean parity (95% CI)
Qwen2.5-1.5B	4.40x (4.30-4.51)	1.71x (1.68-1.75)
TinyLlama-1.1B-Chat	4.55x (4.45-4.66)	3.23x (3.16-3.30)
SmolLM2-1.7B	5.09x (4.98-5.22)	4.83x (4.73-4.94)
<p align="center"> <img src="results/parity_plot.png" alt="Tokenization parity on FLORES-200" width="720"> </p>
Bytes per token (higher = more efficient)
Model	English	Hindi	Korean
Qwen2.5-1.5B	4.76	2.77	3.41
TinyLlama-1.1B-Chat	4.19	2.36	1.59
SmolLM2-1.7B	4.69	2.36	1.19
<p align="center"> <img src="results/bytes_per_token_plot.png" alt="Tokenizer efficiency by language" width="720"> </p> <details> <summary><b>📂 Click to see the full results table (all metrics)</b></summary>
Model	Lang	Parity	CI low	CI high	Fertility	Bytes/token	Avg tokens
Qwen2.5-1.5B	en	1.00	1.00	1.00	1.32	4.76	27.53
Qwen2.5-1.5B	hi	4.40	4.30	4.51	4.76	2.77	119.05
Qwen2.5-1.5B	ko	1.71	1.68	1.75	3.13	3.41	46.49
SmolLM2-1.7B	en	1.00	1.00	1.00	1.34	4.69	27.98
SmolLM2-1.7B	hi	5.09	4.98	5.22	5.59	2.36	139.58
SmolLM2-1.7B	ko	4.83	4.73	4.94	8.89	1.19	132.32
TinyLlama-1.1B-Chat	en	1.00	1.00	1.00	1.50	4.19	31.37
TinyLlama-1.1B-Chat	hi	4.55	4.45	4.66	5.59	2.36	139.79
TinyLlama-1.1B-Chat	ko	3.23	3.16	3.30	6.64	1.59	98.89

Raw file: token_ratio.csv

</details> <details> <summary><b>🧪 Click to see how the 5-sentence pilot compared with the final run</b></summary>
Model	Korean (pilot)	Korean (FLORES, n=300)	Hindi (pilot)	Hindi (FLORES, n=300)
Qwen2.5-1.5B	1.86x	1.71x	4.76x	4.40x
TinyLlama-1.1B-Chat	3.64x	3.23x	5.18x	4.55x
SmolLM2-1.7B	5.50x	4.83x	5.86x	5.09x

The pilot overestimated the ratios by about 8-13%; the model ranking stayed the same.

</details>
🇰🇷 Korean tokenization example

The same sentence, tokenized by each model:

EN: He built a WiFi door bell, he said.
KO: 그는 무선 도어벨(Wi-Fi doorbell)을 만들었다고 말했다.
<p align="center"> <img src="results/korean_example_tokens.png" alt="Tokens needed for one Korean sentence" width="640"> </p>
Model	Tokens	What happens
Qwen2.5-1.5B	20	Most Hangul syllables are single tokens
TinyLlama-1.1B-Chat	38	Some syllables stay whole, others are split into bytes
SmolLM2-1.7B	55	Most of the Korean text is split into byte-level pieces

Tokens shown as � are partial UTF-8 bytes. A Hangul character takes 3 bytes, and when a tokenizer has no merge for it, the character is split into several byte tokens that cannot be decoded on their own. The full token lists are printed in the notebook.

🔎 Observations
Hindi needs roughly 4.4-5.1x more tokens than English across all three models.
Korean varies strongly by tokenizer: from 1.71x (Qwen2.5) to 4.83x (SmolLM2).
SmolLM2 on Korean has about 1.19 bytes/token, and the example sentence shows byte-level splitting. This is consistent with frequent byte-level fallback, but the fallback rate over the full dataset has not been measured yet.
Qwen2.5 handles Korean better (3.41 bytes/token) than Hindi (2.77 bytes/token), so coverage differs by language even within one model.
📚 Related work
Petrov et al. (2023), Language Model Tokenizers Introduce Unfairness Between Languages: arXiv:2305.15425
⚠️ Limitations
Only 3 languages and 3 small models; tokenizer vocabulary size and training data were not controlled for.
FLORES text is Wikipedia/news style; results may differ for conversational text.
The first 300 devtest sentences were used (not randomly sampled).
The Korean example is a single sentence; it illustrates the effect but does not measure it.
Tokenization cost only; no model quality evaluation yet.
🚀 Next steps
[ ] Add more tokenizers (e.g. Gemma, Llama-3.2) and measure byte-fallback rates over the full set
[ ] Quantization (FP16 vs 8-bit vs 4-bit): perplexity (bits-per-byte), memory and speed per language
[ ] Downstream accuracy on Hindi/Korean benchmarks
▶️ Run it

Click the Open In Colab badge at the top, or open notebooks/multilingual_slm_tokenisation.ipynb in Google Colab. Dependencies: requirements.txt.

<div align="center">

Author: Shruti Singh Kushwah · GitHub

</div>
