# Day 2 自测 · 从一行代码到屏幕像素

> 先自己答，再点开核对。

---

**1. 从 `<View style={{flex:1}}>` 到屏幕像素，完整链路的 5 个站点是什么？**

<details><summary>参考答案</summary>

① JSX → React Element（`React.createElement`）
② Element → Fiber（Reconciler 构建/更新 Fiber 树）
③ Fiber → Shadow Tree（通过 JSI 在 C++ 层创建 Shadow Node）
④ Shadow Tree → Yoga 算布局（算出每节点 x/y/width/height）
⑤ 布局结果 → 原生 View（应用到真实 UIView/android.view.View）
</details>

**2. 这 5 个站点里，哪些是你在 react-source-study 已经学过的，哪些是 RN 独有的？**

<details><summary>参考答案</summary>

**已学过（完全一样）**：①② —— Element 生成、Fiber diff、Reconciler。
**RN 独有**：③④⑤ —— 因为渲染目标从 DOM 换成原生 View，多出了 Shadow Tree、Yoga 布局、原生 View 挂载三步。
</details>

**3. 用一句话解释 Shadow Tree 是什么。**

<details><summary>参考答案</summary>

**C++ 层的一份"渲染指令草稿/图纸"**——记录了要创建什么原生组件、什么样式、什么子结构，但还没真正创建原生 View。就像建筑图纸和实际建筑的关系。
</details>

**4. Fiber 树和 Shadow Tree 是同一棵树吗？它们怎么关联？**

<details><summary>参考答案</summary>

**不是同一棵树**。Fiber 树在 JS 层，Shadow Tree 在 C++ 层，两者通过 **JSI 指针**一一对应（Fiber 在 JS 层持有指向 C++ Shadow Node 的指针）。这是面试常混淆点。
</details>

**5. Yoga 在链路里扮演什么角色？为什么 RN 需要它？**

<details><summary>参考答案</summary>

**RN 版的"浏览器布局引擎"**。Web 里浏览器自带布局引擎算 Flexbox，RN 没有浏览器，且 iOS/Android 原生布局系统互不兼容，所以引入独立的 C++ 布局引擎 Yoga，用同一套 Flexbox 算法在所有平台算出一致布局。
</details>

**6. （核心易错）这条链路上有几个 diff？分别在哪层、比较什么？**

<details><summary>参考答案</summary>

**两个 diff**：
1. **Fiber diff**（站点②，JS 层）：Reconciler 比较新旧 Fiber 树——就是你学过的那套。
2. **Shadow Tree diff**（站点⑤，C++ 层）：Fabric 比较新旧 Shadow Tree，产出面向原生 View 的原子操作（createView/updateView）——RN 独有。
两者是**流水线上下游**（Fiber diff 输出 = Shadow Tree diff 输入），不是同一套代码。
</details>

**7. 旧架构在这条链路上的"异步卡点"体现在哪？新架构怎么解？**

<details><summary>参考答案</summary>

旧架构站点③④⑤间的通信走 Bridge 异步队列，导致：布局结果不能同步返回 JS（`measure()` 用回调）、UI 更新有延迟、高频更新时队列成瓶颈。
新架构用 JSI 把 JS 和 C++ 直连，Fiber→Shadow Node 变成同步指针引用，Fabric 同步渲染管线消除了异步卡点。
</details>
