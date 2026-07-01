# Day 12 · 实战一：React Navigation 源码简读 + 状态管理库在 RN 的适配

> 类型：实战 | 本日为工程实践导览，不承诺逐行源码级精确度；涉及具体 API 行为请以你实际安装的库版本文档为准，动手验证优先于记忆本文结论。

## 入场自测题

1. React Navigation 的路由切换，本质上是不是也走了一次 React 组件树的 diff？
2. Redux/Zustand 这类状态库在 RN 里跟 Web 端用法有本质区别吗？

---

## 一、React Navigation 的核心心智模型：路由状态即组件树

React Navigation（v6+）的核心思路：**导航状态本身就是一份普通的 React state**，路由切换不是"页面跳转"这种传统原生 App 概念，而是"根据当前导航状态渲染出不同的组件子树"。

- `NavigationContainer` 维护整体导航状态；
- 每个 Navigator（`Stack.Navigator`、`Tab.Navigator` 等）内部用 `useNavigationState`/`useReducer` 风格管理"当前在哪个路由、历史栈是什么"；
- 路由切换本质上是**触发一次 state 更新**，让 React Reconciler 重新计算哪些屏幕组件需要挂载/卸载/保留——这就是你在源码周学的 Fiber diff 在应用层的真实体现：**导航库没有绕开 React 的更新机制，而是完全建立在它之上**。

**动手验证建议**（本日不代替你跑）：用 React DevTools 观察一次 `navigation.navigate('Screen2')` 触发后，组件树的挂载/卸载顺序，对照你 Day6-7 学的 Mount 阶段 Tree Diffing 概念，实际感受一次"导航"如何映射成"渲染更新"。

## 二、Stack Navigator 的关键行为：卸载还是保留？

常见误区：以为 `Stack.Navigator` 切换页面时旧页面组件会被卸载（unmount）。实际上默认配置下，`react-navigation` 的 Stack Navigator **默认保留历史栈里的屏幕组件（不卸载），只是把它们移出可见区域或降低渲染优先级**（具体行为受 `detachInactiveScreens` 等配置影响，且不同版本/底层实现如 `react-native-screens` 集成程度会影响实际表现）。这意味着：
- 返回上一页时组件状态（如表单输入）大概率还保留着；
- 但如果栈很深、页面很重，内存占用会累积——这是 Day15/16 性能优化周要处理的问题之一。

## 三、状态管理库在 RN 的适配：本质上"无本质区别"，但要留意三点

Redux/Zustand/Jotai 这类基于 JS 的状态管理库，核心逻辑（reducer、订阅、selector）和 Web 端完全一样——因为它们不依赖 DOM API，纯 JS 逻辑天然跨平台。但在 RN 场景要注意：

1. **持久化存储 API 不同**：Web 用 `localStorage`，RN 没有这个全局对象，通常搭配 `@react-native-async-storage/async-storage`（异步）或 `react-native-mmkv`（同步，基于 JSI，回顾 Day4——MMKV 正是靠 JSI 的 `HostFunction` 机制做到同步读写的典型例子）；
2. **DevTools 连接方式不同**：Redux DevTools 在 RN 里通常需要额外配置（如 `redux-devtools-expo-dev-plugin`或 Flipper 插件），不能像 Web 端直接浏览器插件连接；
3. **渐进式渲染/懒初始化**：RN 应用冷启动更敏感，大型 store 的初始化时机要考虑是否需要按屏幕/模块懒加载，而不是一次性全量初始化。

## 四、动手实验任务（demos/day12/）

> 按 `STUDY_PROTOCOL.md` 硬规则：以下是实验**任务清单**，不是预先写好答案。请实际创建一个最小 RN 项目（或复用已有项目），完成后把真实观察写入 `demos/day12/observations.md`，包括你用的 RN/react-navigation 具体版本号。

1. 创建一个 3 屏 Stack Navigator，A→B→C 依次跳转，用 React DevTools 或简单的 `console.log` + 组件唯一标识（注意 Day 前置课强调的"控制台会折叠相同日志"陷阱）观察 A、B 组件在 C 页面时是否仍然 mounted。
2. 用 Zustand 写一个跨屏共享的计数器 store，验证从 C 页面 `navigate` 回 A 页面时，A 页面此前的 store 状态是否保留（对比"组件本地 state"是否保留，两者应该有差异）。
3. 记录：你的 react-navigation 版本、是否用了 `react-native-screens`、实际观察到的挂载/卸载行为，如与本文描述不一致，以你的实测结果为准并在 summary 里标注版本差异。

## 五、验收清单

- [ ] 能说清"导航状态即 React state"这个心智模型
- [ ] 能说出至少一个 Stack Navigator 默认行为的常见误区
- [ ] 能说出 RN 场景下状态管理库需要额外关注的 3 个点
- [ ] 完成 demos/day12 实验并写入真实 observations.md

## 六、Day 13 预告

Day13 手写一个真正的 TurboModule：从写 `Native<Xxx>.ts` spec 文件开始，跑一次 Codegen，看生成物，再补上原生实现代码，完整走一遍 Day10 学的理论链路。

**预读问题**：你打算做一个什么功能的原生模块？（建议选一个简单到能一天内跑通的，比如"获取设备电量""读取一个原生 Toast"）
