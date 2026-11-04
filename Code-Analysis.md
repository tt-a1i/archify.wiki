# Code Analysis · Feature One Page

> **状态：Labs 实验，尚未合入 dev/main。** 当前优先把分析做准确、覆盖说清楚、证据可追溯；前端展示暂不扩展。最近核对：2026-11-04（UTC+8）。

## 目标与价值

从源码出发，帮助人和 AI 理解代码库及改动：有哪些模块和依赖、改了什么、哪些关系值得继续查、结论依据在哪里。分析结果以后可用于展示和 AI 改善代码的反馈闭环；当前阶段先验证分析本身，不把复杂度高直接当成缺陷，也不把图当完整架构真值。

## 以哪个分支为准

| 项目 | 当前事实 |
| --- | --- |
| 共同实验基线 | [labs/code-analysis](https://github.com/tt-a1i/archify/tree/labs/code-analysis)，本次核对 HEAD：[`883f37df4c06`](https://github.com/tt-a1i/archify/commit/883f37df4c06e4d3a6948293537e34c2f0890781) |
| 集成入口 | [#998](https://github.com/tt-a1i/archify/pull/998)，**Open / Draft**，目标 dev；保留讨论，不代表已获准整体合并 |
| Atlas | [#1103](https://github.com/tt-a1i/archify/pull/1103) 已合入上述 Labs 基线；[#1165](https://github.com/tt-a1i/archify/pull/1165) 撤回提案已关闭且未合并，因此 Atlas 仍在基线中 |
| 主要贡献与协作 | 原模块主要贡献者 [@yijiez666-alt](https://github.com/yijiez666-alt)；基线、范围和整合由 [@tt-a1i](https://github.com/tt-a1i) 协调。新增工作先在 #998 或关联 Issue 对齐，避免重复接手 |

## 共同基线已有能力

| 能力 | 当前范围 |
| --- | --- |
| 源码提取 | JS/TS、Python、Java；**每次分析一种语言**，混合仓库需明确选择。读取工作树，不执行被分析代码 |
| 结构与规则 | 文件依赖折叠为模块图；检查导入循环、耦合、函数复杂度和显式配置的架构边界 |
| 证据与比较 | 保存捕获源码及位置；基线记录已接受的问题；比较两次分析，同时说明配置、规则和解析覆盖的可比性限制 |
| CLI / AI 任务 | `check` 支持无图分析、JSON 产物及门禁；`task` 从 finding 导出 AI 调查任务，并检查证据是否仍有效 |
| 已有展示 | Classic 把结果关联到架构图并查看源码；Atlas 展示同次分析的模块、文件、依赖和复杂度，**不新增分析事实** |

源码与用法：[固定基线 README](https://github.com/tt-a1i/archify/blob/883f37df4c06e4d3a6948293537e34c2f0890781/archify/modules/code-analysis/README.md) · [使用说明](https://github.com/tt-a1i/archify/blob/883f37df4c06e4d3a6948293537e34c2f0890781/archify/modules/code-analysis/docs/USAGE.md) · [设计与边界](https://github.com/tt-a1i/archify/blob/883f37df4c06e4d3a6948293537e34c2f0890781/archify/modules/code-analysis/ARCHITECTURE.md)。首次运行可能安装分析依赖；导出的 raw facts / 自包含报告可能包含捕获源码，分享前核对内容。

## 维护者本地实验：尚不在共同基线

另有本地分支 `codex/code-analysis-evidence-20261103`，截至 `c3dddd5c` 共 22 个相对基线的提交，**未推送、未开整合 PR**。以下只是维护者实验进展，不能在远端 Labs 上假定可用：

- 基础正确性修复、分析范围提示及部分 JS/TS 静态调用绑定。
- 不依赖 finding 的问题调查；双版本变化文件与定义对照；紧凑索引、按文件详情及显式省略清单。
- 可选 JSON 字节变化清单，补充 schema 等未被源码解析器分析的变化；不判断 JSON 兼容性或运行影响。
- 工作流说明：区分真实声明入口与启发式阅读候选，区分依赖图与跨进程执行关系。

维护者报告：Archify 固定样本的 24 个变化 JS/TS 文件被选中，另发现 2 份 JSON 变化；独立 Agent 配合源码完成 5 个契约问题及 3 条关键路径调查。**这些结果不代表全仓准确率，也没有证明相对直接读源码更快或更准。** 原始材料目前保存在维护者本地，提交可共享审查材料前不视为社区可复现验收。此前 Chalk 小样对照的两侧答案基本相当。

## 当前边界与下一步

模块图是已解析 import 的聚合，不是完整调用图；默认分组可能过粗，`entry` 是阅读候选；动态成员调用、计算路径、子进程和跨语言协同仍需源码补充。未解析、排除、解析失败、截断必须保留为未知或覆盖限制，不能解释成“没有关系 / 没有问题”。

接下来先把本地改动按基础修复、调用证据、双版本调查与覆盖、文档四块整理成可审查成果，保留贡献归属。用真实调查检验关键路径覆盖和结论正确性，再决定是否补能力；前端和自动改善闭环后续再推进。任何合入 dev 的范围都单独审查，不因使用 Labs 基线而默认接受整个 feature。

## 如何更新这页

基线变化时更新 SHA 和 PR 状态；能力变化时分别更新“共同基线”和“本地实验”；验证结论写明对象、版本、方法及限制。原作者可直接纠正上述能力描述，贡献者在开始相关工作前先说明负责范围。首版由维护者使用 Codex 整理，未代替原作者作确认。
