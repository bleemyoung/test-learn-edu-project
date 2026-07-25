# AGENT.md

## Context

该 workspace 用于 2026 年 333 教育综合备考复习。项目使用以下 skills：

| Skill | 用途 |
|-------|------|
| `pdf-to-markdown` | 将 90-attachment/ 中的 PDF 考纲转为 10-docs/333考纲.md |
| `teach` | 基于 333考纲.md 和后续提供的课件，设计交互式复习课程 |
| `grill-me` / `grilling` / `grill-with-docs` | 方案设计 / 计划推敲 |

## 工作流

1. **来源**：课件/资料放在 `90-attachment/`，用 `pdf-to-markdown` skill 转为 md 到 `10-docs/`
2. **复习设计**：用 `teach` skill，基于 `10-docs/` 中的 md 文件设计每课内容
3. **课程产出**：每课输出在 `lessons/`，参考文档在 `reference/`，学习记录在 `learning-records/`

## 当前状态

- 考纲已转换：`10-docs/333考纲.md`
- 教学工作区已初始化（MISSION.md / RESOURCES.md / NOTES.md / reference/ / learning-records/ / assets/）
- 第一课：lessons/0001-study-plan-overview.html
- 待提供具体课程课件后进行第一轮细化复习
