# Tasks

## Local Action Runner 部署到局域网服务器

**创建日期**: 2025-01-XX
**状态**: ✅ 配置文件已创建

### 任务概述
使用 GitHub Actions Self-hosted Runner 将 Gemini Balance 部署到局域网 Windows 11 服务器 (192.168.0.104)，并迁移现有 MySQL 数据。

### 环境信息
- **目标服务器**: 192.168.0.104 (Windows 11)
- **Self-hosted Runner**: 已安装
- **触发分支**: `main` (或手动触发)
- **现有数据卷**: `gemini-balance-1_mysql_data`
- **Docker**: 已安装

### 已完成事项

#### Phase 1: 配置文件创建 ✅
- [x] 1.1 创建 `.github/workflows/deploy-local.yml` - 监听 main 分支 + 手动触发
- [x] 1.2 创建 `docker-compose.local.yml` - 使用现有数据卷 (external: true)
- [x] 1.3 创建 `.env.production.example` - 生产环境变量模板
- [x] 1.4 创建 `docs/local-deployment-plan.md` - 部署文档

### 待办事项

#### Phase 2: 服务器准备
- [ ] 2.1 验证现有数据卷 `gemini-balance-1_mysql_data` 状态
- [ ] 2.2 确保 `.env` 文件存在于 Runner 工作目录
- [ ] 2.3 停止旧容器（如有）

#### Phase 3: 部署与验证
- [ ] 3.1 推送代码到 main 分支触发部署
- [ ] 3.2 验证服务正常启动
- [ ] 3.3 验证数据迁移成功
- [ ] 3.4 验证 API 端点可访问

### 关键文件
- `.github/workflows/deploy-local.yml` - 本地部署 workflow (PowerShell 脚本适配 Windows)
- `docker-compose.local.yml` - 本地部署专用 compose 文件
- `.env.production.example` - 生产环境变量模板
- `docs/local-deployment-plan.md` - 完整部署文档
- `.env` - 环境变量配置 (服务器上手动创建)

### 注意事项
1. Windows 上的 Docker Desktop 需要启用 WSL2 后端
2. 数据卷路径在 Windows 上可能需要特殊处理
3. Self-hosted Runner 需要有执行 Docker 命令的权限
4. `.env` 文件不应提交到 Git，应在服务器上手动配置
5. Workflow 使用 PowerShell 脚本适配 Windows 环境