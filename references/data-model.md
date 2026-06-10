# Data Model — JSON Schema 完整定义

> 所有数据文件存储在 `.claude/project-management/` 下。工程上用英文 key，显示用中文 label。

## 文件索引

| 文件 | 用途 | 创建时机 |
|------|------|---------|
| `config.json` | 项目配置 + taxonomy 定义 | 初始化时创建 |
| `file-inventory.json` | 所有文件快照 | 初始化时创建空快照，每次扫描更新 |
| `file-history.json` | 文件变更日志 (机器可读) | 初始化时创建空数组 |
| `progress.json` | 项目进度 | 初始化时创建空结构，每次扫描更新 |
| `meetings.json` | 会议记录 | 初始化时创建空数组 |
| `action-items.json` | 行动项数据源 | 初始化时创建空数组 |
| `changes.json` | 变更请求 (CR) | 初始化时创建空数组 |
| `translations.json` | Core_Info 英文翻译缓存 | 初始化时创建空对象 |

---

## config.json

```json
{
  "projectName": "DR40X Motor Driver Development",
  "projectId": "DR40X-2025",
  "projectType": "hardware-software",
  "createdAt": "2025-06-10T09:00:00+08:00",
  "updatedAt": "2026-06-10T14:30:00+08:00",
  "team": [
    { "name": "Zhang Wei", "role": "PM", "email": "zw@company.com" }
  ],
  "reportTemplates": {
    "weekly": "Reports/_Templates/Weekly_Template.html"
  },
  "taxonomy": {
    "version": 1,
    "folders": [
      {
        "name": "Requirements",
        "keywords": ["SRS", "requirement", "需求", "spec", "规格", "SyRS", "VOC"],
        "extensions": [".pdf", ".docx", ".xlsx"],
        "subfolders": [
          { "name": "Customer", "keywords": ["customer", "客户", "VOC", "user story"] },
          { "name": "System", "keywords": ["system", "系统", "SRS", "SyRS"] }
        ]
      },
      {
        "name": "Design",
        "keywords": ["design", "设计", "architecture", "架构", "schematic", "原理图", "PCB", "layout", "BOM", "物料"],
        "extensions": [".pdf", ".dwg", ".step", ".sch", ".pcb", ".brd", ".bom"],
        "subfolders": [
          { "name": "Hardware", "keywords": ["hw", "硬件", "schematic", "PCB", "原理图"] },
          { "name": "Software", "keywords": ["sw", "软件", "firmware", "固件", "FOC"] }
        ]
      },
      {
        "name": "Quality",
        "keywords": ["test", "测试", "validation", "验证", "EMC", "实验", "DVP", "品质"],
        "extensions": [".pdf", ".xlsx", ".docx"],
        "subfolders": [
          { "name": "Test_Plans", "keywords": ["plan", "计划", "DVP", "strategy"] },
          { "name": "Test_Reports", "keywords": ["report", "报告", "result", "结果", "EMC"] }
        ]
      },
      {
        "name": "Meetings",
        "keywords": ["meeting", "会议", "agenda", "议程", "minutes", "纪要", "review", "评审"],
        "extensions": [".pdf", ".docx", ".msg"]
      },
      {
        "name": "Reports",
        "keywords": ["report", "报告", "汇报", "weekly", "周报", "monthly", "月报", "summary", "总结"],
        "extensions": [".pdf", ".pptx", ".docx"]
      },
      {
        "name": "Commercial",
        "keywords": ["contract", "合同", "商务", "procurement", "采购", "quotation", "报价", "PO", "订单"],
        "extensions": [".pdf", ".docx", ".xlsx"],
        "subfolders": [
          { "name": "Contracts", "keywords": ["contract", "合同", "agreement", "协议"] },
          { "name": "Procurement", "keywords": ["procurement", "采购", "PO", "订单", "quotation", "报价"] }
        ]
      },
      {
        "name": "Correspondence",
        "keywords": ["email", "邮件", "函件", "letter", "通知", "notice"],
        "extensions": [".msg", ".eml", ".pdf"]
      },
      {
        "name": "Standards",
        "keywords": ["standard", "标准", "IEC", "ISO", "GB", "UL", "规范", "regulation"],
        "extensions": [".pdf", ".docx"]
      }
    ],
    "inboxRules": {
      "askUser": true,
      "autoFileAfterDays": 7
    }
  }
}
```

**字段说明：**
- `projectType`: `"software"` | `"hardware"` | `"hardware-software"`
- `autoFileAfterDays`: _Inbox 中超过 N 天未分类的文件，skill 自动提醒用户（不自动分类）
- 无子文件夹的 category 省略 `subfolders` 字段

---

## file-inventory.json

```json
{
  "scanTime": "2026-06-10T15:30:00+08:00",
  "files": [
    {
      "path": "Requirements/System/SRS_v2.3.pdf",
      "sizeBytes": 2450000,
      "sha256": "a1b2c3d4e5f6...",
      "mtime": "2026-06-09T10:00:00+08:00",
      "status": "active",
      "category": "Requirements",
      "subCategory": "System",
      "confidence": "HIGH",
      "firstSeen": "2025-10-01T09:00:00+08:00",
      "lastChanged": "2026-06-09T10:00:00+08:00"
    },
    {
      "path": "Obsoleted/Design_Hardware_schematic_revA.sch",
      "sizeBytes": 890000,
      "sha256": "d4e5f6a7b8...",
      "mtime": "2025-03-01T09:00:00+08:00",
      "status": "obsoleted",
      "category": "Obsoleted",
      "confidence": null,
      "firstSeen": "2025-03-01T09:00:00+08:00",
      "lastChanged": "2026-04-15T14:00:00+08:00",
      "obsoletedDate": "2026-04-15T14:00:00+08:00",
      "obsoletedReason": "Replaced by Rev B"
    }
  ]
}
```

**字段说明：**
- `status`: `"active"` | `"obsoleted"` | `"inbox"`
- `confidence`: `"HIGH"` | `"MEDIUM"` | `"LOW"` | `null` (for obsoleted files)
- SHA256 仅在 mtime 或 size 变化时重新计算

---

## file-history.json

```json
{
  "history": [
    {
      "id": "H-001",
      "timestamp": "2026-06-10T15:30:05+08:00",
      "action": "classified",
      "filePath": "Requirements/System/SRS_v2.3.pdf",
      "previousPath": "SRS_v2.3.pdf",
      "sha256": "a1b2c3d4e5f6...",
      "sizeBytes": 2450000,
      "confidence": "HIGH",
      "reason": "关键词匹配: SRS→Requirements, System→System",
      "userConfirmed": false
    },
    {
      "id": "H-002",
      "timestamp": "2026-06-10T15:35:10+08:00",
      "action": "obsoleted",
      "filePath": "Obsoleted/Design_Hardware_schematic_revA.sch",
      "previousPath": "Design/Hardware/schematic_revA.sch",
      "sha256": "e5f6a7b8...",
      "sizeBytes": 890000,
      "confidence": null,
      "reason": "被 Rev B 替代",
      "userConfirmed": true
    }
  ]
}
```

**action 类型：** `detected` | `classified` | `modified` | `obsoleted` | `moved` | `renamed` | `annotated`

---

## progress.json

```json
{
  "updatedAt": "2026-06-10T15:30:00+08:00",
  "currentPhase": "EVT",
  "phases": [
    {
      "name": "Concept",
      "startDate": "2025-06-10",
      "endDate": "2025-09-30",
      "status": "completed",
      "completionPct": 100
    }
  ],
  "milestones": [
    {
      "id": "MS-001",
      "name": "Concept Phase Complete",
      "plannedDate": "2025-09-30",
      "actualDate": "2025-10-05",
      "status": "completed",
      "completionPct": 100,
      "derivedFromFiles": ["Requirements/System/SRS_v2.0.pdf"]
    }
  ],
  "derivedRisks": [
    {
      "id": "R-001",
      "description": "MCU供应风险",
      "level": "high",
      "trend": "up",
      "triggeredBy": "milestone MS-002 overdue + 采购文件未更新 > 30天"
    }
  ],
  "statistics": {
    "totalFiles": 45,
    "activeFiles": 40,
    "obsoletedFiles": 5,
    "filesByCategory": { "Design": 18, "Quality": 10, "Requirements": 4 },
    "lastWeekChanges": 12,
    "unclassifiedInbox": 3
  }
}
```

**说明：** 由 skill 在每次扫描后自动计算更新。`derivedRisks` 从文件活动和里程碑状态自动推断。`trend`: `"up"` | `"down"` | `"stable"` | `"new"`.

---

## meetings.json

```json
{
  "meetings": [
    {
      "id": "MTG-001",
      "type": "weekly_review",
      "title": "Weekly Project Review - Week 23",
      "date": "2026-06-09",
      "startTime": "14:00",
      "endTime": "15:30",
      "location": "Teams / Building A Room 301",
      "attendees": [
        { "name": "Zhang Wei", "role": "PM", "attended": true }
      ],
      "agenda": [
        { "item": "Review action items", "duration": 10, "owner": "Zhang Wei" }
      ],
      "minutes": "会议讨论了 EVT 原型进展...",
      "decisions": [
        {
          "id": "DEC-001",
          "description": "Use second-source MCU for next batch",
          "decidedBy": "Zhang Wei",
          "date": "2026-06-09"
        }
      ],
      "actionItems": [
        {
          "id": "AI-001",
          "description": "Investigate gate driver shorts",
          "assignee": "Li Ming",
          "dueDate": "2026-06-12",
          "priority": "high"
        }
      ],
      "nextMeeting": "2026-06-16T14:00:00+08:00"
    }
  ]
}
```

**type:** `"weekly_review"` | `"design_review"` | `"customer"` | `"ad_hoc"` | `"kickoff"`

---

## action-items.json

```json
{
  "items": [
    {
      "id": "AI-001",
      "priority": "high",
      "description_cn": "排查gate driver短路根因",
      "description_en": "Investigate gate driver short circuit root cause",
      "assignee": "Li Ming",
      "dueDate": "2026-06-12",
      "status": "open",
      "source": "meeting",
      "sourceRef": "MTG-005 (6/9周会)",
      "createdAt": "2026-06-09T15:00:00+08:00",
      "updatedAt": "2026-06-09T15:00:00+08:00",
      "completedAt": null
    },
    {
      "id": "AI-014",
      "priority": "low",
      "description_cn": "更新风险登记册 (MCU供应风险)",
      "description_en": "Update risk register (MCU supply risk)",
      "assignee": "Zhang Wei",
      "dueDate": "2026-06-11",
      "status": "suggested",
      "source": "ai",
      "sourceRef": "自动扫描 — R-001风险升级",
      "createdAt": "2026-06-10T15:30:00+08:00",
      "updatedAt": "2026-06-10T15:30:00+08:00",
      "completedAt": null
    }
  ]
}
```

**status 流转：** `suggested` → `open` (确认) / `rejected` (拒绝) ; `open` → `done` / `cancelled` / `deleted`
**priority:** `"high"` | `"medium"` | `"low"`
**source:** `"meeting"` | `"ai"` | `"manual"`

---

## changes.json

```json
{
  "changes": [
    {
      "id": "CR-001",
      "title": "Replace gate driver IC DRV8353→DRV8353R",
      "requestedBy": "Li Ming",
      "requestDate": "2026-05-15",
      "status": "approved",
      "priority": "high",
      "category": "hardware",
      "description": "SPI variant provides register-level fault readout for ISO 13849.",
      "impactAnalysis": {
        "schedule": "+2 weeks for schematic change",
        "cost": "+$0.45/unit BOM",
        "scope": "Schematic rev B, PCB layout, FW driver rewrite",
        "risk": "Low — pin-compatible",
        "affectedDeliverables": ["DEL-001", "DEL-003"],
        "affectedMilestones": ["MS-002"]
      },
      "approvals": [
        { "role": "HW Lead", "name": "Li Ming", "approved": true, "date": "2026-05-15" },
        { "role": "PM", "name": "Zhang Wei", "approved": true, "date": "2026-05-17" }
      ],
      "resolution": "Approved. FW driver in parallel with schematic.",
      "resolvedDate": "2026-05-18"
    }
  ]
}
```

**status:** `"open"` | `"under_review"` | `"approved"` | `"rejected"` | `"deferred"` | `"implemented"` | `"closed"`
**priority:** `"critical"` | `"high"` | `"medium"` | `"low"`
**category:** `"hardware"` | `"firmware"` | `"software"` | `"mechanical"` | `"process"` | `"scope"` | `"budget"`

---

## translations.json

```json
{
  "updatedAt": "2026-06-15T14:00:00+08:00",
  "sections": {
    "change_summary": {
      "cn": "## Change Summary\n\n| Date | Section | Change | Reason |\n...",
      "en": "## Change Summary\n\n| Date | Section | Change | Reason |\n..."
    },
    "§1_identity": {
      "cn": "## §1 项目标识\n\n| 字段 | 值 |\n...",
      "en": "## §1 Project Identity\n\n| Field | Value |\n..."
    },
    "§2_objectives": {
      "cn": "## §2 项目目标\n\n| # | 目标 | KPI | 指标 | 状态 |\n...",
      "en": "## §2 Project Objectives\n\n| # | Objective | KPI | Target | Status |\n..."
    }
  }
}
```

**说明：** 以 MD 段落为 key（`§N_xxx` 格式）。MD 更新时仅重译变更的 key。每个 key 存 `cn`（中文原文）和 `en`（英文译文）。
