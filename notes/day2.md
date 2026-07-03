# Day 2 · 从一行代码到屏幕像素——RN 渲染链路全景

> 类型：建立链路直觉 | 承接 Day1"RN = React + 原生渲染目标"
> 本篇用一条完整链路把概念串起来，不堆源码路径，目标是让你"看到全局"再逐站拆解

## 入场自测题（基于 Day1 学到的直觉）

1. 你写 `<View style={{flex:1}}>`，到屏幕上出现一个原生矩形，中间你觉得需要经过几步？
2. 在 Web 里浏览器自己会算 Flexbox 布局。RN 没有浏览器，谁来算？
3. 你觉得 JS 里的 `style={{backgroundColor:'red'}}` 这个对象，是怎么变成原生 View 的红色背景的？

---

## 一、先看全链路地图（一张图记住全貌）

你写一行代码，到屏幕上出现像素，RN 内部走了一条这样的链路：

```
你写的代码              JS 层                          C++ 层                    原生层
─────────────────────────────────────────────────────────────────────────────────────────
<View style={{flex:1}}>  → React Element → Fiber → Shadow Tree → Yoga算布局 → 原生View
                        （你已经学过的）    （新概念）   （新概念）   （新概念）
```

拆成 5 个站点：

| 站点 | 发生了什么 | 你在 react-source-study 学过吗 |
|---|---|---|
| ① JSX → React Element | `React.createElement` 产出元素对象 | ✅ 学过，完全一样 |
| ② Element → Fiber | Reconciler 构建/更新 Fiber 树 | ✅ 学过，完全一样 |
| ③ Fiber → Shadow Tree | Fiber 通过 JSI 在 C++ 层创建对应的 Shadow Node | ❌ RN 独有，新概念 |
| ④ Shadow Tree → Yoga 算布局 | Yoga 根据 Flexbox 规则算出每个节点的 x/y/width/height | ❌ RN 独有（Web 里是浏览器自己算的） |
| ⑤ 布局结果 → 原生 View | 把计算好的样式和布局应用到真实的 UIView/android.view.View | ❌ RN 独有（Web 里是浏览器操作 DOM） |

**核心发现**：站点 ①②你在 react-source-study 已经系统学过了——Element 怎么生成、Fiber 怎么 diff、Reconciler 怎么工作，这些在 RN 里**完全一样**。RN 真正"多出来"的是 ③④⑤——因为渲染目标从 DOM 换成了原生 View，中间需要多走几步。

## 二、逐站拆解：每一步在干嘛

### 站点 ①②：JSX → Element → Fiber（你已经会的，快速过）

你写 `<View style={{flex:1}}>`，Babel/SWC 会把它转成 `React.createElement(View, {style:{flex:1}})`，产出一个 React Element 对象。Reconciler 拿到这个 Element，创建或更新对应的 Fiber 节点。

这部分和你在 Web 里写的 React **完全一样**——同样的 Fiber 树、同样的 diff 算法、同样的 Hooks 调度。Day1 已经说过：RN 没有重新发明 React。

### 站点 ③：Fiber → Shadow Tree（RN 多出来的第一层）

在 Web 里，Fiber 节点直接持有一个 DOM 节点的引用——commit 阶段直接操作 DOM（`domElement.style.color = 'red'`）。

在 RN 里，DOM 不存在了。Fiber 节点要操作的是原生 View，但 JS 不能直接碰原生对象。所以 RN 在 C++ 层维护了一棵 **Shadow Tree（影子树）**——每个 Fiber 节点在 Shadow Tree 里有一个对应的 **Shadow Node**。

**Shadow Tree 是什么**：你可以把它理解成"C++ 层的一份渲染指令草稿"——它记录了"要创建什么类型的原生组件、什么样式、什么子节点结构"，但还**没有真正创建原生 View**。就像建筑图纸和实际建筑的关系：Shadow Tree 是图纸，原生 View 是按图纸盖出来的楼。

**Fiber 和 Shadow Node 怎么关联的**：通过 Day1 提到的 JSI——Fiber 在 JS 层持有一个指向 C++ Shadow Node 的指针（JSI 让 JS 能直接持有 C++ 对象引用，回顾 Day1 的"直连电话线"比喻）。

> ⚠️ 常见误解纠正：Fiber 树和 Shadow Tree **不是同一棵树**。Fiber 树在 JS 层，Shadow Tree 在 C++ 层，两者通过 JSI 指针一一对应。这是面试容易搞混的点，Day6 会深入讲。

### 站点 ④：Yoga 算布局（RN 多出来的第二层）

在 Web 里，你写了 `flex:1`、`margin:10`，**浏览器自己**会用内置的布局引擎算出每个元素的位置和尺寸。你不需要关心"谁来算布局"。

RN 没有浏览器，原生平台（iOS 的 AutoLayout、Android 的 Measure/Layout）各自的布局系统又不兼容。所以 RN 引入了一个独立的 C++ 布局引擎——**Yoga**——用同一套 Flexbox 算法在所有平台上算出一致的布局结果。

**Yoga 的角色**：拿到 Shadow Tree（记录了每个节点的 Flexbox 样式），根据 Flexbox 规则算出每个节点的 `(x, y, width, height)`，写回 Shadow Node。

**类比你熟的 Web**：Yoga 就是 RN 版的"浏览器布局引擎"——Web 里你从来不用想"谁来算布局"，因为浏览器自带了；RN 里没有浏览器，所以得自己带一个（就是 Yoga）。

> 一个你会踩的坑：RN 的 Flexbox 默认值和 Web CSS **不完全一样**（比如 `flexDirection` 默认是 `column` 不是 `row`）。这些差异 Day9 会详细列，现在先知道"有差异"就行。

### 站点 ⑤：布局结果 → 原生 View（RN 多出来的第三层）

Shadow Tree 有了布局结果后，最后一步是把"图纸"变成"实际的楼"：

- 比较新旧 Shadow Tree 的差异（哪些节点新增了、删除了、样式变了）；
- 产出一组原子操作：`createView`、`updateView`、`removeView`；
- 在 UI 线程上，把这些操作应用到真实的原生 View——创建 `UIView`/`android.view.View`、设置 frame、设置 backgroundColor、添加到父 View。

到这一步，屏幕上才真正出现了像素。

## 三、把整条链路用一张图记住

```
┌──────────────────────────────────────────────────────┐
│  JS 线程                                                │
│  ┌─────────┐    ┌─────────┐    ┌──────────────┐       │
│  │  你的JSX  │ → │ Element │ → │  Fiber 树     │       │
│  └─────────┘    └─────────┘    └──────┬───────┘       │
│                                      │ JSI 指针        │
└──────────────────────────────────────┼───────────────┘
                                       ↓
┌──────────────────────────────────────┼───────────────┐
│  C++ 层（跨线程）                      ↓               │
│  ┌──────────────────────────────────────────┐         │
│  │  Shadow Tree（图纸）                      │         │
│  │  → Yoga 算布局（算出 x/y/w/h）           │         │
│  │  → Diff 新旧树（产出 createView/updateView）│         │
│  └──────────────────┬───────────────────────┘         │
└─────────────────────┼─────────────────────────────────┘
                      ↓
┌─────────────────────┼─────────────────────────────────┐
│  UI 线程             ↓                                  │
│  ┌──────────────────────────────────────────┐         │
│  │  原生 View Tree                           │         │
│  │  → UIView / android.view.View             │         │
│  │  → 屏幕像素                                │         │
│  └──────────────────────────────────────────┘         │
└────────────────────────────────────────────────────────┘
```

**这张图是你接下来 10 天源码学习的"导航地图"**：
- Day4（JSI）讲的是图里"JSI 指针"那个箭头——JS 怎么拿到 C++ 对象引用
- Day6-7（Fabric）讲的是"Shadow Tree + Diff"那整块——新渲染管线的三阶段
- Day9（Yoga）讲的是"算布局"那一步——Flexbox 算法
- Day5（Hermes）讲的是最左边的 JS 线程跑在什么引擎上
- Day8（RuntimeScheduler）讲的是这条链路"什么时候触发、按什么优先级跑"

## 四、新旧架构在这条链路上的差异在哪

用这条链路看新旧架构的差异，比看"四大件技术名词"直观多了：

**旧架构**：站点③④⑤之间，JS 和 C++/原生层的通信要走 **Bridge（异步消息队列）**——每次传信息都要"写纸条→排队→送→执行→写回纸条→传回"。链路里有些步骤是异步的，导致：
- 站点④的布局结果不能同步返回给 JS（`measure()` 要用回调）；
- 站点⑤的 UI 更新有延迟，`useLayoutEffect` 语义不精确；
- 高频更新（动画、滚动）时消息队列成为瓶颈。

**新架构**：用 **JSI** 把 JS 和 C++ 直连——站点②③之间的"Fiber→Shadow Node"关联变成了同步指针引用，不再走消息队列。站点④⑤的布局和挂载也变成了 Fabric 的同步渲染管线。整条链路的"异步卡点"被消除了。

**对你写代码的影响**（这是 Day3 会详细展开的内容）：新架构下，`measure()` 可以同步返回了、`useLayoutEffect` 语义和 Web 对齐了、React 18 的 `useTransition`/`Suspense` 能真正生效了。

## 五、一个容易搞混的澄清："Fabric 的 diff" ≠ "Fiber 的 diff"

这条链路上有**两个**"diff"过程，初学者很容易混成一个：

1. **Fiber 的 diff**（站点②，JS 层）：React Reconciler 比较新旧 Fiber 树，决定哪些节点要更新——**这就是你在 react-source-study 学的那套 diff 算法，RN 里完全一样**。
2. **Shadow Tree 的 diff**（站点⑤，C++ 层）：Fabric 比较"上一次渲染的 Shadow Tree"和"新的 Shadow Tree"，产出面向原生 View 的原子操作（createView/updateView）——**这是 RN 独有的，和 Fiber diff 是两套独立实现**。

两者的关系：**Fiber diff 的输出（新 Shadow Tree）是 Shadow Tree diff 的输入**。它们是流水线上下游，不是同一套代码。

这个点 Day6 会用官方文档原文再确认一次，现在先记住"有两个 diff，不是同一个"。

## 六、我之前以为…其实是…

1. **我之前以为** RN 里只有一套 diff（就是 React 的 Fiber diff），**其实是**链路上有两个 diff：JS 层的 Fiber diff（你学过的）和 C++ 层的 Shadow Tree diff（RN 独有的），是流水线上下游关系。
2. **我之前以为**布局计算是"原生平台自己做的"（iOS 用 AutoLayout，Android 用自己的），**其实是**RN 用了一个跨平台统一的 C++ 布局引擎 Yoga 来算——因为原生平台布局系统互不兼容，必须统一。
3. **我之前以为** Shadow Tree 和 Fiber 树是同一个东西的两种叫法，**其实是**Fiber 树在 JS 层，Shadow Tree 在 C++ 层，通过 JSI 指针一一对应——是两棵树。

## 七、验收清单

- [ ] 能画出"JSX → Element → Fiber → Shadow Tree → Yoga → 原生 View"的完整链路
- [ ] 能说出哪些站点是你已经学过的（①②），哪些是 RN 独有的（③④⑤）
- [ ] 能用一句话解释 Shadow Tree 是什么（"C++ 层的渲染图纸"）
- [ ] 能说出 Yoga 在链路里的角色（"RN 版的浏览器布局引擎"）
- [ ] 知道链路上有两个 diff，且不是同一套代码

## 八、Day 3 预告

Day1-2 建立了 RN 的直觉地图和链路全貌。Day3 换到**开发者视角**：新旧架构对你实际写代码到底有什么影响？哪些 Web 直觉在旧架构 RN 里会踩坑、新架构修复了哪些？用一个"踩坑对照表"讲清楚，然后给新旧架构的核心差异做一个面试能背的总结。

**预读问题**：
1. 你在 Web 里用 `useLayoutEffect` 做过什么？你觉得它在 RN 里能完全对齐 Web 语义吗？
2. 如果让你给一个从 Web 转 RN 的开发者列"最容易踩的 3 个坑"，你会列什么？
