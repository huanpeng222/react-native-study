# Day 17 · 打包发布：Metro 深入 + OTA 热更新 + 多端构建发布流程

> 类型：实战 | 源码依据：Day1 已学 `metrobundler.dev/docs/concepts`；OTA 方案对比部分参考行业实践文章（`blog.codemagic.io`、社区评测），**具体厂商定价/服务状态变化快，务必以你评估时的官方最新信息为准**，本教程只给决策框架。

## 入场自测题

1. Day1 学的 Metro 三阶段分别是什么？
2. 如果 App Store 审核要 2-3 天，业务方要"今天修复一个紧急 bug"，你有哪些选择？

---

## 一、Metro 深入：三阶段在生产构建里的具体产物

回顾 Day1：Resolution → Transformation → Serialization。生产发布时，这三阶段的产物最终交给 Hermes Compiler（Day5）：

```
入口文件
  ↓ Resolution：构建完整依赖图
  ↓ Transformation：转译 JSX/TS，多核并行
  ↓ Serialization：合并成一个或多个 bundle 文件
  ↓（若启用 Hermes，几乎所有新架构项目默认启用）
Hermes Compiler (hermesc) 编译 bundle → .hbc 字节码
  ↓
打进最终的 APK/IPA
```

**多 bundle vs 单 bundle**：Metro 默认输出单一 bundle，但支持配置代码分割（如按路由懒加载的 bundle 拆分），具体拆分策略和收益需要结合应用规模评估，属于进阶配置，本教程不展开逐行配置（避免脱离你实际项目版本给出过时配置项）。

## 二、多端构建发布流程要点

- **iOS**：Xcode Archive → App Store Connect 上传 → TestFlight/审核 → 上架；
- **Android**：Gradle 构建 AAB/APK → Google Play Console 上传 → 内部/封闭/生产测试轨道 → 上架；
- **CI/CD 常见做法**：用 Fastlane、EAS Build、Codemagic 等工具把上述流程自动化，区分 dev/staging/production 三种构建变体，各自指向不同的 API 环境和签名配置。

**新架构对构建流程的影响**：官方结论——新架构改变的是运行时 JS-Native 通信机制，**不改变**打包、签名、上架这套发布流程本身。真正需要留意的是：确保 CI 环境的 RN 版本、Hermes 版本与本地开发环境一致，避免因环境差异导致的构建产物行为不一致。

## 三、OTA 热更新：解决"审核周期太长"的问题，但有边界

**OTA 能做的**：推送 JS/TS 代码变更、JSON 配置、从 JS 引用的图片资源、样式改动——本质上是**只更新 JS bundle**，不重新走应用商店审核。

**OTA 不能做的**（这是硬边界，行业文章一致强调）：
- 原生代码变更（Swift/Kotlin/Objective-C/Java）；
- 原生模块的配置变更；
- `AndroidManifest.xml`/`Info.plist` 里的权限声明；
- App 二进制结构本身的变化。

**如果你的更新涉及原生代码，必须走应用商店审核，OTA 无法绕过。**

## 四、OTA 方案选择的决策框架（不做具体产品推荐，给评估维度）

| 评估维度 | 说明 |
|---|---|
| 是否已用 Expo | 如果项目基于 Expo，官方托管方案（如 EAS Update）集成成本最低；纯 Bare RN 项目需要看该方案是否支持 |
| 自建 vs 托管 | 自建（S3+CDN 等）掌控度高但需要自己运维监控、处理回滚；托管方案省运维但有成本和厂商锁定风险 |
| 回滚能力 | 评估方案是否内置"一键回滚到上一个稳定 bundle"能力，这是生产事故时的救命机制 |
| Hermes 字节码版本一致性 | **关键风险点**（Day16 已提）：OTA bundle 编译时的 Hermes 版本必须和用户设备原生二进制内置的 Hermes 版本兼容，CI/CD 环境和构建原生包的环境要用一致的工具链版本 |
| 新旧架构迁移窗口期的特殊处理 | 迁移期间用户群体会同时存在"旧架构原生包"和"新架构原生包"两种设备，此时推送的 OTA bundle 必须同时兼容两种运行时，行业实践建议在迁移窗口期保守推送、避免推送假设新架构专属行为的代码，等旧架构用户占比降到可忽略后再放开 |

**行业趋势提醒**（截至你学习时请自行核实最新状态）：Microsoft App Center 的 CodePush 服务已进入退役/迁移阶段，社区出现了多个继任方案（Expo EAS Update、开源自建方案如 HotUpdater 等），选型前建议查询当前时间点的官方公告确认服务状态，**不要依赖本教程给出的具体服务名称做最终决策**，技术生态变化速度快。

## 五、字节码差分更新（Bytecode Diffing）：了解即可，细节以官方文档为准

部分现代 OTA 方案（如 Expo 生态较新版本）支持"只传输两次构建之间字节码差异的部分"而不是整个 bundle，理论上能大幅减少更新包体积。这是 Hermes 字节码格式特性带来的可能性（回顾 Day5 字节码的紧凑设计），具体压缩率、支持的 SDK 版本以官方发布记录为准，不作为本教程的确定性结论。

## 六、动手实验任务（demos/day17/）

1. 完整走一遍你熟悉平台（Android 或 iOS）的本地 Release 构建流程，记录构建产物大小；
2. 对比开启/关闭 Hermes 的构建产物体积差异（如果项目允许切换）；
3. 如果条件允许，接入一个 OTA 方案的最小示例（哪怕只是官方 Demo），实际推送一次热更新，观察设备端收到更新的完整链路，记录真实耗时和体验。

## 七、验收清单

- [ ] 能说清 OTA 能做什么、不能做什么的边界
- [ ] 能说出评估 OTA 方案时至少 4 个关键维度
- [ ] 理解 Hermes 字节码版本不一致可能导致的 bundle 加载问题
- [ ] 知道新旧架构迁移窗口期对 OTA 推送策略的特殊要求

## 八、Day 18 预告：进入综合项目周

实战周（Day12-17）结束。Day18 开始设计一个综合项目——**mini-bridge 或 mini shadow-tree diff 复刻**，用 200-500 行代码把 Day2（Bridge 协议）或 Day6-7（Shadow Tree diff）的核心机制自己实现一遍，这是检验源码理解程度最直接的方式。

**预读问题**：如果只能选一个复刻，你会选 mini-bridge（重点是序列化协议 + 消息队列）还是 mini-shadow-tree-diff（重点是不可变树 + diff 算法产出 mutation 列表）？为什么？
