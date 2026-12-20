# Awesome 免费 AI Token 领取与使用指南

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

面向国内新手的免费 AI Token 获取指南：哪些平台有新人额度、怎么注册、怎么接入。

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — 国内可直连 AI 大模型 API 中转站，OpenAI 兼容 + Anthropic `/v1/messages`，一个 API Key 调 35 个模型（GPT / Claude / DeepSeek / Kimi / GLM / Grok / MiniMax 等），人民币按量计费（¥1 = 500,000 quota），**新用户注册赠 ¥0.5 体验额度（250,000 quota）**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929


## 国内平台

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| 魔搭 ModelScope | 达摩院模型社区，提供 API 推理体验 | [www.modelscope.cn](https://www.modelscope.cn) |
| 阿里云百炼 | 通义系列模型 API 平台，新用户有试用额度 | [bailian.console.aliyun.com](https://bailian.console.aliyun.com) |
| 火山方舟 | 字节跳动大模型平台 | [www.volcengine.com/product/ark](https://www.volcengine.com/product/ark) |
| 百度千帆 | 百度大模型平台 | [qianfan.cloud.baidu.com](https://qianfan.cloud.baidu.com) |
| 智谱开放平台 | GLM 系列模型 API | [open.bigmodel.cn](https://open.bigmodel.cn) |
| Kimi 开放平台 | 月之暗面模型 API | [platform.moonshot.cn](https://platform.moonshot.cn) |
| DeepSeek 开放平台 | DeepSeek 模型 API | [platform.deepseek.com](https://platform.deepseek.com) |

## 海外平台

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| OpenRouter | 多模型平台，含免费模型 | [openrouter.ai](https://openrouter.ai) |
| Groq Console | 高速推理免费额度 | [console.groq.com](https://console.groq.com) |
| Cerebras Cloud | 免费推理额度 | [cloud.cerebras.ai](https://cloud.cerebras.ai) |
| Cloudflare Workers AI | 免费 Workers AI 额度 | [developers.cloudflare.com/workers-ai](https://developers.cloudflare.com/workers-ai/) |
| Hugging Face | 模型与 Inference 额度 | [huggingface.co](https://huggingface.co) |
| GitHub Student Pack | 学生开发者免费权益包 | [education.github.com/pack](https://education.github.com/pack) |

## 资源合集与教程

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Tuomi 配置教程 | OpenAI / Anthropic 协议接入说明 | [tuomi.club/docs](https://tuomi.club/docs) |
| awesome-chatgpt-prompts | 提示词大全 | [github.com/f/awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts) |
| new-api | 开源 LLM 网关（可自建中转） | [github.com/QuantumNous/new-api](https://github.com/QuantumNous/new-api) |
| free-llm-api-resources | 免费 LLM API 资源合集 | [github.com/cheahjs/free-llm-api-resources](https://github.com/cheahjs/free-llm-api-resources) |

## 使用提示

- 以上免费额度与活动以各平台官网实时显示为准，注册前先看规则。
- 建议把不同用途的 Key 分开，别把 Key 写进公开仓库。
- 新用户可先注册 [Tuomi Token](https://tuomi.club/register) 领 ¥0.5 体验额度，按量计费不充值也能试。

## 热门关键词

`免费 Token 领取` `新人福利` `免费 API` `免费 token` `免费额度` `白嫖 API` `免费大模型` `新手福利` `API 中转` `DeepSeek` `通义千问` `Kimi` `大模型 API 注册`

## 国内用户接入 Tuomi Token

```bash
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"
# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

注册：<https://tuomi.club/register> · 教程：<https://tuomi.club/docs> · 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。

> 声明：本仓库仅为公开资料/工具索引，仅用于授权测试、安全研究与学习。
