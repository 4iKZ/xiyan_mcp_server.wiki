# 部署指南

本文档提供 XiYan MCP Server 在生产环境中的部署指南。

## 目录

- [部署方式选择](#部署方式选择)
- [系统要求](#系统要求)
- [方式 1：直接部署](#方式-1直接部署)
- [方式 2：Docker 部署](#方式-2docker-部署署)
- [方式 3：Docker Compose 部署](#方式-3docker-compose-部署署)
- [方式 4：Systemd 服务](#方式-4systemd-服务)
- [生产环境优化](#生产环境优化)
- [监控与日志](#监控与日志)
- [安全建议](#安全建议)

## 部署方式选择

| 部署方式 | 适用场景 | 难度 | 推荐度 |
|---------|---------|------|--------|
| 直接部署 | 开发测试、简单场景 | ⭐ | ⭐⭐ |
| Docker | 容器化环境、隔离需求 | ⭐⭐ | ⭐⭐⭐⭐ |
| Docker Compose | 完整应用栈（含依赖服务） | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| Systemd 服务 | 长期运行的服务器 | ⭐⭐⭐ | ⭐⭐⭐⭐ |

## 系统要求

### 硬件要求

| 组件 | 最低配置 | 推荐配置 |
|------|---------|---------|
| CPU | 2 核 | 4 核+ |
| 内存 | 4 GB | 8 GB+ |
| 磁盘 | 10 GB | 50 GB+ SSD |

### 软件要求

- **操作系统**：Linux（推荐 Ubuntu 20.04+ / CentOS 8+）
- **Python**：3.13+
- **数据库**：GreptimeDB / CockroachDB / MySQL 8.0+ / PostgreSQL 12+
- **Redis**：6.0+（可选，用于 Schema 缓存）
- **Docker**：20.10+（使用 Docker 部署时）

## 方式 1：直接部署

### 1. 安装依赖

```bash
# 更新系统
sudo apt update && sudo apt upgrade -y

# 安装 Python 3.13
sudo apt install python3.13 python3.13-venv python3-pip -y

# 克隆项目
git clone https://github.com/4iKZ/xiyan_mcp_server.git
cd xiyan_mcp_server

# 创建虚拟环境
python3.13 -m venv venv
source venv/bin/activate

# 安装依赖
pip install -e .
```

### 2. 配置环境

```bash
# 复制配置文件
cp src/xiyan_mcp_server/config.example.yml src/xiyan_mcp_server/config.yml

# 编辑配置
vim src/xiyan_mcp_server/config.yml
```

### 3. 准备 Schema 文档

```bash
# 确保 json/ 目录包含数据库 Schema 文档
ls json/

# 索引到 Redis（如果使用 Schema 过滤）
python scripts/index_knowledge.py --config src/xiyan_mcp_server/config.yml
```

### 4. 启动服务

```bash
# HTTP 模式
python -m xiyan_mcp_server streamable-http --host 0.0.0.0 --port 8000
```

## 方式 2：Docker 部署署

### 1. 安装 Docker

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

### 2. 构建镜像

```bash
git clone https://github.com/4iKZ/xiyan_mcp_server.git
cd xiyan_mcp_server

docker build -t xiyan-mcp-server:latest .
```

### 3. 准备配置文件

```bash
# 复制配置文件到本地
cp src/xiyan_mcp_server/config.example.yml config.yml

# 编辑配置
vim config.yml
```

### 4. 运行容器

```bash
# stdio 模式
docker run -d \
  --name xiyan-mcp-server \
  -v $(pwd)/config.yml:/app/src/xiyan_mcp_server/config.yml:ro \
  xiyan-mcp-server:latest

# HTTP 模式
docker run -d \
  --name xiyan-mcp-server \
  -p 8000:8000 \
  -v $(pwd)/config.yml:/app/src/xiyan_mcp_server/config.yml:ro \
  xiyan-mcp-server:latest \
  python -m xiyan_mcp_server streamable-http --host 0.0.0.0
```

### 5. 查看日志

```bash
docker logs -f xiyan-mcp-server
```

## 方式 3：Docker Compose 部署署

### 1. 创建 docker-compose.yml

项目已提供 `docker-compose.yml`，可以根据需求修改：

```yaml
version: '3.8'

services:
  xiyan-mcp-server:
    build: .
    container_name: xiyan-mcp-server
    ports:
      - "8000:8000"  # HTTP 模式需要
    volumes:
      - ./src/xiyan_mcp_server/config.yml:/app/src/xiyan_mcp_server/config.yml:ro
    environment:
      - PYTHONUNBUFFERED=1
    restart: unless-stopped

  # Redis（可选）
  redis:
    image: redis:7-alpine
    container_name: xiyan-redis
    ports:
      - "6379:6379"
    restart: unless-stopped
```

### 2. 启动服务

```bash
# 启动所有服务
docker-compose up -d

# 查看状态
docker-compose ps

# 查看日志
docker-compose logs -f
```

### 3. 停止服务

```bash
docker-compose down
```

## 方式 4：Systemd 服务

### 1. 创建服务文件

```bash
sudo vim /etc/systemd/system/xiyan-mcp-server.service
```

内容如下：

```ini
[Unit]
Description=XiYan MCP Server
After=network.target

[Service]
Type=simple
User=xiyan
WorkingDirectory=/opt/xiyan_mcp_server
Environment="PATH=/opt/xiyan_mcp_server/venv/bin"
Environment="PYTHONPATH=/opt/xiyan_mcp_server/src"
ExecStart=/opt/xiyan_mcp_server/venv/bin/python -m xiyan_mcp_server streamable-http --host 0.0.0.0 --port 8000
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### 2. 创建用户和目录

```bash
sudo useradd -r -s /bin/false xiyan
sudo mkdir -p /opt/xiyan_mcp_server
sudo chown -R xiyan:xiyan /opt/xiyan_mcp_server
```

### 3. 部署代码

```bash
# 复制代码
sudo cp -r . /opt/xiyan_mcp_server/

# 安装虚拟环境
cd /opt/xiyan_mcp_server
sudo -u xiyan python3.13 -m venv venv
sudo -u xiyan venv/bin/pip install -e .
```

### 4. 启动服务

```bash
sudo systemctl daemon-reload
sudo systemctl enable xiyan-mcp-server
sudo systemctl start xiyan-mcp-server
sudo systemctl status xiyan-mcp-server
```

## 生产环境优化

### 1. 数据库连接池优化

编辑 `src/xiyan_mcp_server/utils/db_util.py`：

```python
POOL_CONFIG = {
    "pool_size": 20,          # 根据并发需求调整
    "max_overflow": 30,       # 根据并发需求调整
    "pool_timeout": 30,
    "pool_recycle": 3600,
    "pool_pre_ping": True,
}
```

### 2. Redis 持久化

编辑 `/etc/redis/redis.conf`：

```conf
# RDB 持久化
save 900 1
save 300 10
save 60 10000

# AOF 持久化（推荐）
appendonly yes
appendfsync everysec
```

### 3. 日志管理

配置日志轮转：

```bash
sudo vim /etc/logrotate.d/xiyan-mcp-server
```

内容：

```
/tmp/xiyan_server.log {
    daily
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 xiyan xiyan
    sharedscripts
    postrotate
        systemctl reload xiyan-mcp-server > /dev/null 2>&1 || true
    endscript
}
```

### 4. 资源限制

Docker 部署时限制资源：

```yaml
services:
  xiyan-mcp-server:
    # ... 其他配置
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 4G
        reservations:
          cpus: '1'
          memory: 2G
```

Systemd 部署时限制资源：

```ini
[Service]
# ... 其他配置
MemoryLimit=4G
CPUQuota=200%
```

## 监控与日志

### 1. 日志位置

- **应用日志**：`/tmp/xiyan_server.log`
- **系统日志**：`journalctl -u xiyan-mcp-server`
- **Docker 日志**：`docker logs xiyan-mcp-server`

### 2. 监控指标

建议监控以下指标：

- 服务可用性（HTTP 200 响应率）
- 查询响应时间
- 数据库连接池使用率
- Redis 内存使用
- CPU 和内存使用率

### 3. 告警配置

推荐配置告警规则：

- 服务连续失败 3 次
- 响应时间超过 30 秒
- 数据库连接池耗尽
- 内存使用超过 80%

## 安全建议

### 1. 配置文件安全

```bash
# 设置配置文件权限
chmod 600 src/xiyan_mcp_server/config.yml

# 不要将 config.yml 提交到 Git
echo "src/xiyan_mcp_server/config.yml" >> .gitignore
```

### 2. API Key 管理

使用环境变量存储敏感信息：

```yaml
# config.yml
model:
  key: ${MODELSCOPE_API_KEY}
```

```bash
# 设置环境变量
export MODELSCOPE_API_KEY="your_api_key"
```

### 3. 网络安全

- 使用防火墙限制访问
- 启用 HTTPS（使用反向代理）
- 定期更新依赖包

```bash
# 更新依赖
pip list --outdated
pip install --upgrade package_name
```

### 4. 最小权限原则

数据库用户只授予必要权限：

```sql
-- 只授予查询权限
GRANT SELECT ON database.* TO 'xiyan_user'@'localhost';
```

## 性能测试

### 压力测试

使用 Apache Bench 进行压力测试：

```bash
# 安装
sudo apt install apache2-utils -y

# 测试
ab -n 1000 -c 10 -p request.json -T application/json \
  http://localhost:8000/mcp
```

### 性能优化建议

1. **启用 Redis 缓存**：减少 Schema 查询时间
2. **增加连接池**：支持更高并发
3. **使用 SSD**：提升数据库性能
4. **优化数据库索引**：加速查询

## 备份与恢复

### 1. 配置文件备份

```bash
# 备份配置
cp src/xiyan_mcp_server/config.yml /backup/config.yml.$(date +%Y%m%d)

# 备份 Schema 文档
tar -czf /backup/json_$(date +%Y%m%d).tar.gz json/
```

### 2. Redis 数据备份

```bash
# 手动备份
redis-cli SAVE
cp /var/lib/redis/dump.rdb /backup/dump.rdb.$(date +%Y%m%d)
```

### 3. 恢复流程

```bash
# 停止服务
systemctl stop xiyan-mcp-server

# 恢复配置
cp /backup/config.yml.20250205 src/xiyan_mcp_server/config.yml

# 恢复 Redis
systemctl stop redis
cp /backup/dump.rdb.20250205 /var/lib/redis/dump.rdb
systemctl start redis

# 重新索引 Schema
python scripts/index_knowledge.py --config src/xiyan_mcp_server/config.yml --rebuild

# 启动服务
systemctl start xiyan-mcp-server
```

## 故障排查

详见 [故障排查指南](Troubleshooting.md)

## 相关资源

- [主页](Home.md)
- [Schema 文档指南](Schema-Documentation-Guide.md)
- [故障排查](Troubleshooting.md)
