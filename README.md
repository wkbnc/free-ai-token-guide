# Awesome 本地大模型部署与推理导航 (Local LLM & Inference)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

整理本地运行大模型、推理加速与部署工具的中文导航，适合想在自己硬件上跑 LLM 的开发者。

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — AI 大模型 API 中转站，OpenAI 兼容接口，同时支持 Anthropic `/v1/messages` 与 OpenAI Responses，一个 API Key 调用 35 个模型（OpenAI、Claude、DeepSeek、Kimi、GLM、Grok、MiniMax 等），按量计费，**新注册赠 ¥0.5 体验额度**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929


## 本地运行与推理

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Ollama | 一键在本地运行大模型 | [github.com/ollama/ollama](https://github.com/ollama/ollama) |
| llama.cpp | C/C++ LLM 推理 | [github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) |
| vLLM | 高吞吐 LLM 推理引擎 | [github.com/vllm-project/vllm](https://github.com/vllm-project/vllm) |
| SGLang | 高效 LLM 服务引擎 | [github.com/sgl-project/sglang](https://github.com/sgl-project/sglang) |
| LocalAI | OpenAI 兼容的本地推理服务 | [github.com/mudler/LocalAI](https://github.com/mudler/LocalAI) |
| text-generation-webui | 本地 LLM Web 界面 | [github.com/oobabooga/text-generation-webui](https://github.com/oobabooga/text-generation-webui) |
| KoboldCpp | 基于 llama.cpp 的推理工具 | [github.com/LostRuins/koboldcpp](https://github.com/LostRuins/koboldcpp) |
| LM Studio | 桌面端本地模型管理 | [lmstudio.ai](https://lmstudio.ai) |

## 量化与工具

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| llama.cpp | GGUF 量化格式生态 | [github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) |
| vLLM | OpenAI 兼容 API 服务 | [github.com/vllm-project/vllm](https://github.com/vllm-project/vllm) |
| Ollama | 模型拉取与管理 | [github.com/ollama/ollama](https://github.com/ollama/ollama) |

## 热门关键词

`本地大模型` `Ollama` `llama.cpp` `vLLM` `SGLang` `GGUF` `量化` `LM Studio` `私有化部署`

## 接入 Tuomi Token

```bash
# OpenAI 兼容
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"

# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

- 注册：<https://tuomi.club/register>
- 教程：<https://tuomi.club/docs>
- 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。
