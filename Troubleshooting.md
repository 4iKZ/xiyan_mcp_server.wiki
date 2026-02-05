# 故障排查指南

本文档提供 XiYan MCP Server 常见问题的排查和解决方案。

## 目录

- [快速诊断](#快速诊断)
- [安装问题](#安装问题)
- [配置问题](#配置问题)
- [数据库连接问题](#数据库连接问题)
- [Schema 检索问题](#schema-检索问题)
- [查询执行问题](#查询执行问题)
- [性能问题](#性能问题)
- [Docker 部署问题](#docker-部署问题)
- [获取帮助](#获取帮助)

## 快速诊断

### 健康检查脚本

```bash
#!/bin/bash
echo "=== XiYan MCP Server 健康检查 ==="

# 1. 检查 Python 版本
echo -n "[1/8] Python 版本: "
python3 --version

# 2. 检查依赖安装
echo -n "[2/8] 依赖包: "
python3 -c "import mcp" 2>/dev/null && echo "✓" || echo "✗ 缺少 mcp"

# 3. 检查配置文件
echo -n "[3/8] 配置文件: "
test -f src/xiyan_mcp_server/config.yml && echo "✓" || echo "✗ 不存在"

# 4. 检查 Redis
echo -n "[4/8] Redis: "
redis-cli ping 2>/dev/null && echo "✓" || echo "✗ 未运行"

# 5. 检查数据库连接
echo -n "[5/8] 数据库: "
python3 -c "from xiyan_mcp_server.utils.db_util import init_db_conn; from xiyan_mcp_server.utils.db_config import DBConfig; print('✓')" 2>/dev/null || echo "✗ 连接失败"

# 6. 检查 Schema 文档
echo -n "[6/8] Schema 文档: "
test -d json && test "$(ls -A json)" && echo "✓" || echo "✗ 目录为空"

# 7. 检查 Redis 索引
echo -n "[7/8] Redis 索引: "
redis-cli --scan --pattern "xiyan_schema:*" | head -1 > /dev/null 2>&1 && echo "✓" || echo "✗ 未索引"

# 8. 检查服务运行
echo -n "[8/8] 服务运行: "
curl -s http://localhost:8000/mcp > /dev/null && echo "✓" || echo "✗ 未运行"

echo "=== 检查完成 ==="
```

使用方法：

```bash
# 保存为健康检查脚本
cat > health_check.sh << 'EOF'
[上面的脚本内容]
EOF

chmod +x health_check.sh
./health_check.sh
```

## 安装问题

### 问题 1：pip install -e . 失败

**症状**：
```
ERROR: Could not build wheels for xxx
```

**解决方案**：

```bash
# 1. 更新 pip
pip install --upgrade pip

# 2. 安装编译依赖（Ubuntu/Debian）
sudo apt install -y build-essential python3-dev

# 3. 使用 --no-binary 强制从源码安装
pip install --no-binary :all: -e .

# 4. 如果还是失败，尝试安装特定包
pip install sentence-transformers llama-index --no-cache-dir
```

### 问题 2：Python 版本不兼容

**症状**：
```
ERROR: Python 3.12 is required, but 3.11 is installed
```

**解决方案**：

```bash
# Ubuntu/Debian - 安装 Python 3.13
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install python3.13 python3.13-venv python3-dev

# 使用 pyenv（推荐）
curl https://pyenv.run | bash
pyenv install 3.13.0
pyenv global 3.13.0
```

### 问题 3：依赖冲突

**症状**：
```
ERROR: pip's dependency resolver does not currently take into account...
```

**解决方案**：

```bash
# 创建干净的环境
python3.13 -m venv venv
source venv/bin/activate
pip install --upgrade pip setuptools wheel

# 安装项目
pip install -e .
```

## 配置问题

### 问题 4：配置文件不存在

**症状**：
```
FileNotFoundError: config.yml not found
```

**解决方案**：

```bash
# 复制示例配置
cp src/xiyan_mcp_server/config.example.yml src/xiyan_mcp_server/config.yml

# 编辑配置文件
vim src/xiyan_mcp_server/config.yml

# 确保填写了必要的信息：
# - model.url 和 model.key（或 model.name）
# - database 连接信息
# - redis 连接信息（如果使用 Schema 过滤）
```

### 问题 5：YAML 格式错误

**症状**：
```
yaml.scanner.ScannerError: while scanning...
```

**解决方案**：

```bash
# 验证 YAML 格式
python3 -c "import yaml; yaml.safe_load(open('src/xiyan_mcp_server/config.yml'))"

# 如果报错，检查：
# 1. 缩进是否正确（使用空格，不要用 Tab）
# 2. 冒号后面是否有空格
# 3. 字符串是否正确用引号包裹

# 在线工具验证：https://www.yamllint.com/
```

### 问题 6：环境变量未设置

**症状**：
```
KeyError: 'MODELSCOPE_API_KEY'
```

**解决方案**：

```bash
# 方式 1：导出环境变量
export MODELSCOPE_API_KEY="your_api_key"

# 方式 2：在配置文件中使用默认值
# config.yml:
model:
  key: ${MODELSCOPE_API_KEY:-"default_key"}

# 方式 3：创建 .env 文件
echo "MODELSCOPE_API_KEY=your_api_key" > .env
```

## 数据库连接问题

### 问题 7：数据库连接失败

**症状**：
```
sqlalchemy.exc.OperationalError: (pymysql.err.OperationalError) (2003, "Can't connect to MySQL server on 'localhost' ([Errno 111] Connection refused)")
```

**诊断步骤**：

```bash
# 1. 检查数据库是否运行
systemctl status mysql
# 或
docker ps | grep mysql

# 2. 测试网络连接
telnet localhost 3306
# 或
nc -zv localhost 3306

# 3. 测试数据库连接
mysql -h localhost -u root -p

# 4. 检查防火墙
sudo iptables -L -n | grep 3306
```

**解决方案**：

```bash
# 启动数据库
sudo systemctl start mysql

# 检查配置中的端口和地址
vim src/xiyan_mcp_server/config.yml

# 确保：
# - host 正确（localhost vs 127.0.0.1）
# - port 正确（3306 vs 3307）
# - user 和 password 正确
```

### 问题 8：数据库权限不足

**症状**：
```
pymysql.err.OperationalError: (1142, "SELECT command denied to user...")
```

**解决方案**：

```sql
-- 授予必要权限
GRANT SELECT ON database_name.* TO 'username'@'localhost';
FLUSH PRIVILEGES;

-- 或者授予所有权限（不推荐生产环境）
GRANT ALL PRIVILEGES ON database_name.* TO 'username'@'localhost';
FLUSH PRIVILEGES;
```

### 问题 9：连接池耗尽

**症状**：
```
sqlalchemy.exc.TimeoutError: QueuePool limit exceeded...
```

**诊断**：

```bash
# 检查当前连接数
mysql -e "SHOW PROCESSLIST;" | wc -l

# 检查配置的连接池大小
grep -A 5 "POOL_CONFIG" src/xiyan_mcp_server/utils/db_util.py
```

**解决方案**：

```python
# 编辑 src/xiyan_mcp_server/utils/db_util.py
POOL_CONFIG = {
    "pool_size": 20,          # 增加基础连接数
    "max_overflow": 30,       # 增加最大额外连接数
    "pool_timeout": 30,       # 增加超时时间
    "pool_recycle": 3600,
    "pool_pre_ping": True,
}
```

```bash
# 重启服务
systemctl restart xiyan-mcp-server
```

## Schema 检索问题

### 问题 10：json 目录为空

**症状**：
```
ValueError: No schema documents found in json/ directory
```

**解决方案**：

```bash
# 1. 检查 json 目录
ls -la json/

# 2. 如果为空，需要创建 Schema 文档
# 详见：https://github.com/4iKZ/xiyan_mcp_server/wiki/Schema-Documentation-Guide

# 3. 或使用脚本自动生成
python scripts/generate_schema_docs.py --config src/xiyan_mcp_server/config.yml
```

### 问题 11：Redis 索引不存在

**症状**：
```
Redis Error: NOMATCH No matching keys in database
```

**诊断**：

```bash
# 检查 Redis 是否运行
redis-cli ping

# 检查索引是否存在
redis-cli --scan --pattern "xiyan_schema:*" | head -5
```

**解决方案**：

```bash
# 重新索引 Schema
python scripts/index_knowledge.py --config src/xiyan_mcp_server/config.yml --rebuild

# 验证索引
redis-cli --scan --pattern "xiyan_schema:*" | wc -l
```

### 问题 12：Schema 检索效果差

**症状**：查询时选择了错误的表

**解决方案**：

```bash
# 1. 优化 Schema 文档注释
# 详见：https://github.com/4iKZ/xiyan_mcp_server/wiki/Schema-Documentation-Guide

# 2. 调整检索参数
# 编辑 config.yml：
schema_filter:
  top_k: 10                # 增加返回的表数量
  score_threshold: 0.3     # 降低相似度阈值

# 3. 重新索引
python scripts/index_knowledge.py --config src/xiyan_mcp_server/config.yml --rebuild
```

## 查询执行问题

### 问题 13：SQL 语法错误

**症状**：
```
sqlalchemy.exc.ProgrammingError: (mysql.connector.errors.ProgrammingError) You have an error in your SQL syntax...
```

**诊断**：

```bash
# 查看日志中的 SQL 语句
tail -f /tmp/xiyan_server.log | grep "SQL:"
```

**解决方案**：

```python
# SQL 自动修复会尝试 5 次
# 如果仍然失败，检查：

# 1. 表名和列名是否正确
# 2. 数据库方言是否匹配（config.yml 中的 dialect）
# 3. 是否使用了不支持的 SQL 函数
```

### 问题 14：查询超时

**症状**：
```
TimeoutError: Query execution timeout
```

**解决方案**：

```python
# 增加超时时间
# 编辑 src/xiyan_mcp_server/utils/db_util.py

# 添加连接超时配置
POOL_CONFIG = {
    # ... 其他配置
    "connect_args": {
        "connect_timeout": 60  # 60 秒
    }
}
```

```bash
# 或优化数据库查询
# 1. 添加索引
# 2. 优化 WHERE 条件
# 3. 分页查询大数据量
```

## 性能问题

### 问题 15：响应慢

**诊断**：

```bash
# 1. 检查查询时间
tail -f /tmp/xiyan_server.log | grep "Query executed"

# 2. 检查数据库性能
mysql -e "SHOW PROCESSLIST;"

# 3. 检查连接池使用
mysql -e "SHOW STATUS LIKE 'Threads_connected';"
```

**解决方案**：

```bash
# 1. 启用 Redis 缓存（config.yml）
schema_filter:
  enabled: true

# 2. 增加连接池大小
# 编辑 src/xiyan_mcp_server/utils/db_util.py

# 3. 优化数据库索引
# 4. 使用更快的硬件（SSD、更多内存）
```

### 问题 16：内存占用高

**诊断**：

```bash
# 检查进程内存
ps aux | grep python

# 检查 Redis 内存
redis-cli INFO memory
```

**解决方案**：

```bash
# 1. 限制 Redis 内存
# 编辑 /etc/redis/redis.conf
maxmemory 2gb
maxmemory-policy allkeys-lru

# 2. 重启 Redis
sudo systemctl restart redis

# 3. 定期清理缓存
redis-cli --scan --pattern "xiyan_schema:*" | xargs redis-cli DEL
```

## Docker 部署问题

### 问题 17：容器无法启动

**症状**：
```
Error: The container exited immediately
```

**诊断**：

```bash
# 查看容器日志
docker logs xiyan-mcp-server

# 查看容器状态
docker ps -a
```

**解决方案**：

```bash
# 1. 检查配置文件是否挂载
docker inspect xiyan-mcp-server | grep -A 10 Mounts

# 2. 交互式运行以调试
docker run -it --rm \
  -v $(pwd)/config.yml:/app/src/xiyan_mcp_server/config.yml:ro \
  xiyan-mcp-server:latest /bin/bash

# 3. 在容器内手动运行
python -m xiyan_mcp_server
```

### 问题 18：容器无法访问数据库

**症状**：
```
Can't connect to MySQL server on 'db' (115)
```

**解决方案**：

```bash
# 1. 使用 Docker 网络
docker network create app-network
docker network connect app-network xiyan-mcp-server
docker network connect app-network mysql-container

# 2. 使用 host 网络模式
docker run --network host xiyan-mcp-server

# 3. 使用主机 IP（不是 localhost）
# config.yml:
database:
  host: "host.docker.internal"  # Mac/Windows
  # 或
  host: "172.17.0.1"  # Linux Docker 默认网桥 IP
```

### 问题 19：容器内文件权限问题

**症状**：
```
PermissionError: [Errno 13] Permission denied: '/app/src/xiyan_mcp_server/config.yml'
```

**解决方案**：

```bash
# 1. 调整文件权限
chmod 644 config.yml

# 2. 使用正确的用户运行
docker run -u $(id -u):$(id -g) xiyan-mcp-server

# 3. 或使用只读挂载
docker run -v $(pwd)/config.yml:/app/src/xiyan_mcp_server/config.yml:ro
```

## 获取帮助

### 日志收集

提交问题时，请提供以下信息：

```bash
# 1. 系统信息
uname -a
python3 --version
pip list | grep xiyan

# 2. 配置文件（脱敏）
cat src/xiyan_mcp_server/config.yml | sed 's/your_password/****/g'

# 3. 日志（最后 100 行）
tail -100 /tmp/xiyan_server.log

# 4. 健康检查结果
./health_check.sh
```

### 常用调试命令

```bash
# 启用详细日志
export PYTHONPATH=/path/to/src
export LOG_LEVEL=DEBUG
python -m xiyan_mcp_server streamable-http

# 使用 pdb 调试
python -m pdb -m xiyan_mcp_server

# 检查数据库连接
python -c "
from xiyan_mcp_server.utils.db_util import init_db_conn
from xiyan_mcp_server.utils.db_config import DBConfig
import yaml

with open('src/xiyan_mcp_server/config.yml') as f:
    config = yaml.safe_load(f)

db_config = DBConfig(**config['database'])
engine = init_db_conn(db_config)
print('Database connection: OK')
"
```

### 获取社区支持

- **GitHub Issues**: https://github.com/4iKZ/xiyan_mcp_server/issues
- **Wiki**: https://github.com/4iKZ/xiyan_mcp_server/wiki
- **README**: https://github.com/4iKZ/xiyan_mcp_server/blob/main/README.md

### 提交问题指南

提交问题时，请包含：

1. **问题描述**：清晰描述问题
2. **复现步骤**：如何触发问题
3. **预期行为**：期望的结果
4. **实际行为**：实际的结果
5. **环境信息**：操作系统、Python 版本、数据库类型
6. **日志**：相关的错误日志
7. **配置**：脱敏后的配置文件

## 相关资源

- [主页](Home.md)
- [部署指南](Deployment-Guide.md)
- [Schema 文档指南](Schema-Documentation-Guide.md)
