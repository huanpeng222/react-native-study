# Day 1 · RN 整体架构总览：新旧架构对比 + 三线程模型 + Metro 打包三阶段

> 类型：源码 | 前置：已掌握 React 源码 Fiber/Reconciler/Hooks/Lane（react-source-study Day1-15+）
> 源码依据：`reactnative.dev/docs/the-new-architecture/why`、`reactnative.dev/blog/2024/10/23/the-new-architecture-is-here`、`metrobundler.dev/docs/concepts`

## 入场自测题（先自己想，不查资料）

1. RN 和纯 Web React 最大的运行时差异是什么？（提示：宿主环境）
2. 你听说过"新架构""旧架构"，猜猜它们各自的关键词是什么？
3. Metro 和 Webpack 都是打包工具，你觉得它们的角色一样吗？

---

## 一、RN 是什么：一句话定位

React Native 让你用 React 的组件模型写 UI，但**最终渲染目标不是 DOM，而是原生 View**（iOS 的 `UIView`，Android 的 `android.view.View`）。

React 负责的部分（Element → Fiber → Reconciler → commit 副作用调度）在 RN 里**基本原样复用**——这是你之前学 React 源码没有白学的地方。RN 要解决的是另一个问题：**JS 世界和 Native 世界之间怎么通信、怎么协调渲染**。这条通信链路，就是新旧架构最大的分野。

## 二、旧架构（Legacy / "Paper"）：三线程 + Bridge

旧架构下 RN 天然是三线程模型：

| 线程 | 职责 |
|---|---|
| **JS Thread** | 运行 React 应用逻辑，执行 Reconciler，产出更新指令 |
| **Native/Shadow Thread** | 接收 JS 的布局指令，用 Yoga 计算布局 |
| **UI/Main Thread** | 真正操作原生 View，绘制到屏幕 |

三个线程之间**不能直接调用对方**，只能通过一个叫 **Bridge** 的异步消息通道通信：JS 侧把调用（模块名、方法名、参数）序列化成 JSON，塞进消息队列，批量发给 Native；Native 执行完，同样序列化结果，异步发回 JS。

这个设计的好处很直接：**主线程永远不会被 JS 计算阻塞**——JS 卡死了，UI 至少还能滚动。但代价也很直接：
- 每次跨线程调用都要经过"序列化 → 排队 → 反序列化"，高频调用（比如逐帧动画）开销很大；
- JS 无法**同步**读取 Native 的布局信息（比如 `measure()` 必须走回调），导致一些场景会出现"先渲染一次、量完尺寸再更新一次"的视觉跳动；
- Native 侧的 UI 树是**可变（mutable）**的单一实例，只能原地改，无法支持"多版本渲染树并存"，这正是 React 18 并发特性（Suspense、useTransition）在旧架构下无法真正落地的根本原因。

> **认知纠正预埋**：不要把"Bridge"想象成一根管道，它准确的名字应该是"异步消息队列"——下一天你会看到它在源码里就是 `MessageQueue` 这个类。

## 三、新架构（New Architecture）：四大件替换 Bridge

新架构不是"优化 Bridge"，而是**整个换掉通信方式**，官方博客 *New Architecture is here*（2024-10-23）明确给出四个核心重构点，我们接下来 10 天会逐个吃透：

| 新组件 | 替换的旧组件 | 一句话职责 |
|---|---|---|
| **JSI**（JavaScript Interface） | Bridge/MessageQueue | C++ 层接口，让 JS 直接同步调用 C++ 对象和函数，不再需要序列化 |
| **Fabric** | 旧渲染器（Paper：`UIManager` → `Shadow Tree(mutable)` → Native View Tree） | 新渲染管线，Shadow Tree 变成 C++ 层不可变、可多版本共存的树 |
| **TurboModules** | `NativeModules`（旧原生模块系统） | 原生模块按需懒加载，且用 Codegen 生成类型安全的绑定代码 |
| **RuntimeScheduler** | 无直接对应（旧架构没有这层） | 让原生平台参与 JS runtime 的任务调度，对齐浏览器 Event Loop 语义，支撑 React 并发特性 |

关键认知：**JSI 是基石**，Fabric 和 TurboModules 都建立在 JSI 提供的"JS 直连 C++"能力之上；RuntimeScheduler 解决的是"JS 和 Native 谁都不知道对方在干什么"的调度盲区问题。

## 四、Metro：RN 的打包器

Metro 是 RN 官方打包工具（不是 Webpack，虽然作用类似）。官方文档定义打包分三个阶段：

1. **Resolution（解析）**：从入口文件开始，用 resolver 递归找出所有依赖，构建一张模块依赖图。
2. **Transformation（转换）**：每个模块经过 transformer 转换成目标平台能理解的格式（转译 JSX/TS 等），**多核并行执行**。
3. **Serialization（序列化）**：所有模块转换完后，由 serializer 把它们合并成一个或多个 bundle 文件。

Metro 产出的 bundle 就是最终塞进 App 的 JS 代码。如果你开启了 Hermes 引擎（Day5 细讲），这个 bundle 还会被 Hermes 编译器进一步编译成字节码，而不是直接以源码形式跑在手机上。

**类比 React 源码学习经验**：Metro 的三阶段和 Webpack 的"依赖图构建 → loader 转换 → 输出打包"思路是同构的，如果你熟悉 Webpack 心智模型，迁移成本很低——这是工程经验类比，不是官方文档明文对照。

## 五、我之前以为…其实是…（本日认知纠正，共 3 条）

1. **我之前以为**新架构只是"优化了一下 Bridge 的性能"，**其实是**直接废弃了整个异步消息桥接模式，JS 和 Native 现在可以同步互调。
2. **我之前以为**RN 的渲染树和 React 的 Fiber 树是一回事，**其实是**Fiber 树仍在 JS 层由 Reconciler 维护，而 Shadow Tree 是 C++ 层的另一棵树，两者通过 JSI 建立指针关联——具体机制 Day6-7 细讲。
3. **我之前以为**Metro 只是"RN 专用的 Webpack"，**其实是**它的三阶段模型（Resolution/Transformation/Serialization）是独立设计的，且默认输出单一 bundle，与 Webpack 的 chunk 分包策略有明显差异（这条留到 Day17 打包发布篇细化）。

## 六、验收清单

- [ ] 能说清旧架构三线程各自的职责
- [ ] 能说清 Bridge 通信为什么必须异步、必须序列化
- [ ] 能列出新架构四大件，并说出各自替换的旧组件
- [ ] 能说出 Metro 三阶段名称和顺序

## 七、Day 2 预告

明天深入旧架构的通信细节：**Bridge 到底怎么把一次 `NativeModules.SomeModule.someMethod()` 调用，从 JS 变成 Native 真正执行的**？我们会看 `MessageQueue.js` 的真实源码路径（`packages/react-native/Libraries/BatchedBridge/MessageQueue.js`），拆解序列化协议和批处理机制。

**预读问题**：
1. 如果 JS 侧连续调用 5 个原生方法，Bridge 是每调一次就发一次消息，还是攒起来一起发？
2. 原生方法的返回值，是"同步返回"还是"回调返回"？为什么？
3. `NativeModules.XXX.method()` 这行代码背后，`XXX` 对象是提前生成好的，还是运行时动态拼出来的？
