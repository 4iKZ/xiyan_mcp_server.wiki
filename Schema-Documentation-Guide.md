# Schema 文档编写指南

本文档说明如何为 XiYan MCP Server 编写数据库 Schema 文档。

## 为什么需要 Schema 文档？

XiYan MCP Server 使用语义检索来选择相关的数据库表和列。这依赖于 `json/` 目录下的结构化文档，这些文档描述了：

- 表名和业务含义
- 列名、数据类型和用途
- 表之间的关系
- 业务规则和约束

## 文档位置

所有 Schema 文档应放在项目的 `json/` 目录下：

```
xiyan_mcp_server/
└── json/
    ├── users.json           # 用户表
    ├── orders.json          # 订单表
    ├── products.json        # 产品表
    └── ...
```

## 文档格式

每个表对应一个 JSON 文件，格式如下：

### 基本结构

```json
{
  "table_name": "users",
  "table_comment": "用户信息表",
  "columns": [
    {
      "column_name": "id",
      "data_type": "bigint",
      "column_comment": "用户唯一标识"
    },
    {
      "column_name": "username",
      "data_type": "varchar(50)",
      "column_comment": "用户登录名"
    },
    {
      "column_name": "email",
      "data_type": "varchar(100)",
      "column_comment": "用户邮箱地址"
    },
    {
      "column_name": "created_at",
      "data_type": "timestamp",
      "column_comment": "账号创建时间"
    }
  ]
}
```

### 完整示例（带关系和约束）

```json
{
  "table_name": "orders",
  "table_comment": "订单表，记录用户的购买订单信息",
  "business_context": "存储用户在平台上的所有订单，包括待支付、已支付、发货中、已完成等状态的订单",
  "columns": [
    {
      "column_name": "id",
      "data_type": "bigint",
      "column_comment": "订单唯一标识"
    },
    {
      "column_name": "user_id",
      "data_type": "bigint",
      "column_comment": "下单用户ID，关联users表"
    },
    {
      "column_name": "product_id",
      "data_type": "bigint",
      "column_comment": "购买商品ID，关联products表"
    },
    {
      "column_name": "quantity",
      "data_type": "int",
      "column_comment": "购买数量"
    },
    {
      "column_name": "total_amount",
      "data_type": "decimal(10,2)",
      "column_comment": "订单总金额"
    },
    {
      "column_name": "status",
      "data_type": "varchar(20)",
      "column_comment": "订单状态：pending(待支付), paid(已支付), shipped(已发货), completed(已完成), cancelled(已取消)"
    },
    {
      "column_name": "created_at",
      "data_type": "timestamp",
      "column_comment": "订单创建时间"
    },
    {
      "column_name": "updated_at",
      "data_type": "timestamp",
      "column_comment": "订单最后更新时间"
    }
  ],
  "relationships": [
    {
      "foreign_table": "users",
      "foreign_column": "id",
      "relationship": "many_to_one",
      "description": "一个用户可以有多个订单"
    },
    {
      "foreign_table": "products",
      "foreign_column": "id",
      "relationship": "many_to_one",
      "description": "一个订单包含一个商品"
    }
  ],
  "indexes": [
    {
      "column_name": "user_id",
      "description": "按用户查询订单"
    },
    {
      "column_name": "created_at",
      "description": "按时间查询订单"
    }
  ]
}
```

## 编写指南

### 1. 表注释（table_comment）

**要求**：清晰描述表的业务用途

✅ 好的示例：
- "用户信息表，存储用户的基本资料和认证信息"
- "订单表，记录用户的所有购买订单"
- "产品库存表，记录每个SKU的库存数量"

❌ 不好的示例：
- "用户表"
- "订单"
- "库存"

### 2. 列注释（column_comment）

**要求**：说明列的业务含义和用途

✅ 好的示例：
- "用户唯一标识，主键"
- "订单状态：pending(待支付), paid(已支付), shipped(已发货), completed(已完成), cancelled(已取消)"
- "商品单价，单位为元"
- "最后登录时间，用于判断用户活跃度"

❌ 不好的示例：
- "ID"
- "状态"
- "价格"
- "时间"

### 3. 业务上下文（business_context）

可选字段，用于提供额外的业务背景信息：

```json
{
  "business_context": "该表用于存储XX业务场景下的数据，主要特点是..."
}
```

### 4. 表关系（relationships）

描述表与表之间的关系，帮助系统理解数据关联：

```json
{
  "relationships": [
    {
      "foreign_table": "users",
      "foreign_column": "id",
      "relationship": "many_to_one",
      "description": "一个用户可以有多个订单"
    }
  ]
}
```

**关系类型**：
- `one_to_one`: 一对一
- `one_to_many`: 一对多
- `many_to_one`: 多对一
- `many_to_many`: 多对多

### 5. 索引信息（indexes）

记录表的索引信息，帮助优化查询：

```json
{
  "indexes": [
    {
      "column_name": "user_id",
      "description": "按用户查询订单"
    }
  ]
}
```

## 自动生成脚本

如果数据库已有表结构，可以使用脚本自动生成基础文档：

### 方式 1：使用数据库元数据

```python
import json
from sqlalchemy import create_engine, inspect

# 连接数据库
engine = create_engine('mysql+pymysql://user:password@localhost:3306/database')
inspector = inspect(engine)

# 遍历所有表
for table_name in inspector.get_table_names():
    columns = []
    for column in inspector.get_columns(table_name):
        columns.append({
            "column_name": column["name"],
            "data_type": str(column["type"]),
            "column_comment": column.get("comment", "")
        })

    table_doc = {
        "table_name": table_name,
        "table_comment": f"{table_name}表",
        "columns": columns
    }

    # 保存为 JSON
    with open(f"json/{table_name}.json", "w", encoding="utf-8") as f:
        json.dump(table_doc, f, ensure_ascii=False, indent=2)
```

**注意**：自动生成的文档需要手动补充业务含义和上下文信息。

## 验证文档质量

### 检查清单

- [ ] 所有表都有对应的 JSON 文件
- [ ] 每个文件都有 `table_name` 和 `table_comment`
- [ ] 所有列都有 `column_comment`
- [ ] 枚举类型列说明了所有可能的值
- [ ] 外键关系在 `relationships` 中说明
- [ ] 重要字段在注释中说明了业务用途

### 测试检索效果

生成文档后，测试 Schema 检索效果：

```bash
# 1. 索引到 Redis
python scripts/index_knowledge.py --config src/xiyan_mcp_server/config.yml

# 2. 测试查询
python test_natural_language_queries.py
```

如果检索效果不佳，考虑优化：
- 增加 `column_comment` 的详细程度
- 添加 `business_context` 说明业务场景
- 补充 `relationships` 说明表间关系

## 最佳实践

### 1. 使用业务术语

✅ 使用用户熟悉的业务术语：
- "用户"、"订单"、"商品"等业务词汇

❌ 避免纯技术术语：
- 除非必要，不要使用 "实体"、"记录" 等技术词汇

### 2. 说明单位和格式

对于数值、时间等类型，说明单位和格式：

```json
{
  "column_name": "amount",
  "column_comment": "订单金额，单位为元，保留两位小数"
}
```

### 3. 枚举所有可能的值

对于状态、类型等枚举字段：

```json
{
  "column_name": "status",
  "column_comment": "订单状态：pending(待支付), paid(已支付), shipped(已发货), completed(已完成), cancelled(已取消)"
}
```

### 4. 保持文档更新

数据库结构变更时，同步更新 Schema 文档：
- 添加新表时创建新文档
- 修改列时更新注释
- 删除表时移除文档

## 常见问题

### Q: 如果 json 目录为空会怎样？

A: Schema 语义检索功能将无法工作，系统会退化为全表扫描模式，效果会大打折扣。

### Q: 必须为所有表编写文档吗？

A: 强烈建议为所有表编写文档。如果某些表不重要，可以编写简化的文档，但至少要有表名和列名。

### Q: 文档可以用中文吗？

A: 可以，而且推荐使用中文，因为用户的查询也是中文，这样可以提高语义匹配度。

### Q: 如何处理视图（View）？

A: 视图可以像表一样编写文档，只需在 `table_comment` 中注明这是视图：

```json
{
  "table_name": "user_order_summary",
  "table_comment": "用户订单汇总视图（VIEW）",
  ...
}
```

## 相关资源

- [项目架构说明](Home.md#架构设计)
- [故障排查指南](Troubleshooting.md)
