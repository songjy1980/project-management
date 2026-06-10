# Auto-Scan — 核心引擎

> 每次 skill 调用的自动执行流程：扫描 → 分类 → 更新驻留文档 → 进度。

---

## 第一步：自动扫描

### 流程

```
1. 读取 file-inventory.json (上次快照)
2. Glob 递归扫描根目录所有文件
3. 排除: .claude/, Obsoleted/, 4个驻留文档, Reports/自生成文件, 隐藏文件, node_modules/
4. 对每个文件: 获取 mtime + size
5. 与快照做 Diff:
   • NEW:     在磁盘但不在快照 → 待分类
   • MODIFIED: 在两边但 mtime/size 变化 → 记录变更, 重新计算 SHA256
   • MISSING:  在快照但不在磁盘 → 标记 ⚠ 警告
   • SAME:     mtime+size 不变 → 跳过 SHA256
6. 输出变更摘要给用户
```

### SHA256 性能优化

- file-inventory.json 中记录每个文件的 mtime + size + SHA256
- 扫描时先比较 mtime + size
- 两者均不变 → 直接标记 SAME，不重算 SHA256
- 仅 mtime 或 size 变化 → 重新计算 SHA256 → 标记 MODIFIED

### Diff 结果处理

| 状态 | 行为 |
|------|------|
| NEW | 进入第二步（智能分类） |
| MODIFIED | 更新 file-inventory.json, 追加 Document_Change_Log, 触发 Project_Progress |
| MISSING | 输出 ⚠ 警告 "文件可能被移动或删除: {path}" |
| SAME | 跳过 |

---

## 第二步：智能分类

### 分类流程

对新文件和根目录散落文件（不在任何分类文件夹中的文件）：

```
1. 提取文件特征:
   • 文件名拆分为词 (按 _ - . 空格 分割)
   • 记录扩展名
   • 文本文件(.txt/.md/.csv/.log): 读取前 50 行提取关键词
   • 二进制文件: 仅用文件名

2. 对照 config.json taxonomy.folders 打分:
   • 遍历所有文件夹
   • 对每个文件夹独立计分
   • 关键词命中(文件名) = +2分/个
   • 关键词命中(内容) = +1分/个 (仅文本文件)
   • 扩展名匹配 = +1分
   • 子文件夹关键词命中 = 额外 +1分 (加权父文件夹)

3. 最高分文件夹 = 文件归属

4. 置信度决策:
   • HIGH (≥3分且与次佳差距≥2): 直接分类 → 移动文件 → 通知用户
   • MEDIUM (≥1分且差距<2): 分类但标注"请确认" → 移动文件
   • LOW (0分): 不移动 → 放入 _Inbox/ → 提示用户手动分类
```

### 移动文件后

- 更新 file-inventory.json (添加记录, 含 path, sha256, category, confidence)
- 追加 file-history.json (action: classified)
- 追加 Document_Change_Log.md (action: ➕ Added)
- 执行 pandoc 更新 Document_Change_Log.html

### 检测到新文件但 0 分时

- 文件移入 _Inbox/
- 追加 Document_Change_Log.md (action: 🔍 Detected)
- 提示用户: "N 个文件暂存 _Inbox/, 请手动分类"

### 用户反馈学习

用户手动将 _Inbox 文件移到某个 PM 文件夹 → Skill 检测到 → 将文件名中的新词加入该文件夹 keywords → 更新 config.json taxonomy

---

## 第三步：更新驻留文档

### 3a. Document_Change_Log.md

每次文件操作（检测/分类/修改/废弃/移动）后追加一行。

**MD 写入流程：**
```
1. 读取 MD → 找到最后一个 | N | 的序号 N
2. 在末尾前插入: | N+1 | YYYY-MM-DD HH:MM | Action | File Path | Summary |
3. 更新顶部 Last updated + Total entries
4. 写入 MD
5. 执行: pandoc Document_Change_Log.md -o Document_Change_Log.html --standalone --metadata title="Document Change Log" --include-in-header=.claude/se-pandoc-header.html
```

**Summary 用中文撰写。** 国际术语可在中文后加括号补充英文。

**Action 类型与触发：**

| 触发事件 | Action | Icon | Summary 示例 |
|---------|--------|------|-------------|
| 新文件 0 分 → _Inbox | Detected | 🔍 | "新文件发现, 暂存 _Inbox 待分类" |
| 新文件 HIGH/MEDIUM → 分类 | Added | ➕ | "系统需求规格说明书 v2.3 — 从客户处导入" |
| 已有文件 mtime/size 变 | Modified | ✏️ | "更新: gate driver IC 替换为 DRV8353R" |
| 用户标记废弃 | Obsoleted | 🗑️ | "被 Rev B 替代 — gate driver 升级" |
| 文件在同一项目内移动 | Moved | 🔄 | "重新归类: BOM 属于采购而非设计" |
| 仅文件名变化 | Renamed | 🔖 | "重命名: 旧名 → 新名" |
| 用户添加备注 | Annotated | 📝 | "用户备注: 此文件需要更新" |

### 3b. Project_Core_Info.md

**更新触发条件：**
- 用户明确说"更新项目目标/交付物/风险/团队"
- 新增交付物文件被分类 → 提示是否加入 §6 Deliverables
- 会议产生新风险 → 提示是否加入 §9 Risk Register
- 变更请求获批 → 提示更新 Change Summary

**更新方式：**
```
1. 定位要修改的 § 板块
2. 旧内容加 ~~删除线 + 废弃日期 + 原因~~, 紧跟新内容
3. 在顶部 Change Summary 表新增一行
4. 写入 MD
5. 重新生成 Project_Core_Info.html (直接生成, 不用 pandoc)
```

**MD→HTML 转换：** Project_Core_Info.md 使用有限 Markdown 语法（`##`/`|`/`~~`/`**`/`---`），用直接字符串替换完成转换。不需要 Markdown 解析库。

**HTML 生成流程（不使用 pandoc）：**
```
1. 读取 Project_Core_Info.md 中文内容
2. 识别变更段落 → 在当前对话中请求模型翻译 → 增量存入 translations.json
3. 将 MD 内容字符串转换为 HTML (##→h2, |→table, ~~→del, **→b, ---→hr)
4. 从 translations.json 注入对应英文翻译
5. 每个 § 板块用 <div class="cn"> / <div class="en"> 成对包裹
6. 嵌入 SE brand CSS + JS 语言切换逻辑 ([中文] [English] [中英对照])
7. 输出单文件 Project_Core_Info.html
```

**SE Brand 样式引用：**
- 读取 `C:\Users\z002m6ab\.claude\skills\se-brand-system\SE_Color_Guidelines.md`
- CSS 色值：标题栏 `#1B1534` (SE Dark Purple), 正文 `#564646` (SE Brown 5), 强调 `#009999` (SE Petrol)
- 图标：`file:///C:/Users/z002m6ab/.claude/skills/se-brand-system/icons/image{N}.svg`

### 3c. Action_Items 自动建议

**AI 建议触发条件：**

| 触发场景 | 检测方式 | 建议示例 |
|---------|---------|---------|
| 会议纪要产生新行动项 | meetings.json 新增 actionItems | 提取为 AI 建议 |
| 里程碑 overdue | progress.json milestones[].status != completed 且 plannedDate < 今天 | "调查 MS-xxx 延期原因" |
| 风险等级上升 | derivedRisks[].trend == "up" | "更新风险登记册 (R-xxx)" |
| 关键文件 > 30 天未更新 | file-inventory 中 category 文件 lastChanged > 30 天 | "确认 xxx 文件评审状态" |
| 会议决策有后续动作 | meetings.json decisions 需要跟进 | "确认 MCU 第二货源评估结果" |

**创建方式：**
- status = `suggested`
- source = `ai`
- 在 Action_Items.html 中以黄底 + 🤖 图标标记
- 不要自动确认 — 等待用户手动确认

### 3d. Project_Progress.md 自动生成

**触发：** 扫描发现文件变化 (NEW 或 MODIFIED 文件) 后自动生成一条记录。

**生成前先检查去重：**
- 距上一条自动记录 < 8 小时
- 且本次变更 ≤ 2 个文件
- 且无重大变化（无新文件夹、无里程碑关联文件变更、新增 ≤ 5 个文件）
- → 跳过，不生成

**重大变化强制生成：** 里程碑关联文件变更、风险等级变化（检查 progress.json derivedRisks）、新增 > 5 个文件

**生成逻辑：**
```
收集上下文:
  • 变更文件列表、所在文件夹、规模
  • 影响的 PM 领域（硬件/软件/测试/商务等）

灵活分析（AI 叙事，非模板填充）:
  • 检查变更文件所属的文件夹 → 判断影响的 PM 领域
  • 检查文件名中是否有关键词匹配里程碑/风险/CR 编号
  • 对每个受影响的领域写一段分析
  • 叙述风格: "硬件团队正在执行 CR-001, 原理图→PCB→BOM 联动更新"
  • 不要写: "硬件文件: 3个变更"
```

**可选板块（AI 自行判断写哪些）：**

| 板块 | 何时写 |
|------|-------|
| 变更概览 | 必写 — 几行交代变更规模 |
| 进展分析 | 变更涉及交付物/关键文档 → 按领域分析 |
| 风险影响 | 变更涉及风险 → 标趋势 ↑↓→🆕 |
| 里程碑关联 | 变更与里程碑相关 |
| 建议关注 | AI 判断 PM 需注意的异常 |

**写入格式：**
- 自动条目标题: `## YYYY-MM-DD HH:MM — 文件活动`
- 手动条目标题: `## YYYY-MM-DD HH:MM — 手动记录`
- 最新在最上方（在前面插入）
- 仅中文

---

## 第四步：文件夹健康检查

触发条件（非每次调用都执行，约每周一次或用户触发）：
- 距上次检查 > 7 天 → 自动检查
- 用户说"检查文件夹" / "整理文件夹" → 立即检查

检查项目：
- 某文件夹文件数 > 50 → 建议拆分
- 某文件夹 > 30 天空 → 建议合并/移除
- 符合条件 → 向用户提案 → 用户同意 → 执行

---

## 第五步：Obsoleted 处理

用户说"废弃 {文件名}" 或 "这个文件过期了" 或 "作废 {文件}"。

```
1. 确认废弃文件和原因
2. 移动文件到 Obsoleted/ (平铺，不建子文件夹)
3. 文件名: 原始路径用下划线替代 /
   例: Design/Hardware/test.sch → Obsoleted/Design_Hardware_test.sch
4. 同名碰撞: 追加 _2, _3
5. 更新 file-inventory.json (status: obsoleted)
6. 追加 file-history.json (action: obsoleted)
7. 追加 Document_Change_Log.md (action: 🗑️ Obsoleted)
8. 执行 pandoc 更新 Document_Change_Log.html
```

**绝不执行 rm/del。文件物理保留。**

---

## 第六步：进度更新

每次扫描后自动更新 progress.json：
- 重新统计 totalFiles, activeFiles, obsoletedFiles
- 重新统计 filesByCategory
- 计算 lastWeekChanges（file-history.json 中最近 7 天的变更数）
- 计算 unclassifiedInbox（_Inbox 文件数）
- 重新评估 derivedRisks（基于 overdue milestones + 文件活动模式）
- 更新 updatedAt

---

## 第七步：按需路由

用户主动触发的操作（非自动）：

| 用户说 | 转到 | 操作 |
|--------|------|------|
| "项目进展" / "写进展" | Project_Progress | 生成手动记录 |
| "周报" / "月报" | [reporting.md](reporting.md) | 生成报告 |
| "会议纪要" / "记录会议" | [meetings.md](meetings.md) | 管理会议 |
| "变更申请" / "CR" | [change-management.md](change-management.md) | 管理变更 |
| "项目状态" / "概况" | 汇总展示 | 读取所有 JSON 展示摘要 |
| "处理待分类" / "inbox" | _Inbox | 列出 _Inbox 文件, 逐一确认归属 |
| "目录结构" / "重新组织" | taxonomy | 查看/调整文件夹结构 |
| "打开变更日志" / "open log" | Document_Change_Log | 提示打开 HTML |
| "打开行动项" | Action_Items | 重新生成 HTML, 提示打开 |
| "保存行动项" | Action_Items | 读取 HTML 提取 JSON → 写入 JSON → 重新生成 HTML |

---

## Action_Items HTML 保存机制

```
用户在浏览器编辑 → 点击 [标记待保存]
  → JS 将数据序列化为 JSON → 存入 <script id="action-items-data" type="application/json">
  → 页面提示: "⚠️ 未保存修改 — 回 Claude Code 说 '保存行动项'"
  
用户回到 Claude Code: "保存行动项"
  → Skill 读取 Action_Items.html
  → 正则提取: <script id="action-items-data" type="application/json">(.*?)</script>
  → 解析 JSON → 验证 → NEW-x → 替换为 AI-xxx
  → 补齐缺失语言 (仅中文→加英文, 仅英文→加中文)
  → 写入 action-items.json
  → 重新生成 Action_Items.html (清除未保存标记)
```

---

## 首次初始化流程

当 `.claude/project-management/config.json` 不存在时：

```
1. 检测空目录 → 提示初始化
2. 询问: 项目名称? 项目类型? [1]软件 [2]硬件 [3]软硬结合
3. 根据类型建议文件夹结构 → 用户可修改
4. 创建 .claude/project-management/ 目录
5. 创建 8 个 JSON 数据文件 (骨架)
6. 创建初始空 Document_Change_Log.md + Project_Progress.md
7. 生成初始 Project_Core_Info.md (含 10 个板块模板)
8. 生成初始 Action_Items.html (空列表)
9. 检查 pandoc:
   • 可用 → 生成所有 .html
   • 不可用 → 提示安装, 暂不生成 .html
10. 扫描根目录现有文件 → 智能分类
11. 写入 Memory: pm_active_project
```

## pandoc 缺失处理

- Document_Change_Log 和 Project_Progress 的 HTML 依赖 pandoc
- Core_Info 和 Action_Items 不依赖 pandoc（Skill 直接生成）
- 首次初始化时检查 pandoc → 不可用则提示安装，.md 正常创建
- 用户安装后说"重新生成 HTML" → 统一生成所有缺失的 .html
