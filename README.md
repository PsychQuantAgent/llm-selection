# llm-selection

Which model to use for a piece of work, and how hard it should think, across vendors.

| Part | What it is | State |
|---|---|---|
| [`data/model_cards.csv`](data/model_cards.csv) | One row per model: prices, effort levels, limits, retirement date, with the vendor page and the date behind every row | OpenAI and Anthropic; Gemini and local models are not in yet |
| [`plugins/`](plugins) | One Claude Code plugin per vendor that says how to choose, and reads the list above first | `model-effort-claude` |
| Benchmark results | Results on our own tasks, with the conditions needed to compare them | Not started ([#1](https://github.com/PsychQuantAgent/llm-selection/issues/1)) |
| Recommendations | A module that takes a kind of task and returns a model and an effort level computed from the data, or says what data is missing | Not started ([#1](https://github.com/PsychQuantAgent/llm-selection/issues/1)) |

## Install

This repository is a Claude Code plugin marketplace:

```bash
claude plugin marketplace add PsychQuantAgent/llm-selection
claude plugin install model-effort-claude@llm-selection
```

`model-effort-claude` replaces `model-effort` of the `claude-code-logos` marketplace. Uninstall that one, or both will load.

## Why one place

Tools that call models each used to pin a default model in their own files. Those defaults went stale one by one and disagreed with each other. When a new model comes out, change the list here; the plugins read it.

This repository was called `llm-benchmark` until 2026-12-22. It was renamed because benchmarks are one part of it, not the whole.
