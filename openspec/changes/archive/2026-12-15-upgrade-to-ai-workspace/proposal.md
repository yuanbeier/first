# Proposal: upgrade-to-ai-workspace

## Why

当前 `my-first-project` 采用单仓库双目录（`frontend/`、`backend/`），AI 协作骨架、数据库编排与前后端源码混在同一仓库，前后端难以独立演进与复用。将根仓库升级定位为 **AIWorkSpace**（AI 协作工作区），把 `frontend/`、`backend/` 拆分为各自独立的 GitHub 仓库并以 Git submodule 挂载，让根仓库专注 AI 协作规则、规格与编排文档，子仓库独立迭代；用户价值是「一个工作区统一协作入口，同时保持前后端仓库独立可克隆、可复用」。

## What Changes

- **子仓库独立化**：`frontend/`、`backend/` 原地初始化为独立 Git 仓库并提交现有源码，分别推送到 `https://github.com/yuanbeier/first_frontend.git` 与 `https://github.com/yuanbeier/first_backend.git`（`main` 分支）。
- **独立化配套**：新增 `backend/.gitignore`，忽略 `target/` 等构建产物与本地环境文件；`frontend/` 沿用现有 `.gitignore`。
- **根仓库 submodule 化**：根仓库配置 `origin` 为 `https://github.com/yuanbeier/first.git`，通过 `.gitmodules` 与 gitlink 将 `frontend/`、`backend/` 挂载为 submodule，并推送首提交（`main` 分支）。
- **项目定位升级**：`AGENTS.md`、`README.md`、`openspec/config.yaml` 中项目名称/定位改为 AIWorkSpace，并在 `AGENTS.md` 目录地图与工作流说明中补充 `frontend/`、`backend/` 作为 submodule 的远程地址、克隆初始化、更新及子仓库提交约定。

### In Scope

- `frontend/`、`backend/` 独立仓库初始化、首次提交与推送。
- 根仓库 submodule 接入、首次提交与推送。
- `AGENTS.md`、`README.md`、`openspec/config.yaml` 的文档同步。

### Out of Scope

- 任何应用功能与业务行为变更（`notes` CRUD、API 契约、数据库 schema 不变）。
- 子仓库内部命名调整（`backend/pom.xml` 的 `artifactId`、`application.yml` 中的应用名）及 `docker-compose.yml` 的容器名。
- 本地工作目录改名与父目录结构迁移。
- CI/CD、部署、鉴权等能力建设。

### 非目标

- 不引入 monorepo 工具链（Nx/Turborepo 等）或 Maven 多模块改造。
- 不新增业务依赖或自动化脚本。
- 不清理或重装本地已有的 `node_modules/`、`dist/`、`target/` 等未跟踪产物。

## Capabilities

### New Capabilities

- 无。本 change 只调整仓库形态与协作文档，不改变系统行为。

### Modified Capabilities

- 无。现有 `notes` 规格不受影响；本 change 在 `.openspec.yaml` 声明 `skip_specs: true`。

## Impact

- **仓库形态**：由单仓库双目录变为「AIWorkSpace 根工作区仓库 + 2 个 submodule 子仓库（frontend、backend）」。
- **影响文件**：根目录 `.gitmodules`、`AGENTS.md`、`README.md`、`openspec/config.yaml`；`backend/.gitignore`；三个仓库的首次提交。
- **影响远程**：`https://github.com/yuanbeier/first.git`、`https://github.com/yuanbeier/first_frontend.git`、`https://github.com/yuanbeier/first_backend.git`（当前均为空仓库）。
- **无应用代码、API、依赖与数据变更**，无破坏性变更。
- **环境约束**：本机直连 GitHub 不通，操作需经本机代理 `127.0.0.1:10808`；首次推送需要用户完成 GitHub 授权。
