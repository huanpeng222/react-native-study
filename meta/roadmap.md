# React Native Source Study · 总学习路线图（roadmap.md）

> 前置条件：已完成 `react-source-study` 的 React 源码学习（Day1-15+，覆盖 JSX/Fiber/diff/commit/Hooks/Context/Lane 并发/Suspense）。本路线图建立在这些知识之上，不重复讲 React 基础。
>
> 共 8 周，每天 2-4 小时。源码学习为主线，实战开发穿插在每周末尾巩固。

| 周 | 主题 | Day 范围 | 说明 |
|---|---|---|---|
| W1 | RN 整体架构 + 新旧架构对比 + Metro 打包原理 | D1-D5 | 从"RN 是什么"讲到 Bridge 时代的三线程模型（JS/Native/Shadow），Metro 如何把 JS bundle 打包进 App |
| W2 | 旧架构核心：Bridge 通信机制 + MessageQueue 序列化协议 | D6-D9 | JS↔Native 异步通信、批处理、序列化开销，理解为什么新架构要革掉它 |
| W3 | 新架构核心一：JSI（JavaScript Interface）+ Hermes 引擎 | D10-D13 | JSI 如何让 JS 直接同步调用 C++，Hermes 字节码预编译、GC 机制 |
| W4 | 新架构核心二：Fabric 渲染器 + Shadow Tree + Yoga 布局引擎 | D14-D18 | Fabric 如何复用 React Reconciler、Shadow Tree 与 Fiber 树的对应关系、Yoga 如何算 Flexbox 布局 |
| W5 | 新架构核心三：TurboModules + Codegen | D19-D21 | 原生模块按需加载、类型安全的 JS-Native 接口生成 |
| W6 | 跨端工程化实战一：导航/状态管理/原生模块封装 | D22-D26 | React Navigation 源码简读、Zustand/Redux 在 RN 的适配、自己封装一个原生模块 |
| W7 | 跨端工程化实战二：性能优化 + 打包发布 + Hermes 字节码分析 | D27-D31 | 列表虚拟化(FlashList)、启动优化、CodePush/OTA、多端构建发布 |
| W8 | 综合项目：自研 mini-bridge 或 mini-fabric 复刻 + 面试包装 | D32-D36 | 用 200-500 行代码复刻一个简化版 Bridge 或 Shadow Tree diff，产出面试口述稿 |

## 与 React 源码学习的映射关系（类比索引）

| RN 概念 | 对应 React 源码已学概念 | 差异点 |
|---|---|---|
| Fabric Reconciler | Fiber Reconciler（Day3-5） | 复用同一套 diff 算法，commit 阶段操作对象从 DOM 节点换成 ShadowNode |
| Shadow Tree | Fiber 树 / 影子渲染树 | Shadow Tree 是 C++ 层的渲染树，与 JS 层 Fiber 树通过 Fabric 双向映射 |
| Hooks (useState/useEffect) | Day6-9 学过的 Hooks 实现 | 实现完全一致，只是宿主环境的 commit 副作用目标不同 |
| Lane 优先级调度 | Day10 学过的 Lane 模型 | RN 新架构下同样复用，用于原生渲染的优先级调度 |
| JSI | 无直接对应 | React 源码没有这层，是 RN 独有的 JS-Native 桥接层，需要单独学习 |
| Bridge/MessageQueue | 无直接对应 | RN 旧架构独有的异步通信机制，新架构已用 JSI 替代 |

---

_最后更新：2026-07-01_
