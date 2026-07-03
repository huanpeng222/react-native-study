# cognitive-corrections.md · 认知纠正累计清单

> 格式：`[DayN] 我之前以为... 其实是...`
>
> 本清单为 20 天教程一次性生成版本的全量归档（2026-07-01）。综合项目周（Day18-19）的认知纠正为空白，需学习者实际完成动手实验/编码后真实回填，不由 AI 代填。

---

## Day1 · 从 React Web 出发理解 RN（零基础友好版）

1. 我之前以为学 RN 要重新学一套 React，其实是 React 的组件/Hooks/Reconciler 原样复用，变的只是"最终渲染成什么"——从 DOM 变成原生 View。
2. 我之前以为"新旧架构"是个很大的开发层差异，其实是对纯 JS 业务代码几乎无感，真正受影响的是写原生模块/组件的库作者。
3. 我之前以为 RN 的线程模型和 Web 一样是单线程，其实是 JS 线程和 UI 线程分开的——移动端"不能让 JS 卡死整个 UI"的设计决策。

## Day2 · 代码到像素的渲染链路

1. 我之前以为 RN 里只有一套 diff（就是 React 的 Fiber diff），其实是链路上有两个 diff：JS 层的 Fiber diff（学过的）和 C++ 层的 Shadow Tree diff（RN 独有的），是流水线上下游关系。
2. 我之前以为布局计算是原生平台自己做的，其实是 RN 用了跨平台统一的 C++ 布局引擎 Yoga——因为原生平台布局系统互不兼容。
3. 我之前以为 Shadow Tree 和 Fiber 树是同一个东西的两种叫法，其实是 Fiber 树在 JS 层、Shadow Tree 在 C++ 层，通过 JSI 指针一一对应——是两棵树。

## Day3 · 新旧架构对开发者的实际影响

1. 我之前以为新旧架构是"我写代码方式"的差异，其实是对纯 JS 业务代码几乎无感，真正受影响的是底层通信方式和写原生模块/组件的库作者。
2. 我之前以为 React 18 的 useTransition 在 RN 里"能写就能用"，其实是旧架构下语法能写但行为退化成同步——因为原生 UI 树不支持多版本并发。
3. 我之前以为"新旧架构"只是性能优化，其实是新架构解锁了旧架构根本做不到的能力（同步布局、并发渲染）——这是能力差异，不只是性能差异。

## Day4 · JSI

1. 我之前以为 JSI 是某种"协议规范"，其实是一层实打实的 C++ 抽象基类接口（Runtime/HostObject/Function）。
2. 我之前以为 JS 对象"直接拿到"C++ 对象引用是黑魔法，其实是通过 HostObject 把 C++ 对象包装成特殊 JS Object，语法不变、底层触发 get/set 虚函数。
3. 我之前以为 JSI 只是给 TurboModules 用的，其实是它是与 React Native 无关的通用 JS-Native 桥接层，Fabric、TurboModules、第三方库都基于它构建。

## Day5 · Hermes 引擎

1. 我之前以为 Hermes 追求"JS 执行更快"，其实是它只优化冷启动 TTI、包体积、内存占用三个指标。
2. 我之前以为没有 JIT 就是"技术落后"，其实是团队评估过 JIT 对这三个指标是负向收益，主动砍掉。
3. 我之前以为 GC 停顿不可避免，其实是 Hades GC 通过后台线程标记、限制段大小，把主线程停顿压缩到很小量级。

## Day6 · Fabric 渲染管线

1. **【高价值纠正】** 我之前以为 Fabric "复用了 React Fiber 的 diff 算法"，其实是 Fabric 在 Mount 阶段的 Tree Diffing 是完全独立的 C++ 实现，只是消费 Reconciler 产出的新 Shadow Tree 作为输入。
2. 我之前以为自定义组件也会在 Shadow Tree 里有对应节点，其实是只有 Host Component 才会创建 Shadow Node。
3. 我之前以为 Layout Calculation 和 Tree Diffing 是同一阶段的事，其实是分属 Commit 和 Mount 两个不同阶段，执行线程也不同。

## Day7 · Fabric 细节 + 线程模型

1. **【高价值纠正】** 我之前以为新架构沿用旧架构三线程模型，其实是新架构简化为两个线程：JS Thread + UI Thread，Shadow Thread 角色不再独立存在。
2. 我之前以为渲染阶段永远发生在 JS 线程，其实是遇到高优先级/离散事件时，整个 Render 阶段可以同步切到 UI 线程执行。
3. 我之前以为 View Flattening 是"渲染完之后额外做的优化扫描"，其实是内置在 Mount 阶段的 Diffing 步骤里同步完成，不产生额外 CPU 开销。

## Day8 · RuntimeScheduler

1. 我之前以为 RuntimeScheduler 只是"把 React 的 Scheduler 从 JS 挪到了 C++"，其实是宿主级调度基础设施，让原生平台参与控制调度，React 自己的 Scheduler 逻辑仍在 JS 层运行。
2. 我之前以为"可中断渲染"只是纯算法概念，其实是依赖具体探测接口 `getShouldYield`，是跨语言协作实现的能力。
3. 我之前以为 RuntimeScheduler 是一次性设计定型的模块，其实是源码里存在 Legacy/Modern 两套并行实现。

## Day9 · Yoga 布局引擎

1. 我之前以为 RN 的 Flexbox 和 Web CSS Flexbox 完全一样，其实是官方文档明确列出至少 4 项默认值/语法差异。
2. 我之前以为 `flexDirection` 默认值两端应该一致，其实是官方刻意把 RN 默认设为 `column`（Web 是 `row`）。
3. 我之前以为 Yoga 布局计算和文本测量是同一套逻辑，其实是遇到 Text/TextInput 时 Yoga 会把测量工作回调给宿主平台完成。

## Day10 · TurboModules + Codegen

1. **【高价值纠正】** 我之前以为 Codegen 是运行时"动态生成绑定代码"，其实是构建阶段的静态代码生成步骤，生成的是参与正常编译链接的真实源文件。
2. 我之前以为类型安全只是 IDE 层面的提示，其实是 Codegen 生成的抽象类/接口会在编译期强制校验，不匹配直接编译失败。
3. 我之前以为懒加载是框架内部黑盒优化，其实是有具体可见的 API `TurboModuleRegistry.getEnforcing(name)`，实例化时机就是这次调用触发的。

## Day11-17 · 串讲与实战周

Day11 为串讲整合日，无新增认知纠正条目（已在混淆点校准表汇总 Day1-10 核心易错点）。Day12-17 为实战引导日，认知纠正需基于学习者实际动手结果真实回填，本轮一次性生成未代填，避免违反"实验必须本地实测"硬规则。

## Day18-20 · 综合项目周

留空，需学习者完成 mini-bridge/mini-shadow-tree-diff 实际编码后，将真实踩坑与理解偏差回填于此。这批认知纠正预期价值最高——因为是亲手实现暴露出的理解偏差，不应由 AI 代写。

---

_最后更新：2026-07-01，20 天教程一次性生成版本全量归档_
