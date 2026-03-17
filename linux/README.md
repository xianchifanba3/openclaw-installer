# Linux Package

这里存放 Linux 版安装器和对应配置文件。

## 当前内容

- `openclaw-installer-linux`
- `installer.json`
- `openclaw-installer-linux.tar.gz`

## 使用方式

先编辑 `installer.json`，然后在本目录执行：

```bash
chmod +x ./openclaw-installer-linux
./openclaw-installer-linux --config ./installer.json --dry-run
./openclaw-installer-linux --config ./installer.json
./openclaw-installer-linux --uninstall --dry-run
./openclaw-installer-linux --uninstall-all --yes --dry-run
```

说明：当前版本的 `installer.json` 支持 `//` 和 `/* ... */` 注释，可以直接在文件里写中文说明。

如果你希望程序自动读取配置，也可以直接运行：

```bash
./openclaw-installer-linux
```

当前随包的 `installer.json` 默认会在安装 CLI 后继续执行 `openclaw onboard`，并支持通过 `configValues` 追加安装后的配置。
当前默认值还会一起安装 daemon、保留 Dashboard/UI，并自动为本地 Gateway 生成 token 鉴权。

## 最先该改什么

`installer.json` 里最常改的不是端口或 health check，而是 `openclaw.authChoice` 这一组模型字段。

如果它保持：

```json
"authChoice": "skip"
```

就表示安装器会装好 OpenClaw CLI、daemon 和 Gateway，但不会替你配置模型，所以还不能直接聊天。

如果你想让空环境执行脚本后就能直接开始用，通常先确认这 4 项：

```json
"authChoice": "openai-api-key",
"secretInputMode": "ref",
"openaiApiKey": "${OPENAI_API_KEY}",
"acceptRisk": true
```

其中：

- `acceptRisk=true`：当前 `nonInteractive=true` 时，OpenClaw 通常要求显式接受这项确认，不然 onboarding 会中止
- `authChoice`：选择模型 / provider 类型
- `secretInputMode`：决定密钥来自环境变量、明文配置，还是交互输入
- 对应的 `xxxApiKey` / `remoteToken` 等字段：真正把模型凭证接进去

## 三种密钥输入方式

- `ref`
  推荐给自动化安装。配置里写 `${ENV_NAME}`，真正的值来自环境变量。
- `inline`
  直接把 key 写进 `installer.json`。适合临时测试，不适合长期保存。
- `prompt`
  onboarding 时再交互输入。通常要把 `install.nonInteractive` 改成 `false`。

Linux 下，最常见的环境变量写法是：

```bash
export OPENAI_API_KEY="replace-me"
export OPENROUTER_API_KEY="replace-me"
export OPENCLAW_REMOTE_TOKEN="replace-me"
```

## 本地模式怎么选模型

本地模式时，保持：

```json
"mode": "local"
```

然后选择一个 `authChoice`，再补它对应的字段。

| `authChoice` | 还需要补的字段 | 常见环境变量名 |
| --- | --- | --- |
| `skip` | 不补模型字段 | 无 |
| `openai-api-key` | `openaiApiKey` | `OPENAI_API_KEY` |
| `anthropic-api-key` | `anthropicApiKey` | `ANTHROPIC_API_KEY` |
| `openrouter-api-key` | `openrouterApiKey` | `OPENROUTER_API_KEY` |
| `gemini-api-key` | `geminiApiKey` | `GEMINI_API_KEY` |
| `mistral-api-key` | `mistralApiKey` | `MISTRAL_API_KEY` |
| `ai-gateway-api-key` | `aiGatewayApiKey` | `AI_GATEWAY_API_KEY` |
| `moonshot-api-key` | `moonshotApiKey` | `MOONSHOT_API_KEY` |
| `kimi-code-api-key` | `kimiCodeApiKey` | `KIMI_CODE_API_KEY` |
| `zai-api-key` | `zaiApiKey` | `ZAI_API_KEY` |
| `minimax-api-key` | `minimaxApiKey` | `MINIMAX_API_KEY` |
| `opencode-zen-api-key` | `opencodeZenApiKey` | `OPENCODE_ZEN_API_KEY` |
| `opencode-go-api-key` | `opencodeGoApiKey` | `OPENCODE_GO_API_KEY` |
| `custom-api-key` | `customApiKey` + `customBaseUrl` + `customModelId` | `CUSTOM_API_KEY` |

统一操作步骤：

1. 保持 `mode=local`
2. 把 `authChoice` 改成你要的 provider
3. 选择 `secretInputMode`
4. 补对应的 `xxxApiKey` 字段
5. 运行安装器

例如 OpenAI：

```json
"authChoice": "openai-api-key",
"secretInputMode": "ref",
"openaiApiKey": "${OPENAI_API_KEY}",
"acceptRisk": true
```

例如 OpenRouter：

```json
"authChoice": "openrouter-api-key",
"secretInputMode": "ref",
"openrouterApiKey": "${OPENROUTER_API_KEY}",
"acceptRisk": true
```

例如自定义兼容 OpenAI 的 provider：

```json
"authChoice": "custom-api-key",
"secretInputMode": "ref",
"customApiKey": "${CUSTOM_API_KEY}",
"customBaseUrl": "https://your-provider.example/v1",
"customModelId": "your-model-id",
"acceptRisk": true
```

## Remote 模式怎么接

`remote` 不是 `authChoice` 的值，而是 `openclaw.mode` 的值。

如果你已经有一台远端 OpenClaw，只想让当前机器连过去，最少改这些字段：

```json
"mode": "remote",
"authChoice": "skip",
"secretInputMode": "ref",
"remoteUrl": "https://your-openclaw-server",
"remoteToken": "${OPENCLAW_REMOTE_TOKEN}",
"acceptRisk": true
```

说明：

- `remoteUrl`：远端 OpenClaw 的地址
- `remoteToken`：远端访问令牌
- `authChoice` 在 remote 模式下通常保持 `skip` 即可，因为你不再走本地 provider key

Linux 下常见用法：

```bash
export OPENCLAW_REMOTE_TOKEN="replace-me"
./openclaw-installer-linux --config ./installer.json
```

## 跑安装器前后的最小步骤

本地 OpenAI 例子：

```bash
export OPENAI_API_KEY="replace-me"
chmod +x ./openclaw-installer-linux
./openclaw-installer-linux --config ./installer.json
```

跑完后建议检查：

```bash
openclaw config validate
openclaw status
openclaw dashboard
```

卸载现在也走统一入口：

- 标准卸载：`./openclaw-installer-linux --uninstall`
- 完全卸载：`./openclaw-installer-linux --uninstall-all --yes`
- 保留工作区：`./openclaw-installer-linux --uninstall-all --keep-workspace --yes`

## 重新构建

从 `source/` 目录重新打包：

```bash
cd ../source
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o ../linux/openclaw-installer-linux .
```
