# Reporting — 项目汇报 (HTML + PPTX)

## 生成报告

用户说："周报"/"月报"/"项目汇报"/"weekly"/"monthly"/"executive summary"

### 输出格式

每次同时产出两份内容一致的文件：
- `Reports/Weekly/YYYY_Www_Report.html` (质量基准)
- `Reports/Weekly/YYYY_Www_Report.pptx` (交付/投屏)

### 报告内容板块（初始版）

| 板块 | 数据来源 |
|------|---------|
| 项目概览 | config.json (项目名、报告周期、项目阶段) |
| 里程碑状态 | progress.json + file-inventory.json |
| 本周文件活动 | file-history.json |
| 关键变更 | changes.json |
| 风险与问题 | progress.json derivedRisks |
| 会议与决策 | meetings.json |
| 下周计划 | 用户手动补充 或 基于到期任务推测 |

首次创建时询问："这些板块中, 哪些你不需要？还需要增加什么？"

### HTML 生成

- 自包含单文件，纯内联 CSS，不依赖外部 CDN
- 使用 SE brand 色系：封面 SE Dark Purple `#1B1534`，板块标题 SE Petrol `#009999` 下划线，进度条 SE Petrol + SE Gray 0
- 可嵌入 CSS 绘制的进度条
- 打印友好 `@media print`
- 浏览器"打印为 PDF"

### PPTX 生成

使用 pptx-generator skill。基于相同数据模型 + 样式参数重新生成。

## 样板迭代流程（方案 B）

### 第一周

```
1. Skill 生成初始版 HTML + PPTX
2. PM 审阅 HTML → 提修改意见:
   "标题居中" "进度条用蓝色" "删掉团队动态" "表格加边框"
3. Skill 修改 HTML → PM 确认
4. Skill 重新生成 PPTX
5. PM 满意后: "定型为样板"
6. 样板存入 Reports/_Templates/Weekly_Template.html + .pptx
```

### 第二周起

```
1. PM: "周报"
2. Skill 读取样板 → 填入最新数据 → 生成报告
3. 排版与样板一致, 仅数据更新
```

### 样板修改

PM: "样板里的表格改一下" → Skill 修改样板 → 下次生效。

样板也纳入 Document_Change_Log 追踪。

## SE Brand 汇报规范

| 元素 | 颜色 |
|------|------|
| 封面标题 | SE Dark Purple `#1B1534` 全宽背景 + White 大字 |
| 板块标题 | SE Petrol `#009999` 下划线 |
| 图表色系 | Chart & Data Visualization Palette 顺序 |
| 进度条 | SE Petrol (已完成) + SE Gray 0 `#EAF4F8` (未完成) |
| 页脚 | SE Dark Purple + White |

## 数据来源

参见 [data-model.md](data-model.md) 了解 JSON Schema。
