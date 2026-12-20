主分支：[dev](https://github.com/tt-a1i/archify/tree/dev/archify/modules/code-analysis)

Maintainer：[@yijiez666-alt](https://github.com/yijiez666-alt)

## 目标

- 帮助开发者和 AI 理解代码库的模块划分和依赖关系。
- 在审查代码变更时，定位可能受影响的模块和函数。
- 让开发者能从分析结果回到源码，核查问题并验证修改。

## 已有能力

Code Analysis 已随 [v3.3.0](https://github.com/tt-a1i/archify/releases/tag/v3.3.0) 发布。

| 能力 | 说明 |
| --- | --- |
| 源码分析 | 支持 JS/TS、Python、Java、Kotlin、Go、Rust、C 和 C++。每次分析选用一个语言适配器 |
| 依赖与质量检查 | 检查循环依赖、耦合、函数复杂度和配置的架构边界。支持导入 ESLint、Ruff、SARIF 和 GitHub 评审结果 |
| 可视化 | 在工作台和 Atlas 中查看模块、文件、依赖及源码，也可对照已有架构图查看分析结果 |
| 变更审查 | 对比 PR 前后的源码和依赖，检查两次提交之间新增的依赖是否与架构图一致 |
| AI 任务与验证 | 从分析结果导出带源码位置的任务，修改后重新分析。可通过 CLI 在 CI 中执行检查 |

未解析的代码可能遗漏依赖。动态调用和跨语言关系仍需结合源码核查。

[使用说明](https://github.com/tt-a1i/archify/blob/dev/archify/modules/code-analysis/docs/USAGE.md) · [语言支持与限制](https://github.com/tt-a1i/archify/blob/dev/archify/modules/code-analysis/docs/LANGUAGE-REFERENCE.md#capability-matrix) · [架构设计](https://github.com/tt-a1i/archify/blob/dev/archify/modules/code-analysis/ARCHITECTURE.md) · [历史验证记录](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Archive)

## TODO

> 如需 claim TODO，请在条目末尾 @自己。已有 PR 的事项请先查看评审进展。有关联 Issue 或 PR 时，请附上链接。

- [ ] 修复 Python 同目录模块的导入解析，在大量内部导入无法解析时给出警告。[Issue #1889](https://github.com/tt-a1i/archify/issues/1889) · [PR #1965](https://github.com/tt-a1i/archify/pull/1965)
- [ ] 支持按配置将外部检查规则映射为架构边界规则。[Issue #1823](https://github.com/tt-a1i/archify/issues/1823) · [PR #1848](https://github.com/tt-a1i/archify/pull/1848)
- [ ] 为工作台和 CLI 增加繁体中文（`zh-TW`）支持。提案人已有本地实现，参与前请先查看讨论。[Issue #2043](https://github.com/tt-a1i/archify/issues/2043)
