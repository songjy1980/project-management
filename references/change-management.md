# Change Management — 变更管理

## 创建变更请求 (CR)

用户说："变更申请"/"change request"/"CR"/"提出变更"/"new CR"

```
1. 收集 CR 基本信息:
   • 标题
   • 请求人
   • 优先级: critical / high / medium / low
   • 类别: hardware / firmware / software / mechanical / process / scope / budget
   • 变更描述

2. 影响分析:
   • 对进度的影响 (+N weeks)
   • 对成本的影响
   • 对范围的影响 (受影响的交付物/里程碑)
   • 风险评估

3. 审批路由 (按类别):
   • 硬件变更 → HW Lead → PM
   • 固件/软件变更 → SW Lead → PM
   • 范围/预算变更 → PM → Sponsor
   • 紧急变更 (priority=critical) → 直接 PM + Sponsor

4. 存入 changes.json

5. 可选: 生成 CR 文档 (DOCX)
```

## 查看变更状态

用户说："变更状态"/"CR 列表"/"所有变更"

- 列出 changes.json 中所有 CR（按日期降序）
- 显示 ID、标题、状态、优先级

## 审批变更

用户说："审批 CR-xxx"/"approve CR-xxx"/"拒绝 CR-xxx"

```
1. 查找 changes.json 中对应 CR
2. 更新 approvals[] 中当前用户的审批状态
3. 所有必需审批人通过 → status: approved
4. 任一拒绝 → status: rejected
5. 更新 resolvedDate
```

## 变更影响追踪

当 CR 被批准后：
- 检查 impactAnalysis.affectedMilestones → 提示更新 progress.json
- 检查 impactAnalysis.affectedDeliverables → 提示更新 Project_Core_Info.md §6
- 关联的文件路径变化会被 Document_Change_Log 自动追踪

## 数据存储

参见 [data-model.md](data-model.md) 中的 `changes.json` Schema。

### 状态流转

```
open → under_review → approved / rejected / deferred
approved → implemented → closed
```

### 优先级

| priority | 审批速度要求 |
|----------|------------|
| `critical` | 紧急 — 直接 PM + Sponsor 审批 |
| `high` | 标准路由，加急处理 |
| `medium` | 标准路由 |
| `low` | 标准路由，宽松时间 |
