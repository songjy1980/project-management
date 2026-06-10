# Project Management Skill — 项目管理系统

为软硬件结合复杂项目设计的 Claude Code 智能 PM 工具。

## 核心能力

- **自动扫描** — 每次调用自动扫描项目根目录，检测新文件/修改文件
- **智能分类** — 按 PM 概念（需求/设计/测试/会议/商务...）归类文档，非按文件格式
- **文件保护** — 永不删除文件，废弃文档移至 `Obsoleted/` 归档
- **驻留文档** — 4 个根目录文档（变更日志/核心信息/进展/行动项），MD+HTML 双格式
- **会议管理** — 议程创建 + 纪要记录 + 行动项追踪
- **项目汇报** — HTML+PPTX 双输出，样板迭代定型
- **变更管理** — CR 生命周期 + 影响分析 + 审批追踪

## 安装

### 前置依赖

```bash
# Windows
winget install pandoc

# macOS
brew install pandoc

# Linux (Debian/Ubuntu)
sudo apt install pandoc
```

### 安装 Skill

```bash
# 克隆到 Claude Code skills 目录
cd ~/.claude/skills/
git clone https://github.com/YOUR_USER/project-management.git

# 或手动复制
cp -r project-management/ ~/.claude/skills/
```

安装后 Claude Code 自动识别 SKILL.md 中的触发词。

### 验证安装

在 Claude Code 中输入 `项目管理` — 应该触发 skill 并显示初始化提示。

## 快速开始

### 1. 初始化项目

```
项目管理
```

Skill 检测到无 `.claude/project-management/` → 引导完成初始化：
- 输入项目名称和类型（纯软件/纯硬件/软硬件结合）
- 确认/定制文件夹结构
- 自动扫描根目录文件并智能分类
- 创建 4 个驻留文档

### 2. 日常使用

将工作文档放在项目根目录 → 每次 Claude Code 打开项目时：

```
项目管理
```

自动执行扫描 → 分类 → 更新日志 → 更新进度。无需额外指令。

### 3. 常用操作

| 操作 | 指令 |
|------|------|
| 查看项目状态 | `项目状态` |
| 废弃文档 | `废弃 [文件名]` |
| 添加行动项 | `添加行动项: xxx, 分配给xxx, 周五前` |
| 生成周报 | `周报` |
| 记录会议 | `会议纪要` |
| 变更申请 | `变更申请` |
| 查看变更日志 | `打开变更日志` |

## 项目结构

初始化后项目根目录结构：

```
项目根目录/
├── Document_Change_Log.md/.html      ← 文档变更追踪
├── Project_Core_Info.md/.html        ← 项目核心信息 (活文档,CN/EN/双语)
├── Project_Progress.md/.html         ← 项目进展时间线
├── Action_Items.html                 ← 行动项管理 (可编辑,CN/EN/双语)
├── Requirements/ Design/ Quality/    ← PM 分类文件夹
├── Meetings/ Reports/ Commercial/
├── Correspondence/ Standards/
├── Obsoleted/ _Inbox/
└── .claude/project-management/       ← 数据源 (8个JSON文件)
```

## 四条硬约束

1. **从不删除文件** — 废弃仅移到 `Obsoleted/`
2. **文件夹最多 3 层** — 根目录算第 1 层
3. **每次调用自动扫描** — 无需手动触发
4. **当前目录 = 项目根目录**

## 文档

- [TRIGGERS.md](TRIGGERS.md) — 完整触发词和指令参考
- [references/](references/) — Skill 内部参考文档

## 依赖的技能

| 技能 | 用途 |
|------|------|
| `se-brand-system` | 所有 HTML 的色系和图标 (Siemens Energy 品牌) |
| `pptx-generator` | 汇报 PPTX 生成 |
| `minimax-docx` | 会议纪要/CR文档导出 (可选) |

## License

MIT
