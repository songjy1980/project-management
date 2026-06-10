---
name: project-management
description: >
  Comprehensive project management skill for hardware-software integrated projects.
  Core: auto-scan + smart classification + file protection.
  Six modules: goal definition, progress tracking, meeting organization,
  document management, project reporting, change management.
  Maintains 4 resident documents (Document_Change_Log, Project_Core_Info,
  Project_Progress, Action_Items) in MD + HTML dual format.
  Integrates with minimax-docx, minimax-xlsx, pptx-generator, minimax-pdf for outputs.
  Uses SE brand system for all non-pandoc HTML styling.
triggers:
  - 项目管理
  - project management
  - 周报
  - 月报
  - 项目汇报
  - 会议纪要
  - 会议
  - meeting
  - minutes
  - 议程
  - agenda
  - 扫描
  - 整理文件
  - scan
  - 归类
  - 废弃
  - obsoleted
  - 作废
  - 待分类
  - inbox
  - 文档日志
  - change log
  - 项目状态
  - 项目进度
  - 初始化项目
  - setup project
  - 变更申请
  - change request
  - CR
  - 帮助
  - help
---

# Project Management — 项目管理路由器

为软硬件结合复杂项目设计的智能 PM 工具。核心能力：**自动扫描 + 智能归类 + 文件保护 + 驻留文档**。

## Quick Start

### 首次使用

在项目根目录调用 skill，自动触发初始化：

```
项目管理
```

Skill 检测到无 `.claude/project-management/` → 引导完成项目初始化：
1. 输入项目名称和类型
2. 确认/定制文件夹结构
3. 自动扫描根目录文件并智能分类
4. 创建 4 个驻留文档

### 日常使用

每次调用自动执行：扫描 → 分类 → 更新日志 → 更新进度。无需额外指令。

### 检查 pandoc

Document_Change_Log 和 Project_Progress 的 HTML 生成依赖 pandoc。若未安装：

```bash
winget install pandoc
# 或 https://pandoc.org/installing.html
```

安装后说"重新生成 HTML"即可补全所有缺失的 HTML 文件。

## 路由表

| 用户意图 | 触发词/场景 | 参考文档 |
|---------|------------|---------|
| 初始化项目 | `初始化项目` `setup project` / 首次调用自动触发 | [auto-scan.md](references/auto-scan.md) |
| 自动扫描 & 分类 | 每次调用自动执行 / `扫描` `整理文件` `归类` | [auto-scan.md](references/auto-scan.md) |
| 文件分类体系 | `目录结构` `文件夹整理` `重新组织` `taxonomy` | [taxonomy.md](references/taxonomy.md) |
| 废弃文档 | `废弃` `obsoleted` `作废` `文件过期` | [auto-scan.md](references/auto-scan.md) |
| 文档变更日志 | `文档日志` `change log` `变更记录` | [auto-scan.md](references/auto-scan.md) |
| 项目核心信息 | 更新目标/交付物/风险/团队 / `项目信息` | [auto-scan.md](references/auto-scan.md) |
| 项目进展 | `项目进展` `progress` `项目状态` / 自动生成 | [auto-scan.md](references/auto-scan.md) |
| 行动项管理 | `action items` `待办` `行动项` / 自动建议 | [auto-scan.md](references/auto-scan.md) |
| 会议管理 | `会议纪要` `meeting minutes` `议程` `agenda` | [meetings.md](references/meetings.md) |
| 项目汇报 | `周报` `月报` `项目汇报` `weekly` `monthly` | [reporting.md](references/reporting.md) |
| 变更管理 | `变更申请` `change request` `CR` | [change-management.md](references/change-management.md) |
| 数据模型参考 | 查看 JSON schema 定义 | [data-model.md](references/data-model.md) |

## 项目数据位置

```
项目根目录/
├── Document_Change_Log.md/.html      ← ① 文档变更追踪 (pandoc)
├── Project_Core_Info.md/.html        ← ② 项目核心信息 (Skill 直接生成)
├── Project_Progress.md/.html         ← ③ 项目进展时间线 (pandoc)
├── Action_Items.html                 ← ④ 行动项管理 (从JSON生成)
├── Requirements/ Design/ Quality/    ← PM 分类文件夹
├── Meetings/ Reports/ Commercial/
├── Correspondence/ Standards/
├── Obsoleted/ _Inbox/
└── .claude/project-management/       ← 数据源 (8个JSON)
    ├── config.json
    ├── file-inventory.json
    ├── file-history.json
    ├── progress.json
    ├── meetings.json
    ├── action-items.json
    ├── changes.json
    └── translations.json
```

## 每次调用的自动流程

```
① 扫描根目录 → Diff 快照 → 输出变更摘要
② 智能分类 → 关键词匹配打分 → 归类/确认/Inbox
③ 更新驻留文档 → Change_Log + Core_Info + Action_Items
④ 文件夹健康检查 (按需)
⑤ Obsoleted 处理 (用户触发)
⑥ 进度更新 → Project_Progress 自动生成
⑦ 按需路由 → 会议/汇报/变更管理
```

## 四条硬约束

1. **当前目录 = 项目根目录**
2. **从不删除任何文件** — 废弃文档只移到 `Obsoleted/`
3. **文件夹最多 3 层**（根目录算第 1 层）
4. **每次调用自动扫描**

## 依赖

| 依赖 | 用途 | 安装 |
|------|------|------|
| **pandoc** | Document_Change_Log 和 Project_Progress 的 MD→HTML | `winget install pandoc` |
| **se-brand-system** | 非 pandoc HTML 的色系和图标 | 已安装于 `~/.claude/skills/se-brand-system/` |

Project_Core_Info 和 Action_Items 不依赖 pandoc。

## 详细文档

- [auto-scan.md](references/auto-scan.md) — ★ 扫描 + 智能分类 + Obsoleted + 进度 + 驻留文档更新
- [taxonomy.md](references/taxonomy.md) — ★ 分类体系设计 + 关键词规则 + 调整机制
- [data-model.md](references/data-model.md) — JSON Schema 完整定义
- [meetings.md](references/meetings.md) — 会议组织 & 纪要
- [reporting.md](references/reporting.md) — 项目汇报 (HTML+PPTX)
- [change-management.md](references/change-management.md) — 变更管理
