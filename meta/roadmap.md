# React Native Source Study · 总学习路线图（roadmap.md）

> 前置条件：已完成 `react-source-study` 的 React 源码学习（Day1-15+，覆盖 JSX/Fiber/diff/commit/Hooks/Context/Lane 并发/Suspense）。本路线图建立在这些知识之上，不重复讲 React 基础。
>
> **2026-07-01 更新**：应学习者要求，由原 8 周/36 天压缩为 **20 天**，且本轮以"一次性完整教程输出"方式产出 `notes/day1.md ~ day20.md`（不走每日交互打卡流程）。**demos/ 与 summary 类文件保留给学习者后续实际动手/复盘时按 `STUDY_PROTOCOL.md` 规则真实产出**，不在本轮伪造实验结果或踩坑记录（违反"实测优先"硬规则）。

## 20 天路线图

| Day | 主题 | 类型 |
|---|---|---|
| D1 | 从 React Web 出发理解 RN：代码对比 + 渲染目标差异 + 通信直觉 | 源码 |
| D2 | 代码到像素的渲染链路：JSX → Fiber → Shadow Tree → Yoga → 原生View 全景 | 源码 |
| D3 | 新旧架构对开发者的实际影响：踩坑对照 + 面试版总结 | 串讲 |
| D4 | JSI（JavaScript Interface）：HostObject、同步调用、C++ 直连 | 源码 |
| D5 | Hermes 引擎：字节码预编译（AOT）、无 JIT 设计、Hades GC | 源码 |
| D6 | Fabric 渲染器总览：Shadow Tree + 渲染管线三阶段 Render/Commit/Mount | 源码 |
| D7 | Fabric 细节：C++ Tree Diffing、View Flattening、与 React Fiber 的协作边界 | 源码 |
| D8 | RuntimeScheduler：事件循环模型、优先级调度、对齐 React Concurrent | 源码 |
| D9 | Yoga 布局引擎：Flexbox 算法、YGNode、测量与布局两阶段 | 源码 |
| D10 | TurboModules + Codegen：spec 生成原生代码、懒加载注册机制 | 源码 |
| D11 | 新旧架构综合对比 + 迁移路径（面试串讲日） | 串讲 |
| D12 | 实战一：React Navigation 源码简读 + Zustand/Redux 在 RN 的适配 | 实战 |
| D13 | 实战二：手写一个 TurboModule 原生模块（JS spec → Codegen → 原生实现） | 实战 |
| D14 | 实战三：自定义 Fabric Native Component | 实战 |
| D15 | 性能优化一：列表虚拟化原理（FlashList/VirtualizedList）+ 启动优化 | 实战 |
| D16 | 性能优化二：Hermes 字节码分析 + 内存/掉帧排查方法论 | 实战 |
| D17 | 打包发布：Metro 深入 + OTA 热更新 + 多端构建发布流程 | 实战 |
| D18 | 综合项目预备：设计一个 mini-bridge / mini-shadow-tree-diff 复刻方案 | 综合 |
| D19 | 综合项目：编码实现 mini-bridge 或 mini shadow-tree diff（200-500 行） | 综合 |
| D20 | 复盘总结：全量认知纠正归档 + 面试口述稿整理 | 综合 |

## 与 React 源码学习的映射关系（类比索引）

| RN 概念 | 对应 React 源码已学概念 | 差异点 | 类型标注 |
|---|---|---|---|
| Fabric 渲染管线的 Render 阶段 | Fiber Reconciler 生成 Fiber 树（Day3-5） | React 层仍是同一套 Reconciler/Fiber，只是产出目标变成 C++ 层的 React Shadow Tree | 源码事实（reactnative.dev/architecture/render-pipeline） |
| Fabric 的 Tree Diffing（Mount 阶段） | Fiber 的 diff 算法 | **不是同一套代码**：Mount 阶段的树差异计算"entirely in C++"，是独立于 Reconciler 的 Shadow Tree 层比较，只是消费 Reconciler 的输出 | 源码事实（同上），纠正常见误传"Fabric 复用 Fiber diff 算法" |
| Shadow Tree | Fiber 树 | Shadow Tree 是 C++ 层不可变（immutable）、可多版本共存的渲染树；Fiber 树在 JS 层通过 JSI 持有对应 Shadow Node 的指针 | 源码事实 |
| Hooks（useState/useEffect） | Day6-9 学过的 Hooks 实现 | 实现机制完全一致（同一套 react-reconciler），commit 阶段的副作用目标从 DOM 变成 Shadow Node/原生 View | 类比（工程经验，非逐行源码对照） |
| RuntimeScheduler | React 的 Scheduler（Day10 Lane 模型的调度基础） | RuntimeScheduler 是 RN 宿主层的任务调度器，让 React Scheduler 能在原生平台上稳定运行，弭平 Web/原生的调度差异 | 源码事实（reactnative.dev + juejin 技术长文，需以官方文档为准） |
| JSI | 无直接对应 | React 源码没有这层，是 RN 独有的 JS-Native 桥接层 | — |
| Bridge/MessageQueue | 无直接对应 | RN 旧架构独有的异步通信机制，新架构已用 JSI 替代 | — |
| Yoga | 无直接对应 | React DOM 场景下浏览器自带布局引擎，RN 没有宿主布局引擎，必须自己实现 Flexbox | — |

---

_最后更新：2026-07-01，压缩为 20 天版本_
