# Day 10 · TurboModules + Codegen：spec 生成原生代码、懒加载注册机制

> 类型：源码 | 源码依据：`reactnative.dev/docs/the-new-architecture/using-codegen`（官方文档，含生成文件目录结构原文）、`deepwiki.com/facebook/react-native`（对 codegen 构建管线的源码索引，交叉印证用）

## 入场自测题

1. 旧架构下 `NativeModules` 是启动时全量加载的，新架构怎么做到"用到才加载"？
2. Codegen 是在写代码时、构建时，还是运行时跑的？

---

## 一、TurboModules 要解决的问题（承接 Day2-3）

回顾 Day2：旧架构下原生模块调用必须走 Bridge，参数和返回值都要可序列化，且**所有原生模块在 App 启动时一次性全量加载**——不管你这次启动用不用到相机模块，相机模块的初始化开销都要背上，直接拖慢冷启动。

TurboModules 用 **C++ 重写了整个原生模块系统**，建立在 JSI 之上，带来：
- **同步访问**：JS 与原生 runtime 可以同步通信（回顾 Day4 的 `HostFunction` 机制）；
- **类型安全**：通过 Codegen 生成强类型绑定代码，JS 层和原生层之间的类型不匹配会在**编译期**报错，而不是运行时崩溃；
- **懒加载**：模块默认按需加载，只有第一次被访问时才初始化。

## 二、Spec 文件命名约定：Codegen 怎么"认出"要处理哪些文件

Codegen 运行时会扫描应用所有依赖，寻找符合特定命名约定的 JS/TS 文件：

- **TurboModule 规范文件**：文件名必须以 `Native` 为前缀，例如 `NativeLocalStorage.ts`；
- **Fabric 组件规范文件**：文件名必须以 `NativeComponent` 为后缀，例如 `WebViewNativeComponent.ts`。

这是纯粹的**文件名约定驱动**——不需要额外配置声明"这个文件是 spec"，Codegen 靠命名模式自动识别。

## 三、Codegen 生成了哪些文件（官方文档给出的真实目录结构，以 Android 为例）

运行 `./gradlew generateCodegenArtifactsFromSchema` 后，生成目录结构（官方原文）：

```
build/generated/source/codegen/
├── java/com/facebook/react/viewmanagers/
│   ├── <Component>ManagerDelegate.java   # ViewManager 可调用的方法
│   └── <Component>ManagerInterface.java  # ViewManager 的接口定义
├── java/<你的包名>/
│   └── Native<ModuleName>Spec.java       # TurboModule 必须实现的抽象类
├── jni/
│   ├── <ModuleName>-generated.cpp
│   ├── <ModuleName>.h
│   ├── CMakeLists.txt
│   └── react/renderer/components/<组件名>/
│       ├── JSI-generated.cpp / .h
│       ├── ComponentDescriptors.cpp / .h
│       ├── EventEmitters.cpp / .h
│       ├── Props.cpp / .h
│       ├── ShadowNodes.cpp / .h
│       └── States.cpp / .h
└── schema.json
```

生成代码分两个文件夹：**`java`**（平台特定代码）和 **`jni`**（连接 JS 和 Java 的 C++ 胶水代码）。iOS 侧结构类似，生成 `.h`（接口）+ `-generated.mm`（Objective-C++ 粘合代码）+ `JSI-generated.cpp/.h`（C++ 接口）。

**关键理解**：`Native<ModuleName>Spec.java`（或 iOS 对应的接口文件）是 Codegen 根据你写的 TS spec **反向生成的一个抽象类/接口**，你的原生模块实现类必须实现这个接口——这就是"类型安全"的落地方式：如果你的原生实现方法签名和 TS spec 声明的不一致，**编译不通过**，问题在构建阶段就被拦下来，不会流到运行时才报错。

## 四、Codegen 运行时机：构建阶段，不是写代码时、也不是运行时

- Android：集成在 React Native Gradle Plugin（RNGP）里，通过 Gradle task（如 `generateCodegenArtifactsFromSchema`）触发，读取 `package.json` 里的 `codegenConfig` 配置执行生成；
- iOS：通过 CocoaPods 或 Swift Package Manager 在构建流程中调用；
- 生成的代码位置：应用自身的模块生成到 `android/app/build/generated/source/codegen`，第三方库模块生成到各自 `node_modules/<库名>/android/build/generated/source/codegen`。

**认知纠正预埋**：Codegen 不是"写 TS spec 文件时 IDE 自动补全"那种即时行为，也不是 App 启动后运行时动态生成——它是**构建流水线里的一步**，生成的 `.h`/`.cpp`/`.java` 文件是构建产物，会参与后续的编译链接。

## 五、懒加载具体怎么实现（对照旧架构 `NativeModules` 全量加载）

```js
// 旧架构：NativeModules 在 App 启动时全部初始化好
import { NativeModules } from 'react-native';
const { MyCamera } = NativeModules; // 已经初始化完毕

// 新架构：TurboModuleRegistry 首次访问时才加载
import { TurboModuleRegistry } from 'react-native';
const MyCamera = TurboModuleRegistry.getEnforcing('MyCamera'); // 第一次调用才触发初始化
```

`TurboModuleRegistry` 充当一个**按需查找 + 缓存**的注册表：第一次调用 `get`/`getEnforcing` 时才真正实例化对应的原生模块（通过 JSI 建立 `HostObject`，回顾 Day4），后续调用直接复用已实例化的对象。这直接对应 Day3 映射表里"原生模块启动时全量加载，冷启动慢"这条问题的解法。

## 六、TurboModules 与 Fabric Codegen 生成物的关联（承接 Day6-7）

注意 Codegen 目录结构里 `jni/react/renderer/components/<组件名>/` 下生成的 `ComponentDescriptors`/`Props`/`EventEmitters`/`ShadowNodes`/`States` 文件——这些是**给 Fabric 组件用的**，不是给 TurboModule 用的。也就是说 Codegen 是一个**通用生成引擎**，同一套机制同时服务 TurboModules（原生方法调用）和 Fabric Native Components（自定义原生 UI 组件），生成物类型因你写的是哪种 spec 而不同。

## 七、我之前以为…其实是…

1. **我之前以为** Codegen 是运行时"动态生成绑定代码"，**其实是**它是构建阶段的静态代码生成步骤，生成的文件是实打实的 `.java`/`.h`/`.cpp` 源文件，参与正常的编译链接流程。
2. **我之前以为**类型安全只是"IDE 层面的提示"，**其实是**Codegen 生成的抽象类/接口会在**编译期**强制校验你的原生实现签名，不匹配直接编译失败，把错误拦在了运行时之前。
3. **我之前以为**懒加载是"框架内部某种黑盒优化"，**其实是**有一个具体可见的 API `TurboModuleRegistry.getEnforcing(name)`，模块的实例化时机就是这次调用触发的，逻辑很直白，不神秘。

## 八、验收清单

- [ ] 能说出 TurboModule spec 文件和 Fabric 组件 spec 文件各自的命名约定
- [ ] 能画出 Codegen 生成文件的目录结构大致轮廓（java/jni 两大块）
- [ ] 能说清 Codegen 运行的阶段（构建阶段，Gradle task/CocoaPods 触发）
- [ ] 能写出 `TurboModuleRegistry.getEnforcing` 的懒加载调用示例
- [ ] 能说出 Codegen 同时服务 TurboModules 和 Fabric 组件这一点

## 九、Day 11 预告

Day11 是源码周的收尾串讲：把 Day1-10 十天内容整理成一张**新旧架构全景对比表 + 一次完整更新的端到端链路图**，用于面试口述串讲。之后 Day12 起进入实战周。

**预读问题**：口述准备——试着不看笔记，给自己讲一遍"从 App 启动到一次 `setState` 上屏"的完整链路，中间提到了哪些新架构组件，卡在哪里说不清楚，就是明天要重点补的地方。
