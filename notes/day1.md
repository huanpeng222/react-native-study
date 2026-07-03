# Day 1 · 从你已经会的 React Web 出发——RN 是什么、变了什么

> 类型：入门建立直觉 | 前置：会 React Web 开发（不需要 RN 经验）
> 本篇不引入任何源码路径，目标是让你"建立 RN 的直觉地图"，Day4 起才进入源码细节

## 入场自测题（基于你已有的 React Web 经验，不需要查资料）

1. 在 Web 里你写 `<div>`，浏览器最终会创建一个什么对象？RN 里你写 `<View>`，最终会创建什么？
2. 在 Web 里，你的 JS 代码和浏览器的渲染引擎跑在同一个线程里。RN 里你觉得 JS 代码和原生 UI 渲染是在同一个线程吗？
3. 你在 Web 里调用 `document.querySelector('#x').getBoundingClientRect()` 能**同步**拿到布局信息。你觉得 RN 里能做到吗？

---

## 一、先用代码建立直觉：同一个功能，Web 版 vs RN 版

假设你要写一个"点击按钮 +1"的功能。

**Web React 版（你已经很熟的）：**

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div style={{ padding: 20, backgroundColor: '#f0f0f0' }}>
      <p>当前计数：{count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}
```

**RN 版（你第一次看的）：**

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <View style={{ padding: 20, backgroundColor: '#f0f0f0' }}>
      <Text>当前计数：{count}</Text>
      <TouchableOpacity onPress={() => setCount(count + 1)}>
        <Text>+1</Text>
      </TouchableOpacity>
    </View>
  );
}
```

**发现没有？结构几乎一模一样。** `useState` 没变，`return JSX` 没变，组件写法没变，事件处理（`onPress` ≈ `onClick`）思路也没变。变的只是"基础元素"的名字：

| Web React | React Native | 说明 |
|---|---|---|
| `<div>` | `<View>` | 容器 |
| `<p>` / `<span>` | `<Text>` | 文本（RN 里所有文字**必须**包在 `<Text>` 里，不能直接写裸文字） |
| `<button>` | `<TouchableOpacity>` / `<Pressable>` | 可点击元素 |
| `<img>` | `<Image>` | 图片 |
| `<input>` | `<TextInput>` | 输入框 |
| `<ScrollView>`（Web 原生） | `<ScrollView>` / `<FlatList>` | 滚动容器 |

**第一条核心认知**：RN 没有重新发明 React。你写的组件、Hooks、状态管理（useState/useEffect/useMemo）、Context、Suspense——**这些全部原样可用，行为也一致**。你在 react-source-study 学的 Fiber/Reconciler/Hooks 内部机制，在 RN 里同样适用。

RN 改变的只有一个东西：**你的 JSX 最终渲染成了什么**。

## 二、你的 JSX 最终变成了什么

在 Web 里，你写 `<div>`，React Reconciler 最终会调用 `document.createElement('div')`，创建一个真实的 **DOM 节点**，挂到 DOM 树上。

在 RN 里，你写 `<View>`，React Reconciler（同一套代码）最终会创建一个 **原生 View**——在 iOS 上是 `UIView`，在 Android 上是 `android.view.View`。**不是 DOM，不是 HTML，是实打实的原生 UI 组件。**

这就是 RN 的核心定位，一句话：

> **React Native = React + 原生渲染目标。**

你用 React 的方式写 UI，最终产物是各平台的原生 View，而不是浏览器 DOM。这意味着：
- RN App 的 UI 和原生 App 的 UI **看起来一样、性能也接近**（因为底层就是原生组件）；
- 但 RN **不能跑在浏览器里**——它没有 DOM，你写的 `<View>` 在浏览器里什么都不渲染；
- 所以 RN 不是"响应式网页"，而是"用 React 写的原生 App"。

## 三、Web 里不存在、RN 里必须面对的一层：JS 和原生之间的通信

在 Web 里，你的 JS 和浏览器的渲染引擎**天然在同一个环境里**——你调 `document.querySelector()`，浏览器同步响应，你调 `element.style.color = 'red'`，DOM 节点立刻变色。因为 JS 和 DOM 本来就生活在一个世界里。

RN 不一样。你的 JS 代码跑在一个 JS 引擎里（比如 Hermes），而原生 UI（`UIView`/`android.view.View`）跑在原生平台的运行时里——**这是两个完全独立的世界**。

打个比方：Web 里 JS 和 DOM 是"同住一屋的室友"，喊一声对方就听到了；RN 里 JS 和原生是"隔了两栋楼的同事"，你想让对方做点什么，得想办法把消息传过去。

**这就是 RN 最核心的技术问题：JS 世界和原生世界之间怎么通信？**

RN 历史上有两套通信方案，对应"旧架构"和"新架构"：

**旧方案（Bridge）**：像一个**异步传话筒**——JS 想调用原生功能，把请求写成纸条（序列化成 JSON），塞进一个消息队列，等队列批量送到原生那边，原生执行完再把结果写成纸条传回来。整个过程是**异步的**，你调一个原生方法不能立刻拿到返回值，得用回调。

**新方案（JSI）**：像给 JS 和原生之间拉了一根**直连电话线**——JS 可以直接同步调用原生的 C++ 函数，不需要写纸条、不需要等队列、不需要序列化，调完立刻拿到结果。

新架构（2024 年 RN 0.76 起默认启用）就是把旧方案整个换成了新方案。但**对你写业务代码来说，这个变化基本无感**——你照样写 `useState`、写 `<View>`、写组件，变化的是底层怎么把你的代码"搬运"到原生世界。

## 四、RN 的线程：为什么要把 JS 和 UI 分开

在 Web 里，JS 和页面渲染共享**同一个主线程**。好处是简单直接，坏处是一段 JS 执行太久会卡住页面渲染（你肯定遇到过"JS 跑死了、页面卡住不动"的情况）。

RN 的设计思路不同：**JS 跑在自己的线程，原生 UI 渲染跑在 UI 线程**，两者互不阻塞。

| 线程 | 跑什么 | 类比 Web |
|---|---|---|
| **JS Thread** | 你的全部 React 代码：组件渲染、useState、事件处理、业务逻辑 | 相当于 Web 主线程里"跑 JS"的那部分 |
| **UI Thread** | 操作原生 View、绘制到屏幕 | 相当于 Web 主线程里"渲染页面"的那部分 |

分开的好处：**JS 线程就算卡死了，UI 线程还能继续响应用户的滑动/触摸**——至少不会"整个 App 完全冻住"。这在移动端很重要，用户对"App 完全无响应"的容忍度远低于 Web。

分开的代价：JS 想读布局信息（"这个 View 有多宽"）或想更新 UI，必须跨线程传递信息——这正是上一节说的通信问题的具体体现。

> **注意**：你可能在别处看到 RN "三线程模型"（JS/Native Shadow/UI），那是**旧架构**的说法。新架构简化成了两个线程，这是 Day7 会详细讲的内容，现在你只需要记住"JS 和 UI 是分开的"这个核心直觉。

## 五、新旧架构：先记住一个比喻就够了

旧架构（2015-2024）和新架构（2024 起默认）的区别，一句话总结：

> **旧架构用"异步消息队列"通信，新架构用"JSI 同步直连"通信。**

旧架构下，JS 和原生之间每次通信都要"写纸条 → 排队 → 送到 → 执行 → 写回纸条 → 传回来"——这个流程导致了一些你在 Web 上不会碰到的"反直觉"问题：

| 你在 Web 里的直觉 | 旧架构 RN 的现实 | 为什么 |
|---|---|---|
| `getBoundingClientRect()` 同步返回尺寸 | `measure()` 必须用**回调**，不能同步返回 | 跨线程要排队传消息，没法同步拿结果 |
| 改了 style 屏幕立刻更新 | 有时有轻微延迟 | 消息要排队过 Bridge |
| `useLayoutEffect` 在 paint 前同步执行 | 语义不能完全保证 | UI 更新要异步过 Bridge，commit 时机不精确 |
| 列表滚动流畅 | 复杂列表有时掉帧 | 每帧的 UI 更新都要过 Bridge 通信 |

新架构用 JSI 直连后，这些问题被从根源上解决了——**同步布局读取、更精确的 `useLayoutEffect` 语义、支持 React 18 并发特性**。这也是为什么 RN 团队花了 8 年时间做这次大重构。

**但是**——注意这个"但是"——对你写业务代码来说，新旧架构的切换基本无感：你的 `useState`、`<View>`、`<FlatList>` 写法完全不变。真正需要关心新旧架构差异的是**写原生模块/原生组件的库作者**。

## 六、Metro：RN 的 Webpack

你在 Web 用 Webpack（或 Vite）做打包，RN 用的是 **Metro**——同样是打包工具，角色基本一样：把你的 JS/TS 源码和依赖打包成一个 bundle 文件，塞进 App 里。

Metro 的三阶段（Resolution 解析依赖 → Transformation 转译 → Serialization 输出 bundle），你可以类比 Webpack 的"构建依赖图 → loader 转换 → 输出"——心智模型是同构的，不用当新概念学。具体差异留到 Day17 打包发布篇再讲。

## 七、学习地图：这 20 天你会学什么

你现在有了 RN 的直觉地图，接下来 20 天的路线：

| 阶段 | Day | 你会学到什么 | 对应你开发中的什么场景 |
|---|---|---|---|
| 建立直觉 | D1-D3 | RN 全貌、代码到像素的链路、新旧架构对开发者的实际影响 | "我写的 RN 代码到底在干嘛" |
| 源码核心 | D4-D10 | JSI、Hermes、Fabric、RuntimeScheduler、Yoga、TurboModules | "面试被问 RN 原理时怎么答" |
| 串讲收尾 | D11 | 全景对比 + 面试口述稿 | "能不能给别人讲清楚" |
| 实战开发 | D12-D17 | 导航、状态管理、原生模块、性能优化、打包发布 | "实际做 RN 项目要会什么" |
| 综合项目 | D18-D20 | 手写 mini-bridge 或 mini-diff 复刻 | "源码理解是否真内化了" |

## 八、我之前以为…其实是…

1. **我之前以为**学 RN 要重新学一套 React，**其实是**React 的组件/Hooks/Reconciler 原样复用，变的只是"最终渲染成什么"——从 DOM 变成原生 View。
2. **我之前以为**"新旧架构"是个很大的开发层差异，**其实是**对纯 JS 业务代码几乎无感，真正受影响的是写原生模块/组件的库作者。
3. **我之前以为** RN 的线程模型和 Web 一样是单线程，**其实是**JS 线程和 UI 线程是分开的——这是移动端"不能让 JS 卡死整个 UI"的设计决策。

## 九、验收清单

- [ ] 能说清"RN 改变了什么、没改变什么"（React 机制没变，渲染目标从 DOM 变成原生 View）
- [ ] 能说出 Web 的 `<div>` 对应 RN 的什么（`<View>`），`<p>` 对应什么（`<Text>`）
- [ ] 能用一句话解释"旧架构用异步消息队列通信，新架构用 JSI 同步直连"
- [ ] 能说出 RN 为什么要把 JS 和 UI 分到不同线程
- [ ] 大致知道这 20 天会学什么（看了学习地图表）

## 十、Day 2 预告

明天换一个视角理解同一个系统：**从你写一行 `<View style={{flex:1}}>` 开始，跟踪它一路变成屏幕上的原生矩形，中间经过了哪些环节**。用这条"代码到像素"的完整链路，自然地把 Bridge/JSI/Shadow Tree/Yoga 这些概念串起来——不再是抽象名词，而是链路上的一个个站点。

**预读问题**：
1. 在 Web 里，你写 `<div style={{padding:10}}>`，浏览器是怎么算出这个 div 最终位置的？RN 里没有浏览器，谁来算这个布局？
2. 你觉得"JS 里的 style 对象"和"原生 View 的最终样式"之间，需要经过几步转换？
