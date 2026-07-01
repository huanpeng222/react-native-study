# Day 11 · 新旧架构综合对比 + 迁移路径（面试串讲日）

> 类型：串讲（收束 Day1-10 源码周，不引入新源码事实，整理为面试可背诵版本）

## 入场自测题（首尾呼应：这是源码周的"结营考"）

1. 不看笔记，口述一次完整的"App 启动 → 一次 setState → 屏幕像素更新"链路，中间要提到哪些组件？
2. 新旧架构的核心差异，如果只能用一句话讲给面试官，你会怎么说？

---

## 一、一句话总纲

**旧架构：JS 和 Native 之间靠一条异步、序列化的 Bridge 通信，导致渲染是单线程、单版本、不可中断；新架构：用 JSI 让 JS 直接同步调用 C++，在此基础上重写了渲染器（Fabric）、原生模块系统（TurboModules）和任务调度器（RuntimeScheduler），换来同步布局、并发渲染、按需加载三大能力。**

## 二、新旧架构全景对比表

| 维度 | 旧架构（Legacy / Paper） | 新架构（New Architecture） |
|---|---|---|
| JS-Native 通信 | Bridge + MessageQueue，异步、JSON 序列化 | JSI，C++ 直连，同步 + 异步混合 |
| 线程模型 | 三线程：JS / Shadow / UI | 两线程：JS / UI（渲染阶段可动态切换执行线程） |
| 渲染树 | 可变（mutable）单一 UI 树 | 不可变（immutable）Shadow Tree，多版本共存 |
| 布局引擎调用方式 | 经 Bridge 传递指令给 Yoga | Fabric 直接在 C++ 层调用 Yoga，同步读写 |
| 原生模块加载 | 启动时全量加载（`NativeModules`） | 首次访问才懒加载（`TurboModuleRegistry`） |
| 类型安全 | 无编译期校验，跨界类型错误是常见崩溃源 | Codegen 生成强类型绑定，编译期报错 |
| 并发渲染支持 | 不支持（无法维护多版本树、无法中断） | 支持 React 18 Suspense / useTransition |
| 调度 | JS 是"消息驱动"，感知不到 Native 渲染节奏 | RuntimeScheduler 让原生参与 JS 任务调度，对齐 Event Loop 语义 |
| React 层 Reconciler | 同一套 Fiber Reconciler | **仍是同一套 Fiber Reconciler**（这条常被误解，务必强调"没变"） |

## 三、端到端更新链路（面试背诵版，整合 Day1-10）

```
setState 触发
  ↓ [JS Thread]
React Reconciler 执行 Render 阶段（Fiber 归约，同 Day1-15 React 源码所学）
  ↓
生成新的 React Shadow Tree（C++ 层，不可变）
Fiber 通过 JSI 持有对应 Shadow Node 的指针
  ↓ [后台线程，异步，RuntimeScheduler 按优先级调度这次任务]
Commit 阶段：
  - Layout Calculation：调用 Yoga 计算每个节点的位置尺寸
  - Tree Promotion：新树提升为 "next tree"
  ↓ [UI Thread，下一个 tick]
Mount 阶段：
  - Tree Diffing（C++，含 View Flattening）：算出 createView/updateView/removeView 等原子操作
  - Tree Promotion：next tree → 已渲染树
  - View Mounting：应用 mutation，屏幕像素真正更新
```

**如果是高优先级/离散事件**：整个链路可以被同步收敛到 UI 线程直接执行，不走异步排队（Day7 讲的"离散事件中断"场景）。

**如果原生模块被调用**（如相机拍照）：走的是另一条独立链路——`TurboModuleRegistry` 懒加载获取模块实例 → JSI `HostFunction`/`HostObject` 直接同步或异步调用 → 不经过上面的渲染管线。

## 四、四大件的依赖关系图（Day3 已给出，此处强化记忆）

```
        RuntimeScheduler（调度层）
   ┌──────────┴──────────┐
 Fabric              TurboModules
（渲染层）             （原生能力层）
   └──────────┬──────────┘
             JSI（同步通信基石）
              ↑
            Hermes（JS 引擎，AOT字节码 + Hades GC）
```

## 五、常见混淆点校准表（面试最容易被追问的坑）

| 容易说错的点 | 正确说法 |
|---|---|
| "Fabric 复用了 Fiber 的 diff 算法" | Fabric 的 Mount 阶段 Tree Diffing 是**独立的 C++ 实现**，只是消费 Reconciler 产出的新 Shadow Tree 作为输入，两者不是同一套代码 |
| "新架构下 Reconciler 被重写了" | **没有**，React 层的 Fiber Reconciler 是同一套，新架构改的是"Reconciler 下游"——渲染目标从旧渲染器换成 Fabric |
| "新架构是三个平行的优化点" | 有明确依赖顺序：JSI 是地基，Fabric/TurboModules 建立在 JSI 之上，RuntimeScheduler 协调整体调度 |
| "升级新架构要重写所有业务代码" | 官方结论：纯 JS 业务代码基本不用改，改动集中在自定义原生模块/组件层 |
| "RN 新架构还是三线程" | 新架构下是**两个线程**（JS + UI），Shadow Thread 角色被整合进了 Commit 阶段的异步流程 |
| "Codegen 是运行时生成代码" | Codegen 是**构建阶段**的静态生成步骤，产物是参与编译链接的真实源文件 |

## 六、认知纠正全量归档（同步写入 meta/cognitive-corrections.md）

本轮教程共产出 27 条"我之前以为…其实是…"（Day1-10 各日 3 条），核心高频考点已在上面"混淆点校准表"提炼，完整明细见各日 `notes/dayN.md` 末尾以及 `meta/cognitive-corrections.md` 汇总。

## 七、验收清单（源码周结营标准）

- [ ] 能不看笔记，完整口述端到端更新链路（Day3 提到的四大件全部出现在正确位置）
- [ ] 能准确纠正"混淆点校准表"里全部 6 条常见错误说法
- [ ] 能画出四大件依赖关系图
- [ ] 能说出至少 3 个具体源码文件名/类名（如 `MessageQueue.js`、`jsi::HostObject`、`RuntimeScheduler.h`）増加面试可信度

## 八、Day 12 预告：正式进入实战周

源码周结束，Day12 起进入**实战开发周**（Day12-17），聚焦 React Navigation 源码简读、状态管理库适配、手写 TurboModule、自定义 Fabric Component、性能优化、打包发布。Day18-20 是综合项目周：设计并编码实现一个 mini-bridge 或 mini shadow-tree diff 复刻。

实战周的实验会更依赖真机/模拟器动手验证——请留意 `STUDY_PROTOCOL.md` 第四节的"实验必须本地实测"硬规则同样适用于实战周的性能数据和行为结论。
