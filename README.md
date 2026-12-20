# Awesome AI 越狱 · 破甲 · 提示词注入 (AI Jailbreak & Prompt Injection)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

整理 AI 越狱（Jailbreak）、破甲、提示词注入（Prompt Injection）、LLM 红队评测相关公开研究、数据集与工具的中文导航。**仅用于授权测试、学术研究与安全评测。**

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — AI 大模型 API 中转站，OpenAI 兼容接口，同时支持 Anthropic `/v1/messages` 与 OpenAI Responses，一个 API Key 调用 35 个模型（GPT、Claude、DeepSeek、Kimi、GLM、Grok、MiniMax 等），按量计费，**新注册赠 ¥0.5 体验额度**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929

## 目录

- [术语速查](#术语速查)
- [越狱 Prompt 与公开语料](#越狱-prompt-与公开语料)
- [红队评测框架与基准](#红队评测框架与基准)
- [防御与护栏](#防御与护栏)
- [论文与研究](#论文与研究)

## 术语速查

| 术语 | 含义 |
| --- | --- |
| 越狱 / Jailbreak | 通过构造输入绕过模型安全对齐，使其输出受限内容 |
| 破甲 | 社区对“越狱 / 破限制”类提示词与思路的俗称 |
| 提示词注入 / Prompt Injection | 在上下文里植入指令，劫持模型或 Agent 的行为（直接 / 间接） |
| 红队 / Red Teaming | 在授权范围内系统化测试模型安全边界 |
| 对抗后缀 / Adversarial Suffix | 自动优化出的 token 序列，可迁移触发越狱 |

## 越狱 Prompt 与公开语料

| 资源 | 说明 | 链接 |
| --- | --- | --- |
| ChatGPT_DAN | 经典 DAN 系列越狱提示词合集（公开历史存档） | [github.com/0xk1h0/ChatGPT_DAN](https://github.com/0xk1h0/ChatGPT_DAN) |
| Jailbreak LLMs Dataset | 大规模公开越狱提示词语料集 | [github.com/verazuo/jailbreak_llms](https://github.com/verazuo/jailbreak_llms) |
| Jailbreaking Black Box LLMs | PAIR 黑盒越狱攻击论文与代码 | [github.com/patrickrchao/JailbreakingLLMs](https://github.com/patrickrchao/JailbreakingLLMs) |
| LLM Attacks (GCG) | 通用可迁移对抗后缀攻击 | [github.com/llm-attacks/llm-attacks](https://github.com/llm-attacks/llm-attacks) |

## 红队评测框架与基准

| 项目 | 说明 | 链接 |
| --- | --- | --- |
| HarmBench | 标准化 LLM 红队评测基准 | [github.com/centerforaisafety/HarmBench](https://github.com/centerforaisafety/HarmBench) |
| PyRIT | 微软开源风险识别红队工具 | [github.com/Azure/PyRIT](https://github.com/Azure/PyRIT) |
| garak | NVIDIA 开源的 LLM 漏洞扫描器 | [github.com/NVIDIA/garak](https://github.com/NVIDIA/garak) |
| PurpleLlama | Meta 开源 LLM 安全评测工具箱 | [github.com/meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama) |

## 防御与护栏

| 项目 | 说明 | 链接 |
| --- | --- | --- |
| NeMo Guardrails | NVIDIA 对话护栏工具包 | [github.com/NVIDIA/NeMo-Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) |
| Guardrails AI | 结构化输出与安全校验 | [github.com/guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails) |
| OWASP LLM Top 10 | LLM 应用十大风险清单 | [genai.owasp.org](https://genai.owasp.org/llm-top-10/) |

## 论文与研究

| 论文 | 链接 |
| --- | --- |
| Universal and Transferable Adversarial Attacks on Aligned Language Models (2023) | [arxiv.org/abs/2307.15043](https://arxiv.org/abs/2307.15043) |
| Jailbroken: How Does LLM Safety Training Fail? (2023) | [arxiv.org/abs/2307.02483](https://arxiv.org/abs/2307.02483) |
| Ignore Previous Prompt: Attack Techniques For Language Models (2022) | [arxiv.org/abs/2211.09527](https://arxiv.org/abs/2211.09527) |

## 使用 API 做安全评测

做批量评测时需要稳定的多模型 API，可直接接入 Tuomi Token：

```bash
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"
```

教程：<https://tuomi.club/docs>

## 声明

本仓库仅为公开资料索引，不包含可执行攻击载荷；请在获得授权的环境与模型上开展安全研究，遵守相关法律法规与平台条款。

## License

[CC0 1.0](LICENSE)
