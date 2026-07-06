# Day 9 自测 · Yoga 布局引擎

> 先自己答，再点开核对。

---

**1. 一句话说清 Yoga 的定位。**

<details><summary>参考答案</summary>

Yoga 是 Meta 开源的、用 C++ 实现的**独立 Flexbox 布局引擎**——只做一件事：根据节点样式和层级算出每个节点最终的位置和尺寸，不管怎么画、不依赖任何 UI 框架。
</details>

**2. 为什么 RN 必须要有 Yoga，不能直接用宿主平台原生布局？**

<details><summary>参考答案</summary>

iOS 用 AutoLayout/Frame、Android 用 Measure/Layout、Web 用 CSS Box Model——三套完全不同的布局模型。RN 要"一次编写多端渲染一致"，必须有一个**平台无关、独立计算**的布局引擎用 Flexbox 统一表达。Yoga 就是这个"翻译官"。
</details>

**3. Yoga 在 Fabric 渲染管线的哪个位置被调用？**

<details><summary>参考答案</summary>

**Commit 阶段的第一个子操作 Layout Calculation**。JS 侧把 Flexbox 样式设到 Yoga 节点上 → Yoga 在 C++ 层算出每节点 (x,y,width,height) → 结果写回 Shadow Node，供 Mount 阶段的 Tree Diffing/View Mounting 使用。
</details>

**4. `Text`/`TextInput` 的布局测量，Yoga 自己能算吗？**

<details><summary>参考答案</summary>

不能。这类组件的测量**依赖宿主平台文本渲染引擎**（要考虑字体度量），Yoga 会**回调宿主平台定义的测量函数**。这也解释了为什么"文字排版"相关布局 bug 有时是平台特定的。
</details>

**5. Measure 和 Layout 两个动作分别解决什么？父子怎么"协商"？**

<details><summary>参考答案</summary>

- **Measure（测量）**：我需要多大空间？
- **Layout（布局）**：我最终放在哪？
协商本质是**父子约束博弈**：父给子传"可用空间"约束（如"最多 300px 宽"），子根据自己样式（固定 width 咬死、`flex:1` 争取按比例分剩余空间、minWidth 等）决定想要多大。
</details>

**6. 布局计算的递归顺序是什么？为什么？**

<details><summary>参考答案</summary>

**后序遍历**——先递归算完所有子节点布局，再根据子节点结果决定父节点最终尺寸和位置。因为很多场景父节点尺寸依赖子节点内容撑起来（如没设固定高度的容器，高度由内容决定）。
</details>

**7.（官方原文，必背）RN 与 Web CSS Flexbox 的默认值差异有哪些？**

<details><summary>参考答案</summary>

| 属性 | Web CSS | React Native |
|---|---|---|
| `flexDirection` | `row` | **`column`** |
| `alignContent` | `stretch` | **`flex-start`** |
| `flexShrink` | `1` | **`0`** |
| `flex` 简写 | 支持三值 | **只支持单个数字**，需拆写 flexGrow/flexShrink/flexBasis |

这是 `reactnative.dev/docs/flexbox` **官方原文**，务必精确记忆。
</details>

**8.（区分事实与推断）"flexDirection 默认 column 是为了适配移动端阅读"这个说法准确吗？**

<details><summary>参考答案</summary>

要分开说：**"默认值不同"是官方事实**；**"为了适配移动端竖向滑动阅读习惯"是社区的合理推断**——官方文档只陈述了默认值不同，没展开解释"为什么"。回答时把两者分清，别把推断当官方结论。
</details>
