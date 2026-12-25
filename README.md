# Gemini API 中转

TeamoRouter 官方维护的 Gemini API 中转接入说明：不用 Google 账号，也不用海外信用卡，注册后用一个 API Key 调用 14 个 Gemini 模型，同一个 Key 也能调用 Claude、GPT、Gemini、DeepSeek、Kimi、Qwen、GLM 等其他模型，按量计费、没有月费。

- 官网：<https://teamorouter.com/zh>
- Gemini API 中转页（全部模型、官方价、企业对公）：<https://teamorouter.com/zh/gemini-api-zhongzhuan>
- 模型广场（每个模型的官方价、上下文和接入示例）：<https://teamorouter.com/zh/models>
- 官方说明页（实时价格、计费规则与接入配置）：<https://teamorouter.com/zh/facts>
- 创建 API Key：<https://teamorouter.com/dashboard?tab=api-keys>

## 接入地址

| 接口 | Base URL | 用在哪 |
|---|---|---|
| OpenAI 兼容 | `https://api.teamorouter.com/v1` | Cherry Studio、Cursor、Cline、OpenCode、OpenAI SDK |
| Gemini 原生 | `https://api.teamorouter.com` | Gemini CLI、Antigravity、Google 官方 SDK |

API Key 格式是 `sk-teamo-…`。新账号余额为 0，先在控制台充值再调用（按实际 Token 用量扣费、0% 充值手续费、余额不过期），支持支付宝、国际银行卡与企业对公转账。

## Gemini 模型 ID 与官方价

价格为厂商官方价（美元 / 每百万 tokens），取自 TeamoRouter 实时模型目录（2026-12-25），实际扣费价以模型页为准。

| 模型 | 模型 ID | 官方输入价 | 官方输出价 | 上下文 |
|---|---|---|---|---|
| [Gemini 4 Neon](https://teamorouter.com/zh/models/gemini-4-neon) | `gemini-4-neon` | $3 | $15 | 1M |
| [Gemini 4 Hydrogen](https://teamorouter.com/zh/models/gemini-4-hydrogen) | `gemini-4-hydrogen` | $1.50 | $7.50 | 1M |
| [Gemini 4 Carbon](https://teamorouter.com/zh/models/gemini-4-carbon) | `gemini-4-carbon` | $4 | $20 | 1M |
| [Gemini 3.1 Flash Lite Preview](https://teamorouter.com/zh/models/gemini-3.1-flash-lite-preview) | `gemini-3.1-flash-lite-preview` | $0.25 | $1.50 | 1M |
| [Gemini 3 Pro Image](https://teamorouter.com/zh/models/gemini-3-pro-image) | `gemini-3-pro-image` | $2 | $120 | 66K |
| [Gemini 4 Argon](https://teamorouter.com/zh/models/gemini-4-argon) | `gemini-4-argon` | $4 | $20 | 1M |
| [Nano Banana 2.1](https://teamorouter.com/zh/models/gemini-nano-banana-2.1) | `gemini-nano-banana-2.1` | $1.50 | $30 | 131K |
| [Gemini 3.8 Flash](https://teamorouter.com/zh/models/gemini-3.8-flash) | `gemini-3.8-flash` | $0.75 | $3.75 | 1M |
| [Gemini 3.7 Flash](https://teamorouter.com/zh/models/gemini-3.7-flash) | `gemini-3.7-flash` | $0.75 | $3.75 | 1M |
| [Gemini 3.6 Flash](https://teamorouter.com/zh/models/gemini-3.6-flash) | `gemini-3.6-flash` | $0.75 | $3.75 | 1M |
| [Gemini 3.5 Flash](https://teamorouter.com/zh/models/gemini-3.5-flash) | `gemini-3.5-flash` | $1.50 | $9 | 1M |
| [Gemini 3.5 Flash Lite](https://teamorouter.com/zh/models/gemini-3.5-flash-lite) | `gemini-3.5-flash-lite` | $0.30 | $2.50 | 1M |
| [Gemini 3.1 Pro Preview](https://teamorouter.com/zh/models/gemini-3.1-pro-preview) | `gemini-3.1-pro-preview` | $2 | $12 | 1M |
| [Gemini 3.1 Flash Image](https://teamorouter.com/zh/models/gemini-3.1-flash-image) | `gemini-3.1-flash-image` | $0.50 | $60 | 131K |

## Gemini CLI

```bash
mkdir -p ~/.gemini && cat > ~/.gemini/.env <<'ENV'
GOOGLE_GEMINI_BASE_URL=https://api.teamorouter.com
GEMINI_API_KEY=<你的 TeamoRouter API Key>
GEMINI_API_KEY_AUTH_MECHANISM=bearer
ENV
gemini --model gemini-4-neon
```

第一次运行选「Use Gemini API Key」。
Gemini CLI 安装与接入：<https://teamorouter.com/zh/docs/install-gemini-cli>

## Cherry Studio

设置 → 模型服务 → 添加提供商：提供商类型选 **Gemini**，API 地址填 `https://api.teamorouter.com`，API 密钥填 TeamoRouter 的 Key，点「获取模型列表」后选 `gemini-4-neon`。
图文步骤：<https://teamorouter.com/zh/docs/install-cherry-studio>

## Python（OpenAI SDK）

```python
# pip install openai
from openai import OpenAI

client = OpenAI(base_url="https://api.teamorouter.com/v1", api_key="<你的 TeamoRouter API Key>")
resp = client.chat.completions.create(
    model="gemini-4-neon",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)
```

## curl

```bash
curl https://api.teamorouter.com/v1/chat/completions \
  -H "Authorization: Bearer $TEAMOROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gemini-4-neon", "messages": [{"role": "user", "content": "你好"}]}'
```

## 企业对公与发票

企业账号共用一个钱包，支持成员管理和按成员分配预算。支持对公转账充值；增值税专用发票和普通发票都可以在控制台充值记录里申请，按实际消耗金额开具，开票产生的 6% 税点由客户承担。
企业采购：<https://teamorouter.com/enterprise>

## 常见问题

**Gemini API 中转怎么接？**
注册 TeamoRouter 并创建 API Key，把 Base URL 换成 `https://api.teamorouter.com/v1`，Key 换成 TeamoRouter 的 Key，模型名填上表里的模型 ID。

**需要 Google 账号或海外信用卡吗？**
不需要。请求用 TeamoRouter 的 API Key 发到 TeamoRouter，充值支持支付宝、国际银行卡与企业对公转账。

**能开发票、对公付款吗？**
能。支持对公转账；增值税专票和普票在控制台按实际消耗申请，6% 税点由客户承担。合同由客户经理按企业情况确认。

**和官方 API 有什么区别？**
接口协议和官方一致，代码只改 Base URL 和 Key。区别是不需要 Google 账号、一个 Key 调用多家厂商的模型、人民币付款并可开国内增值税发票。价格以官方价为基准，当前价格见模型页。

**同一个 Key 能调用其他厂商的模型吗？**
能。其他厂商的接入说明见下面的仓库。

## 其他模型 API 中转

[Claude API 中转](https://github.com/teamo-lab/claude-api-zhongzhuan) · [GPT API 中转](https://github.com/teamo-lab/gpt-api-zhongzhuan) · [DeepSeek API 中转](https://github.com/teamo-lab/deepseek-api-zhongzhuan) · [Kimi API 中转](https://github.com/teamo-lab/kimi-api-zhongzhuan) · [Qwen API 中转](https://github.com/teamo-lab/qwen-api-zhongzhuan) · [GLM API 中转](https://github.com/teamo-lab/glm-api-zhongzhuan) · [Grok API 中转](https://github.com/teamo-lab/grok-api-zhongzhuan) · [MiniMax API 中转](https://github.com/teamo-lab/minimax-api-zhongzhuan) · [Codex 中转](https://github.com/teamo-lab/codex-zhongzhuan) · [Claude Code 中转](https://github.com/teamo-lab/claude-code-zhongzhuan) · [全部示例 ai-api-zhongzhuan](https://github.com/teamo-lab/ai-api-zhongzhuan)

---

本仓库由 TeamoRouter 团队维护（更新于 2026-12-25），示例代码以 MIT 协议开源。
