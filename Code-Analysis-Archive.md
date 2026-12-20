以下记录来自 2026 年 11 月的 Labs 实验。分支、PR 状态和验证结果均以记录时为准。

当前进展见 [Code Analysis](https://github.com/tt-a1i/archify/wiki/Code-Analysis-%C2%B7-One-Page)，各语言的支持范围见[语言支持与限制](https://github.com/tt-a1i/archify/blob/dev/archify/modules/code-analysis/docs/LANGUAGE-REFERENCE.md#capability-matrix)。

## 协作与验证

- [团队分工与实验进展](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Collaboration-Overview)
- [六语言实验与能力边界](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Language-Capabilities)
- [源码分析的验证与复现](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Reliable-Investigation)
- [PR 依赖与审查顺序](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Review-Map)
- [源码验证记录](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Validation)

## 跨语言分析

- [双版本源码问答](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Change-Questions)
- [多语言调用分析](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Combined-Language-Calls)
- [Go 与 Rust 变更分析](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Go-Rust-Investigation-Batch)
- [Rust 生命周期与多语言整合](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Lifetime-Combined)
- [依赖解析设计](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Resolver-Design)
- [Python 与 Java 源码问答](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Saved-Language-Questions)
- [六语言候选方案](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Six-Language-Candidate)
- [多语言分析整合](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Unified-Investigation)

## JavaScript 与 TypeScript

- [JS/TS 静态调用分析](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Call-Evidence)
- [通过路径别名定位调用](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Captured-Alias-Calls)
- [包导出条件中的 null 目标](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Conditional-Null)
- [相对路径与默认导出函数](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Default-Calls)
- [默认导出函数的稳定引用](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Default-References)
- [ESM 显式再导出与调用追踪](https://github.com/tt-a1i/archify/wiki/Code-Analysis-ESM-Forwarding)
- [EventEmitter3 的同名监听器](https://github.com/tt-a1i/archify/wiki/Code-Analysis-EventEmitter3)
- [Node.js 包解析条件与限制](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Node-Conditions)
- [CommonJS 加载与可选链](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Optional-Chains)
- [参数默认值与调用目标](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Parameter-Defaults)
- [Vite 配置合并与包装函数](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Vite-Config-Merge)

## Python

- [HTTPX 的延迟导入](https://github.com/tt-a1i/archify/wiki/Code-Analysis-HTTPX-Lazy-Imports)
- [pandas 选择操作与源码验证](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Pandas-Selection)
- [pluggy 的跨文件回调与注册时机](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Pluggy)
- [显式导入与调用验证](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Python-Explicit-Imports)
- [同名包与源码文件的解析顺序](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Python-Imports)
- [函数的显式再导出](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Python-Reexports)
- [命名空间包的相对导入](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Python-Relative-Imports)
- [SymPy 的全库覆盖和同名导出](https://github.com/tt-a1i/archify/wiki/Code-Analysis-SymPy)

## Java

- [方法调用分析](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Java-Calls)
- [含父类信息的静态调用](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Java-Captured-Parents)
- [按固定参数个数定位静态方法](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Java-Fixed-Arity)
- [项目直接依赖与源码定位](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Java-Project-Dependencies)
- [显式类名限定的静态调用](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Java-Qualified-Calls)
- [静态导入与类型名](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Java-Static-Imports)
- [Guava 的 Unicode 转义](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Java-Unicode)
- [SLF4J 的日志实现选择](https://github.com/tt-a1i/archify/wiki/Code-Analysis-SLF4J)

## Go

- [具体类型的方法调用](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Go-Concrete-Methods)
- [直接调用与已知调用方](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Go-Direct-Calls)
- [接口调用与具体方法变更](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Go-Interface-Candidates)
- [接口方法声明定位](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Go-Interface-Methods)
- [SDK 导出类型与源码调用](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Go-SDK-Types)

## Rust

- [具体类型实例与固有方法](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Rust-Concrete-Instantiations)
- [直接调用与源码定位](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Rust-Direct-Calls)
- [显式调用固有关联函数](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Rust-Inherent-Functions)
- [生命周期参数与固有方法定位](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Rust-Lifetime-Owners)
- [trait 实现与调用分析](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Rust-Trait-Impls)
