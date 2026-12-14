---
trigger: always_on
description: 强制 AI 编码工作流：先规格、再计划、TDD 实现、验证后归档
---

# AI 编码强制规则

完整约定见根目录 `AGENTS.md`。以下为不可跳过的红线，优先级高于 `AGENTS.md`：

1. **无 change 不开发**：任何新功能或行为变更，必须先通过 OpenSpec 创建 change（`/openspec-propose <change-name>`），在 `proposal.md` 中写明 In Scope / Out of Scope / 非目标。
2. **specs 只读**：禁止直接编辑 `openspec/specs/`；只能通过归档 delta（`/openspec-archive-change`）更新。
3. **测试先行**：没有失败的测试，不写实现代码；先写实现后补测试的代码必须删除重来。
4. **验证才算完成**：宣称任务完成前，必须实际运行测试、构建与 lint，并给出命令输出作为证据。
5. **决策留痕**：技术选型与架构决策必须记录在当前 change 的 `design.md`（至少 2 个备选方案及取舍），禁止隐式决定。
6. **一次一个 change**：一个会话只推进一个 change；跨 change 的工作必须拆分会话。
7. **不臆造**：不凭记忆编造 API、依赖或配置；不确定时先查官方文档或询问用户。
8. **破坏性操作需确认**：删除、重置、强制推送等操作必须先获得用户明确同意。

需求模糊时，先使用 `brainstorming` 技能澄清，不要直接进入实现。
