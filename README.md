# Awesome AI API Gateway [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of AI API gateways and model aggregators — one API key, multiple models.

> OpenAI-compatible endpoints that give you access to GPT, Claude, Gemini, DeepSeek, Qwen, GLM, Kimi, and more from a single provider.

## What is an AI API Gateway?

An AI API gateway is a service that:
- Provides an **OpenAI-compatible `/v1` endpoint**
- Routes requests to **multiple AI model providers** (OpenAI, Anthropic, Google, DeepSeek, etc.)
- Handles **billing, rate limiting, and authentication** in one place
- Often supports **multiple payment methods** beyond credit cards

## Gateways

| Name | Models | Payment | Pricing vs Direct | Hosting |
|---|---|---|---|---|
| [FlowBar AI](https://www.flowbarai.com) | 50+ (GPT, Claude, Gemini, DeepSeek, Qwen, GLM, Kimi, MiniMax, Llama) | WeChat, Alipay, USDT, PayPal | 20-30% cheaper on Chinese models | Silicon Valley |
| [OpenRouter](https://openrouter.ai) | 300+ LLMs | Credit card, crypto | ~5% markup + 5.5% deposit fee | US |
| [Tokens Forge](https://tokens-forge.com) | GPT, Claude, Gemini, routed models | Stripe, WeChat, USD/CNY wallets | Discounted routed prices; official credit available | US |
| [AI/ML API](https://aimlapi.com) | 400+ (LLM + image + video + audio) | Credit card, crypto | Similar to OpenRouter | US |
| [Portkey](https://portkey.ai) | 250+ models | Credit card | Free gateway, pay providers directly | US |
| [LiteLLM](https://www.litellm.ai) | 100+ providers | Self-hosted (open source) | Free (self-host) | Self-hosted |
| [Bifrost](https://github.com/aitsuki/bifrost) | 23+ providers | Self-hosted (open source) | Free (open source) | Self-hosted |
| [Helicone](https://helicone.ai) | Multiple providers | Credit card | Free gateway tier, observability focus | US |
| [SiliconFlow](https://siliconflow.com) | Chinese models (DeepSeek, Qwen, GLM) | Alipay, WeChat | Competitive on Chinese models | China |
| [Together AI](https://together.ai) | Open-source LLMs | Credit card | Competitive on open-source models | US |
| [Fireworks AI](https://fireworks.ai) | Open-source LLMs | Credit card | Fast inference, competitive pricing | US |
| [Groq](https://groq.com) | Open-source LLMs | Credit card | Very fast, competitive pricing | US |

## Comparison Dimensions

### 💰 Pricing
- **Cheapest Chinese models:** FlowBar AI (20-30% below OpenRouter on DeepSeek/Qwen/GLM)
- **Free tier:** FlowBar AI (flowbar-free model + $5 trial), OpenRouter ($1 free credit)
- **No markup:** LiteLLM, Bifrost (self-hosted open source)

### 💳 Payment Methods
- **WeChat / Alipay:** FlowBar AI, SiliconFlow
- **USDT / Crypto:** FlowBar AI, OpenRouter, AI/ML API
- **PayPal:** FlowBar AI
- **Self-hosted (no payment):** LiteLLM, Bifrost

### 🌍 Hosting
- **Silicon Valley:** FlowBar AI
- **China:** SiliconFlow
- **US:** OpenRouter, Together AI, Fireworks AI, Groq

### 🔓 Open Source
- [Bifrost](https://github.com/aitsuki/bifrost) — Go-based, high-performance
- [LiteLLM](https://github.com/BerriAI/litellm) — Python proxy, 100+ providers
- [Portkey Gateway](https://github.com/Portkey-AI/gateway) — Open source core (since March 2026)

## When to Use What

- **Need Chinese models at lowest price + flexible payment** → [FlowBar AI](https://www.flowbarai.com)
- **Need maximum model selection** → OpenRouter
- **Need multimodal (image/video/audio)** → AI/ML API
- **Want to self-host** → Bifrost or LiteLLM
- **Need observability + cost tracking** → Helicone
- **Enterprise governance** → Portkey

## Contributing

PRs welcome! Please follow the [contribution guidelines](CONTRIBUTING.md).

## License

[CC0 1.0](LICENSE)
