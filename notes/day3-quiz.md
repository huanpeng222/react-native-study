# Day 3 自测 · 新旧架构对开发者的实际影响

> 先自己答，再点开核对。

---

**1. 列出至少 4 个"Web 直觉在旧架构 RN 里会踩的坑"。**

<details><summary>参考答案</summary>

1. `getBoundingClientRect()` 同步返回 → RN `measure()` 必须用回调
2. `useLayoutEffect` paint 前同步执行 → RN 语义不精确
3. 改 style 立刻更新 → RN 有时轻微延迟/闪烁
4. 列表滚动流畅 → RN 复杂列表快速滚动易掉帧/白屏
5. `useTransition`/`Suspense` 能用 → 旧架构下无法真正生效
6. CSS transition/rAF 做动画 → 复杂动画需 Reanimated 等库绕过 Bridge
</details>

**2. 坑 1-2（measure 回调、useLayoutEffect 不精确）的共同根源是什么？**

<details><summary>参考答案</summary>

**"同步"能力缺失**。有些操作必须"此刻立刻拿到结果"（如量元素位置再定位 tooltip），但旧架构布局信息在原生侧，要跨 Bridge 异步传回 JS，拿不到同步结果，导致视觉跳动。新架构 JSI 直连后 `measureInWindow()` 可同步返回。
</details>

**3.（最关键）为什么 React 18 并发特性（useTransition/Suspense）在旧架构下无法真正生效？**

<details><summary>参考答案</summary>

因为旧架构的原生 UI 树是**单一可变实例**（只有一棵树、只能原地改、不能同时存在两个版本）。而并发渲染的核心能力是"维护多版本渲染树、可中断、可恢复"。原生侧没有"另一棵 work-in-progress 树"可对应，也没法回退改了一半的树，所以 `useTransition`/`Suspense` 语法能写但**行为退化成同步**。新架构的不可变、多版本共存 Shadow Tree 才提供了落地地基。**这是新旧架构最本质的差异，面试最爱追问。**
</details>

**4. 背出新架构四大件的"一句话作用"。**

<details><summary>参考答案</summary>

- **JSI**：让 JS 直接同步调用 C++ 对象/函数，替代 Bridge
- **Hermes**：专为移动端优化的 JS 引擎，构建时预编译字节码
- **Fabric**：新渲染管线，Shadow Tree 不可变多版本
- **TurboModules**：新原生模块系统，懒加载 + 类型安全
</details>

**5. 四大件的依赖关系是怎样的？**

<details><summary>参考答案</summary>

**JSI 是地基** → Fabric 和 TurboModules 都建立在 JSI 之上 → Hermes 是跑 JSI 的 JS 引擎环境 → 整条链路由 RuntimeScheduler 协调调度。不是四个平行优化点，有明确依赖顺序。
</details>

**6. 为什么逐帧动画（拖拽跟手）需要 Reanimated 这类专门库？**

<details><summary>参考答案</summary>

逐帧动画需每帧（~16ms）更新一次 UI。旧架构下每帧更新都要过 Bridge 排队，开销太大。Reanimated 用 JSI 让动画逻辑直接在 UI 线程跑，绕过 Bridge。新架构下 Bridge 虽被消除，Reanimated 仍是首选（JSI 直连 + UI 线程执行性能最好）。
</details>

**7. 新旧架构一句话总结（面试版）。**

<details><summary>参考答案</summary>

**旧架构**：JS 和原生靠异步消息队列（Bridge）通信，导致渲染单线程、单版本、不可中断；布局读取走回调、useLayoutEffect 不精确、React 18 并发无法生效。
**新架构**：用 JSI 让 JS 直接同步调 C++，渲染树改成不可变多版本 Shadow Tree，Fabric/TurboModules/RuntimeScheduler 全部重建在 JSI 之上，换来同步布局、精确 useLayoutEffect、React 18 并发支持。
</details>
