# Meetings — 会议组织 & 纪要

## 创建会议议程

用户说："创建会议"/"安排会议"/"schedule meeting"/"组织会议"

```
1. 收集基本信息:
   • 会议标题
   • 类型: weekly_review / design_review / customer / ad_hoc / kickoff
   • 日期、时间、时长
   • 地点（会议室/线上链接）
   • 参会人（从 config.json team 列表中选择）

2. 自动草拟议程:
   • 检查上次会议的开放行动项 → 加入议程
   • 检查 overdue 里程碑 → 加入议程
   • 检查活跃变更请求 → 加入议程
   • 用户可增删改

3. 生成会议记录 → 存入 meetings.json
4. 可选: 生成议程文档 (DOCX)
```

## 记录会议纪要

用户说："会议纪要"/"记录会议"/"take minutes"/"minutes"

```
1. 读取 meetings.json 找到对应会议
2. 对每个议程项记录讨论内容和决策
3. 记录决策 (decisions[]):
   • 自动生成 DEC-xxx ID
   • 描述决策内容
   • 记录决策人

4. 记录行动项 (actionItems[]):
   • 提取负责人、截止日期、优先级
   • 同时生成对应的 Action_Items 记录 (status: suggested)
   → Skill 在 Action_Items.html 中标记为 AI 建议

5. 设定下次会议时间

6. 可选: 导出会议纪要 DOCX (使用 minimax-docx)
```

## 查看历史会议

用户说："会议记录"/"查看会议"/"meeting history"

- 列出 meetings.json 中所有会议（按日期降序）
- 显示会议 ID、标题、日期、关键决策数、行动项数

## 会议类型

| type | 说明 |
|------|------|
| `weekly_review` | 每周项目例会 |
| `design_review` | 设计评审会 |
| `customer` | 客户会议 |
| `ad_hoc` | 临时会议 |
| `kickoff` | 项目启动会 |

## 数据存储

参见 [data-model.md](data-model.md) 中的 `meetings.json` Schema。
