# Day 6 自测 · Fabric 渲染管线

> 先自己答，再点开核对。今天很多能直接搬你学过的 React 知识。

---

**1. 用"react-dom"类比说清 Fabric 是什么。**

<details><summary>参考答案</summary>

**Fabric 是 RN 版的渲染器，相当于 Web 里的 react-dom**。React 核心（Reconciler/Fiber/diff）只负责"算出该怎么改"，真正落地的渲染器是分开的一层——Web 里是 react-dom（操作 DOM），RN 里是 Fabric（操作原生 View）。React 那套 Fiber/diff 在 RN 里原地没动。
</details>

**2.（核心易错）React 的 Reconciler（Fiber）在 RN 里还跑吗？Fabric 重写了 diff 算法吗？**

<details><summary>参考答案</summary>

Reconciler **仍在跑，是同一套**。Fabric **没有**重写 React 的 diff 算法。Fabric 是 Reconciler 的**下游**，接管"Reconciler 产出的更新如何变成屏幕像素"这条链路。网上"Fabric 复用/重写了 Fiber diff"的说法都是错的。
</details>

**3. 渲染管线三阶段是哪三个？各自职责一句话。**

<details><summary>参考答案</summary>

- **Render**：把 JS 的 React Element Tree 转成 C++ 的 React Shadow Tree
- **Commit**：Layout Calculation（调 Yoga 算布局）+ Tree Promotion（新树提升为 next tree）
- **Mount**：Tree Diffing（C++ 算 mutation）+ Tree Promotion + View Mounting（应用到真实原生 View，出像素）
</details>

**4. 自定义组件 `<MyComponent>` 会在 Shadow Tree 里有对应节点吗？**

<details><summary>参考答案</summary>

**不会**。只有 **Host Component**（`<View>`/`<Text>` 等）才创建 Shadow Node。自定义组件（Composite Component）只是归约过程中的一层逻辑，不留渲染树痕迹。例：`<MyComponent>` 内部渲染出 `<View>`，Shadow Tree 里只有 `ViewShadowNode`，永远没有代表 `<MyComponent>` 的节点。
</details>

**5. Render 阶段的 Shadow Tree 有什么关键特性？和你学过的"双缓存"啥关系？**

<details><summary>参考答案</summary>

**不可变（immutable）**——任何更新都要创建新树，不能改旧树。这和 React 的双缓存思路一致（current 树 + workInProgress 树同时存在、完成后整棵切换）。Fabric 里换了说法叫 next tree / rendered tree。
</details>

**6. Fiber 树和 Shadow Tree 通过什么机制关联？**

<details><summary>参考答案</summary>

React Fiber 通过 **JSI 持有一个指向对应 C++ Shadow Node 的指针**。这就是"Fiber 树和 Shadow Tree 通过 JSI 建立指针关联"的具体机制。
</details>

**7.（精确区分）"Fiber diff"和"Fabric diff"层级差异是什么？**

<details><summary>参考答案</summary>

- **Fiber diff**（JS 层，React）：Element Tree 协调，只克隆需更新的节点，其余结构共享，服务于生成新 Shadow Tree。
- **Fabric diff**（C++ 层，Mount 阶段 Tree Diffing）：完全独立的 diff，比较"上次渲染树"和"下一棵树"，产出面向宿主 View 的原子 mutation。
关系：**流水线上下游**（Reconciler 输出 = C++ Tree Diffing 输入），不是同一套代码复用。
</details>

**8. View Flattening 的量级数据是多少？说明了什么？**

<details><summary>参考答案</summary>

官方数据：一棵 Shadow Tree 通常 **600-1000 个节点**（扁平化前），扁平化后降到约 **200 个节点**。说明 View Flattening 在真实业务规模下收益显著，不是锦上添花的小优化。
</details>

**9. 有没有不经过 React 的更新路径？举例。**

<details><summary>参考答案</summary>

有。**C++ State Update**——比如 `ScrollView` 滚动偏移更新，可直接在 C++ 层触发状态更新，**跳过整个 Render 阶段**（React 没参与），可源自任意线程。说明 Fabric 的 Commit/Mount 基础设施是通用的，不管更新由 React 还是纯 C++/宿主触发，走同一套 Commit/Mount 流程。
</details>
