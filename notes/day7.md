# Day 7 · Fabric 细节：View Flattening 规则 + 新架构线程模型 + 端到端更新链路

> 类型：源码 | 源码依据：`reactnative.dev/architecture/view-flattening`、`reactnative.dev/architecture/threading-model`

## 入场自测题

1. 什么样的 View 会被扁平化，什么样的不会？
2. 新架构下到底是几个线程？和 Day1 学的旧架构三线程模型一样吗？

---

## 一、View Flattening：合并"只影响布局、不渲染任何东西"的节点

React 的组件模型天然鼓励"用组合拆分小组件"，但这会导致 React Element Tree 很深，其中**大量节点只是为了控制布局（margin/padding等），自己不渲染任何视觉内容**。官方文档把这类节点称为 **"Layout-Only" Nodes**。

官方举的例子：

```jsx
function MyComponent() {
  return (
    <View>                          {/* ReactAppComponent */}
      <View style={{margin: 10}}>   {/* ContainerComponent —— Layout-Only */}
        <View style={{margin: 10}}> {/* TitleComponent —— Layout-Only */}
          <Image {...} />
          <Text {...}>This is a title</Text>
        </View>
      </View>
    </View>
  );
}
```

如果每个 React Element 都严格 1:1 对应一个原生 View，这里就会产生 4 层原生 View 嵌套，而中间两层（Container/Title）**只贡献了一个 `margin: 10`**，没有任何自己的视觉内容。

**View Flattening 做的事**：把这类 Layout-Only 节点的样式（`margin`、`padding`、`backgroundColor`、`opacity` 等）**合并到父节点**，直接省掉这两层节点对应的原生 View 创建。合并后，上面 4 层结构最终只创建 1-2 个真实的原生 View。

**关键实现细节**：
- 这个算法**内置在 Mount 阶段的 Diffing 步骤里**，不是"先建完整树再额外扫一遍去优化"，所以**不会额外消耗 CPU 周期**去做这个扁平化判断；
- 完全用 **C++ 实现**，所有平台默认共享同样的优化收益（不像旧架构下 View Flattening 曾经是 Android 专属的性能补丁——回顾 Day6 提到的官方描述"originally a performance solution for Android"）；
- 用户视角**没有任何视觉差异**——扁平化前后渲染结果完全一致，纯粹是内部实现优化。

## 二、新架构线程模型：只有两个线程，不是三个！（重要订正）

**这是本日最重要的一条订正**：Day1 讲的"三线程模型（JS/Native-Shadow/UI）"是**旧架构**的描述。新架构官方文档明确：

> "The renderer uses two different threads: **UI thread**（也叫 main）和 **JavaScript thread**。"

- **UI Thread**：唯一能操作宿主 View 的线程；
- **JavaScript Thread**：React 的 Render 阶段和布局计算都在这里执行。

**线程安全的保证机制**：不是靠锁，而是靠**不可变数据结构**（C++ "const correctness" 特性强制）——每次更新都是创建/克隆新对象，而不是原地修改已有数据结构。这就是为什么框架能对外暴露"线程安全且同步"的 API 给 React 使用：因为底层数据结构天然不会被并发修改坏。

### 渲染管线的四种执行场景（官方列出）

| 场景 | 描述 |
|---|---|
| **Render in JS Thread** | 最常见场景，渲染管线大部分工作在 JS 线程完成 |
| **Render in the UI Thread** | 当 UI 线程上有高优先级事件时，渲染器可以**同步**在 UI 线程上执行完整渲染管线 |
| **默认/连续事件中断** | UI 线程上的低优先级事件可以中断正在进行的渲染阶段，中断后渲染继续在 JS 线程执行 |
| **离散事件中断** | UI 线程上的高优先级事件中断渲染阶段，渲染阶段转为**同步**在 UI 线程执行 |
| **C++ State Update** | 更新源自 UI 线程，**直接跳过 Render 阶段**（回顾 Day6） |

**认知冲击点**：渲染阶段不是"永远在 JS 线程"，遇到高优先级事件时，整个渲染管线可以**切到 UI 线程同步执行**——这正是 Day1 提到的"旧架构下 UI 无法及时响应紧急输入"问题的解法：新架构可以为紧急交互（如触摸响应）走一条同步、不排队的渲染路径。

## 三、端到端更新链路：把 Day1-7 串成一张图

一次 `setState` 触发的完整链路（新架构，正常优先级场景）：

```
[JS Thread]
setState 触发
  → React Reconciler 执行 Render 阶段（Fiber 归约）
  → 生成新的 React Shadow Tree（C++层，不可变）
  → Fiber 通过 JSI 持有新 Shadow Node 的指针
        ↓
[后台线程，异步]
Commit 阶段
  → Layout Calculation：调用 Yoga 计算布局（Day9）
  → Tree Promotion：新树提升为 "next tree"
        ↓
[UI Thread，下一个 tick]
Mount 阶段
  → Tree Diffing（C++，含 View Flattening）：算出 mutation 操作列表
  → Tree Promotion：next tree → 已渲染树
  → View Mounting：把 mutation 应用到真实原生 View，屏幕像素更新
```

RuntimeScheduler（Day8）负责协调"这次更新该在什么优先级下、什么线程上跑这条链路"；TurboModules（Day10）是另一条独立链路，服务于"JS 主动调用原生能力"而不是"渲染更新"。

## 四、我之前以为…其实是…

1. **我之前以为**新架构沿用了旧架构的三线程模型（只是把 Bridge 换成了 JSI），**其实是**新架构把线程模型简化成了两个：JS Thread + UI Thread，旧架构里的"Shadow Thread"这个独立线程角色不再存在（布局计算被整合进了 Commit 阶段的异步流程里，不需要单独一条常驻线程）。
2. **我之前以为**渲染阶段永远发生在 JS 线程，**其实是**遇到高优先级/离散事件时，整个 Render 阶段可以被同步切到 UI 线程执行，用来保证紧急交互的即时响应。
3. **我之前以为** View Flattening 是"渲染完之后再做的一次额外优化扫描"，**其实是**它内置在 Mount 阶段的 Diffing 步骤里同步完成，不产生额外的 CPU 开销。

## 五、验收清单

- [ ] 能准确说出新架构是两个线程还是三个线程，并说清楚旧架构三线程模型少了哪个角色
- [ ] 能举例说明什么是"Layout-Only" Node
- [ ] 能说出 View Flattening 考虑的样式属性类别（margin/padding/backgroundColor/opacity 等）
- [ ] 能背出四种渲染执行场景的名称和区别
- [ ] 能完整口述一次 setState 从触发到上屏的端到端链路

## 六、Day 8 预告

Day8 深入 **RuntimeScheduler**：它具体怎么实现"原生平台参与 JS 任务调度"，两种驱动 Event Loop 的方式（异步任务队列 vs 原生同步触发）分别对应什么场景。

**预读问题**：
1. 浏览器的 Event Loop 靠什么统一调度 JS 任务和渲染？RN 没有浏览器，怎么模拟出等价的东西？
2. `unstable_scheduleCallback` 这种带 `unstable_` 前缀的 API，你在 React 源码学习阶段见过吗？它和 RuntimeScheduler 是什么关系？
