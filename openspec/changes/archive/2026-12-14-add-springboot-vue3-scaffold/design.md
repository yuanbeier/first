# Design: add-springboot-vue3-scaffold

## Context

项目当前只有 Harness + OpenSpec + Superpowers 协作骨架，没有任何可运行代码（见 `proposal.md` 的 Why）。本设计要一次性立起前后端可运行基线，并证明全链路可用。约束：

- 本机环境：Windows + PowerShell、Java 21.0.8、Maven 3.8.4、Node 24.16.0；**未安装 Docker 与任何本地数据库**。
- 用户已确认：Vue 3 + Element Plus、PostgreSQL 16（Docker + Testcontainers）、MyBatis-Plus、一期不做鉴权。
- 现有 specs 影响：项目当前没有 `openspec/specs/` 能力，本 change 新增 `notes` 一个能力，无现有 spec 被修改。

## Goals / Non-Goals

**Goals:**

- 一个可运行的最小全链路：`docker compose` 起 PostgreSQL 16 → Flyway 建表 → MyBatis-Plus 查询 → REST API → Vite 代理 → Vue 页面增删改查 → 前后端自动化测试。
- 目录、配置与约定可直接作为后续业务 change 的模板复用。

**Non-Goals:**

- 不设计鉴权、生产部署、CI/CD 与性能优化方案（属于 proposal 的 Out of Scope）。
- 不引入多模块 Maven、缓存、消息队列等演进型结构。

## Decisions

### D1. 仓库形态：单仓库双目录 `backend/` + `frontend/`

- **选择**：一个 Git 仓库，两个平级目录，各自独立构建；`docker-compose.yml` 置于仓库根目录。
- **备选 A（前后端分仓库）**：交付隔离更彻底，但一个 change 无法原子地描述前后端契约，OpenSpec 与跨端重构成本高。
- **备选 B（Maven 聚合 + frontend-maven-plugin 内嵌构建）**：产物单一，但前端迭代慢、构建耦合、对 Docker 不友好。
- **理由**：AI 协作与 OpenSpec change 都以"一次变更同时覆盖前后端"为单位，单仓库摩擦最小；部署形态后续可再演进。

### D2. 后端版本线：Spring Boot 3.x 稳定线 + Java 21

- **选择**：Spring Boot 3.x（取当前最新稳定 patch），Java 21 LTS，Maven Wrapper 锁定 Maven 3.9.x。
- **备选 A（Spring Boot 4.x）**：更新，但 MyBatis-Plus 对 Boot 4 的官方 starter 支持需核实，生态资料少，骨架期风险高。
- **备选 B（跟随本机 Maven 3.8.4 不加 Wrapper）**：少一个文件，但构建不可复现，换机即漂移。
- **理由**：骨架优先稳定与生态兼容；版本号在任务 1 中通过 Maven Central 与 MyBatis-Plus 官方兼容表核实后锁定，不凭记忆写死。

### D3. 数据访问：MyBatis-Plus（用户已确认）

- **选择**：`mybatis-plus-spring-boot3-starter`，Mapper 继承 `BaseMapper`，分页用 `PaginationInnerInterceptor(DbType.POSTGRE_SQL)`；复杂查询保留 XML 扩展位。
- **备选 A（Spring Data JPA）**：实体驱动、CRUD 更省代码，但与团队习惯不符（用户选择 MP）。
- **备选 B（原生 MyBatis）**：控制力最强，但样板代码多，骨架期效率低。
- **理由**：尊重用户选型；MP 的通用 CRUD 足够覆盖示例，且后续可按需退回原生 SQL。

### D4. 数据库与迁移：PostgreSQL 16 + Flyway（schema 唯一来源）

- **选择**：`postgres:16` 容器（端口 5432，库名 `notes`），`docker-compose.yml` 定义；Flyway 管 schema，`V1__create_notes.sql` 建表；关闭一切隐式建表。
- **备选 A（H2 先行）**：零安装，但与生产方言不一致，切换成本虽可控但非用户选择。
- **备选 B（应用启动时 SQL 初始化 / ddl-auto）**：省迁移文件，但 schema 变更不可审计，违背规格驱动。
- **理由**：用户选择 B 路线（真实数据库 + Testcontainers）；Flyway 让每次 schema 变更都成为一个可审查的文件。
- **实施补充**：表名用 `notes`（避开保留字与大小写折叠问题）；时间列用 `timestamptz`；`updated_at` 由 Service 层显式赋值，不用数据库触发器。

### D5. 前端基线：Vite + Vue 3 + TS + Pinia + Router + Element Plus

- **选择**：Vite 脚手架（vue-ts），Pinia 管状态，Vue Router 一个 `/notes` 路由，Element Plus 提供表格/表单/弹窗，axios 实例统一 `baseURL: '/api'` 与错误处理。
- **备选 A（Nuxt）**：SSR 能力强，但本项目是纯 SPA 骨架，增加服务端复杂度。
- **备选 B（手写样式不引组件库）**：依赖最少，但表单/表格样板代码会淹没"框架演示"的重点。
- **理由**：最低心智负担的国内主流组合，后续可直接堆业务页面。

### D6. 前后端联调：Vite dev server 代理 `/api` → `http://localhost:8080`

- **选择**：`vite.config.ts` 配置 `server.proxy`；后端不开启 CORS。
- **备选 A（后端加 CORS 白名单）**：可行，但把开发环境细节泄漏进后端配置。
- **备选 B（本地网关/Nginx）**：更接近生产，但骨架期引入额外组件。
- **理由**：代理是 Vite 原生能力，零后端侵入，生产形态后续独立决策。

### D7. API 契约与错误模型

- **选择**：REST + JSON；成功响应直接返回资源/分页对象；错误统一为 `{ code, message, fieldErrors? }`，由 `@RestControllerAdvice` 全局处理；springdoc-openapi 暴露 `/swagger-ui.html` 与 `/v3/api-docs`。
- **备选 A（RFC 7807 ProblemDetail）**：标准化好，但前端需要额外适配，示例价值低于统一轻量结构。
- **备选 B（GraphQL）**：灵活度高，但 CRUD 骨架用不上，工具链更重。
- **分页响应**：`{ items, page, size, total }`；时间统一 ISO-8601（UTC）字符串。

### D8. 测试策略：后端 Testcontainers + 前端 Vitest

- **选择**：
  - 后端：JUnit 5 + `@SpringBootTest(RANDOM_PORT)` + Testcontainers `postgres:16`，按 spec 场景覆盖成功/校验失败/404/分页；测试任务先于实现任务（TDD）。
  - 前端：Vitest + Vue Test Utils + jsdom；对 `api/notes.ts` 用 `vi.mock` 模拟，测试列表渲染与表单提交调用。
- **备选 A（H2 测试库）**：启动快，但方言与生产不一致，容易假绿。
- **备选 B（MockMvc + 纯 Mock 不连库）**：更快，但无法验证 Flyway 与 Mapper 的真实链路。
- **理由**：骨架的价值在于"真实链路可测"，Testcontainers 与本地 compose 使用同一镜像，环境一致。

### D9. 包结构与前端目录：按功能切分

- **选择**：后端 `com.example.app` 下按功能分包：`common/`（统一错误、分页模型）+ `notes/`（Controller、Service、Mapper、领域对象、DTO）；前端 `src/{api,router,stores,views,types}`。
- **备选（按层分包 controller/service/mapper）**：初期文件少时更"整齐"，但功能增长后跨层跳转成本高。
- **理由**：按功能切分让 AI 与人都能在一个目录内完成一个能力的闭环。

## Risks / Trade-offs

- [本机未安装 Docker，Testcontainers 与 compose 均不可用] → 任务 0 作为前置检查：安装并启动 Docker Desktop（WSL2），失败则阻塞并报告，不降级为 H2。
- [Spring Boot / MyBatis-Plus 版本兼容不确定] → 任务 1 通过 Maven Central 与官方兼容表核实后锁定版本；如 3.x starter 不兼容最新 Boot patch，回退到兼容组合。
- [PG 方言差异：保留字、标识符大小写、分页方言] → 表名小写复数、MP 显式 `DbType.POSTGRE_SQL`、集成测试真实连 PG。
- [单模块后端随业务膨胀] → 记录演进触发条件（出现独立部署单元或团队并行开发冲突时再拆多模块），本 change 不提前抽象。
- [前端依赖版本漂移（Node 24）] → 锁定 lockfile，`engines` 字段声明 Node 版本范围。
- [时间与排序不稳定导致测试偶发] → 统一 UTC 存储与返回，测试中对时间只断言存在与先后关系，不断言具体值。

## Migration Plan

绿地项目，无数据迁移。实施顺序：环境前置检查 → 后端工程与迁移 → 后端 API + 测试 → 前端工程与联调 → 示例页面 + 测试 → 文档同步。回滚策略：删除本 change 新增的 `backend/`、`frontend/`、`docker-compose.yml` 等文件（git revert 即可），不影响既有协作骨架。

## Open Questions

- Spring Boot 3.x 的具体 patch 版本、MyBatis-Plus 与 Testcontainers 的精确版本：在任务 1 中核实后写进 `pom.xml`，不影响规格与任务拆分。
- Docker Desktop 是否已由用户安装：任务 0 运行时确认；若未安装，该任务阻塞并提示用户，不擅自安装。
