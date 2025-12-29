# Gemini Balance 局域网部署方案

## 概述

使用 GitHub Actions Self-hosted Runner 将 Gemini Balance 自动部署到局域网 Windows 11 服务器 (192.168.0.104)。

**触发方式**: 推送到 `main` 分支或手动触发

## 架构图

```mermaid
flowchart TD
    subgraph GitHub
        A[开发者推送 main 分支] --> B[GitHub Actions 触发]
    end
    
    subgraph Server [192.168.0.104 - Windows 11]
        B --> C[Self-hosted Runner]
        C --> D[拉取代码]
        D --> E[本地构建 Docker 镜像]
        E --> F[停止旧容器]
        F --> G[启动新容器]
        
        subgraph Docker
            H[gemini-balance 容器]
            I[MySQL 容器]
            J[(mysql_data 数据卷)]
        end
        
        G --> H
        G --> I
        I --> J
    end
```

## 部署流程图

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant GH as GitHub
    participant Runner as Self-hosted Runner
    participant Docker as Docker Desktop
    
    Dev->>GH: git push main
    GH->>Runner: 触发 workflow
    Runner->>Runner: checkout 代码
    Runner->>Docker: docker-compose down
    Runner->>Docker: docker build
    Runner->>Docker: docker-compose up -d
    Docker->>Docker: 启动 MySQL 容器
    Docker->>Docker: 等待 MySQL 健康
    Docker->>Docker: 启动 gemini-balance 容器
    Runner->>GH: 报告部署成功
```

## 需要创建的文件

### 1. `.github/workflows/deploy-local.yml`

GitHub Actions Workflow 文件，配置自动部署流程：

```yaml
name: Deploy to Local Server

on:
  push:
    branches: [main]
  workflow_dispatch:  # 允许手动触发

jobs:
  deploy:
    runs-on: self-hosted
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Stop existing containers
        run: docker-compose -f docker-compose.local.yml down --remove-orphans
        continue-on-error: true
      
      - name: Build and start containers
        run: docker-compose -f docker-compose.local.yml up -d --build
      
      - name: Wait for services to be healthy
        run: |
          timeout 120 bash -c 'until docker-compose -f docker-compose.local.yml ps | grep -q "healthy"; do sleep 5; done'
        shell: bash
      
      - name: Verify deployment
        run: |
          curl -f http://localhost:8000/health || exit 1
```

### 2. `docker-compose.local.yml`

本地部署专用的 Docker Compose 文件：

```yaml
volumes:
  gemini-balance-1_mysql_data:
    external: true  # 使用现有的外部数据卷

services:
  gemini-balance:
    build:
      context: .
      dockerfile: Dockerfile
    image: gemini-balance:local
    container_name: gemini-balance
    restart: unless-stopped
    ports:
      - "8000:8000"
    env_file:
      - .env
    depends_on:
      mysql:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8000/health || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s

  mysql:
    image: mysql:8
    container_name: gemini-balance-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-your_root_password}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - gemini-balance-1_mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 60s
```

### 3. `.env.production.example`

生产环境变量模板（不含敏感信息）：

```bash
# 数据库配置
DATABASE_TYPE=mysql
MYSQL_HOST=gemini-balance-mysql
MYSQL_PORT=3306
MYSQL_USER=gemini
MYSQL_PASSWORD=<your_password>
MYSQL_DATABASE=default_db
MYSQL_ROOT_PASSWORD=<your_root_password>

# API Keys (JSON 数组格式)
API_KEYS=["your_api_key_1","your_api_key_2"]
ALLOWED_TOKENS=["your_token_1"]
AUTH_TOKEN=your_auth_token

# 其他配置...
```

## 实施步骤

### Phase 1: 准备工作

1. **验证 Runner 状态**
   ```powershell
   # 在服务器上检查 Runner 服务
   Get-Service -Name "actions.runner.*"
   ```

2. **验证现有数据卷**
   ```powershell
   docker volume ls | findstr mysql_data
   docker volume inspect gemini-balance-1_mysql_data
   ```

3. **备份现有数据（可选但推荐）**
   ```powershell
   docker run --rm -v gemini-balance-1_mysql_data:/source -v C:\backup:/backup alpine tar cvf /backup/mysql_backup.tar /source
   ```

### Phase 2: 创建配置文件

1. **添加配置文件**
   - 创建 `.github/workflows/deploy-local.yml`
   - 创建 `docker-compose.local.yml`
   - 创建 `.env.production.example`

2. **推送到 GitHub**
   ```bash
   git add .
   git commit -m "feat: add local deployment workflow"
   git push origin main
   ```

### Phase 3: 服务器配置

1. **确保 .env 文件存在于 Runner 工作目录**
   - Runner 工作目录通常在: `C:\actions-runner\_work\<repo-name>\<repo-name>`
   - 复制或创建 `.env` 文件到该目录

2. **处理现有容器**
   ```powershell
   # 如果有旧容器在运行
   docker stop gemini-balance gemini-balance-mysql
   docker rm gemini-balance gemini-balance-mysql
   ```

### Phase 4: 触发部署

1. **推送代码到 main 分支触发自动部署**
   ```bash
   git push origin main
   ```

2. **或手动触发**
   - 在 GitHub Actions 页面手动运行 "Deploy to Local Server" workflow

### Phase 5: 验证

1. **检查容器状态**
   ```powershell
   docker ps
   docker-compose -f docker-compose.local.yml logs
   ```

2. **测试 API**
   ```powershell
   curl http://localhost:8000/health
   curl http://192.168.0.104:8000/health  # 从其他机器测试
   ```

## 注意事项

### Windows 特定问题

1. **路径问题**: Windows 使用反斜杠，但 Docker 和 Git Bash 使用正斜杠
2. **换行符**: 确保 shell 脚本使用 LF 而非 CRLF
3. **权限**: Runner 服务账户需要有执行 Docker 命令的权限

### 数据卷迁移

由于数据卷 `gemini-balance-1_mysql_data` 已存在于目标服务器，只需在 `docker-compose.local.yml` 中声明为 `external: true` 即可复用。

### 环境变量管理 (GitHub Secrets)

本项目使用 GitHub Secrets 集中管理 `.env` 文件内容，部署时自动生成。

#### 配置步骤

1. **打开仓库设置**: GitHub 仓库 → Settings → Secrets and variables → Actions
2. **创建 Secret**: 点击 "New repository secret"
3. **名称**: `ENV_FILE`
4. **内容**: 粘贴完整的 `.env` 文件内容（参考 `.env.production.example`）

#### 工作原理

```mermaid
flowchart LR
    A[GitHub Secrets<br/>ENV_FILE] --> B[Workflow Step<br/>Generate .env]
    B --> C[.env 文件<br/>Runner 工作目录]
    C --> D[docker-compose up<br/>读取 .env]
    D --> E[容器启动]
```

部署时，Workflow 会自动：
1. 从 `secrets.ENV_FILE` 读取完整 `.env` 内容
2. 写入到工作目录的 `.env` 文件
3. `docker-compose` 读取该文件启动服务

#### 注意事项

- **不要用引号包裹整体** —— 直接粘贴 `.env` 内容即可
- **更新配置**: 修改 GitHub Secret 后，手动触发 workflow 或推送代码即可生效
- **安全性**: Secret 内容不会在 Actions 日志中显示

### 其他安全建议

1. 限制 Runner 的网络访问权限
2. 定期轮换 API Keys 和 Tokens

## 回滚方案

如果部署失败，可以快速回滚：

```powershell
# 1. 停止新容器
docker-compose -f docker-compose.local.yml down

# 2. 恢复旧镜像（如果存在）
docker-compose -f docker-compose.local.yml up -d --no-build

# 或者使用备份的数据恢复
docker run --rm -v gemini-balance-1_mysql_data:/target -v C:\backup:/backup alpine tar xvf /backup/mysql_backup.tar -C /target --strip-components=1