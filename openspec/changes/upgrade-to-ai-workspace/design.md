# Design: upgrade-to-ai-workspace

## Context

动机见 `proposal.md` 的 Why。当前可直接观察到的状态与约束：

- 根目录 `d:\MySpace\Code\my-first-project` 已 `git init`，位于未出生（unborn）分支 `master`，无任何提交，未配置 remote；工作区全部文件未跟踪。
- `frontend/`、`backend/` 是普通目录，均不是 Git 仓库；本地存在未跟踪产物：`frontend/node_modules/`、`frontend/dist/`、`backend/target/`。
- 三个 GitHub 远程仓库 `first.git`、`first_frontend.git`、`first_backend.git` 均已创建但为空（`git ls-remote` 退出码 0、无任何 ref）。
- 本机（Windows + PowerShell，git 2.47.1）直连 `github.com:443` 失败，需经本机代理 `127.0.0.1:10808`（`socks5h`）；凭据管理器仅有 gitee 凭据，首次向 GitHub 推送需用户完成授权。
- 现有 specs：`openspec/specs/notes/spec.md`（notes CRUD 行为）；本 change 不改变任何应用行为。

## Goals / Non-Goals

**Goals:**

- 根仓库定位为 AIWorkSpace，`frontend/`、`backend/` 以标准 Git submodule 形态挂载，指向各自独立 GitHub 仓库的固定提交。
- 三个仓库均有可复现的首个提交并推送到 GitHub（`main` 分支）。
- `AGENTS.md`、`README.md`、`openspec/config.yaml` 对 AIWorkSpace 定位与前后端子模块的说明一致、可执行。
- 保留本地已有未跟踪产物，不移除/重装依赖。

**Non-Goals:**

- 不改变子仓库源码、依赖、构建输出与 `notes` 行为。
- 不修改子仓库内部命名与 `docker-compose.yml` 容器名。
- 不重命名本地工作目录。

## Decisions

### D1. 仓库拓扑：根工作区仓库 + 两个 submodule

- **选择**：根仓库保留 AI 协作骨架（`AGENTS.md`、`.qoder/`、`.agents/`、`openspec/`、`docker-compose.yml`），`frontend/`、`backend/` 为独立 GitHub 仓库并以 submodule 挂载。
- **备选 A（保持单仓库双目录）**：改动最小，但前后端无法独立演进与复用，不满足本次目标。
- **备选 B（多仓库但不使用 submodule）**：仅靠文档约定并排克隆，根仓库无法固定子仓库提交，AI 与 CI 复现性差。
- **理由**：submodule 用 gitlink 固定子仓库提交，同时保留根仓库作为单一 AI 协作入口。

### D2. 子仓库原地独立化 + `git submodule absorbgitdirs`

- **选择（方案 A）**：在现有 `frontend/`、`backend/` 目录内 `git init -b main`、配置 origin、提交并推送；根仓库写入 `.gitmodules` 并 `git add` 两个子目录生成 gitlink（mode 160000），再执行 `git submodule absorbgitdirs` 把 `frontend/.git`、`backend/.git` 移入根仓库 `.git/modules/`，形成标准 submodule 布局。
- **备选 A（方案 B，移走目录后 `git submodule add` 重新克隆）**：命令最标准，但需移走并清理原目录（破坏性操作），且会丢失 `frontend/node_modules/`、`dist/`、`backend/target/` 需重装/重建。
- **备选 B（保留嵌套 `.git` 目录，不执行 absorbgitdirs）**：能生成 gitlink，但目录布局非标准，后续 `git submodule` 命令与工具行为易混淆。
- **理由**：原地转换零删除、保留本地产物，最终布局与 `git submodule add` 等价。

### D3. 默认分支统一为 `main`

- **选择**：根仓库将未出生分支 `master` 改名为 `main`；`frontend/`、`backend/` 初始化使用 `git init -b main`；三个仓库首次推送均使用 `git push -u origin main`。
- **备选 A（根仓库保留 `master`，子仓库用 `main`）**：命名不一致，增加新成员与脚本出错概率。
- **备选 B（全部使用 `master`）**：与 GitHub 新建仓库默认分支 `main` 不一致。
- **理由**：与 GitHub 默认分支一致，三个仓库命名统一。

### D4. 子仓库忽略规则自包含

- **选择**：`frontend/` 沿用现有 `.gitignore`（已忽略 `node_modules`、`dist`、`.vscode/*` 但保留 `.vscode/extensions.json`）；新增 `backend/.gitignore` 忽略 `target/`、`.idea/`、`.vscode/`、`*.log`、`.env`、`.env.*`、`.DS_Store`、`Thumbs.db`；根仓库 `.gitignore` 继续保留。
- **备选 A（沿用根仓库 `.gitignore`）**：子仓库单独克隆后就没有忽略规则，容易误提交构建产物。
- **备选 B（把 `target/`、`dist/` 一并提交）**：二进制产物污染仓库，不可接受。
- **理由**：每个独立仓库必须自带忽略约定。

### D5. 文档更新范围与命名边界

- **选择**：仅更新根仓库文档与配置（`AGENTS.md`、`README.md`、`openspec/config.yaml`）中的项目名称/定位为 AIWorkSpace，并在 `AGENTS.md` 目录地图及新增「子模块协作」说明中写明：两个子模块路径与远程 URL、`git clone --recurse-submodules`、`git submodule update --init --recursive`、`git submodule update --remote`、子仓库内先提交推送再回根仓库提交 gitlink；不改子仓库内部命名（`backend/pom.xml` 的 `artifactId`、`application.yml` 的应用名）与 `docker-compose.yml` 的 `container_name`；本地目录名不变。
- **备选 A（全面改名）**：连子仓库内部与容器名一起改，扩大变更面并影响子仓库构建/运行环境，用户已明确排除。
- **备选 B（只改 `AGENTS.md`）**：会导致 `README.md`、`openspec/config.yaml` 与 `AGENTS.md` 描述不一致。
- **理由**：聚焦工作区定位与子模块协作说明，保持应用行为零变更。

### D6. specs 处理：`skip_specs: true`

- **选择**：在 `.openspec.yaml` 声明 `skip_specs: true`，不新增或修改 spec。
- **备选 A（新增 `workspace` 能力规格）**：把仓库治理结构写成系统行为规格，污染 `openspec/specs/` 事实源。
- **备选 B（修改 `notes` 规格）**：与 notes 行为无关。
- **理由**：本 change 不改变系统行为（纯仓库/文档/工具链调整），符合 OpenSpec「specs 描述行为」的定位。

## Risks / Trade-offs

- [本机直连 GitHub 不通] → 所有网络类 git 操作显式通过 `HTTPS_PROXY=socks5h://127.0.0.1:10808` / `-c http.proxy=socks5h://127.0.0.1:10808` 执行；仍失败时暂停并报告，不绕过验证。
- [GitHub 首次推送需要授权] → 先推送 `frontend`、`backend`，再推送根仓库；若弹窗/终端需要登录，请用户完成授权；授权失败时保留全部本地提交并如实报告，不丢弃工作。
- [误提交本地构建产物] → 各子仓库提交前运行 `git status --short` 确认 `node_modules/`、`dist/`、`target/` 均未出现；不删除本地目录。
- [`absorbgitdirs` 后布局异常] → 用 `git submodule status`（无 `-` 前缀）与 `git ls-files --stage`（模式 `160000` 且 SHA 等于子仓库 HEAD）验证；异常时按官方 `git submodule` 文档修复。
- [根 `.gitignore` 忽略 `.vscode/`] → 维持现状，不把本地 IDE 配置纳入提交（不在本次范围）。
- [文档与真实结构漂移] → 文档更新后逐条核对路径、URL、命令输出。

## Migration Plan

1. `frontend/` 原地独立化（`init -b main`、配置 origin、检查忽略项、提交、推送）。
2. `backend/` 新增 `.gitignore` 后原地独立化（同上）。
3. 根仓库：分支改名 `main`、配置 origin；更新 `AGENTS.md`、`README.md`、`openspec/config.yaml`；写 `.gitmodules`、`git add frontend backend .gitmodules` 生成 gitlink；`git submodule absorbgitdirs`；首次提交并推送。
4. 验证：结构检查（`git submodule status`、`git ls-files --stage`、`.gitmodules`）+ 前端 `npm run test -- --run` / `npm run build` + 后端 `docker info` 可用时 `.\mvnw.cmd test`；通过后归档 change 并推送归档提交。
5. 回滚：三个远程仓库当前为空，可借助本地提交与子目录内容恢复；如需撤销根仓库 submodule 化，则删除根仓库 `.gitmodules` 与 gitlink、移除 `.git/modules/` 并将子目录还原为普通目录（属破坏性操作，需用户确认后执行），或 revert 根仓库首提交。

**对现有 specs 的影响**：无。`skip_specs: true`，`openspec/specs/notes/spec.md` 保持不变。
