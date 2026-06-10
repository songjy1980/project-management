# Taxonomy — 分类体系设计

> PM 导向的可配置文件分类。按文档**内容和用途**归类，而非文件格式。

## 默认文件夹结构

适用于软硬件结合项目。最大 3 层（根目录 = 第 1 层）。

```
Root/                                    ← 第 1 层
├── Requirements/                        ← 第 2 层 (需求)
│   ├── Customer/                        ← 第 3 层 (客户需求)
│   └── System/                          ← 第 3 层 (系统需求)
├── Design/                              ← 第 2 层 (设计)
│   ├── Hardware/                        ← 第 3 层 (硬件设计)
│   └── Software/                        ← 第 3 层 (软件设计)
├── Quality/                             ← 第 2 层 (质量)
│   ├── Test_Plans/                      ← 第 3 层 (测试计划)
│   └── Test_Reports/                    ← 第 3 层 (测试报告)
├── Meetings/                            ← 第 2 层 (会议)
│   ├── Agendas/                         ← 第 3 层 (议程)
│   └── Minutes/                         ← 第 3 层 (纪要)
├── Reports/                             ← 第 2 层 (汇报)
│   ├── Weekly/                          ← 第 3 层 (周报)
│   ├── Monthly/                         ← 第 3 层 (月报)
│   └── _Templates/                      ← 第 3 层 (样板)
├── Commercial/                          ← 第 2 层 (商务)
│   ├── Contracts/                       ← 第 3 层 (合同)
│   └── Procurement/                     ← 第 3 层 (采购)
├── Correspondence/                      ← 第 2 层 (函件/邮件)
├── Standards/                           ← 第 2 层 (标准规范)
├── Obsoleted/                           ← 第 2 层 (废弃, 平铺)
└── _Inbox/                              ← 第 2 层 (待分类)
```

- 无子文件夹的分类（如 Standards, Correspondence）为第 2 层
- 第 3 层已是最深，不可再细分子目录
- 根目录文件夹数控制在 **10 个左右**（含 Obsoleted 和 _Inbox）

## 分类关键词表

完整的分类规则定义在 `config.json` 的 `taxonomy.folders` 中。初始化时使用以下默认值：

| 文件夹 | Keywords | Extensions | 子文件夹 |
|--------|----------|------------|---------|
| Requirements | SRS, requirement, 需求, spec, 规格, SyRS, VOC | .pdf, .docx, .xlsx | Customer, System |
| Design | design, 设计, architecture, 架构, schematic, 原理图, PCB, layout, BOM, 物料 | .pdf, .dwg, .step, .sch, .pcb, .brd, .bom | Hardware, Software |
| Quality | test, 测试, validation, 验证, EMC, 实验, DVP, 品质 | .pdf, .xlsx, .docx | Test_Plans, Test_Reports |
| Meetings | meeting, 会议, agenda, 议程, minutes, 纪要, review, 评审 | .pdf, .docx, .msg | Agendas, Minutes |
| Reports | report, 报告, 汇报, weekly, 周报, monthly, 月报, summary, 总结 | .pdf, .pptx, .docx | — |
| Commercial | contract, 合同, 商务, procurement, 采购, quotation, 报价, PO, 订单 | .pdf, .docx, .xlsx | Contracts, Procurement |
| Correspondence | email, 邮件, 函件, letter, 通知, notice | .msg, .eml, .pdf | — |
| Standards | standard, 标准, IEC, ISO, GB, UL, 规范, regulation | .pdf, .docx | — |

## 智能分类打分算法

```
文件进入根目录 →
  │
  ├─ 1. 提取文件特征
  │     • 文件名关键词匹配
  │     • 扩展名辅助判断
  │     • 文本文件(.txt/.md/.csv/.log)额外读内容提取关键词
  │     • 二进制文件(.sch/.pcb/.dwg/.step/.msg/.xlsx/.docx/.pdf)仅靠文件名
  │
  ├─ 2. 打分规则
  │     • 关键词命中 (文件名中): 每个匹配 +2分
  │     • 关键词命中 (内容中, 仅文本文件): 每个匹配 +1分
  │     • 扩展名匹配: +1分 (在文件夹的 extensions 列表中)
  │     • 子文件夹关键词命中: 额外 +1分 (加权父文件夹得分)
  │     • 每个文件夹独立计分, 最高分为归属
  │
  ├─ 3. 置信度决策
  │     • HIGH:  得分 ≥3 且最佳与次佳差距 ≥2分 → 直接归类
  │     • MEDIUM: 得分 ≥1 且差距 <2分 → 归类但标注"请确认"
  │     • LOW:   得分 = 0 → 放入 _Inbox/
  │
  └─ 4. 反馈学习
        • 用户手动将 _Inbox 文件移到某文件夹
        • Skill 从文件名中提取新词 → 加入目标文件夹 keywords
        • 下次同类文件自动识别
```

## 文件夹动态调整机制

### 触发条件

| 条件 | 阈值 | 行为 |
|------|------|------|
| 文件夹过大 | 文件数 > 50 | 建议拆分子文件夹 |
| 文件夹为空 | > 30 天空 | 建议合并或移除 |
| 项目阶段变化 | 用户提及新阶段 | 建议增加对应文件夹 |
| 用户主动 | "重新组织文件夹" | 全扫描, 提出优化方案 |

### 调整流程

1. Skill 检测到触发条件 → 向用户提案（含理由和具体方案）
2. 用户确认 → 创建文件夹 → 移动文件 → 更新 config.json + file-inventory.json + file-history.json
3. 用户拒绝 → 记录偏好，不再以同样理由建议
4. **约束不变：** 调整后不超 3 层，不删除文件

## 扫描排除规则

每次扫描自动跳过：
- `.claude/` 整个目录
- `Obsoleted/` 整个目录
- 4 个驻留文档：`Document_Change_Log.md/.html`、`Project_Core_Info.md/.html`、`Project_Progress.md/.html`、`Action_Items.html`
- `Reports/` 下的 skill 自生成报告文件（周报/月报 HTML+PPTX）
- 隐藏文件和目录（`.` 开头）
- 常见忽略目录：`node_modules/`, `__pycache__/`, `.git/`

## Obsoleted 规则

1. 废弃文件全部平铺在 `Obsoleted/` 根目录下，**不建子文件夹**
2. 文件名保留原始路径：`Design_Hardware_schematic_revA.sch`（用下划线替代 `/`）
3. 同名防碰撞：追加数字后缀 `_2`, `_3`...
4. 绝对不删除任何文件
5. Obsoleted 内的文件不参与扫描和分类
