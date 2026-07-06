# Day 8 自测 · RuntimeScheduler

> 先自己答，再点开核对。

---

**1. RuntimeScheduler 要解决的"根本问题"是什么？**

<details><summary>参考答案</summary>

**JS 感知不到 Native 的渲染状态**。旧架构下 JS 把调度权交给宿主环境，自己被动等消息，导致：① `ref`/`useLayoutEffect` 执行时机无法保证；② 没对齐 Web 的 task/microtask 执行语义。解决思路：模仿浏览器，在宿主层引入符合 Web 规范的 Event Loop 模型，把调度权拿回来。
</details>

**2. RuntimeScheduler 两个设计目标是什么？**

<details><summary>参考答案</summary>

① **对齐 React 的调度模型**：让 React 的并发渲染和优先级调度能在 RN 稳定运行，弭平 Web/原生行为差异；
② **逐步对齐浏览器宿主环境语义**：为实现 microtasks、MutationObserver、IntersectionObserver 等依赖精细任务时序控制的能力打基础。
</details>

**3. 两种驱动 Event Loop 的方式分别是什么、适用场景？**

<details><summary>参考答案</summary>

① **异步任务队列调度**：绝大多数状态更新走这条，React Scheduler 通过 `unstable_scheduleCallback` 按优先级把任务交给 RuntimeScheduler，放进优先级队列依次消费。
② **原生同步触发**：Native 侧直接同步触发一次 Event Loop tick 立即执行，用于**离散事件**等需立刻响应、不能排队的场景（对应 `executeNowOnTheSameThread`）。
</details>

**4.（易错）RuntimeScheduler 是"把 React Scheduler 从 JS 挪到了 C++"吗？**

<details><summary>参考答案</summary>

不是。它是一层**宿主级调度基础设施**，让原生平台**参与**控制 JS runtime 任务调度。React 自己的 Scheduler 逻辑（Lane、优先级模型）**依然在 JS 层运行**，二者是**协作关系不是替代关系**。
</details>

**5. 说出至少 3 个 `RuntimeScheduler.h` 里的接口名及用途。**

<details><summary>参考答案</summary>

- `scheduleTask(SchedulerPriority, jsi::Function&&)`：按优先级把 JS 回调加入队列
- `scheduleIdleTask(...)`：调度空闲优先级任务，带超时
- `getShouldYield()`：返回"宿主是否有待处理的抢占请求"，是可中断渲染的关键探测点（类似 React 的 `shouldYield`）
- `callExpiredTasks(jsi::Runtime&)`：处理"已过期但必须在下个事件送达 React 前执行完"的任务
- `now()`：返回单调时间（monotonic，与墙上时钟无关）
</details>

**6. 你在 react-source-study 学的 Lane/SchedulerPriority，在这里怎么体现？**

<details><summary>参考答案</summary>

RuntimeScheduler 用一套 **C++ 实现的优先级任务队列**承接 React 的调度优先级思想。头文件里 `scheduleTask(SchedulerPriority priority, ...)` 的 `priority` 参数直接对应 React 调度优先级的传递。
</details>

**7. 源码里 Legacy/Modern 两套实现说明了什么？**

<details><summary>参考答案</summary>

源码有 `RuntimeScheduler_Legacy` 和 `RuntimeScheduler_Modern` 两套实现类，通过 feature flag 运行时切换——说明 RuntimeScheduler 本身也在**持续演进迭代**，学习时要留意所看文档/源码对应的具体版本。
</details>

**8.（诚实性）Day8 的调度模型描述，哪些是源码原文、哪些是社区解读？**

<details><summary>参考答案</summary>

**源码路径已核实存在**（`ReactCommon/react/renderer/runtimescheduler/RuntimeScheduler.h/.cpp`），接口签名来自头文件。但"根本原因/解决思路"的表述部分**来自社区技术长文对官方博客的梳理**，涉及具体行为需以官方头文件注释为准。这是本项目"来源标注"硬规则的体现。
</details>
