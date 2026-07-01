# Day 14 · 实战三：自定义 Fabric Native Component

> 类型：实战 | 承接 Day10 Codegen 目录结构中 `jni/react/renderer/components/<组件名>/` 的生成物（`ComponentDescriptors`/`Props`/`EventEmitters`/`ShadowNodes`/`States`）

## 入场自测题

1. TurboModule 是"调一次方法拿一次结果"，Fabric Component 是持续存在的 UI 实例，这个本质差异会导致 spec 写法有什么不同？
2. Props 从 JS 传到原生 View，中间要经过 Day6 学的哪个阶段？

---

## 一、Fabric Component 与 TurboModule 的本质差异

TurboModule 建模的是"**一次性方法调用**"（哪怕是异步 Promise，本质也是请求-响应）。Fabric Component 建模的是"**一个持续存在、要被渲染到屏幕上、有生命周期的 UI 节点**"——它必须：
- 有 Props（初始渲染和后续更新都要传）；
- 可能有 State（组件内部维护、不完全由 JS 驱动的状态，比如 ScrollView 的滚动位置——回顾 Day7 提到的"C++ State Update"跳过 Render 阶段的场景，Fabric Component 的 State 正是这条路径的典型使用者）；
- 可能有 EventEmitter（原生侧发生的事件要通知回 JS，比如"地图缩放完成"）；
- 必须接入 Day6-7 学的 Render → Commit → Mount 渲染管线——它对应的是一个真实的 **Shadow Node**，参与 Yoga 布局计算、参与 Tree Diffing。

## 二、Spec 命名与生成物对应关系（回顾 Day10）

- Spec 文件命名：`<ComponentName>NativeComponent.ts`（后缀 `NativeComponent`）；
- Codegen 据此生成（Day10 已列出目录）：
  - `Props.h/.cpp`：对应 spec 里声明的 props 类型，生成 C++ struct；
  - `ShadowNodes.h/.cpp`：这个组件对应的 Shadow Node 类定义，接入 Day6 讲的渲染管线；
  - `EventEmitters.h/.cpp`：原生向 JS 发事件的接口；
  - `States.h/.cpp`：组件的原生 State（如果声明了）；
  - `ComponentDescriptors.h/.cpp`：把上面几个粘合起来，注册进 Fabric 的组件描述符表，供渲染管线识别"这是什么类型的组件、该怎么创建对应的 Shadow Node"。

## 三、Props 更新的路径（串联 Day6-7）

当 JS 侧给这个自定义组件传入新的 props（比如地图组件的 `zoomLevel` 变化），走的完全是 Day6-7 学的标准渲染管线：
1. Render 阶段：React 归约出新的 Element，Codegen 生成的 `Props` struct 承载新值，创建新的 Shadow Node；
2. Commit 阶段：Yoga 重新计算布局（如果 props 影响了尺寸）；
3. Mount 阶段：Tree Diffing 发现这个节点 props 变化，产出 `updateView` 操作；
4. View Mounting：在 UI 线程，把新 props 应用到真实的原生 View 实例上（这一步需要你在原生实现里写"收到新 props 时怎么更新原生 View"的逻辑，比如 iOS 的 `updateProps` 方法、Android 对应 ViewManager 的更新回调）。

## 四、动手实验任务（demos/day14/）

1. 选一个简单的自定义原生视图（建议：一个原生画一个圆形的 View，接受 `radius` 和 `color` 两个 prop——足够简单，能快速验证链路通不通）；
2. 写 `<YourComponent>NativeComponent.ts` spec，声明 props 类型；
3. 跑 Codegen，观察生成的 `Props.h`、`ShadowNodes.h` 等文件内容，**截图存进 demos/day14/screenshots/**；
4. 实现至少一个平台的原生渲染逻辑 + props 更新逻辑；
5. 在 JS 侧用这个组件，动态改 `radius`/`color`，验证原生视图能实时响应更新；
6. 真实记录：Props 类型声明踩过什么坑、原生侧收到 props 更新的回调时机是否符合预期。

## 五、我之前以为…其实是…（留空，等你实际做完组件后填写真实踩坑）

## 六、验收清单

- [ ] 理解 Fabric Component 和 TurboModule 的本质差异（持续 UI 实例 vs 一次性调用）
- [ ] 能说出 Props/State/EventEmitters/ShadowNodes 各自的生成物文件类型
- [ ] 成功创建一个最简自定义原生组件并跑通 props 动态更新
- [ ] `demos/day14/observations.md` 填入真实记录

## 七、Day 15 预告

Day15 起进入性能优化专题：先讲**列表虚拟化**原理（`FlashList`/`VirtualizedList`），理解"为什么长列表不能一次性渲染所有 item"，这跟你已经学过的 React 组件树规模（Day6 提到的"600-1000 节点"）有直接关系。

**预读问题**：如果一个列表有 10000 条数据，直接 `.map()` 渲染会发生什么？跟 Day6 学的渲染管线规模数据联系起来想。
