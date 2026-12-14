# Anthropic Messages API 经中转直连示例（curl / Python / Node）

> 面向要在代码里直连"Anthropic 协议兼容中转站"的开发者。三份最小可运行示例 + 流式 + 常见错。
> 最后更新：2026-12 · 有问题欢迎 issue

## 协议要点

Anthropic Messages API 的三个关键点：

- 端点：`POST {base_url}/v1/messages`
- 鉴权头：`x-api-key: <KEY>` + `anthropic-version: 2023-06-01`
- 请求体：`model` / `max_tokens` / `messages`（与官方一致，中转站按官方格式收发）

## 1. curl

```bash
curl https://你的中转域名/v1/messages \
  -H "x-api-key: sk-你的中转Key" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": "Hello"}
    ]
  }'
```

## 2. Python（官方 SDK，改 base_url）

```python
from anthropic import Anthropic

client = Anthropic(
    base_url="https://你的中转域名",   # 只写根域名
    api_key="sk-你的中转Key",
)

msg = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
print(msg.content[0].text)
```

```bash
pip install anthropic
```

## 3. Node（官方 SDK，改 baseURL）

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  baseURL: "https://你的中转域名",
  apiKey: "sk-你的中转Key",
});

const msg = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello" }],
});
console.log(msg.content[0].text);
```

```bash
npm install @anthropic-ai/sdk
```

## 4. 流式（SSE）

SDK 里加 `stream=True` / `stream: true` 即可，事件类型与官方一致（`message_start` / `content_block_delta` / `message_stop`）。**如果中转站流式不稳，先用非流式确认连通性再排查站方。**

## 常见错

| 现象 | 原因 |
|---|---|
| 401 | Key 错或没传 `x-api-key`（有些站同时接受 `Authorization: Bearer`，以站方文档为准） |
| 404 | base_url 带了 `/v1/messages`（SDK 自动拼路径，只写根域名） |
| `model not found` | 站方模型名与官方不同，用站方模型广场的名字 |
| SDK 版本过老 | 旧版 SDK 强制官方域名校验，升级到最新版 |

## 相关仓库

- [claude-code-zhongzhuan](https://github.com/yoyo-sincerely/claude-code-zhongzhuan) — Claude Code 接中转
- [codex-api-zhongzhuan](https://github.com/yoyo-sincerely/codex-api-zhongzhuan) — Codex CLI 接中转
- [gemini-cli-proxy](https://github.com/yoyo-sincerely/gemini-cli-proxy) — Gemini CLI 接中转

## 自荐

本站 **追光API**（chaselux.com）即 Anthropic 协议兼容中转，上面三份示例直接可用：注册送 ¥10 等值额度：

👉 [chaselux.com/register?promo_code=GHTOOL](https://chaselux.com/register?promo_code=GHTOOL)

（本条为仓库维护者自荐。示例代码对任何 Anthropic 协议兼容中转通用。）
