# localcodeeval


**Which small local code model is good enough, and how sure can we be?**

Many companies can't send their code to cloud AI services for privacy reasons,
so they run small open-source models locally. Most comparisons of these models
report a single accuracy number with no measure of uncertainty.

LocalCodeEval runs small code models locally (via [Ollama](https://ollama.com))
on public coding benchmarks (MBPP / HumanEval), executes the generated code
against the benchmark tests, and reports results **with confidence intervals
and significance tests** instead of a single score.

## Status
🚧 Work in progress (Step 1: setup and proposal)

## Planned
- [ ] Run 2–3 small code models locally with Ollama
- [ ] Load benchmark tasks and run generated code against tests
- [ ] Report pass rates with bootstrap confidence intervals
- [ ] Compare models with paired statistical tests

Everything runs locally: no cloud, no paid API.

