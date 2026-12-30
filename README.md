# K L Aadithya

I build AI tooling end to end: CUDA kernels for LLM inference, developer tools for AI-written code, and RAG/agent backends.
B.Tech Computer Science & Data Science at Sai University (2027).

[LinkedIn](https://www.linkedin.com/in/k-l-aadithya-62b018295) · [Blog: building an LLM engine in CUDA](https://medium.com/@klaadithya/how-i-built-an-llm-inference-engine-from-scratch-in-cuda-235-tokens-s-on-a-6-gb-laptop-gpu-f5ac062950a6)

---

## [FrameShift](https://github.com/Aadithya-kl/Frameshift) · Scheduling local LLMs between GPU frames

Can a local language model share a GPU with a game without making the game stutter? FrameShift watches GPU queue counters on Windows and runs small groups of transformer layers between frames. The foreground app needs no changes.

I compared eight policies across 1,008 valid trials on one RTX 3050 laptop. Under changing load with a frame cap, deadline scheduling cut missed frames from **26.7% to 3.7%** at similar inference throughput. When the renderer kept the GPU busy, no policy beat a tuned static throttle.

[Scheduling code](https://github.com/Aadithya-kl/Frameshift/blob/main/src/core/policy.cpp) · [Benchmarks](https://github.com/Aadithya-kl/Frameshift/tree/main/benchmarks)

## Grok-map: find the AI-written code nobody on your team understands

<a href="https://github.com/Aadithya-kl/grokmap">
  <img src="https://raw.githubusercontent.com/Aadithya-kl/grokmap/main/docs/demo.gif" alt="A coding agent checks Grok-map before editing, quizzes the developer, and the editor gutter turns from red to green" width="760">
</a>

Coding agents write a growing share of the code we merge. [Grok-map](https://github.com/Aadithya-kl/grokmap) traces every line to the commit that wrote it, recognises commits from AI agents (Claude Code, Copilot, Cursor, Codex, Aider, Devin, Gemini…), and measures the **comprehension debt**: AI-written lines no person has shown they understand. Your coding agent then quizzes you on exactly those lines and records the result.

- Ships as a CLI ([PyPI](https://pypi.org/project/grokmap/)), an [MCP server](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.Aadithya-kl/grokmap), a [VS Code extension](https://marketplace.visualstudio.com/items?itemName=aadithya-kl.grokmap) and a GitHub Action. It runs locally on git history, with no network calls and no dependencies.
- [Study](https://aadithya-kl.github.io/grokmap/study/) of 18 open-source projects: in the MCP reference servers, 94% of commits from August to October 2026 were co-authored by Claude.
- [Live demo](https://aadithya-kl.github.io/grokmap/demo/) · `pipx install grokmap && grokmap status`

## tinyinfer: an LLM inference engine from scratch in CUDA

[tinyinfer](https://github.com/Aadithya-kl/tinyinfer) runs Llama-family models with hand-written kernels: no PyTorch, no cuBLAS. Measured on an RTX 3050 6 GB laptop GPU (168 GB/s peak), TinyLlama-1.1B q4, batch 1:

| version | change | decode speed |
|---|---|---|
| v0.1 | baseline kernels | 200.7 tok/s (66% of peak bandwidth) |
| v0.2 | autotuned multi-row GEMV, split-K GQA attention | 212.3 tok/s (69%) |
| v0.3 | shared-memory-tiled attention, fused QKV and gate/up GEMVs | **235.2 tok/s (77%)** |

- INT4/INT8/FP16 weights, dequantized inside the GEMV. Llama-2-7B fits in about 3.8 GB.
- Final logits match `transformers.LlamaForCausalLM` within 1e-3 relative error, and `--verify` checks the GPU against a CPU reference.
- [Full benchmarks and kernel notes](https://github.com/Aadithya-kl/tinyinfer#benchmarks)

## Other projects

| Project | What it does | Stack |
|---|---|---|
| [Enterprise Compliance AI](https://github.com/Aadithya-kl/enterprise-compliance-ai) | Checks company policies against GDPR, SOC 2 and ISO 27001 with RAG and LangGraph agents: risk scores, gap analysis, audit reports. [Live demo](https://enterprise-compliance-ai-swart.vercel.app/login) | FastAPI, LangGraph, Gemini, React |
| [PhishGuard AI](https://github.com/Aadithya-kl/PhishGuard-AI) | Email threat analysis for security teams: headers, links, attachments and language combined into a 0–100 risk verdict with its evidence | FastAPI, Celery, PostgreSQL, Next.js |
| [ScamSentry AI](https://github.com/Aadithya-kl/Scam_Sentry) | Analyses suspicious messages and URLs with a local ML classifier, IOC extraction and live threat-intel lookups, plus a Chrome extension | FastAPI, scikit-learn, Next.js |
| [doubletake](https://github.com/Aadithya-kl/doubletake) | Red-teams LLM document ingestion: finds text a parser reads but a person can't see (hidden PDF layers, DOCX field codes, …) | Python |
| [tensorpeek](https://github.com/Aadithya-kl/tensorpeek) | Inspects .safetensors and .gguf files (shapes, dtypes, parameter counts) without loading them | Python |

## Experience

- AI/ML Intern, Altrosyn Technologies: LLM and MCP tool integration
- ML Intern, Cognifyz Technologies

## Affiliations

- NVIDIA 6G Developer Program · Member

## Open source

- [sharkdp/fd #2244](https://github.com/sharkdp/fd/pull/2244) · Used directory entry metadata to avoid redundant `stat` calls in the `--size` filter.
- [tinygo-org/tinygo #6623](https://github.com/tinygo-org/tinygo/pull/6623) · Fixed an I²C pin naming conflict on the Adafruit ESP32 Feather V2.
- [microsoft/PyRIT #3890](https://github.com/microsoft/PyRIT/pull/3890) · Kept Unicode surrogate pairs intact when truncating text previews.
- [local-llm-net/mullama #55](https://github.com/local-llm-net/mullama/pull/55) · Added structured JSON logging to the local inference server.

[All merged contributions](https://github.com/search?q=author%3AAadithya-kl+is%3Apr+is%3Amerged+-user%3AAadithya-kl&type=pullrequests).

**Languages and tools:** Python, C++/CUDA, TypeScript · FastAPI, PostgreSQL, Redis, Docker · PyTorch, LangGraph, MCP

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Aadithya-kl/Aadithya-kl/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Aadithya-kl/Aadithya-kl/output/github-snake.svg" />
  <img alt="Animated GitHub contribution snake" src="https://raw.githubusercontent.com/Aadithya-kl/Aadithya-kl/output/github-snake-dark.svg" />
</picture>
