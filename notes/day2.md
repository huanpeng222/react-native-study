# Day 2 · 旧架构核心：Bridge 通信机制 + MessageQueue 序列化协议

> 类型：源码 | 源码依据：`packages/react-native/Libraries/BatchedBridge/MessageQueue.js`（facebook/react-native）、`packages/react-native/Libraries/BatchedBridge/BatchedBridge.js`、`packages/react-native/Libraries/BatchedBridge/NativeModules.js`

## 入场自测题

1. 昨天说 Bridge 是"异步消息队列"，那"队列"体现在哪？是攒够几条才发，还是按时间攒？
2. `NativeModules.SomeModule.someMethod(...)` 这行代码，`SomeModule` 对象是何时被创建出来的？
3. Native 执行完一个方法要把结果传回 JS，走的是"函数返回值"还是别的机制？

---

## 一、Bridge 在源码里的真实构成（不是一个类，是三个文件的协作）

JS 侧 Bridge 实现在 `Libraries/BatchedBridge` 目录下，核心是三个文件：

- **`MessageQueue.js`**：Bridge 的核心实现类，负责管理"待发送到原生端的消息队列"，处理来自原生的调用/响应。
- **`BatchedBridge.js`**：`MessageQueue` 的一个全局单例实例，业务代码实际使用的就是这个实例。
- **`NativeModules.js`**：在 `BatchedBridge` 之上封装了一层，把原生暴露的模块包装成 `NativeModules.XXX.method()` 这种可直接调用的 JS 对象。

**认知纠正预埋**：`NativeModules.XXX` 不是运行时"现调现拼"出来的临时对象，而是启动阶段基于 Native 侧上报的模块配置表（模块名、方法列表）**提前生成好**的一批代理对象——每次调用 `XXX.method()`，本质是调用一个预先生成的、内部转发给 `MessageQueue.callFunctionReturnFlushedQueue` 的包装函数。

## 二、"批处理"体现在哪：不是攒时间，是攒调用

Bridge 的关键设计是 **Batched**（批处理）：JS 侧发起的原生调用不是"调一次立刻发一次"，而是先记录进队列，等**当前这一轮 JS 执行栈结束**（一次事件循环 tick 跑完）后，**一次性把整批调用打包发给 Native**。

这解决了什么问题？如果 JS 在一次事件处理里连续调用了 5 个原生方法，逐个发送意味着 5 次跨线程开销；批处理后只有 1 次跨线程开销，Native 侧收到后再依次执行这 5 条指令。

## 三、序列化协议：调用被编码成了什么

每次调用会被记录为若干个**并行数组**（不是对象数组，是为了减少序列化体积）：

- `moduleIDs`：模块 ID 列表
- `methodIDs`：方法 ID 列表
- `params`：参数列表（每项对应一次调用的参数数组）

也就是说，"调用 #3"指的是 `moduleIDs[3] / methodIDs[3] / params[3]` 三者的组合，而不是一个 `{module, method, args}` 的对象。这种"列式存储"的设计是为了让 JSON 序列化后的体积更小（减少重复的 key 名）。

`MessageQueue` 的消息有方向区分（源码里用 `type` 字段标注方向）：`native -> javascript` 或 `javascript -> native`，可以通过 `MessageQueue.spy(callback)` 挂一个观察函数，实时打印跨线程消息流（这是社区常用的调试手段，来自 `MessageQueue.js` 暴露的 `spy` 静态方法，非本日必须掌握但值得记录）。

## 四、返回值：为什么不能是"同步返回"

`nativeModule.getValue()` 在旧架构下**不能**直接返回值——因为调用本身是异步排队发出的，JS 侧发起调用的那一刻，Native 还没执行。所以旧架构约定：

```js
// 旧架构写法：必须用回调接收结果
nativeModule.getValue(value => {
  // value 只能是"可序列化"的值，不能是原生对象的引用
  nativeModule.doSomething(value);
});
```

**回调函数本身也要走 Bridge**：JS 侧把回调函数注册在本地，生成一个数字 ID 传给 Native；Native 执行完，把这个 ID 和结果序列化后通过"native -> javascript"方向的消息发回来，JS 侧的 `MessageQueue` 根据 ID 找到对应回调并触发。这一整套"注册回调 ID → 异步触发"机制，就是新架构用 JSI 同步调用彻底绕开的部分。

## 五、这套设计到底卡在哪（承接 Day1，为 Day3 铺垫）

把上面几点串起来看，旧架构 Bridge 的性能瓶颈本质上是三层叠加：
1. **序列化开销**：每次跨线程调用都要 JSON 序列化/反序列化；
2. **异步延迟**：即使是逐帧动画这种需要"立刻拿到结果"的场景，也必须走一次消息往返；
3. **无法传递原生对象引用**：回调参数必须可序列化，导致"获取一个原生 View 的引用再操作它"这类操作在旧架构下做不到（回调里的 `value` 不能是原生对象）。

这三条直接对应官方博客 *New Architecture is here* 里列的旧架构问题清单，也直接解释了 JSI 要解决的核心诉求：**同步 + 可传递引用**。

## 六、我之前以为…其实是…

1. **我之前以为** Bridge 是"每次调用都发一次消息"，**其实是**同一轮 JS 执行栈里的所有调用会被攒进队列，一次性批量发送。
2. **我之前以为** `NativeModules.XXX` 对象是运行时动态代理生成的（类似 Proxy 拦截），**其实是**启动时基于配置表预生成的一批包装对象，具体生成时机和实现方式建议后续动手实验时在 RN 项目里打断点验证（本教程未做该项验证，不下绝对结论）。
3. **我之前以为**原生方法的回调参数可以是任意值，**其实是**必须是可序列化的值——这是"异步桥接"架构下的硬约束，新架构 JSI 用同步引用调用解除了这个约束。

## 七、验收清单

- [ ] 能说清 `MessageQueue.js` / `BatchedBridge.js` / `NativeModules.js` 三个文件各自的职责
- [ ] 能解释"批处理"具体批的是什么（一次 JS 执行栈内的调用）
- [ ] 能说出调用为什么用并行数组而不是对象数组序列化
- [ ] 能解释为什么旧架构下原生方法必须用回调、不能同步返回

## 八、Day 3 预告

Day3 做一次"过渡串讲"：把旧架构的问题清单和新架构四大件的动机对应起来，形成一张"问题→解决方案"的映射表，为后面 4 天分别深入 JSI/Fabric/RuntimeScheduler/TurboModules 打好总纲。

**预读问题**：
1. React 18 的并发特性（Suspense、useTransition）为什么在旧架构下无法真正生效？
2. "UI 只有一份可变实例"和"无法支持优先级中断渲染"之间是什么因果关系？
