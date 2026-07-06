# Day 4 自测 · JSI

> 先自己答，再点开核对。看不懂 C++ 语法没关系，抓"它想干嘛"。

---

**1. 一句话说清 JSI 要解决的问题。**

<details><summary>参考答案</summary>

**让 JS 能像调用普通 JS 函数一样，直接、同步地调用底层 C++ 函数**——不写纸条、不排队、不序列化、调完立刻拿结果。它就是 Day1 说的那根"直连电话线"。
</details>

**2. JSI 是一个"协议规范"（类似 HTTP）吗？**

<details><summary>参考答案</summary>

不是。JSI 是一层**用 C++ 写成的抽象基类接口**（`Runtime`/`HostObject`/`Function`），是可以被继承、重写的实打实代码，不是文档层面的约定。
</details>

**3. `HostObject` 是干什么的？它的 `get`/`set`/`getPropertyNames` 各自何时被触发？**

<details><summary>参考答案</summary>

`HostObject` 让一个 **C++ 对象伪装成 JS 对象**（戴上"JS 面具"）。你写继承 `HostObject` 的 C++ 类、重写方法，包成 JS Object 塞进全局。
- `get(Runtime&, PropNameID)`：JS **读取属性**时触发（`myObj.someProp`）
- `set(Runtime&, PropNameID, Value)`：JS **设置属性**时触发（默认抛类型错误）
- `getPropertyNames(Runtime&)`：JS 执行 `Object.keys(obj)` / `for...in` 时触发
</details>

**4. `HostFunction` 让 JS 拿到 C++ 函数返回值是同步还是异步？对比旧架构回调机制。**

<details><summary>参考答案</summary>

**同步**。`const result = global.nativeMultiply(5, 10)` 直接拿到 50，中间没有消息队列、没有序列化，因为 `multiply` 本质是一个 C++ 函数被直接暴露给了 JS 引擎。
对比旧架构（Day2）：`nativeModule.getValue(callback)` 必须注册回调 ID → Bridge 异步消息 → 触发回调，是异步的。
</details>

**5. `HostObject` 析构函数有哪两个约束？为什么是常见踩坑点？**

<details><summary>参考答案</summary>

① **不能执行 JS runtime 操作**；② **可能在任意线程被调用，必须线程安全、轻量、不阻塞**。
析构发生在 JS GC 回收对应 JS 对象时（或延迟到 Runtime 关闭）。如果析构里做了重活或调用 JS，可能导致崩溃或死锁。
</details>

**6. 为什么说"JSI 与 React 无关"？这带来了什么好处？**

<details><summary>参考答案</summary>

JSI 是一层"JS 引擎无关"的通用接口，任何 JS 引擎（JSC/V8/Hermes）都能实现自己的 `Runtime` 子类。它不依赖 React，Fabric、TurboModules、甚至第三方库（Reanimated、MMKV）都直接基于 JSI 构建同步能力。好处：RN 从"锁死 JSC"变成"可插拔 JS 引擎"，这是 Hermes 能接入的前提之一。
</details>

**7. C++ 函数（HostFunction）内部抛异常，JS 层会怎样？**

<details><summary>参考答案</summary>

如果抛的异常继承自 `std::exception`，JSI 自动转成 JS 的 `Error` 对象（信息取 `what()`）；非 `std::exception` 类型则创建通用 JS `Error` 兜底。所以 C++ 侧异常会以"正常 JS Error"形式冒泡到 JS 层，不会直接崩溃 App（野指针崩溃那种除外）。
</details>

**8.（回顾直觉）今天要认识的 3 个 C++ 角色分别是什么、一句话职责？**

<details><summary>参考答案</summary>

- `Runtime`：代表"一个 JS 运行环境"，所有 JSI 操作都要传它做上下文
- `HostObject`：让 C++ 对象伪装成 JS 对象
- `HostFunction`：让 C++ 函数伪装成 JS 函数
核心魔法：JS 侧写法完全不变（`obj.xxx`、`fn(a,b)`），背后触发的其实是 C++。
</details>
