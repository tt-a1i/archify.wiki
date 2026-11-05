主分支：[labs/code-analysis](https://github.com/tt-a1i/archify/tree/labs/code-analysis)

Maintainer：[@yijiez666-alt](https://github.com/yijiez666-alt)

## 目标

- 帮助人和 AI 理解代码库的模块与依赖。
- 对比代码变更，辅助调查影响范围。
- 为分析结果提供源码依据，便于核查。

当前优先验证分析准确性和覆盖范围，暂不扩展前端展示。  
文档归类:
 - 设计讨论: https://github.com/tt-a1i/archify/blob/labs/code-analysis/docs/designDoc/code-analysis-product-plan.md  
 - 路线图: https://github.com/tt-a1i/archify/blob/labs/code-analysis/docs/designDoc/code-analysis-roadmap.md
## 已有能力

| 能力 | 说明 |
| --- | --- |
| 源码分析 | 支持 JS/TS、Python、Java，每次分析一种语言；读取源码，不执行代码 |
| 结构检查 | 生成模块依赖图，检查循环依赖、耦合、函数复杂度及配置的架构边界 |
| 结果对比 | 保留源码及位置，记录已接受的问题，对比两次分析结果并说明覆盖限制 |
| CLI | `check` 支持无图分析、JSON 输出和检查门禁；`task` 根据分析结果生成 AI 调查任务，并检查源码依据是否仍有效 |
| 可视化 | Classic 关联架构图与源码；Atlas 展示模块、文件、依赖和复杂度 |

当前处于实验阶段，尚未合入 `dev` / `main`。模块依赖图不等于完整调用图，动态调用和跨语言关系仍需结合源码确认；未覆盖的范围不代表没有问题。

[README](https://github.com/tt-a1i/archify/blob/labs/code-analysis/archify/modules/code-analysis/README.md) · [使用说明](https://github.com/tt-a1i/archify/blob/labs/code-analysis/archify/modules/code-analysis/docs/USAGE.md) · [架构设计](https://github.com/tt-a1i/archify/blob/labs/code-analysis/archify/modules/code-analysis/ARCHITECTURE.md)

## TODO

> 如需 claim TODO，请在对应条目末尾 @自己；有关联 Issue 或 PR 时，请附上链接。

> 认领 TODO 时，在条目末尾 @自己；如有关联 Issue，请附上链接。

- [ ] 将本地实验中的基础修复、调用分析、版本对比和文档改动整理为可审查的 PR。
- [ ] 使用真实代码调查验证分析准确性和覆盖范围，提供可复现的验证记录。
- [ ] 明确合入 `dev` 的范围并完成审查，相关讨论见 [PR #998](https://github.com/tt-a1i/archify/pull/998)。
