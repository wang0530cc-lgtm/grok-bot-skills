---
name: zenmux
description: 需要通过 ZenMux 调用第三方模型、查可用模型清单，或用 OpenAI 兼容接口做对话、出图、出视频、语音时使用。
---
# ZenMux

用户的 ZenMux 账户调第三方模型。这不会替换 bot 自己的对话模型，只在需要另外调模型时用。

## 密钥

优先从 `/home/box/.config/zenmux/api_key` 读取（文件权限 600）；文件不在再退回环境变量 `ZENMUX_API_KEY`。

永远不要把密钥写进聊天、技能、日志或回复里。Shell 里用 `$(tr -d '\n' < /home/box/.config/zenmux/api_key)`，不要 `echo` 密钥本身。

## 调用

- Base URL：`https://zenmux.ai/api/v1`
- 鉴权：`Authorization: Bearer <key>`
- 兼容 OpenAI Chat Completions：`POST https://zenmux.ai/api/v1/chat/completions`
- 模型列表：`GET https://zenmux.ai/api/v1/models`（直接拉现活目录，不要背诵旧清单）
- 模型 id 格式：`厂商/模型名`，例如 `anthropic/claude-sonnet-5.5`、`google/gemini-4-carbon`

调用前先 `GET /models` 确认该 id 还在；价格看返回里的 `pricings`，文字模型通常是每百万 tokens 的美元价，视频常是按秒。

失败时只报状态码和错误信息，不要把请求头或密钥贴出来。
