<p align="center">
  <img src="docs/images/logo.svg" width="96" height="96" alt="ZhuoStack Logo" />
</p>

<h1 align="center">ZhuoStack</h1>

<p align="center">
  基于 NestJS 和 Next.js 的开源全栈管理后台脚手架<br />
  内置用户与权限管理、文件存储、实时通知和服务监控，支持 PostgreSQL 或 MySQL。
</p>

<p align="center">
  <img src="docs/images/tech-stack.svg" alt="Node.js 24 · NestJS 11 · Next.js 16 · Prisma 7 · pnpm 10" />
</p>

<p align="center">
  <a href="#界面预览">界面预览</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#功能与使用限制">功能与使用限制</a> ·
  <a href="#隐私保护与权限">隐私保护与权限</a> ·
  <a href="#开发指南">开发指南</a> ·
  <a href="#生产部署">生产部署</a> ·
  <a href="#参与贡献">参与贡献</a> ·
  <a href="LICENSE">Apache 2.0</a>
</p>

## 界面预览

点击截图打开原图，可在浏览器中放大查看细节。

|                                      登录、注册、仪表盘与文件管理                                      |                                菜单权限、定时任务、缓存与服务器监控                                |
| :----------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------: |
| [![登录页、注册页、仪表盘和文件管理列表](docs/login-dashboard.png)](docs/login-dashboard.png?raw=true) | [![菜单管理、定时任务、Redis 缓存列表和服务器信息](docs/settings.jpg)](docs/settings.jpg?raw=true) |

<details>
<summary>展开查看操作演示（GIF）</summary>

<p align="center">
  <a href="docs/demo.gif?raw=true"><img src="docs/demo.gif" alt="ZhuoStack 后台操作演示" width="800" /></a>
</p>

</details>

## 快速开始

本地开发需要 **Node.js 24**（见 [`.nvmrc`](.nvmrc)）、**pnpm 10**（版本由 [`package.json`](package.json) 固定）和 **Docker Compose v2**。如果已有独立的开发数据库和 Redis，可修改 API 连接配置并跳过 Compose 命令。

### 1. 安装依赖并准备配置

已有 pnpm 10 时可跳过 `corepack enable`。本地已有配置文件时，请跳过对应的复制命令，对照 [API 配置模板](apps/api/.env.example) 和 [Web 配置模板](apps/web/.env.example) 补充缺失项。

```bash
git clone https://github.com/1503963513/ZhuoStack.git
cd ZhuoStack
corepack enable
pnpm install
cp apps/api/.env.example apps/api/.env.development
cp apps/web/.env.example apps/web/.env.local
```

以下命令均在仓库根目录执行。

### 2. 启动数据库和 Redis

默认使用 PostgreSQL（`5432`）和 Redis（`6379`），无需修改模板。

```bash
docker compose -f docker-compose.dev.yml up -d --wait
```

<details>
<summary>改用 MySQL 8.0（替代上面的启动步骤）</summary>

修改 `apps/api/.env.development` 中的两项配置。

```dotenv
DB_TYPE=mysql
DATABASE_URL=mysql://root:root@localhost:3307/zhuostack
```

启动 MySQL 和 Redis，然后继续第 3 步。

```bash
docker compose -f docker-compose.dev.yml --profile mysql up -d --wait mysql redis
```

</details>

### 3. 初始化并运行

> [!WARNING]
> `pnpm db:setup` 会生成 Prisma Client、执行迁移并运行演示 seed。**seed 会清空并重建部分数据**。请先确认 `DATABASE_URL` 指向空库或可丢弃的开发库。日常启动只需确保依赖服务已运行，再执行 `pnpm dev`。

```bash
pnpm db:setup
pnpm dev
```

打开 [Web 首页](http://localhost:3000)，用下列本地演示账号登录。可通过 [API 存活检查](http://localhost:3100/health/liveness) 确认进程已启动，通过 [就绪检查](http://localhost:3100/health/readiness) 检查依赖连接，或在 [Swagger](http://localhost:3100/api/docs) 查看接口。

| 角色     | 邮箱                                                          | 密码           |
| -------- | ------------------------------------------------------------- | -------------- |
| 管理员   | `admin@example.com`                                           | `Admin@123456` |
| 普通用户 | `user1@example.com`、`user2@example.com`、`user3@example.com` | `Password@123` |

### 4. 上手示例 · 修改后台名称

1. 以管理员身份进入 **系统管理 → 参数设置**，找到 **基础信息与品牌**。
2. 将 **系统名称** 改为 `团队工作台`，点击 **保存更改**。侧边栏顶部会显示新名称，无需重新构建。
3. 将名称恢复为 `ZhuoStack` 并保存。退出后用普通用户登录，对比两个账号可见的菜单。

按 `Ctrl+C` 停止开发进程。下列命令会停止本地依赖并保留数据卷，MySQL 用户需加上 `--profile mysql`。

```bash
docker compose -f docker-compose.dev.yml down
```

启动失败时，先检查端口占用和数据库连接，再查阅[排障指南](docs/troubleshooting.md)。

## 功能与使用限制

| 模块       | 可以做什么                                                                  |
| ---------- | --------------------------------------------------------------------------- |
| 组织与权限 | 管理用户、部门、岗位和角色，按角色分配菜单与按钮权限（RBAC）。              |
| 系统设置   | 维护数据字典，修改品牌、主题、注册与验证码开关，前端支持中英文切换。        |
| 文件管理   | 上传、预览、下载和删除文件，可使用本地磁盘、阿里云 OSS 或腾讯云 COS。       |
| 通知中心   | 通过 SSE 推送全员公告和个人消息，显示未读状态。                             |
| 安全与审计 | 配置 IP 或 CIDR 访问规则、接口限流，查询登录与操作日志。                    |
| 运维监控   | 管理定时任务和 Redis 缓存，查看服务器状态、筛选运行日志，配置群机器人告警。 |

**使用前请留意以下限制**

- **数据库** — 每个 API 实例使用 `DB_TYPE` 选定的一种数据库。切换类型不会把已有数据迁移到另一种数据库。
- **文件大小与格式** — 通用上传默认上限为 50 MB，可通过 `FILE_MAX_SIZE_MB` 调整。图片专用接口另有 5 MB 上限。服务端校验文件内容，拒绝 HTML、SVG、旧版 `.doc` 和 `.xls`，Office 文档请使用 `.docx` 或 `.xlsx`。
- **存储切换** — `FILE_STORAGE_TYPE` 可选 `local`、`aliyun`、`tencent`。切换只影响新上传文件。要继续访问历史文件，需保留原存储及相应凭据。
- **生产运行** — 生产环境需要可用的 Redis。Web 默认导出为静态文件，由 Nginx 托管。新增依赖 Next.js 服务端运行时的功能时，需要同步调整构建和部署方案。

## 隐私保护与权限

| 范围       | 数据处理与权限边界                                                                                                                                                   |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 登录与会话 | 服务端使用 bcrypt 哈希保存密码。浏览器通过 HttpOnly Cookie 携带访问令牌和刷新令牌，另有用于 CSRF 校验的 Cookie。                                                     |
| 浏览器存储 | `localStorage` 保存当前用户资料、登录状态、语言和公开配置，`sessionStorage` 保存页面标签。使用共享设备后请退出登录。                                                 |
| 角色与文件 | 内置管理员拥有全局权限。普通用户按已启用的角色授权，在文件管理接口中只能访问自己上传的文件。隐藏菜单无法阻止直接调用接口，新增受限接口时须在服务端校验权限。         |
| 审计记录   | 登录日志可包含邮箱、IP、浏览器、操作系统和登录结果。操作日志会记录部分写请求的操作者、路径、IP 和结果。部署方应限制日志访问和导出，按业务需要设置保留期限。          |
| 外部服务   | 使用云存储时，文件会上传到配置的存储桶。调用 AI 接口时，消息会发送给配置的模型服务。启用群机器人告警后，告警内容会发送到指定 Webhook。接入前请核对接收方和数据范围。 |

请勿将密钥放入 `NEXT_PUBLIC_*` 变量或提交到仓库。分享日志、截图和问题复现材料前，请移除真实用户数据、Cookie、令牌及数据库连接串。

## 开发指南

项目通过 pnpm 工作区和 Turborepo 管理前后端。后端使用 NestJS、Fastify 和 Prisma，前端使用 Next.js App Router、Tailwind CSS、shadcn/ui、TanStack Query 和 Zustand。

<details>
<summary>查看架构图与代码目录</summary>

[![ZhuoStack 架构图](docs/images/architecture.png)](docs/images/architecture.png?raw=true)

```text
apps/api/src/       NestJS 业务模块、守卫、拦截器与数据库接入
apps/api/prisma/    PostgreSQL 与 MySQL 的 Schema、迁移和种子数据
apps/web/src/       页面、共享组件、请求客户端、状态与中英文文案
docker/             容器与 Nginx 配置
scripts/            部署、构建和打包脚本
docs/               定制、开发、发布与排障文档
```

</details>

### 新增业务模块

1. 参考[模板定制指南](docs/customization.md)和[部门管理示例](docs/module-development.md)，先确定数据模型、API、菜单与操作权限。
2. 涉及数据结构时，同时维护 `apps/api/prisma/postgres/` 和 `mysql/` 两套 Schema。在各自的开发库中分别运行 `pnpm db:migrate --pg` 和 `pnpm db:migrate --mysql`，审核两份迁移 SQL。详见 [Prisma 迁移规范](apps/api/prisma/README.md)。
3. 在后端定义 DTO 和权限检查。接口变更后运行 `pnpm contract:sync`，从 OpenAPI 生成前端客户端，避免手动修改 `apps/web/src/api/generated/`。
4. 新增前端页面、菜单和中英文文案，分别验证授权与未授权用户的访问结果，并补充测试。

### 常用命令

| 命令                                  | 用途                                                       |
| ------------------------------------- | ---------------------------------------------------------- |
| `pnpm db:generate` / `pnpm db:studio` | 生成 Prisma Client / 打开数据库管理界面                    |
| `pnpm db:schema:check`                | 检查两套 Schema 的一致性                                   |
| `pnpm typecheck` / `pnpm lint`        | 类型检查 / 代码规范检查                                    |
| `pnpm test` / `pnpm test:e2e`         | 运行 API 和 Web 测试 / API 端到端测试                      |
| `pnpm test:ci`                        | 依次执行 Schema 检查、类型检查、Lint、单元测试与端到端测试 |
| `pnpm build` / `pnpm audit:prod`      | 构建全部工作区 / 审计生产依赖                              |

[持续集成工作流](.github/workflows/ci.yml) 还会验证 PostgreSQL 和 MySQL 的迁移链，并检查密钥泄露和容器镜像漏洞。

## 生产部署

部署脚本使用 Bash。请先阅读[部署指南](docs/deployment.md)，按目标环境准备配置、证书、数据库备份和回滚方案。

| 场景                         | 命令                                                    |
| ---------------------------- | ------------------------------------------------------- |
| Docker Compose 部署          | `pnpm docker:up` 或 `pnpm ops docker up`                |
| PM2 运行 API，Nginx 托管 Web | 先运行 `pnpm build:deploy`，再运行 `pnpm ops pm2 start` |
| 按组件、数据库和联网条件打包 | `pnpm release`                                          |
| 查看部署命令                 | `pnpm ops --help`                                       |

- 启用 HTTPS，设置 `COOKIE_SECURE=true`，替换示例凭据并配置独立的 JWT 密钥和 RSA 密钥对。前端的 RSA-OAEP 密码加密不能替代 TLS。
- 保持 `DB_SEED_ON_START=false`，不要在生产库运行 `db:setup` 或 `db:seed`。全新生产库完成迁移后，按[生产初始化说明](docs/deployment.md#生产初始化升级与回滚)使用 `pnpm admin:bootstrap` 创建首个管理员。
- 升级前查看 [GitHub Releases](https://github.com/1503963513/ZhuoStack/releases) 和[发布流程](docs/release.md)，核对版本、校验和及迁移要求。

## 参与贡献

欢迎提交文档修订、测试和代码。请先阅读[贡献指南](.github/CONTRIBUTING.md)与[行为准则](.github/CODE_OF_CONDUCT.md)。

- **反馈问题** — 先[搜索已有 Issue](https://github.com/1503963513/ZhuoStack/issues)，再[报告 Bug](https://github.com/1503963513/ZhuoStack/issues/new?template=bug_report.yml) 或[提出功能建议](https://github.com/1503963513/ZhuoStack/issues/new?template=feature_request.yml)。
- **提交改进** — 从 `main` 创建分支，按 Conventional Commits 编写提交信息。运行 `pnpm test:ci` 和 `pnpm build` 后，[发起 Pull Request](https://github.com/1503963513/ZhuoStack/compare)，说明改动范围和验证结果。
- **报告漏洞或隐私问题** — 按[安全策略](.github/SECURITY.md)通过 [GitHub 私密渠道](https://github.com/1503963513/ZhuoStack/security/advisories/new) 报告，请勿在公开 Issue 或 PR 中披露。

## 开源许可证

ZhuoStack 采用 [Apache License 2.0](LICENSE)。你可以在遵守许可条款的前提下使用、修改和分发本项目。授权范围、再分发条件、专利许可和免责声明以仓库中的许可证原文为准。
