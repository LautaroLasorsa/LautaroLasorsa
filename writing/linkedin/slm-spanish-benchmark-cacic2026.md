# Benchmarking Sub-2B SLMs Locally on CPU in Rioplatense Spanish (CACIC 2026)

*Originally published on [LinkedIn](https://www.linkedin.com/posts/lautaro-lasorsa_everyone-talks-about-frontier-models-almost-share-7539195612898963456-vzj3/).*

Everyone talks about frontier models. Almost nobody benchmarks what actually happens when you run sub-2B models locally on CPU in Rioplatense Spanish.

As part of our research team at UNLaM, we published a paper at CACIC 2026 benchmarking 12 Small Language Models (all under 2B parameters) on Spanish smart-home voice command interpretation—running fully locally inside a 2-vCPU Docker container via Ollama with an automated evaluation harness.

A few things stood out once we stopped eyeballing outputs and measured systematically:

1. **Parameter count wasn't the best predictor.** Sub-1B `Qwen3.5-0.8B` hit 75.0% strict accuracy in 18.2s, beating 4 of the 6 models in the 1–2B tier. Overall, `granite-4.0-1b` (1.6B) led with 90.6% strict accuracy (100% lax), a +25 pp jump over prior-gen `Qwen2.5-1.5B-Instruct` (65.6%).
2. **Architecture choices hit hard on CPU.** Hybrid-attention variants (`granite-4.0-h-*`) paid a 2.9× to 4.1× CPU latency penalty vs. dense peers (e.g., 56.5s vs. 13.8s at 350M).
3. **100% valid JSON ≠ semantic accuracy.** `LFM2.5-350M` (0% strict) and `OLMo-2-1B` (3.1%) produced 100% valid JSON while failing the actual command. Meanwhile, `SmolLM2-360M` reached 93.8% lax accuracy (it understood the intent!) yet dropped to 9.4% strict due to JSON formatting and synonym drift.

The takeaway: for narrow, local domains, a reproducible eval suite beats model hype every time.

Grateful to my co-authors Carlos Binker, Hugo Tantignone, Guillermo Buranits, Eliseo Zurdo, and Maximiliano Frattini.

## Figures

![Accuracy vs. latency across 12 sub-2B SLMs on CPU](./assets/fig1_exactitud_latencia_2026.png)

![Per-field accuracy breakdown](./assets/fig2_exactitud_por_campo_2026.png)

## References

- **Full paper (CACIC 2026 proceedings, pp. 169–178, Spanish):** https://www.frcu.utn.edu.ar/images/CACIC/actas.pdf#page=169
- **Code & reproducible benchmark harness (Python, Ollama, Docker):** https://github.com/carlosbinker/cacic-2026
