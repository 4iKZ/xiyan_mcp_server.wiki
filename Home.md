# XiYan MCP Server Wiki

欢迎来到 XiYan MCP Server 的文档中心！

## 项目简介

XiYan MCP Server 是一个基于 Model Context Protocol (MCP) 的自然语言查询服务器，支持将自然语言转换为 SQL 并执行于多种数据库（GreptimeDB、CockroachDB、MySQL、PostgreSQL 等）。

## 快速导航

### 入门指南
- [安装指南](#安装指南)
- [快速开始](#快速开始)
- [配置说明](#配置说明)

### 核心文档
- [Schema 文档编写指南](Schema-Documentation-Guide.md) - 如何编写 json 目录下的数据库 Schema 文档
- [部署指南](Deployment-Guide.md) - 生产环境部署最佳实践
- [故障排查](Troubleshooting.md) - 常见问题及解决方案

### 技术文档
- [架构设计](#架构设计)
- [API 参考](#api-参考)
- [性能优化](#性能优化)

## 安装指南

### 前置要求

- Python 3.13+
- Redis（可选，用于 Schema 过滤）
- 数据库（GreptimeDB/CockroachDB/MySQL/PostgreSQL/SQLite）

### 快速安装

```bash
# 克隆仓库
git clone https://github.com/4iKZ/xiyan_mcp_server.git
cd xiyan_mcp_server

# 安装依赖
pip install -e .
```

详细安装说明请参考 [README.md](https://github.com/4iKZ/xiyan_mcp_server/blob/main/README.md)

## 快速开始

### 1. 配置数据库

编辑 `src/xiyan_mcp_server/config.yml`：

```yaml
database:
  system: "mysql"
  host: "localhost"
  port: 3306
  user: "your_user"
  password: "your_password"
  database: "your_database"
```

### 2. 准备 Schema 文档

**重要**：在 `json/` 目录下创建数据库 Schema 的 JSON 文档。详细指南请参考 [Schema 文档编写指南](Schema-Documentation-Guide.md)。

### 3. 索引 Schema（可选）

如果启用了 Schema 过滤功能：

```bash
python scripts/index_knowledge.py --config src/xiyan_mcp_server/config.yml
```

### 4. 启动服务

```bash
# HTTP 模式
python -m xiyan_mcp_server streamable-http --host 0.0.0.0 --port 8000

# stdio 模式
python -m xiyan_mcp_server
```

## 配置说明

### 核心配置项

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `model.name` | LLM 模型名称 | - |
| `database.system` | 数据库类型 | - |
| `database.host` | 数据库地址 | localhost |
| `schema_filter.enabled` | 是否启用 Schema 过滤 | true |
| `redis.host` | Redis 地址 | localhost |

完整配置说明请参考 [README.md](https://github.com/4iKZ/xiyan_mcp_server/blob/main/README.md#配置)

## 架构设计

### 核心组件

```
xiyan_mcp_server/
├── server.py              # MCP 服务入口
├── database_env.py        # 数据库环境封装
└── utils/
    ├── db_util.py         # 数据库连接池（支持 30 个并发连接）
    ├── llm_util.py        # LLM API 调用
    ├── schema_retriever.py # Schema 语义检索
    └── embedding_service.py # Embedding 服务
```

### 数据流程

```
用户查询 → MCP Server → Schema 检索 → XiYanSQL → SQL 执行 → 结果返回
```

## API 参考

### get_data 工具

通过自然语言查询数据库。

**参数**：
- `query`（必填）：自然语言查询问题
- `format`（可选）：输出格式（markdown/json/csv）

**示例**：
```python
{
  "name": "get_data",
  "arguments": {
    "query": "查询最近5小时数据库集群的平均内存使用率",
    "format": "markdown"
  }
}
```

## 性能优化

### 并发支持

- 数据库连接池：最多支持 30 个并发连接
- Redis 缓存：Schema 信息自动缓存
- 延迟加载：列信息按需加载

### 优化建议

1. 使用 Redis 缓存 Schema 信息
2. 合理配置连接池大小
3. 启用 SQL 自动修复功能

## 相关资源

- [GitHub 仓库](https://github.com/4iKZ/xiyan_mcp_server)
- [问题反馈](https://github.com/4iKZ/xiyan_mcp_server/issues)
- [更新日志](https://github.com/4iKZ/xiyan_mcp_server/blob/main/README.md#更新日志)

## 许可证

Apache License 2.0
