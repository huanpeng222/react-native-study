# Day 7 自测 · Fabric 细节：View Flattening + 线程模型

> 先自己答，再点开核对。

---

**1. 什么是"Layout-Only" Node？View Flattening 对它做了什么？**

<details><summary>参考答案</summary>

Layout-Only Node 指**只为控制布局（margin/padding 等）存在、自己不渲染任何视觉内容**的节点。View Flattening 把这类节点的样式（margin/padding/backgroundColor/opacity 等）**合并到父节点**，省掉对应原生 View 的创建。4 层嵌套可能最终只创建 1-2 个真实原生 View。
</details>

**2. View Flattening 是"渲染完后额外扫一遍优化"吗？会消耗额外 CPU 吗？**

<details><summary>参考答案</summary>

不是。它**内置在 Mount 阶段的 Diffing 步骤里**同步完成，**不额外消耗 CPU 周期**。完全用 C++ 实现，所有平台默认共享收益（旧架构下它曾是 Android 专属补丁）。用户视角无任何视觉差异。
</details>

**3.（重要订正）新架构是几个线程？和旧架构三线程模型的区别？**

<details><summary>参考答案</summary>

新架构是**两个线程**：**UI Thread**（唯一能操作宿主 View）+ **JavaScript Thread**（Render 阶段和布局计算在此）。
旧架构三线程（JS / Native-Shadow / UI）里的 **Shadow Thread 角色不再存在**——布局计算被整合进了 Commit 阶段的异步流程，不需要单独一条常驻线程。
</details>

**4. 新架构线程安全靠什么保证？靠锁吗？**

<details><summary>参考答案</summary>

**不靠锁**，靠**不可变数据结构**（C++ const correctness 强制）——每次更新都创建/克隆新对象，不原地改。因为底层数据天然不会被并发改坏，所以框架能对外暴露"线程安全且同步"的 API 给 React 用。
</details>

**5. 渲染阶段永远在 JS 线程吗？举一个反例场景。**

<details><summary>参考答案</summary>

不是。遇到**高优先级/离散事件**（如触摸响应）时，整个 Render 阶段可以被**同步切到 UI 线程执行**，走一条不排队的同步渲染路径，保证紧急交互即时响应。这正是旧架构"UI 无法及时响应紧急输入"问题的解法。
</details>

**6. 官方列出的渲染执行四种场景（大致）有哪些？**

<details><summary>参考答案</summary>

① Render in JS Thread（最常见）；② Render in UI Thread（高优先级事件时同步执行完整管线）；③ 默认/连续事件中断（低优先级事件中断后渲染继续在 JS 线程）；④ 离散事件中断（高优先级事件中断，渲染转同步在 UI 线程）。（外加 C++ State Update：源自 UI 线程，跳过 Render 阶段。）
</details>

**7. 口述一次正常优先级 setState 从触发到上屏的端到端链路。**

<details><summary>参考答案</summary>

`[JS Thread]` setState → Reconciler Render 阶段（Fiber 归约）→ 生成新 Shadow Tree（C++，不可变）→ Fiber 通过 JSI 持有 Shadow Node 指针
→ `[后台线程，异步]` Commit：Yoga 算布局 + Tree Promotion（新树→next tree）
→ `[UI Thread，下一 tick]` Mount：Tree Diffing（含 View Flattening）算出 mutation → Tree Promotion（next→已渲染树）→ View Mounting 应用到真实原生 View，像素更新。
RuntimeScheduler（Day8）协调优先级/线程；TurboModules（Day10）是另一条独立链路。
</details>
