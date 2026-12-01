# Harness Workspace — 多租户 AI 开发工作台

[![CI](https://github.com/younggis/harness-workspace/actions/workflows/ci.yml/badge.svg)](https://github.com/younggis/harness-workspace/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776ab.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009485.svg)](https://fastapi.tiangolo.com/)
[![Vue 3](https://img.shields.io/badge/UI-Vue%203-4FC08D.svg)](https://vuejs.org/)
[![Docker](https://img.shields.io/badge/runtime-Docker-2496ED.svg)](https://www.docker.com/)
[![Stars](https://img.shields.io/github/stars/younggis/harness-workspace?style=social)](https://github.com/younggis/harness-workspace/stargazers)

[English](README.md) · **中文**

> 一个可自托管的多租户 AI 工作台。为每位用户分配隔离的 Linux 容器，在浏览器中即可使用 AI Agent、文件编辑和交互终端，并具备企业级身份、RBAC、审计与按租户资源配额。

如果你在寻找 **多租户 AI 工作台**、**AI Agent 的 Docker 隔离沙箱**、**自托管 AI 编程平台**，或带 **企业 SSO / OIDC / SCIM / RBAC** 的 **FastAPI + Vue 3** 参考实现，这个项目正适合你。

---

## 为什么选择 Harness Workspace？

大多数 AI 编程 Demo 是单用户的。本项目面向**团队与企业**：

- **真正的租户隔离**：每个空间独立容器、独立卷、独立内部 Docker 网络；不接默认 bridge，无宿主访问，无跨空间可达性。
- **开箱即用的企业身份**：本地账号（Argon2id）、**OIDC 授权码 + PKCE**（JWKS 验签 / nonce 校验）、**TOTP MFA**、**SCIM 2.0** 用户开通、带 scope 的**服务账号 API token**。
- **细粒度授权**：平台管理员 / 租户管理员 / 普通成员三级角色 + 11 项权限；跨租户资源统一返回 404，不泄露存在性。
- **浏览器内完整工作台**：流式查看 Agent 执行过程、安全编辑文件、使用真实 PTY 终端。
- **生产形态运维**：租约队列、对账、备份/恢复/PITR、Prometheus 指标与告警、Docker secrets、HTTPS/HSTS、CI 门禁。

## 功能特性

| 领域 | 能力 |
|---|---|
| 多租户 | 全局用户、租户成员关系与角色、空间归属成员、按租户配额 |
| 隔离 | 独立容器+卷+内部网络、非 root、只读根文件系统、`cap_drop=ALL`、无 docker.sock |
| AI Agent | 锁定 dsh 运行时、经 OpenAI 兼容代理调用真实 DeepSeek，含预算预留与流式输出 |
| 身份 | 本地登录、OIDC SSO（PKCE/JWKS/nonce）、TOTP MFA、SCIM 2.0、scope API token |
| 授权 | 11 项细粒度权限、会话列举/吊销、Redis 跨进程撤权 |
| 文件与终端 | 防穿越/防符号链接文件服务、原子写、ETag 冲突检测、WebSocket PTY |
| 资源控制 | 租户可配单空间 CPU/内存/PIDS 及运行总量，API 与 worker 双重强制 |
| 可观测 | `/metrics`、告警规则、Prometheus/Grafana compose、审计 CSV 导出、request_id |
| 可靠性 | 幂等操作、租约接管、对账自愈、备份恢复/PITR、孤儿网络 GC |

## 架构

```
浏览器（门户 / 空间域名）
        │
        ▼
   nginx 边缘 ──► FastAPI 控制面 ──► Redis（撤权 / 限流）
        │              │
        │              ├─► worker：DockerRuntimeDriver（队列 + 对账）
        │              └─► relay ──► llm 代理 ──► DeepSeek
        │
        └──► 每空间运行时容器（适配器 → dsh）
                     ├── 文件服务（dir_fd + O_NOFOLLOW）
                     └── PTY 终端
PostgreSQL（专用 schema：harness / harness_test）
```

完整设计与威胁模型见 [`docs/DESIGN.md`](docs/DESIGN.md)。

## 快速开始

前置条件：**Windows 11 + Docker Desktop（Linux 容器）**、本机 PostgreSQL、Node/pnpm、DeepSeek API Key。

```powershell
Copy-Item .env.example .env.local
.\scripts\init-local.ps1
# 维护者交互输入一次 PostgreSQL 口令：
psql -h 127.0.0.1 -p 5432 -U postgres -d postgis -W -f .\db\bootstrap.psql
.\scripts\doctor.ps1
.\scripts\build.ps1
.\scripts\migrate.ps1
.\scripts\admin-create.ps1
.\scripts\up.ps1
```

打开 `http://portal.127.0.0.1.nip.io:8080`。首个管理员由 `admin-create.ps1` 交互式创建，**没有内置默认密码**。

> 项目只操作 `harness` / `harness_test` 专用 schema，不改既有 GIS 表、public schema 或其他 Docker 项目；密钥只存在于 `.env.local`（gitignore）或 Docker secrets 中。

生产 HTTPS/secrets 部署见 [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)，日常运维见 [`docs/OPERATIONS.md`](docs/OPERATIONS.md)。

## 测试与验收

```powershell
.\scripts\test.ps1 -Suite offline       # 99 passed / 11 skipped，无需密钥
.\scripts\test.ps1 -Suite integration   # 真实 Docker + PG：104 passed / 6 skipped
.\scripts\ci.ps1                        # 密钥扫描 + 测试 + 构建 + 配置校验
cd apps/portal; pnpm run test; cd ../..  # 前端 9 项测试
```

真实执行记录、极端条件与 P0–P5 加固见 [`docs/verification.md`](docs/verification.md)。摘要：

- 全流程浏览器 E2E：登录 → 租户切换 → 进入空间 → 真实 DeepSeek 对话 → 文件 → 终端 → RBAC → 登出
- 26 项离线异常测试 + 19/19 容器内文件服务探针
- T17 压测：4 空间，冷启动平均 **1.93s**，热启动平均 **1.97s**，4 空间并发 **4.58s**
- 本地 mock IdP 与生产 nginx 配置完成 OIDC / HTTPS 端到端验证

## 文档

| 文档 | 用途 |
|---|---|
| [需求文档](docs/REQUIREMENTS.md) | 功能/非功能需求、T01–T17 验收映射 |
| [设计文档](docs/DESIGN.md) | 架构、对象模型、时序、隔离与安全设计 |
| [技术文档](docs/TECHNICAL.md) | 技术栈、API 参考、配置、数据、代理链路 |
| [租户资源](docs/TENANT_RESOURCES.md) | CPU/内存/PIDS 配额方案 |
| [部署文档](docs/DEPLOYMENT.md) | 开发/生产、secrets、TLS、网络、升级回滚 |
| [操作文档](docs/OPERATIONS.md) | Runbook、巡检、故障排查、应急响应 |
| [验收记录](docs/verification.md) | 真实执行结果与加固记录 |
| [安全评估](docs/SECURITY_ASSESSMENT.md) | SOC 2 映射、渗透 scope、内部证据 |
| [P5 状态](docs/P5_STATUS.md) | 外部依赖项与本地已验证内容 |

## 路线图 / 已知限制

- 暂不支持 GPU 直通（需 NVIDIA Container Toolkit 与安全评审）。
- 暂不支持 SAML/LDAP 与 K8s RuntimeDriver（驱动接口已预留）。
- 真实企业 IdP、公共 CA 证书、第三方渗透测试 / SOC 2 / DPA、现有 Windows PG 主从归档变更需要外部环境或授权。

## 参与贡献

欢迎 Issue、文档、测试与功能 PR，请先阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md)。如果项目对你有帮助，欢迎点一个 ⭐，让更多人发现它。

## 许可

[MIT](LICENSE) © 2026 younggis
