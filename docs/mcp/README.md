# MCP (Model Context Protocol)

## 目录
- [什么是 MCP](#什么是-mcp)
- [核心概念](#核心概念)
- [使用场景](#使用场景)
- [实现指南](#实现指南)
- [最佳实践](#最佳实践)

## 什么是 MCP

### 简介
Model Context Protocol (MCP) 是 Anthropic 开发的开放协议，用于在 AI 应用和外部数据源、工具之间建立标准化连接。

### 核心价值
- **标准化**: 统一的接口规范
- **可扩展**: 轻松添加新功能
- **互操作**: 不同工具间协同工作
- **安全性**: 受控的数据访问

### 应用场景
- 让 AI 访问本地文件系统
- 连接数据库查询数据
- 调用外部 API
- 执行系统命令
- 集成业务系统

## 核心概念

### 资源 (Resources)
AI 可以访问的数据源：
```json
{
  "resources": [
    {
      "uri": "file:///path/to/document.txt",
      "name": "Project Documentation",
      "mimeType": "text/plain"
    }
  ]
}
```

### 工具 (Tools)
AI 可以调用的函数：
```json
{
  "tools": [
    {
      "name": "search_database",
      "description": "Search the product database",
      "inputSchema": {
        "type": "object",
        "properties": {
          "query": {"type": "string"}
        }
      }
    }
  ]
}
```

### 提示词 (Prompts)
预定义的提示词模板：
```json
{
  "prompts": [
    {
      "name": "code_review",
      "description": "Review code for best practices",
      "arguments": [
        {
          "name": "code",
          "description": "Code to review"
        }
      ]
    }
  ]
}
```

## 架构设计

### 组件关系
```
┌─────────────────┐
│   AI Client     │ (Claude, ChatGPT)
│   (Host)        │
└────────┬────────┘
         │ MCP Protocol
         │
┌────────▼────────┐
│  MCP Server     │
│  (Connector)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
┌───▼──┐ ┌───▼───┐
│ Data │ │ Tools │
└──────┘ └───────┘
```

### 通信流程
1. **发现**: Client 查询 Server 能力
2. **请求**: Client 请求资源或调用工具
3. **执行**: Server 处理请求
4. **响应**: Server 返回结果
5. **迭代**: 根据结果继续对话

## 使用场景

### 1. 文件系统访问

#### 场景描述
让 AI 读取和分析本地文件

#### 实现示例
```python
# MCP Server 实现
class FileSystemServer:
    def list_resources(self):
        return [
            {
                "uri": f"file://{path}",
                "name": os.path.basename(path),
                "mimeType": "text/plain"
            }
            for path in self.allowed_paths
        ]
    
    def read_resource(self, uri):
        path = uri.replace("file://", "")
        with open(path, 'r') as f:
            return f.read()
```

#### 使用示例
```
用户: 分析 /path/to/project 目录下的代码结构
AI: [通过 MCP 访问文件系统]
AI: 这个项目包含以下模块...
```

### 2. 数据库集成

#### 场景描述
让 AI 查询和分析数据库数据

#### 实现示例
```python
class DatabaseServer:
    def get_tools(self):
        return [
            {
                "name": "query_database",
                "description": "Execute SQL query",
                "inputSchema": {
                    "type": "object",
                    "properties": {
                        "query": {"type": "string"}
                    }
                }
            }
        ]
    
    def call_tool(self, name, arguments):
        if name == "query_database":
            return self.execute_query(arguments["query"])
```

#### 使用示例
```
用户: 过去一周销售额最高的产品是什么？
AI: [调用 query_database 工具]
AI: 根据数据，上周销售额最高的是...
```

### 3. API 集成

#### 场景描述
让 AI 调用外部 API 服务

#### 实现示例
```python
class APIServer:
    def get_tools(self):
        return [
            {
                "name": "fetch_weather",
                "description": "Get weather information",
                "inputSchema": {
                    "type": "object",
                    "properties": {
                        "city": {"type": "string"}
                    }
                }
            }
        ]
    
    def call_tool(self, name, arguments):
        if name == "fetch_weather":
            return requests.get(
                f"https://api.weather.com/{arguments['city']}"
            ).json()
```

### 4. 开发工具集成

#### Git 集成
```python
class GitServer:
    def get_tools(self):
        return [
            {
                "name": "git_log",
                "description": "Get git commit history"
            },
            {
                "name": "git_diff",
                "description": "Show changes in working directory"
            }
        ]
```

#### 构建工具集成
```python
class BuildServer:
    def get_tools(self):
        return [
            {
                "name": "run_tests",
                "description": "Execute test suite"
            },
            {
                "name": "build_project",
                "description": "Build the project"
            }
        ]
```

## 实现指南

### 快速开始

#### 1. 安装 MCP SDK
```bash
# Python
pip install mcp

# TypeScript
npm install @modelcontextprotocol/sdk
```

#### 2. 创建简单 Server
```python
from mcp import Server

server = Server("my-server")

@server.list_resources()
async def list_resources():
    return [
        {
            "uri": "demo://hello",
            "name": "Hello Resource",
            "mimeType": "text/plain"
        }
    ]

@server.read_resource()
async def read_resource(uri):
    if uri == "demo://hello":
        return "Hello from MCP!"

if __name__ == "__main__":
    server.run()
```

#### 3. 配置 Client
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

### 完整示例：文件系统 Server

```python
import os
from mcp import Server, Resource, Tool
from pathlib import Path

class FileSystemServer:
    def __init__(self, root_path):
        self.root_path = Path(root_path)
        self.server = Server("filesystem")
        self.setup_handlers()
    
    def setup_handlers(self):
        @self.server.list_resources()
        async def list_resources():
            resources = []
            for file in self.root_path.rglob("*.txt"):
                resources.append(Resource(
                    uri=f"file://{file}",
                    name=file.name,
                    mimeType="text/plain",
                    description=f"Text file: {file.name}"
                ))
            return resources
        
        @self.server.read_resource()
        async def read_resource(uri):
            path = Path(uri.replace("file://", ""))
            if not path.is_relative_to(self.root_path):
                raise ValueError("Access denied")
            return path.read_text()
        
        @self.server.list_tools()
        async def list_tools():
            return [
                Tool(
                    name="search_files",
                    description="Search files by pattern",
                    inputSchema={
                        "type": "object",
                        "properties": {
                            "pattern": {"type": "string"}
                        }
                    }
                )
            ]
        
        @self.server.call_tool()
        async def call_tool(name, arguments):
            if name == "search_files":
                pattern = arguments["pattern"]
                results = list(self.root_path.rglob(pattern))
                return [str(r) for r in results]
    
    def run(self):
        self.server.run()

if __name__ == "__main__":
    server = FileSystemServer("/path/to/documents")
    server.run()
```

## 最佳实践

### 安全性

#### 1. 访问控制
```python
class SecureServer:
    def __init__(self):
        self.allowed_paths = ["/safe/path1", "/safe/path2"]
    
    def validate_access(self, path):
        real_path = os.path.realpath(path)
        return any(
            real_path.startswith(allowed) 
            for allowed in self.allowed_paths
        )
```

#### 2. 输入验证
```python
def validate_tool_input(schema, arguments):
    # 验证参数类型
    # 检查必需字段
    # 清理危险输入
    pass
```

#### 3. 错误处理
```python
@server.call_tool()
async def call_tool(name, arguments):
    try:
        return execute_tool(name, arguments)
    except PermissionError:
        return {"error": "Access denied"}
    except Exception as e:
        return {"error": f"Error: {str(e)}"}
```

### 性能优化

#### 1. 缓存
```python
from functools import lru_cache

@lru_cache(maxsize=100)
def read_file(path):
    with open(path) as f:
        return f.read()
```

#### 2. 异步处理
```python
import asyncio

async def batch_read_files(paths):
    tasks = [read_file_async(p) for p in paths]
    return await asyncio.gather(*tasks)
```

#### 3. 分页
```python
def list_resources(page=1, per_page=50):
    start = (page - 1) * per_page
    end = start + per_page
    return resources[start:end]
```

### 可维护性

#### 1. 模块化
```python
# resources.py
class ResourceManager:
    def list_resources(self):
        pass

# tools.py
class ToolManager:
    def list_tools(self):
        pass

# server.py
server = Server("my-server")
server.add_manager(ResourceManager())
server.add_manager(ToolManager())
```

#### 2. 日志记录
```python
import logging

logger = logging.getLogger(__name__)

@server.call_tool()
async def call_tool(name, arguments):
    logger.info(f"Tool called: {name}")
    result = execute_tool(name, arguments)
    logger.info(f"Tool result: {result}")
    return result
```

#### 3. 配置管理
```yaml
# config.yaml
server:
  name: my-server
  host: localhost
  port: 8000

resources:
  root_path: /path/to/data
  allowed_extensions: [".txt", ".md", ".json"]

tools:
  enabled: ["search", "analyze"]
  timeout: 30
```

## 常见问题

### Q: MCP vs API 有什么区别？
A: MCP 专为 AI 交互设计，提供标准化的上下文和工具发现机制，而 API 更通用。

### Q: 如何保护敏感数据？
A: 实现访问控制、使用白名单、加密传输、审计日志。

### Q: 性能如何优化？
A: 使用缓存、异步处理、分页加载、懒加载。

### Q: 如何调试 MCP Server？
A: 使用日志记录、MCP Inspector 工具、单元测试。

## 进阶主题

### 1. 自定义协议扩展
```python
class CustomServer(Server):
    def __init__(self):
        super().__init__()
        self.add_capability("custom_feature")
    
    def handle_custom_request(self, request):
        # 自定义处理逻辑
        pass
```

### 2. 多 Server 组合
```json
{
  "mcpServers": {
    "files": {"command": "python file_server.py"},
    "database": {"command": "python db_server.py"},
    "api": {"command": "python api_server.py"}
  }
}
```

### 3. 与现有系统集成
```python
class LegacySystemBridge:
    def __init__(self, legacy_api):
        self.api = legacy_api
        self.server = Server("legacy-bridge")
    
    def expose_as_mcp(self):
        # 将遗留系统功能暴露为 MCP 接口
        pass
```

## 相关资源

- [MCP 官方文档](https://modelcontextprotocol.io/)
- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [MCP SDK (Python)](https://github.com/anthropics/anthropic-sdk-python)
- [MCP SDK (TypeScript)](https://github.com/anthropics/anthropic-sdk-typescript)
- [示例项目](https://github.com/anthropics/mcp-examples)
