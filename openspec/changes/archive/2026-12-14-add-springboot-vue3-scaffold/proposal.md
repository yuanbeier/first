# Proposal: add-springboot-vue3-scaffold

## Why

项目目前只有 AI 协作骨架（Harness + OpenSpec + Superpowers），没有任何可运行的代码，技术栈待定导致后续所有功能开发都无法启动。用户需要一个可复用的前后端开发框架：后端 Spring Boot + Maven，前端 Vue 3，数据库 PostgreSQL 16。搭好这条基线后，后续业务功能都可以在统一的目录结构、测试链路与规格流程上迭代，用户价值是"一次搭建、持续复用、AI 可循规开发"。

## What Changes

- 新增单仓库双目录结构：`backend/`（Spring Boot）与 `frontend/`（Vue 3），Vite 开发服务器将 `/api` 代理到后端。
- 后端基线：Spring Boot 3.x + Java 21 + Maven Wrapper（锁定 3.9.x）、MyBatis-Plus、Flyway 迁移、springdoc-openapi、统一异常响应；测试使用 JUnit 5 + Testcontainers PostgreSQL。
- 数据库基线：PostgreSQL 16，本地通过 `docker-compose.yml` 启动，schema 由 Flyway 管理。
- 前端基线：Vite + Vue 3 + TypeScript + Pinia + Vue Router + Element Plus + axios 封装；Vitest 作为测试基线。
- 示例闭环：一个最小 `notes` CRUD（列表、新增、编辑、删除），用于验证「迁移 → Mapper → API → 代理 → 页面 → 测试」全链路。
- 同步更新项目文档：`AGENTS.md` 技术栈与目录地图、`README.md`、`openspec/config.yaml` 的 `context`（在实现完成后执行）。

### In Scope

- 前后端工程脚手架、开发环境 compose 文件、数据库迁移脚本、示例 notes CRUD、两份 README/文档同步、自动化测试基线。

### Out of Scope

- 鉴权与用户体系（Spring Security、JWT、登录页）——留作后续独立 change。
- 生产部署、CI/CD、后端容器镜像、单 jar 打包或前端静态资源内嵌。
- 除 notes 示例之外的业务功能。
- Maven 多模块拆分（保持单模块，需要时再演进）。

### 非目标

- 不追求生产级高可用、监控、告警配置。
- 不引入消息队列、缓存、搜索引擎等中间件。
- 不做国际化、暗色主题等体验增强。

## Capabilities

### New Capabilities

- `notes`：笔记的创建、分页查询、更新与删除行为及校验规则，作为验证全链路的最小业务能力。

### Modified Capabilities

- 无（项目此前没有任何 spec）。

## Impact

- 新增代码目录：`backend/`、`frontend/`、`docker-compose.yml`、`.mvn/`（Wrapper）等。
- 新增依赖：Spring Boot、MyBatis-Plus、Flyway、springdoc-openapi、Testcontainers；Vue 3、Vite、TypeScript、Pinia、Vue Router、Element Plus、axios、Vitest（具体版本在 design 阶段核实后锁定）。
- 影响现有文档与配置：`AGENTS.md`（技术栈从"待定"改为已定）、`README.md`（目录结构与快速开始）、`openspec/config.yaml` 的 `context`。
- 前置条件：本机需安装并启动 Docker Desktop（WSL2 后端），用于本地 PostgreSQL 与 Testcontainers。
- 无破坏性变更。
