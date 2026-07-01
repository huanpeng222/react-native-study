# Day 6 · Fabric 渲染器总览：Shadow Tree + 渲染管线三阶段 Render/Commit/Mount

> 类型：源码 | 源码依据：`reactnative.dev/architecture/fabric-renderer`、`reactnative.dev/architecture/render-pipeline`（React Native 官方架构文档）

## 入场自测题

1. React 的 Reconciler（Fiber）在 RN 里还在跑吗，还是被 Fabric 完全取代了？
2. "不可变的 Shadow Tree"和"多版本共存"之间是什么关系？

---

## 一、Fabric 是什么：不是"新的 Reconciler"，是"新的渲染系统"

官方定义：**Fabric 是 React Native 新的渲染系统（rendering system），是旧渲染系统的概念性演进**。核心原则：把更多渲染逻辑统一到 C++ 层，改善与宿主平台的互操作性，解锁新能力。开发始于 2018 年，2021 年 Facebook App 已用新渲染器承载生产环境。

**关键澄清（纠正常见误传）**：Fabric 不是重写了 React 的 Reconciler（Fiber diff 算法）。React 层的组件树协调（Element → Fiber → 归约）**仍然是你在 react-source-study 里学的那套 Reconciler**，Fabric 是**Reconciler 下游**——它接管的是"Reconciler 产出的更新，如何最终变成屏幕上的原生像素"这条链路。

## 二、渲染管线三阶段：Render → Commit → Mount

官方文档明确：渲染管线分三个阶段，这个流程对**初始渲染**和**状态更新**都适用。

### 阶段 1：Render（渲染）

**职责**：把 JS 里的 React Element Tree 转换成 C++ 里的 **React Shadow Tree**。

- React 递归地把你写的 `<MyComponent />` 归约（reduce）为终态的 **React Host Component**（比如 `<View>`、`<Text>`）——**只有 Host Component 才会创建对应的 Shadow Node**，自定义组件（Composite Component）本身没有对应的 Shadow Node。
  - 举例：`<MyComponent>` 内部渲染出一个 `<View>`，最终 Shadow Tree 里只有 `ViewShadowNode`，**永远不存在直接代表 `<MyComponent>` 的 Shadow Node**。
- **线程与不可变性**：这一阶段同步执行、线程安全，通常发生在 JS 线程。**React Shadow Tree 是不可变的（immutable）**：任何更新都要创建一棵新树，不能直接改旧树。
- **关键连接点**：React Fiber 通过 JSI 持有一个指向对应 C++ React Shadow Node 的指针——**这就是 Day1 认知纠正里提到的"Fiber 树和 Shadow Tree 通过 JSI 建立指针关联"的具体机制**。

### 阶段 2：Commit（提交）

包含两个子操作：

**① Layout Calculation（布局计算）**：计算每个 Shadow Node 的位置和尺寸。在 React Native 里，这一步会调用 **Yoga** 完成计算（Day9 细讲）。特殊情况：`Text`、`TextInput` 等组件的布局计算依赖宿主平台，Yoga 会回调宿主平台定义的测量函数。

**② Tree Promotion（树提升）**：把刚生成的新 Shadow Tree 提升为"下一棵树（next tree）"，等待在 UI 线程的下一个 tick 挂载。

**线程特性**：这两个操作**异步执行在后台线程**。

### 阶段 3：Mount（挂载）

**职责**：把带有布局结果的 Shadow Tree 转换成 **Host View Tree**，渲染出屏幕上真实的像素。分三步：

**① Tree Diffing（树差异计算）**：**完全在 C++ 层**计算"上一次渲染的树"和"下一棵树"之间的差异，产出一份原子级 mutation 操作列表（`createView`、`updateView`、`removeView`、`deleteView` 等）。这一步同时执行 **View Flattening（视图扁平化）**，避免创建不必要的 Host View。

**② Tree Promotion（再次提升）**：把"下一棵树"原子地提升为"已渲染树"，供下一次 Mount 阶段做 diff 基准。

**③ View Mounting（视图挂载）**：把上面算出的原子 mutation 操作应用到真实的宿主 View 上——这一步执行在宿主平台的 **UI 线程**。平台实例：Android 对应 `android.view.ViewGroup`/`TextView`，iOS 对应 `UIView`（文本渲染额外调用 `NSLayoutManager`）。

**规模数据（官方文档给出的真实量级）**：一棵 React Shadow Tree 通常有 **600-1000 个节点**（View Flattening 前），扁平化后降到约 **200 个节点**——这说明 View Flattening 在真实业务规模下的收益非常显著，不是锦上添花的小优化。

## 三、关于"Fabric 复用 Fiber diff 算法"这个说法的精确澄清

这是 RN 学习者极易搞混的一点，务必精确：

- **React 层（JS，Fiber/Reconciler）**：负责 Element Tree 的协调（归约、结构共享）。状态更新时，React **只会克隆需要更新的 Element**（props/style/children 变化的节点），其余节点在新旧树间**结构共享**——这套克隆机制发生在 React 侧，服务于生成新的 Shadow Tree。
- **Fabric 层（C++，Mount 阶段的 Tree Diffing）**：**完全独立**的一套 diff——比较"上一次渲染树"和"下一棵树"，产出面向宿主 View 的原子 mutation 操作。

**结论**：这是两个不同层级、不同语言实现、职责也不同的比较过程，**不是同一套代码复用**，而是**流水线上下游协作关系**——Reconciler 的输出（新 Shadow Tree）是 C++ Tree Diffing 的输入。之前的 roadmap 类比表里"复用同一套 diff 算法"这个说法**不准确**，本日订正为"复用 Reconciler 的产出，但 diff 本身在 C++ 层独立实现"。

## 四、一个不经过 React 的特殊路径：C++ State Update

Fabric 还支持一种更新路径完全跳过 React——比如 `ScrollView` 的滚动偏移更新，可以直接在 C++ 层触发状态更新，**跳过整个 Render 阶段**（因为 React 没有参与）。这类更新可以源自任意线程，包括主线程。这也说明 Fabric 的 Commit/Mount 基础设施是**通用的**，不管更新是 React 触发还是纯 C++/宿主平台触发，走的是同一套 Commit/Mount 流程。

## 五、我之前以为…其实是…

1. **我之前以为** Fabric "复用了 React Fiber 的 diff 算法"，**其实是**Fabric 在 Mount 阶段的 Tree Diffing 是完全独立的 C++ 实现，只是消费 Reconciler 产出的新 Shadow Tree 作为输入——这是本日最重要的一条订正，roadmap.md 已同步修正。
2. **我之前以为**自定义组件（Composite Component）也会在 Shadow Tree 里有一个对应节点，**其实是**只有 Host Component（`View`/`Text` 等）才会创建 Shadow Node，自定义组件只是"归约过程中的一层逻辑"，不留下渲染树痕迹。
3. **我之前以为** Layout Calculation 和 Tree Diffing 是同一个阶段的事，**其实是**它们分属 Commit 和 Mount 两个不同阶段，且执行的线程也不一样（Commit 异步在后台线程，Mount 的最终挂载步骤在 UI 线程）。

## 六、验收清单

- [ ] 能画出 Render → Commit → Mount 三阶段的流程图，标出每阶段的输入输出
- [ ] 能说清 Fiber 树和 Shadow Tree 通过什么机制建立关联（JSI 指针）
- [ ] 能精确说出"Fabric diff"和"Fiber diff"的层级差异，不再混用
- [ ] 记得 600-1000 → ~200 节点这个 View Flattening 量级数据

## 七、Day 7 预告

Day7 深入 Fabric 的两个细节：**View Flattening 具体怎么判定"可以扁平化"**，以及**Fabric 和 RuntimeScheduler/React Fiber 之间"谁触发谁"的完整链路图**——把 Day1-6 的知识串成一张端到端的更新流程图。

**预读问题**：
1. 什么样的 View 会被"扁平化"掉，什么样的不会？（提示：想想 `onPress`、`style` 这类会不会成为阻碍）
2. 一次 `setState` 从 JS 触发，到屏幕像素变化，完整链路经过了哪几个我们学过的组件？
