# Tasks: add-springboot-vue3-scaffold

## 0. 环境前置（阻塞项）

- [x] 0.1 检查 Docker Desktop 可用性：运行 `docker info`，确认 Server Version 与 Compose 均可用；不可用时暂停并请用户安装启动（WSL2 后端），不擅自安装、不降级为 H2。

## 1. 后端工程骨架与依赖

- [x] 1.1 核实并锁定版本：在 Maven Central 查证 Spring Boot 3.x 最新稳定 patch、MyBatis-Plus Boot 3 starter、Flyway（含 `flyway-database-postgresql`）、springdoc-openapi、Testcontainers 的 GA 版本；验证：每个版本号均能在 Maven Central 查到且兼容说明可引用。
- [x] 1.2 创建 `backend/pom.xml`：spring-boot-starter-parent、Java 21、web/validation、mybatis-plus、flyway、postgresql、springdoc、test 依赖；验证：`cd backend; .\mvnw.cmd -q dependency:resolve` 成功（Wrapper 尚未生成时先用本机 mvn，1.3 后复验）。
- [x] 1.3 在 `backend/` 生成 Maven Wrapper 并锁定 3.9.x；在根 `.gitignore` 补充 `target/`；验证：`.\mvnw.cmd -v` 显示 Maven 3.9.x 与 Java 21，`git status` 不含构建产物。
- [x] 1.4 创建启动类 `backend/src/main/java/com/example/app/AppApplication.java` 与 `application.yml`（数据源指向 `localhost:5432/notes`，环境变量可覆盖；Flyway 启用；springdoc 路径默认）；验证：`.\mvnw.cmd -q compile` 通过。
- [x] 1.5 创建根目录 `docker-compose.yml`（`postgres:16`、库名 `notes`、healthcheck、数据卷）；验证：`docker compose up -d db` 后 `docker compose ps` 显示 healthy。

## 2. 数据库迁移与后端 API（TDD）

- [x] 2.1 [测试] 创建 `backend/src/test/java/com/example/app/NoteMigrationTest.java`：Testcontainers 启动 PostgreSQL 16 并执行 Flyway，断言 `notes` 表与关键列存在；运行 `.\mvnw.cmd test -Dtest=NoteMigrationTest` 确认失败（迁移缺失）。
- [x] 2.2 [实现] 创建 `backend/src/main/resources/db/migration/V1__create_notes.sql`（id 自增主键、title varchar(100) 非空、content text、created_at/updated_at timestamptz）；同一测试变绿。
- [x] 2.3 [测试] 在 `backend/src/test/java/com/example/app/notes/NoteApiTest.java` 写「创建成功」场景（`@SpringBootTest(RANDOM_PORT)` + Testcontainers）：POST `/api/notes` 返回 201 与 id/标题/正文/时间戳；确认测试因端点不存在而失败。
- [x] 2.4 [实现] 创建 `notes` 功能包：`Note` 实体、`NoteMapper`、`NoteService.create`、`NoteController` POST 与 DTO（record）；验证：2.3 测试通过。
- [x] 2.5 [测试] 在 `NoteApiTest` 增加「标题为空」「超长标题/正文」两个校验场景，断言 400 与字段级错误；确认测试失败。
- [x] 2.6 [实现] 加入 Bean Validation 与 `common/GlobalExceptionHandler`、`common/ApiError`（code/message/fieldErrors）；验证：2.5 测试通过。
- [x] 2.7 [测试] 在 `NoteApiTest` 增加「默认分页」「非法分页参数」场景；确认测试失败。
- [x] 2.8 [实现] 实现 GET `/api/notes` 分页：`PaginationInnerInterceptor(DbType.POSTGRE_SQL)`、按 updated_at 倒序、返回 `{ items, page, size, total }`；验证：2.7 测试通过。
- [x] 2.9 [测试] 在 `NoteApiTest` 增加「更新成功」「更新不存在返回 404」场景；确认测试失败。
- [x] 2.10 [实现] 实现 PUT `/api/notes/{id}`（校验复用、updated_at 显式更新、404 错误）；验证：2.9 测试通过。
- [x] 2.11 [测试] 在 `NoteApiTest` 增加「删除成功」「删除不存在返回 404」场景；确认测试失败。
- [x] 2.12 [实现] 实现 DELETE `/api/notes/{id}`（204）；验证：2.11 测试通过。
- [x] 2.13 [验证] 后端集成检查：`.\mvnw.cmd test` 全绿；启动应用（连 compose 的 db）后 `curl http://localhost:8080/api/notes` 返回分页结构，`/v3/api-docs` 返回 200。

## 3. 前端工程与笔记页面（TDD）

- [x] 3.1 在 `frontend/` 生成 Vite + Vue 3 + TS 工程并安装 pinia、vue-router、element-plus、axios；验证：`npm run build` 成功。
- [x] 3.2 [测试] 配置 Vitest（jsdom）与 `npm run test` 脚本，创建 `frontend/src/api/notes.test.ts`：断言 `listNotes({page,size})` 请求 GET `/api/notes`、`createNote` 发送 POST；确认测试失败（模块不存在）。
- [x] 3.3 [实现] 创建 `src/api/http.ts`（axios 实例、统一错误处理）与 `src/api/notes.ts`、`src/types/note.ts`；验证：3.2 测试通过。
- [x] 3.4 [测试] 创建 `src/views/NotesView.test.ts`：mock API 返回两条笔记，断言表格渲染标题与操作按钮；确认测试失败。
- [x] 3.5 [实现] 创建 `src/router/index.ts`、`src/stores/notes.ts`、`src/views/NotesView.vue` 与 `App.vue` 挂载（Element Plus 表格、路由 `/notes`）；验证：3.4 测试通过。
- [x] 3.6 [测试] 在 `NotesView.test.ts` 增加「新增笔记提交后刷新列表」场景；确认测试失败。
- [x] 3.7 [实现] 实现新增表单弹窗（Element Plus Dialog + Form 校验、调用 `createNote` 后刷新）；验证：3.6 测试通过。
- [x] 3.8 [测试] 增加「编辑回填并提交」场景；确认测试失败。
- [x] 3.9 [实现] 复用表单支持编辑模式（回填、调用 `updateNote`、刷新）；验证：3.8 测试通过。
- [x] 3.10 [测试] 增加「删除确认后调用删除并刷新」场景；确认测试失败。
- [x] 3.11 [实现] 实现删除按钮与 `ElMessageBox` 确认、调用 `deleteNote`、刷新；验证：3.10 测试通过。
- [x] 3.12 [验证] 前端集成检查：`npm run test -- --run` 全绿；`npm run dev` 启动后页面可访问（代理配置生效）。

## 4. 端到端联调与文档同步

- [x] 4.1 端到端联调：`docker compose up -d db`、后端启动、前端 `npm run dev`，浏览器完成「新增 → 列表 → 编辑 → 删除」；验证：刷新后数据持久化行为与操作一致，`curl` 结果与页面一致。
- [x] 4.2 更新 `AGENTS.md` 第 2 节技术栈（从"待定"改为已定）与第 3 节目录地图（加入 `backend/`、`frontend/`、`docker-compose.yml`）；验证：内容与实际目录一致。
- [x] 4.3 更新 `README.md`：技术栈、目录结构、快速开始（compose → 后端 `.\mvnw.cmd spring-boot:run` → 前端 `npm run dev`）；验证：按 README 步骤逐条可执行。
- [x] 4.4 更新 `openspec/config.yaml` 的 `context`（技术栈已定、测试与迁移约定），运行 `openspec list` 验证配置可解析。
- [x] 4.5 完整验证并留存证据：`backend\mvnw.cmd test`、`frontend` 下 `npm run test -- --run` 与 `npm run build` 全部成功，输出作为完成任务证据。

## Workflow follow-up

- 运行 `openspec validate add-springboot-vue3-scaffold --strict`，修复警告后交付评审。
- 评审通过后执行 `/openspec-archive-change` 归档本 change。
- 归档后核对 `openspec/specs/notes/spec.md` 已由 delta 合并生成。
