# AIWorkSpace

基于 **Harness + OpenSpec + Superpowers** 理念构建的 AI Coding 全栈工作区（本地目录 `my-first-project`）。

根仓库承载 AI 协作骨架（`AGENTS.md`、`.qoder/`、`openspec/`）与数据库编排（`docker-compose.yml`）；`frontend/`、`backend/` 是两个独立 GitHub 仓库，以 **Git submodule** 挂载在根目录：

| 子模块 | 远程仓库 | 说明 |
|---|---|---|
| `frontend/` | `https://github.com/yuanbeier/first_frontend.git` | Vue 3 前端工程（`main` 分支） |
| `backend/` | `https://github.com/yuanbeier/first_backend.git` | Spring Boot 后端工程（`main` 分支） |

包含一个可运行的示例业务能力「笔记（notes）」：支持新增、分页列表、编辑与删除，用于验证前后端全链路（Vite 代理 → REST API → MyBatis-Plus → Flyway/PostgreSQL 16）与 TDD 流程。

## 技术栈

| 领域 | 选型 |
|---|---|
| 后端 | Java 21、Spring Boot 3.5.16、Maven Wrapper 3.9.x、MyBatis-Plus 3.5.19（分页用 `mybatis-plus-jsqlparser`）、Flyway 11.7.2、springdoc-openapi 2.10.1、Bean Validation |
| 数据库 | PostgreSQL 16（本地 Docker Compose；测试用 Testcontainers 同镜像） |
| 前端 | Vue 3 + TypeScript、Vite、Pinia、Vue Router、Element Plus、axios |
| 测试 | 后端 JUnit 5 + Testcontainers；前端 Vitest + Vue Test Utils + jsdom |
| 鉴权 | 一期不做鉴权 |

## 三层体系

| 层 | 作用 |
|---|---|
| **Harness** | 项目级 AI 协作护栏：`AGENTS.md` 总纲、`.qoder/rules/` 强制规则、项目级技能 |
| **OpenSpec** | 规格驱动开发：`openspec/specs/` 作为事实源，变更以 `openspec/changes/` 中的 change 包流转，归档后合并回 specs |
| **Superpowers** | 方法论技能：`brainstorming`（先澄清）、`writing-plans`（拆到可执行）、`test-driven-development`（RED-GREEN-REFACTOR） |

## 目录结构

```text
AIWorkSpace/（本地目录 my-first-project）
├── AGENTS.md                     # AI 编码总纲（Harness 入口，Qoder 原生识别）
├── README.md
├── .gitmodules                   # Git submodule 登记（frontend/、backend/）
├── docker-compose.yml            # PostgreSQL 16 本地开发数据库（服务 db，端口 5432）
├── backend/                      # [Git submodule] Spring Boot 后端（first_backend.git）
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd
│   └── src/
│       ├── main/java/com/example/app/
│       │   ├── common/           # 统一错误模型、分页响应、全局异常处理
│       │   └── notes/            # 笔记能力（Controller/Service/Mapper/实体/DTO）
│       ├── main/resources/
│       │   ├── application.yml
│       │   └── db/migration/     # Flyway 迁移脚本
│       └── test/java/            # Testcontainers 集成测试
├── frontend/                     # [Git submodule] Vue 3 前端（first_frontend.git）
│   └── src/
│       ├── api/                  # axios 实例与笔记 API
│       ├── router/               # 路由（/notes）
│       ├── stores/               # Pinia store
│       ├── types/                # 类型定义
│       └── views/                # NotesView 页面与测试
├── .gitignore
├── .qoder/
│   ├── rules/
│   │   └── ai-dev-workflow.md    # 常驻强制规则（红线）
│   └── skills/
│       ├── openspec-*/           # OpenSpec 工作流技能（由 openspec init 生成）
│       ├── brainstorming/        # 澄清需求与方案
│       ├── writing-plans/        # 可执行任务计划
│       └── test-driven-development/
├── .agents/skills/               # 同一批 openspec 技能的通用 Agent 副本
└── openspec/
    ├── config.yaml               # 项目上下文与工件规则
    ├── specs/                    # 系统当前行为（唯一事实源，只读）
    └── changes/
        └── archive/              # 已归档变更
```

## 快速开始

前置条件：Docker Desktop（WSL2 引擎）已启动、Java 21、Node.js >= 22.20.0。

0. 获取代码（首次克隆，含两个子模块）：

   ```powershell
   git clone --recurse-submodules https://github.com/yuanbeier/first.git
   # 已克隆但子模块为空时
   git submodule update --init --recursive
   ```

1. 启动数据库（仓库根目录）：

   ```powershell
   docker compose up -d db
   ```

2. 启动后端（默认 8080，启动时 Flyway 自动迁移 `notes` 表）：

   ```powershell
   cd backend
   .\mvnw.cmd spring-boot:run
   ```

   验证：`http://localhost:8080/api/notes` 返回分页结构；Swagger UI 见 `http://localhost:8080/swagger-ui.html`。

3. 启动前端（默认 5173，`/api` 已代理到后端）：

   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

   打开 `http://localhost:5173`（自动跳转 `/notes`）即可新增、编辑、删除笔记。

4. 运行测试与构建：

   ```powershell
   # 后端测试（需 Docker 运行，Testcontainers 会启动 PostgreSQL 16）
   cd backend; .\mvnw.cmd test

   # 前端测试与构建
   cd frontend; npm run test -- --run; npm run build
   ```

## 子模块协作

- `frontend/`、`backend/` 是独立 Git 仓库，分别位于 `main` 分支；远程地址见 `.gitmodules`。
- 修改子仓库代码：先在子仓库提交并推送到自身远程，再回根仓库 `git add frontend`（或 `backend`）并提交新的子模块指针（gitlink）。
- 拉取子模块最新提交：`git submodule update --remote frontend backend`。
- OpenSpec 规格与 change 统一维护在根仓库 `openspec/`。

## 工作流

```text
brainstorming → /openspec-propose → writing-plans → /openspec-apply-change (TDD)
      → 审查/验证 → /openspec-archive-change → specs 更新
```

1. **澄清**：用 `brainstorming` 对齐目标、非目标与约束，不写代码。
2. **规格**：`/openspec-propose <change-name>` 生成 `proposal.md`、`specs/` delta、`design.md`、`tasks.md`。
3. **计划**：`writing-plans` 把任务细化到 2-5 分钟粒度，测试任务先于实现任务。
4. **实现**：`/openspec-apply-change` + `test-driven-development`，逐任务红-绿-重构。
5. **验证**：测试/构建/lint 通过并附证据后，才可宣称完成。
6. **归档**：`/openspec-archive-change` 将 delta 合并回 `openspec/specs/`。

常用 OpenSpec 命令（已安装 CLI，或使用 `npx -y @fission-ai/openspec@latest`）：

```powershell
openspec list                              # 查看进行中的 change
openspec validate <name> --strict          # 校验 change
```

## 定制

- 项目上下文 / 工件规则：`openspec/config.yaml`
- 强制红线：`.qoder/rules/ai-dev-workflow.md`
- OpenSpec 技能刷新：`openspec update`

## 参考与致谢

- [OpenSpec](https://github.com/Fission-AI/OpenSpec)（MIT）：规格驱动开发框架与 CLI
- [Superpowers](https://github.com/obra/superpowers)（MIT）：AI Agent 软件开发方法论
- 本仓库中的 `brainstorming`、`writing-plans`、`test-driven-development` 技能为上述方法论的**精简改编版**，用于项目级落地。
