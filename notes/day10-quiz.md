# Day 10 自测 · TurboModules + Codegen

> 先自己答，再点开核对。

---

**1. TurboModules 相比旧 NativeModules 带来哪三点改进？**

<details><summary>参考答案</summary>

① **同步访问**：JS 与原生 runtime 可同步通信（基于 JSI 的 HostFunction）；
② **类型安全**：Codegen 生成强类型绑定，类型不匹配在**编译期**报错而非运行时崩溃；
③ **懒加载**：模块默认按需加载，第一次被访问才初始化。
</details>

**2. Codegen 怎么"认出"哪些文件是 spec？两种 spec 的命名约定是什么？**

<details><summary>参考答案</summary>

纯**文件名约定驱动**，不需额外配置。
- **TurboModule spec**：文件名以 `Native` 为**前缀**，如 `NativeLocalStorage.ts`
- **Fabric 组件 spec**：文件名以 `NativeComponent` 为**后缀**，如 `WebViewNativeComponent.ts`
</details>

**3. Codegen 在什么阶段运行——写代码时、构建时、还是运行时？**

<details><summary>参考答案</summary>

**构建阶段**。Android 通过 RNGP 的 Gradle task（如 `generateCodegenArtifactsFromSchema`）触发，iOS 通过 CocoaPods/SPM 在构建流程调用。生成的 `.h`/`.cpp`/`.java` 是构建产物，参与后续编译链接。不是 IDE 即时补全，也不是运行时动态生成。
</details>

**4. Codegen 生成物大致分哪两大块？各是什么？**

<details><summary>参考答案</summary>

① **`java`**（平台特定代码，如 `Native<ModuleName>Spec.java` 抽象类、ViewManager 接口）；
② **`jni`**（连接 JS 和 Java 的 C++ 胶水代码，含 `JSI-generated`、`ComponentDescriptors`、`Props`、`EventEmitters`、`ShadowNodes`、`States` 等）。
iOS 侧类似：`.h` 接口 + `-generated.mm`（ObjC++ 粘合）+ `JSI-generated.cpp/.h`。
</details>

**5. "类型安全"具体怎么落地的？**

<details><summary>参考答案</summary>

Codegen 根据你写的 TS spec **反向生成一个抽象类/接口**（如 `Native<ModuleName>Spec.java`），你的原生实现类必须实现它。如果原生实现的方法签名和 TS spec 声明的不一致，**编译不通过**——错误在构建阶段就被拦下，不流到运行时。
</details>

**6. 懒加载具体靠哪个 API 实现？和旧架构对比。**

<details><summary>参考答案</summary>

`TurboModuleRegistry.getEnforcing('MyCamera')`——第一次调用 `get`/`getEnforcing` 才真正实例化原生模块（通过 JSI 建 HostObject），后续复用已实例化对象。
对比旧架构：`const { MyCamera } = NativeModules` 在 App 启动时已全量初始化完毕。
</details>

**7.（关联）Codegen 生成的 `ComponentDescriptors`/`Props`/`ShadowNodes` 是给谁用的？说明了什么？**

<details><summary>参考答案</summary>

给 **Fabric 组件**用的，不是给 TurboModule。说明 Codegen 是一个**通用生成引擎**，同一套机制同时服务 TurboModules（原生方法调用）和 Fabric Native Components（自定义原生 UI 组件），生成物类型取决于你写的是哪种 spec。
</details>
