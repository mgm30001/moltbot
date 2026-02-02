# Moltbot MiniMax M2.1 配置

这是 Moltbot Agent 使用 MiniMax M2.1 模型的配置项目。

## 项目概述

本项目配置了 Moltbot Agent 以使用 MiniMax AI 的 M2.1 模型，通过 OpenAI 兼容 API 格式进行交互。

## 配置说明

### Provider 配置

- **Provider Type**: OpenAI (兼容模式)
- **Base URL**: 使用 MiniMax 中转站
- **Model ID**: minimaxai/minimax-m2.1
- **API Type**: openai-completions

### 关键配置文件

- `.clawdbot/moltbot.json` - 主配置文件
- `.clawdbot/agents/main/agent/moltbot.json` - Agent 特定配置

## 本地设置

### 环境变量

创建 `.env` 文件并添加以下内容：

```env
MINIMAX_API_KEY=your_api_key_here
MINIMAX_BASE_URL=https://your-minimax-gateway.com/v1
```

### 配置示例

```json
{
  "models": {
    "providers": {
      "openai": {
        "baseUrl": "https://your-minimax-gateway.com/v1",
        "apiKey": "your_api_key_here",
        "api": "openai-completions",
        "models": [
          {
            "id": "minimaxai/minimax-m2.1",
            "name": "MiniMax M2.1",
            "reasoning": false,
            "input": ["text"],
            "contextWindow": 200000,
            "maxTokens": 8192
          }
        ]
      }
    }
  }
}
```

## 使用方法

### 启动 Gateway

```bash
cd moltbot
pnpm moltbot gateway
```

### 测试 Agent

```bash
pnpm moltbot agent --agent main --message "你的测试消息"
```

### 列出可用模型

```bash
pnpm moltbot models list
```

## 注意事项

⚠️ **安全提醒**：
- 不要将包含 API key 的配置文件提交到公开仓库
- 使用 `.gitignore` 排除敏感文件
- 在生产环境中使用环境变量管理认证信息

## 模型特性

- **Model**: MiniMax M2.1
- **Context Window**: 200,000 tokens
- **Max Tokens**: 8,192 tokens
- **Input Types**: Text
- **API Format**: OpenAI Compatible

## 测试结果

✅ 模型已成功配置并可以正常响应中文消息。

---

## License

请参考 Moltbot 项目原始许可证。
