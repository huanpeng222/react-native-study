# Day 4 · JSI（JavaScript Interface）：HostObject、同步调用、C++ 直连

> 类型：源码 | 源码依据：`packages/react-native/ReactCommon/jsi/jsi/jsi.h`、`jsi.cpp`（facebook/react-native）

> ⚠️ **从今天起进入源码层**。Day1-3 是建立直觉，Day4 开始会看到真实的 C++ 代码。别慌——本篇开头 0 节先用大白话和你已经会的东西把"要看的东西"讲清楚，看到 C++ 时你已经知道它在干嘛了。**看不懂 C++ 语法没关系，抓住"它想干什么"就行。**

## 入场自测题（基于 Day1-3，不需要 RN 经验）

1. Day1 里我用了个比喻：旧架构像"异步传话筒"，新架构像"直连电话线"。你还记得"直连电话线"这个新方案叫什么名字吗？
2. 在 Web 里你写 `Math.max(1, 2)`，能**立刻**拿到返回值 `2`，中间不需要等待、不需要回调。你觉得 RN 新架构下 JS 调用一个原生（C++）函数，能不能也做到这样"调完立刻拿到结果"？

---

## 〇、先别看 C++——今天到底在学什么（零基础铺垫）

### 回忆一下 Day1 的那根"电话线"

Day1 里我们说过：RN 里 JS 世界和原生世界是"隔了两栋楼的同事"。旧架构靠"写纸条排队送"（Bridge），新架构改成"拉一根直连电话线"。

**今天学的 JSI，就是这根电话线本身。** 全称 JavaScript Interface。它要解决的唯一问题就是：

> **让 JS 能像调用普通 JS 函数一样，直接、同步地调用底层的 C++ 函数——不写纸条、不排队、不等待。**

### 用你已经会的东西类比："同步调用"到底多爽

在 Web 里你早就习惯了这种事：

```js
const max = Math.max(3, 5);   // 立刻拿到 5，天经地义
```

你从来不会写 `Math.max(3, 5, (result) => {...})` 用回调去接 `Math.max` 的结果——因为 `Math.max` 就在你 JS 引擎里，调完立刻返回。

而旧架构 RN 里调用原生功能，偏偏就得写成回调那样（Day2 学过）：

```js
NativeModules.MyModule.getValue((result) => { /* 结果在这里 */ });
```

**JSI 干的事，就是把"调用原生 C++ 函数"这件事，从上面那种别扭的回调写法，变回像 `Math.max` 一样的同步写法：**

```js
const result = global.nativeMultiply(5, 10);  // 直接拿到 50
```

看到没？这才是今天的核心爽点——**同步**。至于它怎么做到的，就是下面要拆开看的 C++ 那几个类。

### 今天要看的 C++，其实只有 3 个"角色"

看到 C++ 别怵，今天你只需要认识 3 个角色，它们各自解决一个小问题：

| C++ 角色 | 一句话职责 | 生活类比 |
|---|---|---|
| `Runtime` | 代表"一个 JS 运行环境" | 电话线两端的"接线总机"，所有通话都要报它的名 |
| `HostObject` | 让一个 C++ 对象**伪装成** JS 对象 | 给 C++ 对象戴一张"JS 面具"，JS 以为在跟同类说话，其实对面是 C++ |
| `HostFunction` | 让一个 C++ 函数**伪装成** JS 函数 | 同上，只不过伪装的是"一个可以被调用的函数" |

**核心魔法就一句话**：JS 侧的写法完全不变（还是 `obj.xxx`、`fn(a, b)` 这种最普通的语法），但背后触发的其实是 C++ 代码。JS 根本不知道自己在跟 C++ 打交道——就像你打电话时不用管对面用的是什么型号的手机。

有了这个直觉，下面我们逐个拆开看它们在源码里长什么样。**记住：你是来看"这个类想干嘛"的，不是来背 C++ 语法的。**

---

## 一、JSI 到底是什么：不是协议，是一层 C++ 抽象接口

JSI（JavaScript Interface）是一个用 **C++ 写成的轻量级抽象层**，核心作用：**让 JS 对象可以直接持有并调用 C++ 对象（Host Object）的引用**，调用链变成 `JS → JSI → C++ → Objective-C/Java`，不再需要 Bridge 那套异步序列化通道。

关键设计：**JSI 与 React 无关，可以用在任何 JS 引擎（JSC、V8、Hermes）**——它是一层"JS 引擎无关"的通用接口。有了 JSI，React Native 才能从"锁死 JSC"变成"可插拔 JS 引擎"，这也是 Hermes 能顺利接入的前提之一。

## 二、核心概念（源码 `jsi.h`）

### 1. `Runtime`：JS 执行环境的抽象

`Runtime` 是 JSI 里代表"一个 JS 执行环境"的抽象基类，各引擎各自实现（比如 Hermes 有 `HermesRuntime`）。所有 JSI 操作都要传入 `Runtime&` 作为上下文参数。

### 2. `HostObject`：C++ 对象伪装成 JS 对象的核心载体

源码定义（`jsi.h`）：

```cpp
class JSI_EXPORT HostObject {
 public:
  virtual ~HostObject();
  // JS 读取属性时调用，默认返回 undefined
  virtual Value get(Runtime&, const PropNameID& name);
  // JS 设置属性时调用，默认抛出类型错误（模拟冻结对象行为）
  virtual void set(Runtime&, const PropNameID& name, const Value& value);
  // JS 执行 Object.keys(obj) / for...in 时调用
  virtual std::vector<PropNameID> getPropertyNames(Runtime& rt);
};
```

**工作机制**：你写一个继承 `HostObject` 的 C++ 类，重写 `get`/`set`，然后把它包成一个 JS `Object` 塞进 JS 全局对象。之后 JS 代码写 `myObj.someProp`，实际触发的是你重写的 `get` 方法——**JS 语法糖不变，底层调用换成了直接 C++ 函数调用**，不需要经过任何序列化。

**生命周期**：`HostObject` 的析构发生在 JS 垃圾回收（GC）回收对应 JS 对象时（也可能延迟到 Runtime 关闭时才触发）。**约束**：析构函数里不能执行 JS runtime 操作，且可能在任意线程被调用——必须保证析构逻辑线程安全、轻量、不阻塞。这是写原生模块时容易踩的坑：如果析构里做了重活或者调用了 JS，可能导致崩溃或死锁。

### 3. `HostFunction`：暴露一个可调用的 C++ 函数给 JS

除了对象属性访问，JSI 还支持直接把一个 C++ 函数暴露成 JS 里"可调用"的函数：

```cpp
auto multiply = jsi::Function::createFromHostFunction(
    runtime,
    jsi::PropNameID::forAscii(runtime, "multiply"),
    2, // 参数个数
    [](jsi::Runtime& runtime, const jsi::Value& thisValue,
       const jsi::Value* arguments, size_t count) -> jsi::Value {
      double a = arguments[0].asNumber();
      double b = arguments[1].asNumber();
      return jsi::Value(a * b); // 直接 return，没有 async/回调
    });
runtime.global().setProperty(runtime, "nativeMultiply", std::move(multiply));
```

JS 侧调用：

```js
const result = global.nativeMultiply(5, 10);
console.log(result); // 50，同步拿到结果！
```

**对比 Day2 学的旧架构回调机制**：旧架构下 `nativeModule.getValue(callback)` 必须走注册回调 ID → Bridge 异步消息 → 触发回调；这里 `nativeMultiply(5, 10)` **直接同步返回**，中间不存在消息队列、不存在序列化，因为 `multiply` 本质是一个 C++ 函数指针被直接暴露给了 JS 引擎。

### 4. `NativeState`：给普通 JS 对象挂载 C++ 状态（无需继承 HostObject）

`jsi.h` 里还有一个更轻量的机制：`NativeState`，用于给**任意** JS 对象附加 C++ 原生状态，不需要该对象本身是 `HostObject`。适用于"这个 JS 对象只是想挂一份 C++ 数据，不需要拦截 get/set"的场景。

## 三、异常处理机制

如果 C++ 函数（`HostFunction`）内部抛出异常且继承自 `std::exception`，JSI 会自动把它转换成 JS 的 `Error` 对象，异常信息取 `std::exception::what()` 的返回值；如果抛出的是非 `std::exception` 类型的异常，JSI 会创建一个通用 JS `Error` 对象兜底。这意味着**写原生模块时 C++ 侧的异常会以"看起来很正常"的 JS Error 形式冒泡到 JS 层**，不会直接让 App 崩溃（前提是异常被正确抛出，不是野指针崩溃那种）。

## 四、JSI 带来的直接收益（对照 Day3 的问题映射表）

- **同步 + 异步混合调用**：不像 Bridge 只能异步，JSI 下你可以自由选择同步返回或者继续用回调/Promise 做异步。
- **更清晰的调用栈和错误堆栈**：直接函数调用，减少了"跨线程消息丢失上下文"导致的 undefined behavior 和难以定位的崩溃。
- **启动性能提升**：移除 Bridge 初始化开销（不再需要为 Bridge 本身和 Native Modules 做异步注册流程）。
- **为 Fabric 和 TurboModules 打基础**：这两者都是 JSI 的上层应用（回顾 Day3 的依赖关系图）。

## 五、我之前以为…其实是…

1. **我之前以为** JSI 是某种"协议规范"（类似 HTTP），**其实是**一层实打实的 C++ 抽象基类接口（`Runtime`/`HostObject`/`Function`），是可以被继承、重写的代码，不是文档层面的约定。
2. **我之前以为** JS 对象"直接拿到"C++ 对象引用是某种黑魔法，**其实是**通过 `HostObject` 把 C++ 对象包装成一个特殊的 JS `Object`，JS 侧的属性读写语法完全不变，只是背后触发的是你重写的 `get`/`set` 虚函数——粘合剂就是 JSI 这层 C++ 类的多态机制。
3. **我之前以为** JSI 只是给 TurboModules 用的，**其实是**它是一个和 React Native 无关的通用 JS-Native 桥接层，任何 JS 引擎（JSC/V8/Hermes）都可以实现自己的 `Runtime`，Fabric、TurboModules、甚至第三方库（如 Reanimated、MMKV）都直接基于 JSI 构建自己的同步能力。

## 六、验收清单

- [ ] 能说清 `HostObject` 的 `get`/`set`/`getPropertyNames` 各自何时被 JS 触发
- [ ] 能说清 `HostFunction` 如何让 JS 同步拿到 C++ 函数的返回值
- [ ] 能说出 `HostObject` 析构函数的两个约束（不能操作 JS runtime、需线程安全）
- [ ] 能解释 JSI 为什么"与 React 无关"

## 七、Day 5 预告

明天学新架构默认搭配的 JS 引擎：**Hermes**。重点是它的字节码预编译（AOT）设计、为什么坚持不做 JIT、以及 Hades 分代垃圾回收器怎么把 GC 停顿压到 2ms 以内。

**预读问题**：
1. 一般 JS 引擎的执行流程是"加载源码→解析→生成字节码→执行"，Hermes 改动了哪一步？
2. 没有 JIT 意味着什么代价？Hermes 团队为什么甘愿接受这个代价？
