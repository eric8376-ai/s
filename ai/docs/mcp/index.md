# 🔧 MCP 工具集成

Model Context Protocol (MCP) 是 Anthropic 推出的标准化工具协议。

## 什么是 MCP

MCP 是一种让 AI 模型与外部工具、数据源交互的开放协议。

### 核心概念

| 概念 | 说明 |
|------|------|
| Tool | 可调用的函数 |
| Resource | 可读取的资源 |
| Prompt | 预定义的提示模板 |

## MCP 架构

```
┌─────────────────┐
│   Claude Code   │
│   (MCP Client)  │
└────────┬────────┘
         │ MCP Protocol
         ▼
┌─────────────────┐
│   MCP Server    │
│  (工具提供者)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  外部服务/API    │
└─────────────────┘
```

## 开发 MCP Server

### Python (FastMCP)

```python
from mcp.server import FastMCP

mcp = FastMCP("my-server")

@mcp.tool()
def get_weather(city: str) -> str:
    """获取城市天气"""
    return f"{city}今天晴，25°C"

if __name__ == "__main__":
    mcp.run()
```

### TypeScript

```typescript
import { McpServer } from "@modelcontextprotocol/sdk";

const server = new McpServer({
  name: "my-server",
  version: "1.0.0"
});

server.tool("get_weather",
  { city: z.string() },
  async ({ city }) => ({
    content: [{ type: "text", text: `${city}今天晴，25°C` }]
  })
);
```

## 常用 MCP Server

| Server | 功能 |
|--------|------|
| filesystem | 文件系统操作 |
| postgres/sqlite | 数据库查询 |
| github | GitHub API |
| puppeteer | 浏览器自动化 |
| brave-search | 网页搜索 |

## 配置方式

在 `settings.json` 中配置：

```json
{
  "mcpServers": {
    "my-server": {
      "command": "python",
      "args": ["server.py"]
    }
  }
}
```

## 最佳实践

1. **单一职责** - 每个Server专注一个领域
2. **清晰描述** - 工具说明要详细准确
3. **参数校验** - 严格验证输入参数
4. **错误处理** - 返回有意义的错误信息

---

[[project/|→ 实战项目]]
