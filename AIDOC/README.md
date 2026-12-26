# AIDOC — AI 协作文档归档（Godot 侧）

本目录集中存放与 AI（Codely）协作过程中产生的重要文档与对话记录，按类别分目录管理。
本目录已随 Godot 分支 `godot_mine` 纳入版本管理（首个 AIDOC 文档提交 `a38fbad06e`，位于官方 `master` 的 `1d0a6fe97e` 之上）；可整体备份或迁移，不要并入官方分支。

本目录同样遵循《AIDOC 项目进度与目标跟踪规程》（正文见 `D:\github\offline_renderer\AIDOC\README.md`）：新会话先读 `STATUS.md`，会话结束时更新 `STATUS.md`、对话记录与本索引。

## 入口

| 文件 | 说明 | 日期 |
|---|---|---|
| `STATUS.md` | ★ Godot 侧项目状态入口 | 2026-12-26 |

## 目录结构与分类规则

| 目录 | 存放内容 | 示例 |
|---|---|---|
| `architecture/` | 源码架构分析、阅读指南、模块设计说明 | `GODOT_ARCHITECTURE_GUIDE.md` |
| `howto/` | 操作步骤、环境配置、问题解决方案、构建与调试技巧 | `windows_build_godot.md` |
| `conversations/` | 每次重要对话的记录备份：需求、结论、产出文件、未解决事项 | `2026-12-26_godot架构分析.md` |

新增类别时在本表追加一行，并同步创建子目录。

## 命名规范

- `conversations/`：`YYYY-MM-DD_主题.md`，日期使用对话发生的日期，主题用简短中文或英文。
- `architecture/`、`howto/`：以主题命名，使用大写英文加下划线（如 `GODOT_ARCHITECTURE_GUIDE.md`）或简短中文均可，保持同一目录内风格一致。

## 对话记录应包含的内容

1. 日期与主题
2. 用户需求（原文概述）
3. 分析方法与涉及的主要文件
4. 结论与产出文件（路径）
5. 未完成或待确认事项

## 索引

### architecture/

| 文件 | 说明 | 日期 |
|---|---|---|
| `GODOT_ARCHITECTURE_GUIDE.md` | Godot 4.9 dev 源码架构阅读指南：分层地图、各层详解、端到端调用链、阅读路线、术语表、文件速查表 | 2026-12-26 |
| `GODOT_RENDERING_EXTRACTION_DESIGN.md` | 渲染管线剥离设计（独立渲染库 + 最小宿主，仅 RenderingDevice 后端，离线渲染）：需求决策、耦合点、初始化时序、无窗口上下文方案、依赖清单、构建方案、分阶段计划、风险、验证清单（P0 已完成；项目已搁置，改走独立渲染器路线） | 2026-12-26 |

> 离线渲染器 `offline_renderer` 已迁为独立项目，其设计文档与对话记录移至 `D:\github\offline_renderer\AIDOC\`（随项目仓库 https://github.com/123hcz/offline_renderer 管理）。

### howto/

（暂无）

### conversations/

| 文件 | 主题 | 日期 |
|---|---|---|
| `2026-12-26_godot架构分析.md` | 分析 Godot 源码并编写架构阅读指南 | 2026-12-26 |
| `2026-12-26_渲染管线剥离设计.md` | 确认剥离需求取舍并编写渲染管线剥离设计文档；含 P0 可行性验证结果 | 2026-12-26 |
| `2026-12-26_交接检查与关联项目进展.md` | 交接检查（Godot 侧只读、无里程碑）；关联项目 offline_renderer 进展入口；换机提醒 | 2026-12-26 |
