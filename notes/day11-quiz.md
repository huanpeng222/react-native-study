# Day 11 自测 · 新旧架构综合对比（源码周结营考）

> 这是源码周的"结营考"，尽量不看笔记口述。答错的就是要重点补的地方。

---

**1.（结营题）不看笔记，一句话总纲：新旧架构的核心差异。**

<details><summary>参考答案</summary>

旧架构：JS 和 Native 之间靠一条**异步、序列化的 Bridge** 通信，导致渲染**单线程、单版本、不可中断**；新架构：用 **JSI** 让 JS 直接同步调 C++，在此基础上重写了渲染器（Fabric）、原生模块系统（TurboModules）、任务调度器（RuntimeScheduler），换来**同步布局、并发渲染、按需加载**三大能力。
</details>

**2. 填全景对比表：通信 / 线程 / 渲染树 / 原生模块加载 / 类型安全 / 并发渲染 / Reconciler。**

<details><summary>参考答案</summary>

| 维度 | 旧架构 | 新架构 |
|---|---|---|
| 通信 | Bridge+MessageQueue，异步 JSON 序列化 | JSI，C++ 直连，同步+异步混合 |
| 线程 | 三线程 JS/Shadow/UI | 两线程 JS/UI |
| 渲染树 | 可变单一 UI 树 | 不可变 Shadow Tree，多版本共存 |
| 原生模块加载 | 启动全量（NativeModules） | 首次访问懒加载（TurboModuleRegistry） |
| 类型安全 | 无编译期校验 | Codegen 强类型，编译期报错 |
| 并发渲染 | 不支持 | 支持 Suspense/useTransition |
| Reconciler | 同一套 Fiber | **仍是同一套 Fiber**（重点强调没变） |
</details>

**3.（口述题）完整口述一次 setState 从触发到上屏的端到端链路。**

<details><summary>参考答案</summary>

setState →`[JS]` Reconciler Render（Fiber 归约）→ 生成新 Shadow Tree（C++，不可变）、Fiber 经 JSI 持 Shadow Node 指针 →`[后台线程，RuntimeScheduler 按优先级调度]` Commit：Yoga 算布局 + Tree Promotion（→next tree）→`[UI Thread 下一 tick]` Mount：Tree Diffing（含 View Flattening）算 createView/updateView/removeView → Tree Promotion（next→已渲染树）→ View Mounting 应用 mutation，像素更新。
高优先级/离散事件：链路可同步收敛到 UI 线程执行。原生模块调用（相机等）：走 TurboModuleRegistry 懒加载 + JSI 调用的独立链路，不经渲染管线。
</details>

**4. 画出四大件依赖关系图。**

<details><summary>参考答案</summary>

```
        RuntimeScheduler（调度层）
   ┌──────────┴──────────┐
 Fabric              TurboModules
（渲染层）             （原生能力层）
   └──────────┬──────────┘
             JSI（同步通信基石）
              ↑
            Hermes（JS 引擎）
```
JSI 是地基，Fabric/TurboModules 建其上，RuntimeScheduler 协调，Hermes 是跑 JSI 的引擎环境。
</details>

**5.（混淆点校准）纠正这 6 句常见错误说法。**

<details><summary>参考答案</summary>

1. "Fabric 复用了 Fiber diff 算法" → Mount 阶段 Tree Diffing 是独立 C++ 实现，只消费 Reconciler 产出的新 Shadow Tree，不是同一套代码。
2. "新架构 Reconciler 被重写了" → 没有，Fiber Reconciler 是同一套，改的是下游渲染器。
3. "新架构是三个平行优化点" → 有依赖顺序：JSI 地基，Fabric/TurboModules 建其上，RuntimeScheduler 协调。
4. "升级新架构要重写所有业务代码" → 纯 JS 业务基本不用改，改动集中在自定义原生模块/组件层。
5. "RN 新架构还是三线程" → 两线程（JS+UI），Shadow Thread 被整合进 Commit 异步流程。
6. "Codegen 运行时生成代码" → 构建阶段静态生成，产物是参与编译链接的真实源文件。
</details>

**6.（面试加分）说出至少 3 个具体源码文件名/类名。**

<details><summary>参考答案</summary>

`MessageQueue.js`（旧架构 Bridge）、`jsi::HostObject` / `jsi::Function`（JSI）、`RuntimeScheduler.h`（调度器）、`HermesRuntime`（Hermes 的 JSI 实现）、`Native<ModuleName>Spec`（Codegen 生成的抽象类）。报得出具体文件/类名能显著增加面试可信度。
</details>
