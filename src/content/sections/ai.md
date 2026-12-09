---
title: AI
order: 2
description: "How Jeroen Wellner works with AI: LLM features in production, a self-hosted fine-tuned decision model, open models and a team of AI coding agents."
---
## AI

What I do with AI, day to day:

<dl>
<dt>build</dt><dd>LLM features in production: persona-driven conversations, prompt and reasoning tuning, a fine-tuned decision model as an in-cluster guardrail, and multi-provider traffic splitting with automatic failover.</dd>
<dt>models</dt><dd>Open models through OpenRouter and DeepInfra (GLM, Qwen, DeepSeek, Mistral), picked per job on quality, speed and cost — plus our own fine-tuned decision model (mmBERT GGUF via llama.cpp) and ONNX classifiers self-hosted on CPU in Kubernetes.</dd>
<dt>code</dt><dd>Frontier models for the code itself: Claude Opus in Claude Code, Gemini in Antigravity, and GPT-6 Astra in Codex for reviewing. A local Qwen on my own hardware for cheap experiments.</dd>
<dt>delegate</dt><dd>A team of coding agents: every pull request gets paired bug and security reviews, plus scheduled bug hunts, architecture reviews and weekly summaries.</dd>
<dt>extend</dt><dd>Custom agent skills, plugins and MCP integrations to give agents access to cluster, metrics and data.</dd>
</dl>

I review and own what ships: the agents do the legwork, I do the judgement.
