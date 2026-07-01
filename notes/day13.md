# Day 13 · 实战二：手写一个 TurboModule 原生模块

> 类型：实战 | 源码依据：Day10 已学 `reactnative.dev/docs/the-new-architecture/using-codegen` 的目录结构；本日为动手实践引导，不预置具体实现代码（遵守 STUDY_PROTOCOL 第四节"不贴完整可抄代码骨架"原则）。

## 入场自测题

1. 回忆 Day10：spec 文件命名要满足什么约定？
2. Codegen 生成的抽象类，你的原生实现类要做什么？

---

## 一、完整流程回顾（走一遍 Day10 理论的实操版）

```
1. 写 JS/TS spec 文件（命名 Native<ModuleName>.ts）
        ↓
2. 在 package.json 配置 codegenConfig（name / type / jsSrcsDir 等）
        ↓
3. 触发 Codegen（Android: gradlew generateCodegenArtifactsFromSchema；iOS: pod install 时自动触发或手动跑脚本）
        ↓
4. Codegen 生成抽象类/接口（Java: Native<ModuleName>Spec.java；iOS: 对应 Obj-C++ 接口）
        ↓
5. 你编写原生实现类，实现（extends/implements）Codegen 生成的抽象类
        ↓
6. JS 侧通过 TurboModuleRegistry.getEnforcing('<ModuleName>') 懒加载调用
```

## 二、Spec 文件要遵守的类型约束（TurboModule 特有限制，容易踩坑）

TurboModule 的 spec 文件不是普通 TS 接口，它要能被 Codegen 解析成 Schema，因此有严格限制：
- 只能用 Codegen 支持的类型（`number`、`string`、`boolean`、`Array<...>`、特定形状的 `Object`，以及 RN 提供的 `Double`/`Float`/`Int32` 等精确数值类型别名）；
- 方法参数和返回值必须能被静态推导，**不能用太灵活的 TS 类型体操**（如条件类型、泛型推断），Codegen 的 parser 只认识一部分 TS 语法子集；
- 必须 `export default (TurboModuleRegistry.getEnforcing/get)<Spec>('ModuleName')` 或遵循官方要求的默认导出模式（具体写法请查阅你所用 RN 版本的官方 spec 示例，不同小版本语法细节可能微调）。

**动手前建议**：先在你的 RN 版本官方文档里找一个最简单的官方 spec 示例（比如获取设备信息类的模块），照着改，而不是凭记忆从零写——TurboModule spec 的语法约束比普通 TS 严格，直接抄官方最新示例结构最省事。

## 三、原生实现要注意的两个 Day4 提到的约束

回顾 Day4 学的 `HostObject`/`HostFunction` 生命周期约束，落到 TurboModule 原生实现层面：
1. 如果你的原生方法要做**耗时操作**（网络请求、文件 IO），不要在 JSI 同步调用路径里直接阻塞——大部分 TurboModule 方法仍支持声明为返回 `Promise`（异步），只有明确需要同步返回值的场景才用同步方法，滥用同步调用会阻塞 JS 线程；
2. 模块析构/清理逻辑要轻量、线程安全，不要在清理阶段做重活或反向调用 JS。

## 四、动手实验任务（demos/day13/）

1. 选一个简单功能（建议：读取设备电量 / 显示一个原生 Toast / 读取剪贴板），写 `Native<YourModule>.ts` spec；
2. 配置 `codegenConfig`，实际跑一次 Codegen 命令，**把生成的目录结构截图或文件树存进 `demos/day13/screenshots/`**；
3. 补上 Android 或 iOS 至少一个平台的原生实现（哪个平台你更熟悉就先做那个）；
4. 在 JS 侧调用，验证真的能拿到原生返回值；
5. **真实记录**：Codegen 报错遇到过什么类型解析问题、原生实现编译遇到过什么坑，写入 `demos/day13/observations.md`。

## 五、我之前以为…其实是…（本日为实战引导日，此处留空，等你实际跑完模块后，根据你真实踩的坑填写，不要用本文内容替代）

> 本节严格遵循"实验必须本地实测"硬规则，AI 不代写你的踩坑记录。

## 六、验收清单

- [ ] 成功创建符合命名/类型约束的 spec 文件
- [ ] 实际跑通 Codegen，见到生成的抽象类文件
- [ ] 至少一个平台的原生实现编译通过
- [ ] JS 侧调用拿到真实原生返回值
- [ ] `demos/day13/observations.md` 填入真实踩坑记录

## 七、Day 14 预告

Day14 换一个方向：自定义一个 **Fabric Native Component**（不是原生方法调用，是自定义原生 UI 组件），会用到 Day10 提到的 `NativeComponent` 后缀命名约定和 `ComponentDescriptors`/`Props`/`ShadowNodes` 生成物。

**预读问题**：如果要写一个"原生地图组件"，你觉得 Props 该怎么从 JS 传到原生 View？跟普通 TurboModule 的参数传递有什么本质不同（提示：一个是方法调用，一个是持续存在的 UI 实例）？
