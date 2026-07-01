# Day 8 · RuntimeScheduler：事件循环模型、优先级调度、对齐 React Concurrent

> 类型：源码 | 源码依据：`packages/react-native/ReactCommon/react/renderer/runtimescheduler/RuntimeScheduler.h/.cpp`（facebook/react-native，源码路径已核实存在）；调度模型描述部分参考技术社区对该模块的系统梳理（juejin 技术长文），凡涉及具体行为需以官方头文件注释为准，本教程标注清楚哪些是社区解读、哪些是源码原文。

## 入场自测题

1. 浏览器靠什么统一调度 JS 任务和渲染？RN 没有浏览器，怎么模拟出等价的东西？
2. React 源码里那些 `unstable_scheduleCallback` 之类的调度 API，和 RuntimeScheduler 是什么关系？

---

## 一、为什么需要 RuntimeScheduler：JS 感知不到 Native 的渲染节奏

回顾 Day3：旧架构下典型流程是 `JS 接收 Native 消息 → JS 执行更新逻辑 → JS 通过 Bridge 发回更新指令 → Native 触发渲染`。这个链路有两个具体问题：

1. 一些需要"感知 commit 后同步读布局"的能力（`ref`、`useLayoutEffect`）的执行时机**无法被保证**——因为 UI 更新要经过 Bridge 异步发到 Native 执行，JS 不知道 Native 什么时候真正渲染完；
2. **没有对齐 Web 的 task / microtask 执行语义**（Web 规范要求微任务必须在下一次 render 之前执行完），导致 RN 行为和浏览器不一致。

根本原因：**JS 无法感知 Native 的渲染状态**——因为 JS 把"调度权"完全交给了宿主环境，自己只是被动等消息。

解决思路很直接：模仿浏览器，在宿主层引入一个符合 Web 规范的**事件调度模型（Event Loop model）**，把调度权拿回来。**这就是 RuntimeScheduler 的核心职责**：让原生平台参与 JavaScript runtime 的任务调度，使 React 的调度系统能和平台渲染管线更紧密协同。

> 以上"根本原因"和"解决思路"的表述来自社区技术长文对官方博客 *New Architecture is here* 的系统梳理，逻辑链条清晰、与官方博客问题清单吻合，但原文表述细节建议以官方文档更新为准。

## 二、RuntimeScheduler 的两个设计目标

1. **对齐 React 的调度模型**：React 的并发渲染和优先级调度最初围绕浏览器环境设计，RuntimeScheduler 让 React Scheduler 能在 React Native 里稳定运行，弭平 Web 和原生平台在 React 行为上的差异。
2. **逐步对齐浏览器的宿主环境语义**：统一 JS runtime 的任务调度机制后，RN 才有可能实现更贴近浏览器规范的特性（如 microtasks、`MutationObserver`、`IntersectionObserver`），这些能力依赖宿主环境对任务执行顺序和时机的精细控制。

## 三、两种驱动 Event Loop 的方式

RuntimeScheduler 提供两种驱动方式：

### 方式一：异步任务队列调度

这是**绝大多数状态更新走的路径**，也最符合 React 的设计语义。当 React Scheduler 发现某个 root 有需要异步执行的更新任务时，会按优先级通过（React 内部的）`unstable_scheduleCallback` 把任务交给 RuntimeScheduler，RuntimeScheduler 把它放进优先级队列，按调度节奏依次消费。

**类比 React 源码经验**：你在 react-source-study 学 Lane 模型时接触过的调度优先级思想（`SchedulerPriority` 概念），在这里被 RuntimeScheduler 用一套 C++ 实现的优先级任务队列承接——RuntimeScheduler 头文件里能看到 `scheduleTask(SchedulerPriority priority, ...)` 这样的接口签名，priority 参数直接对应 React 调度优先级的传递。

### 方式二：原生同步触发

由 Native 侧直接同步触发一次 Event Loop tick 立即执行——用于**离散事件**等需要立刻响应、不能排队等待的场景（对应 Day7 讲的"离散事件中断"渲染场景）。源码里对应 `executeNowOnTheSameThread`（同步在调用者所在线程执行）这类接口，注释明确写着"不应被直接调用，预期通过原生组件的事件发射器（event emitter）以同步事件的方式使用"。

## 四、源码里几个值得记住的接口（`RuntimeScheduler.h`）

- `scheduleTask(SchedulerPriority priority, jsi::Function&& callback)`：把一个 JS 回调按优先级加入队列，必要时触发 workloop；
- `scheduleIdleTask(...)`：调度一个空闲优先级任务，带超时时间；
- `getShouldYield()`：返回值表示"宿主平台是否有待处理的、需要抢占 runtime 的访问请求"——这是实现"可中断渲染"的关键探测点，逻辑上类似 React Scheduler 里 `shouldYield` 的角色，但这里是宿主平台层面的实现；
- `callExpiredTasks(jsi::Runtime& runtime)`：在事件分发管线中，事件被发给 React 之后调用——用于处理"已经过期但必须在下一个事件送达 React 之前执行完"的任务（对应立即优先级场景）；
- `now()`：返回当前调度时钟的单调时间，注意注释强调"与墙上时钟时间无关"（monotonic，不是 wall clock）。

**新旧实现并存**：源码里能看到 `RuntimeScheduler_Legacy` 和 `RuntimeScheduler_Modern` 两套实现类，通过 feature flag 在运行时切换——这也提示 RuntimeScheduler 本身也在持续演进，不是一次性定案的模块。

## 五、我之前以为…其实是…

1. **我之前以为** RuntimeScheduler 只是"把 React 的 Scheduler 从 JS 挪到了 C++"，**其实是**它是一层宿主级调度基础设施，让原生平台**参与**控制 JS runtime 的任务调度，React 自己的 Scheduler 逻辑（Lane、优先级模型）依然在 JS 层运行，二者是协作关系不是替代关系。
2. **我之前以为**"可中断渲染"只是一个纯算法概念，**其实是**它依赖一个具体的探测接口（`getShouldYield`）——渲染循环要不断询问"我该让步了吗"，这个询问的答案来自宿主平台是否有更紧急的访问请求，是跨语言协作实现的能力。
3. **我之前以为** RuntimeScheduler 是一次性设计定型的模块，**其实是**源码里存在 Legacy/Modern 两套并行实现，说明这套调度机制本身也在持续迭代，学习时要留意所看文档/源码对应的具体版本。

## 六、验收清单

- [ ] 能说清 RuntimeScheduler 要解决的"根本问题"是什么（JS 感知不到 Native 渲染状态）
- [ ] 能说出两种驱动 Event Loop 方式的名称和各自适用场景
- [ ] 能说出至少 3 个 `RuntimeScheduler.h` 里的接口名及其用途
- [ ] 能解释 RuntimeScheduler 和 React 自身 Scheduler 的关系（协作而非替代）

## 七、Day 9 预告

Day9 学 Yoga 布局引擎：一个纯粹的 C++ Flexbox 计算库，理解它的核心数据结构 `YGNode`（或新版本里的 `yoga::Node`）、Measure/Layout 两阶段博弈过程，以及为什么 RN 里的 Flexbox 布局跟 Web CSS 有一些"反直觉"的默认值差异。

**预读问题**：
1. Web 上 `<div>` 默认是 `display: block`（纵向排列吗？还是别的），RN 里 `<View>` 默认 `flexDirection` 是什么？
2. 父容器和子容器在布局计算时是怎么"互相协商"空间分配的？
