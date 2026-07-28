# 333 教育综合备考复习工作区

本项目用于 **2026 年全国硕士研究生招生考试 333 教育综合** 的系统化备考复习，配合 Kilo AI 工具使用。

## 目录结构

```
/
├── AGENT.md              ← 项目上下文记录，告知 AI 当前状态
├── MISSION.md             ← 备考目标与策略
├── RESOURCES.md           ← 教材、真题资源清单（待补充）
├── NOTES.md               ← 学习偏好记录
├── README.md              ← 本文件
├── skills-lock.json       ← Kilo 工具 skill 锁定文件
│
├── 90-attachment/         ← 原始资料存放处
│   ├── 333考纲（扫描件，仅作教学使用）.pdf
│   └── 333教育综合考研框架背背加（中外教）.pdf
│
├── 10-docs/               ← PDF 转换后的可读文档
│   ├── 333考纲.md
│   └── 333教育综合考研框架背背加（中外教）.md
│
├── lessons/               ← 课程 HTML 文件（按序号命名）
│   ├── 0001-study-plan-overview.html   ← 学习方案总览
│   ├── 0002-concept-of-education.html  ← 教育的概念
│   ├── 0003-structure-and-function.html ← 教育的结构与功能
│   └── 0004-western-zhou-education.html ← 西周官学制度与六艺教育
│
├── reference/             ← 知识点速查参考文档
│   ├── 333-exam-structure.html
│   ├── concept-of-edu-types.html
│   ├── edu-function-types.html
│   └── western-zhou-key-points.html
│
├── learning-records/      ← 学习记录（类似 ADR）
│   └── 0001-study-plan.md
│
├── assets/                ← 共享组件
│   └── style.css          ← 全局样式表
│
└── .agents/skills/        ← Kilo 使用的 AI skill 定义
    ├── pdf-to-markdown/   ← PDF → Markdown 转换
    ├── teach/             ← 教学设计
    ├── grilling/          ← 方案推敲
    ├── grill-me/          ← 方案推敲
    └── grill-with-docs/   ← 方案推敲 + 文档生成
```

## 使用方法

### 第一步：安装 Kilo

参考 [Kilo 官方文档](https://kilo.ai/docs) 安装并配置。

### 第二步：添加新资料

把课程资料（PDF）放入 `90-attachment/`，然后在 Kilo 中告诉 AI 将其转为 Markdown。AI 会自动调用 `pdf-to-markdown` skill，输出到 `10-docs/`。

### 第三步：开始复习

在项目根目录下启动 Kilo，AI 会读取 `AGENT.md` 了解项目上下文，然后根据 `10-docs/` 中的文档和考纲设计课程。

**学习流程：**
1. AI 产出课程 HTML → 自动在浏览器打开
2. 你阅读课程内容，完成练习题
3. 告诉 AI 你的答案，AI 即时反馈
4. 确认掌握后 AI 产出下一课

### 第四步：给同学使用

将整个项目文件夹拷贝给同学。对方需：
1. 安装 Kilo
2. 在项目目录下启动 Kilo
3. Kilo 会自动读取 `AGENT.md` 和 `10-docs/` 中的内容

## 各目录说明

| 目录 | 维护者 | 用途 |
|------|--------|------|
| `90-attachment/` | **你** | 放入原始 PDF 课件 |
| `10-docs/` | **你 + AI** | 从 PDF 转换后的文档，AI 设计课程的依据 |
| `lessons/` | **AI 产出** | 每课一个 `.html` 文件，双击打开即可学习 |
| `reference/` | **AI 产出** | 知识点速查，适合打印或快速回顾 |
| `learning-records/` | **AI 产出** | 学习决策记录，追踪掌握了什么 |
| `assets/` | **AI 产出** | 样式和组件 |

## 当前进度

- [x] 考纲已转换：`10-docs/333考纲.md`
- [x] 第一课：学习方案总览
- [x] 第二课：教育的概念（教育学原理）
- [x] 第三课：教育的结构与功能（教育学原理）
- [x] 第四课：西周官学制度与六艺教育（中外教育史）
- [ ] 持续产出中……
