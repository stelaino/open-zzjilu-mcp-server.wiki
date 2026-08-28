## Cursor

编辑 `~/.cursor/mcp.json` 或项目级 `.cursor/mcp.json`：

### macOS / Linux

```json
{
  "mcpServers": {
    "zzjilu": {
      "command": "npx",
      "args": ["--yes", "github:stelaino/open-zzjilu-mcp-server", "open-zzjilu-mcp-server"],
      "env": {
        "ZZJL_API_KEY": "<你的 API Key>"
      }
    }
  }
}
```

### Windows

```json
{
  "mcpServers": {
    "zzjilu": {
      "command": "cmd",
      "args": ["/c", "npx", "--yes", "github:stelaino/open-zzjilu-mcp-server", "open-zzjilu-mcp-server"],
      "env": {
        "ZZJL_API_KEY": "<你的 API Key>"
      }
    }
  }
}
```

### 本地构建方式（跨平台）

```json
{
  "mcpServers": {
    "zzjilu": {
      "command": "node",
      "args": ["/absolute/path/to/open-zzjilu-mcp-server/dist/index.js"],
      "env": {
        "ZZJL_API_KEY": "<你的 API Key>"
      }
    }
  }
}
```

---

## Claude Desktop

编辑 `~/Library/Application Support/Claude/claude_desktop_config.json`（macOS）：

```json
{
  "mcpServers": {
    "zzjilu": {
      "command": "npx",
      "args": ["--yes", "github:stelaino/open-zzjilu-mcp-server", "open-zzjilu-mcp-server"],
      "env": {
        "ZZJL_API_KEY": "<你的 API Key>"
      }
    }
  }
}
```

---

## Windsurf / 其他 MCP 客户端

大多数 MCP 客户端使用相同的 JSON 配置格式。关键字段：

- `command`: 可执行命令（`npx` 或 `node`）
- `args`: 命令参数
- `env`: 环境变量，必须包含 `ZZJL_API_KEY`

---

## 环境变量

| 变量 | 必需 | 说明 |
|------|------|------|
| `ZZJL_API_KEY` | 是 | 智在记录 API Key |

获取地址：[智在记录开发者中心](https://zzjilu.com/pc/developer)

## 代理配置

如果在需要代理的网络环境中使用，在 `env` 中添加：

```json
{
  "env": {
    "ZZJL_API_KEY": "<你的 API Key>",
    "https_proxy": "http://127.0.0.1:7890"
  }
}
```
