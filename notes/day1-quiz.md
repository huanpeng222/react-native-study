# Day 1 自测 · RN 是什么、变了什么

> 用法：先自己答，再点开折叠核对。答错的记到 `dayN-summary.md`（等你后续回填）。

---

**1. 一句话说清 RN 的定位。**

<details><summary>参考答案</summary>

**React Native = React + 原生渲染目标**。你用 React 的方式写 UI（组件/Hooks/状态管理全不变），但最终产物不是浏览器 DOM，而是各平台的原生 View（iOS 的 `UIView`、Android 的 `android.view.View`）。
</details>

**2. 下面这些 Web 元素，在 RN 里对应什么？`<div>` / `<p>` / `<button>` / `<input>` / `<img>`**

<details><summary>参考答案</summary>

- `<div>` → `<View>`
- `<p>`/`<span>` → `<Text>`（RN 里所有文字**必须**包在 `<Text>` 里，不能写裸文字）
- `<button>` → `<TouchableOpacity>` / `<Pressable>`
- `<input>` → `<TextInput>`
- `<img>` → `<Image>`
</details>

**3. RN 里 `useState`/`useEffect`/`useMemo`/Context/Suspense 需要重新学一套吗？**

<details><summary>参考答案</summary>

不需要。React 的组件模型、Hooks、Reconciler、diff 全部**原样复用、行为一致**。你在 react-source-study 学的 Fiber/Hooks 内部机制在 RN 里同样适用。RN 唯一改变的是"JSX 最终渲染成什么"。
</details>

**4. Web 里 JS 和 DOM 是什么关系？RN 里 JS 和原生 UI 又是什么关系？**

<details><summary>参考答案</summary>

Web：JS 和 DOM 是"同住一屋的室友"，在同一个环境里，调 `document.xxx` 同步响应。
RN：JS 跑在 JS 引擎里（如 Hermes），原生 UI 跑在原生运行时里，是**两个完全独立的世界**（"隔了两栋楼的同事"）。所以 RN 的核心技术问题就是：**这两个世界之间怎么通信**。
</details>

**5. 用一句话概括旧架构和新架构的通信方式差异。**

<details><summary>参考答案</summary>

**旧架构用"异步消息队列"（Bridge）通信，新架构用"JSI 同步直连"通信。** 旧的像异步传话筒（写纸条→排队→送→执行→写回），新的像直连电话线（直接同步调 C++ 函数，立刻拿结果）。
</details>

**6. RN 为什么要把 JS 和 UI 分成不同线程？代价是什么？**

<details><summary>参考答案</summary>

**好处**：JS 线程就算卡死，UI 线程还能继续响应滑动/触摸，不会整个 App 冻住——移动端用户对"完全无响应"容忍度极低。
**代价**：JS 想读布局信息或更新 UI，必须跨线程传递，这正是通信问题的来源。
</details>

**7. （易错）"RN 三线程模型"这个说法对吗？**

<details><summary>参考答案</summary>

那是**旧架构**的说法（JS / Native-Shadow / UI）。新架构简化成了**两个线程**（JS + UI），Day7 详讲。现在只需记住"JS 和 UI 是分开的"这个核心直觉。
</details>

**8. 新旧架构切换，对你写业务代码的影响有多大？**

<details><summary>参考答案</summary>

**几乎无感**。`useState`、`<View>`、`<FlatList>` 写法完全不变。真正需要关心新旧架构差异的是**写原生模块/原生组件的库作者**，不是写业务的你。
</details>
