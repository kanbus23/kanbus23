<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="kanbus23 — LLM tokenization, speculative decoding, and synthetic data pipelines" src="assets/hero-dark.svg" width="100%">
</picture>

</div>

<br>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-14171A?style=for-the-badge&logo=python&logoColor=2DFF9A">
  <img alt="BPE" src="https://img.shields.io/badge/BPE-0B8F55?style=for-the-badge">
  <img alt="Tokenizer" src="https://img.shields.io/badge/Tokenizer-1C2126?style=for-the-badge">
  <img alt="Speculative decoding" src="https://img.shields.io/badge/Speculative%20Decoding-2454D6?style=for-the-badge">
  <img alt="Synthetic data" src="https://img.shields.io/badge/Synthetic%20Data-5E8F00?style=for-the-badge">
  <a href="https://kanbus23.github.io"><img alt="Blog" src="https://img.shields.io/badge/Blog-1C2126?style=for-the-badge&logo=rss&logoColor=2DFF9A"></a>
</p>

## About

Independent engineering notes and small tools around LLM tokenization, speculative decoding, and synthetic data pipelines.

The repositories below are tested Python libraries and CLIs. They train or simulate on small self-contained example inputs. They do not publish model benchmark scores.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/focus-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/focus-light.svg">
  <img alt="Focus areas: byte-level BPE, speculative decoding, and synthetic data pipelines" src="assets/focus-dark.svg" width="100%">
</picture>

## Featured Repositories

| Repository | What it does |
| --- | --- |
| [bpe-token-lab](https://github.com/kanbus23/bpe-token-lab) | Trains a byte-level BPE tokenizer, checks encode/decode round-trips, and reports fertility and bytes per token. |
| [spec-decode-sim](https://github.com/kanbus23/spec-decode-sim) | Models speculative-decoding acceptance, step latency, speedup versus autoregressive decoding, and optimal draft depth. |
| [moe-router-sim](https://github.com/kanbus23/moe-router-sim) | Simulates MoE top-k routing, Switch/GShard auxiliary load-balancing loss, expert-utilization Gini and CV, and capacity-factor token drops. |
| [agent-router-lab](https://github.com/kanbus23/agent-router-lab) | Simulates and evaluates routing agent tasks between small/fast and frontier models under accuracy, latency, and cost constraints. |
| [multi-agent-debate-sim](https://github.com/kanbus23/multi-agent-debate-sim) | Simulates debate and voting among N agents with configurable accuracy and correlation, comparing majority, weighted, and judge aggregation. |

## Stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white">
  <img alt="BPE" src="https://img.shields.io/badge/BPE-0B8F55?style=flat-square">
  <img alt="CLI" src="https://img.shields.io/badge/CLI-14171A?style=flat-square">
  <img alt="MIT" src="https://img.shields.io/badge/License-MIT-2454D6?style=flat-square">
</p>
