# AGENTS.md — AI 编码总纲（Harness 入口）

> 本仓库采用 **Harness + OpenSpec + Superpowers** 三层融合的 AI Coding 模式。
> 本文件是唯一入口约定：AI Agent 在每次会话开始、每次进入实现前，必须完整阅读。
> `.qoder/rules/` 中的规则优先级高于本文件；两者冲突时以规则为准。

## 1. 三层职责

| 层 | 载体 | 回答的问题 | 核心约束 |
|---|---|---|---|
| Harness | `AGENTS.md`、`.qoder/rules/`、`.qoder/skills/` | 怎么协作、边界在哪 | 生命周期固定，红线不可跳过 |
| OpenSpec | `openspec/` | 做什么、验收标准是什么 | `specs/` 是唯一事实源，行为变更必须走 change 流程 |
| Superpowers | `.qoder/skills/` 中的方法技能 | 怎么做、如何保证质量 | 先澄清、再计划、TDD 实现、验证后收尾 |

## 2. 项目现状

- 项目：**AIWorkSpace**（本地目录 `my-first-project`），AI Coding 全栈工作区：根仓库承载 AI 协作骨架（Harness、OpenSpec、技能）与 `docker-compose.yml`，`frontend/`、`backend/` 作为独立 Git 仓库以 Git submodule 挂载；示例业务能力为笔记（notes）CRUD，规格见 `openspec/specs/notes/spec.md`。
- 技术栈（已由 change `add-springboot-vue3-scaffold` 决策）：
  - 后端：Java 21、Spring Boot 3.5.16、Maven Wrapper 3.9.x、MyBatis-Plus 3.5.19（分页需 `mybatis-plus-jsqlparser`）、Flyway 11.7.2、springdoc-openapi 2.10.1、Bean Validation。
  - 数据库：PostgreSQL 16（本地由 `docker-compose.yml` 启动，测试用 Testcontainers 同镜像）。
  - 前端：Vue 3 + TypeScript、Vite、Pinia、Vue Router、Element Plus、axios、Vitest + Vue Test Utils + jsdom。
  - 一期不做鉴权。
- 任何新的选型（框架、数据库、部署方式）仍必须先通过 OpenSpec change 决策，并记录在 `design.md`，禁止隐式决定。

## 3. 目录地图

| 路径 | 作用 |
|---|---|
| `AGENTS.md` | Harness 总纲（本文件） |
| `backend/` | **Git submodule** → `https://github.com/yuanbeier/first_backend.git`（`main` 分支）：Spring Boot 后端工程，Maven Wrapper、`src/main/java/com/example/app/`、Flyway 迁移 `src/main/resources/db/migration/`、测试 `src/test/java/` |
| `frontend/` | **Git submodule** → `https://github.com/yuanbeier/first_frontend.git`（`main` 分支）：Vue 3 前端工程，Vite + TypeScript，源码与测试位于 `src/` |
| `.gitmodules` | 子模块登记：`frontend/`、`backend/` 的路径与远程地址 |
| `docker-compose.yml` | 本地开发数据库：PostgreSQL 16（服务 `db`，库名 `notes`，端口 5432） |
| `.qoder/rules/` | 强制规则，随仓库共享 |
| `.qoder/skills/` | 项目级技能：`openspec-*` 工作流 + `brainstorming` / `writing-plans` / `test-driven-development` 方法技能 |
| `openspec/specs/` | 系统当前行为的唯一事实源；**只读**，仅能由归档动作从 delta 合并更新 |
| `openspec/changes/` | 进行中的变更包：`proposal.md`、`specs/`（delta）、`design.md`、`tasks.md` |
| `openspec/changes/archive/` | 已归档变更，用于历史审计 |
| `openspec/config.yaml` | 项目上下文与规格工件规则 |

### 3.1 子模块协作（frontend/、backend/）

- **克隆工作区**：`git clone --recurse-submodules https://github.com/yuanbeier/first.git`；已克隆但子模块为空时运行 `git submodule update --init --recursive`。
- **更新子模块**：`git submodule update --remote frontend backend`，或在子仓库内 `git pull` 后回根仓库提交新的 gitlink。
- **修改代码**：在 `frontend/` 或 `backend/` 内按各自仓库流程提交并推送到对应远程 `main`；随后在根仓库 `git add frontend backend && git commit` 记录新的子模块指针（gitlink）。顺序必须是先子仓库、后根仓库。
- **规格与编排**：OpenSpec 规格与 change 仍位于根仓库 `openspec/`，`docker-compose.yml` 仍位于根仓库根目录；跨前后端的行为变更在根仓库走完整 change 流程。
- **远程地址**：`frontend/` → `https://github.com/yuanbeier/first_frontend.git`；`backend/` → `https://github.com/yuanbeier/first_backend.git`。
- **约束**：子仓库源码、依赖与内部命名独立维护；子仓库构建产物（`node_modules/`、`dist/`、`target/` 等）由子仓库 `.gitignore` 忽略，根仓库不重复跟踪子仓库文件。

## 4. 强制工作流

每个需求必须按以下顺序推进，禁止跳步、禁止合并阶段：

1. **澄清** — `brainstorming`：对齐目标、非目标与约束
2. **规格** — `/openspec-propose <change-name>`：产出完整 change 包
3. **计划** — `writing-plans`：把 tasks.md 细化到可执行粒度
4. **实现** — `/openspec-apply-change` + `test-driven-development`：TDD 逐任务实现
5. **审查** — 每个任务完成后做「规格合规 + 代码质量」双重检查
6. **验证** — 运行测试/构建/lint，证据先于结论
7. **归档** — `/openspec-archive-change`：delta 合并回 `specs/`

### 4.1 澄清阶段

- 先阅读相关代码与 `openspec/specs/`，再提问，不猜测现状。
- 一次只问一个关键问题，优先澄清「为什么、约束、非目标」。
- 用 5-10 行复述共识（目标/范围/非目标/约束），请用户确认。
- 涉及多文件或架构的改动，必须产出书面设计。

### 4.2 规格阶段

- 任何新功能或行为变更：先 `/openspec-propose <change-name>`，或按需使用 `/openspec-explore` 探索。
- `proposal.md` 必须包含 In Scope / Out of Scope / 非目标。
- `design.md` 至少列出 2 个备选方案及取舍，并说明对现有 specs 的影响。
- **禁止直接修改 `openspec/specs/`**；规格只能通过归档 delta 更新。

### 4.3 计划阶段

- `tasks.md` 中每个任务应能在 2-5 分钟内完成，且只涉及单一关注点。
- 每个任务必须写明：目标文件路径、动作、验证命令与预期结果。
- 测试任务永远排在对应实现任务之前（TDD）。
- 禁止占位符（TODO、`...`、"稍后补充"）；任务完成即勾选并提交。

### 4.4 实现阶段

- 一个会话只推进一个 change，避免上下文污染。
- 大任务用子代理（Subagent）按任务并行/串行分发，每个任务完成后独立审查。
- 严格 TDD：先写失败测试并观察失败，再写最小实现，最后重构。
- 小步提交，commit message 使用 `change-name: task-id 描述`。

### 4.5 审查与验证

- 审查两个维度：是否完全覆盖 spec 场景；代码质量与可维护性。
- 问题按 Critical / Major / Minor 分级，Critical 必须修复后才能继续。
- 宣称"完成"前必须运行测试与构建，并附上实际命令输出作为证据。

## 5. 红线（违反即回退）

1. 没有 OpenSpec change，不修改任何行为相关代码或配置。
2. 没有失败的测试，不写实现代码；实现先于测试的代码一律删除重来。
3. 未运行验证，不得宣称任务完成。
4. 不直接编辑 `openspec/specs/`、不手工创建 `openspec/changes/*` 之外的历史记录。
5. 不臆造 API、依赖或配置项；不确定时先查文档或询问用户。
6. 破坏性操作（删除、重置、强制推送）必须先获得用户明确同意。

## 6. 完成定义（Definition of Done）

- change 的 specs delta 覆盖全部验收场景（WHEN/THEN 可验证）。
- 全部测试通过，构建与 lint 成功。
- 无未处理的 Critical / Major 审查问题。
- 相关文档与配置已同步。
- change 已归档，`openspec/specs/` 已更新。

## 7. 会话启动清单

1. 阅读本文件与 `.qoder/rules/ai-dev-workflow.md`。
2. 运行 `openspec list` 查看进行中的 change；有未完成 change 时优先续作。
3. 确认本次会话目标属于哪个 change；没有则先走澄清与规格阶段。
4. 进入实现前清理/压缩上下文，重新阅读当前 change 包。

## 8. 常用命令

| 场景 | 命令 |
|---|---|
| 查看变更列表 / 状态 | `openspec list`、`openspec show <change>` |
| 探索需求 | `/openspec-explore` |
| 提出变更（生成完整 change 包） | `/openspec-propose <change-name>` |
| 执行变更（TDD 实现） | `/openspec-apply-change` |
| 更新/校验变更 | `/openspec-update-change`、`openspec validate <change>` |
| 同步规格 | `/openspec-sync-specs` |
| 归档变更 | `/openspec-archive-change` |

## 9. 技能触发映射

| 时机 | 技能 |
|---|---|
| 任何新功能、模糊想法、技术选型 | `brainstorming` |
| 方案已确认，进入排期 | `writing-plans` |
| 任何行为实现 | `test-driven-development` |
| 规格相关操作 | `openspec-*` |

## 10. 上下文卫生

- 规划与实现分开进行：规划会话只产出 change 包，实现会话重新读取后再动手。
- 长会话定期压缩上下文；实现前重读 change 包，避免记忆漂移。
- 一次只处理一个 change；跨 change 的工作必须拆分会话。
