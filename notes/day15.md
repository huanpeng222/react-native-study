# Day 15 · 性能优化一：列表虚拟化原理（VirtualizedList/FlatList/FlashList）+ 启动优化

> 类型：实战 | 源码/资料依据：`VirtualizedList` 是 RN 官方长列表核心抽象层，`FlashList` 是 Shopify 开源库；本日部分描述来自社区技术文章整理，凡涉及具体性能数字（如"内存降低50%"）标注为社区测评结果，非本教程本地实测，实际收益请以你项目里的真实 profiling 数据为准。

## 入场自测题

1. 一个 10000 条数据的列表，直接 `.map()` 渲染会发生什么？（联系 Day6 学的 600-1000 节点规模数据）
2. `FlatList` 和 `FlashList` 最核心的实现思路差异是什么？

---

## 一、为什么长列表必须"虚拟化"

回顾 Day6：一棵正常复杂度的页面 Shadow Tree 大约有 600-1000 个节点（View Flattening 前）。如果一个列表有 10000 条数据，每条渲染成一个稍微复杂点的 item（图片+文字+样式），直接全部渲染意味着这棵树的规模会**指数级失控**——不仅初始渲染耗时爆炸，Yoga 布局计算、Tree Diffing、内存占用全部跟着线性甚至更差增长。

**虚拟化的核心思路**：只渲染**可视区域 + 周围缓冲区（window）内**的 item，其余数据只存在于 JS 层的数组里，不创建对应的 Shadow Node / 原生 View。

## 二、VirtualizedList 组件关系图

```
ScrollView          —— 把所有内容全部渲染，直接对接原生滚动
   ↑ 被包装
VirtualizedList      —— 虚拟列表的核心实现（长列表优化的主战场）
   ↑ 被包装
FlatList             —— 一维列表，大部分配置项来自 VirtualizedList
SectionList          —— 底层用 VirtualizedSectionList，把二维分组数据转成一维喂给 VirtualizedList
```

`VirtualizedList` 是 `PureComponent`：props 不变就不重绘（意味着你传入的数据/渲染函数如果每次都是新引用，会导致优化失效——这是常见的实践坑）。

## 三、VirtualizedList 关键配置项（社区实践总结，建议结合官方文档核实具体默认值）

| 配置项 | 作用 |
|---|---|
| `initialNumToRender` | 首批渲染的元素数量，覆盖首屏即可，这批元素会一直留在内存里 |
| `windowSize` | 渲染窗口大小（以视口高度为单位的倍数），窗口外内容会被替换为空白（Blank） |
| `maxToRenderPerBatch` | 一次批量渲染的最大数目 |
| `updateCellsBatchingPeriod` | 批量渲染更新的间隔时间 |
| `getItemLayout` | 如果每项高度固定/可预测，提供这个函数可以让列表**跳过运行时测量**，直接算出位置——显著提升大列表性能 |
| `removeClippedSubviews` | 移除已经不可见的子视图（社区反馈这个选项历史上有兼容性问题，谨慎使用并实测验证） |

**核心机制**：随着滚动，渲染窗口跟着移动；远离可视区域的 item 会以**低优先级**渲染（在其他交互处理完之后才处理），窗口之外的内容用空白占位——这是"内存换体验"的权衡：换来了内存可控，代价是快速滚动时可能看到短暂空白（这是 `FlatList` 常被诟病的"白屏"问题的根源）。

## 四、FlatList 的核心限制：Create → Destroy → Create 循环

`FlatList` 遵循一个"创建→销毁→重建"的循环：item 滚出窗口就被卸载，滚回来时**从头重新创建**——重新走一次挂载、重新走一次布局计算、重新走一次 React reconciliation。列表规模小到中等时这没问题，但规模大、item 复杂（图片、卡片、嵌套组件）、滚动快时，会暴露出：
- 频繁挂载/卸载带来的 CPU 开销；
- 布局重新计算带来的 UI 线程压力；
- 图片重复加载带来的内存抖动；
- 快速滚动时出现的可见空白。

## 五、FlashList 的核心思路：Cell Recycling（视图回收）

Shopify 开源的 `FlashList` 换了一个模型：**创建一次，反复复用（Create once → Reuse repeatedly）**。

- 固定数量的"cell"（视图容器）被创建出来；
- 滚动时，旧的 cell **不销毁**，只是把里面绑定的数据换掉（类似原生 Android `RecyclerView`/iOS `UITableView` 的 cell 复用模式）；
- 布局计算更多地下沉到原生层处理，减少 JS 线程负担和 Bridge/JSI 通信开销。

**复用比创建便宜的原因**：省掉了组件挂载（mount）的完整生命周期开销，减少垂圾回收压力，减少内存抖动——这是"复用"作为通用性能优化思路在 RN 列表场景的具体体现，同样的思路你在 Web 端虚拟列表库（如 `react-window`）里也能看到。

**如何选择**（社区实践建议，非官方强制规定）：列表规模小/中等、性能已经够用 → `FlatList` 足够，依赖少；列表规模大（成百上千条）、item 复杂（图片卡片）、性能是硬指标 → 优先评估 `FlashList`。

## 六、启动优化的关联知识点（串联 Day5 Hermes）

冷启动优化的核心抓手，很多已经在前面的 Day 里学过原理：
- **Hermes 字节码预编译**（Day5）：减少运行时解析编译开销；
- **TurboModules 懒加载**（Day10）：减少启动时不必要的原生模块初始化；
- **首屏列表 `initialNumToRender` 控制得当**：避免首屏渲染过多不可见内容；
- **图片资源的合理预加载/懒加载策略**：属于应用层优化，不是本教程源码周覆盖范围，建议实战时结合具体图片库（如 `expo-image`、`react-native-fast-image`）实测。

## 七、动手实验任务（demos/day15/）

1. 用 `FlatList` 渲染一个 5000 条假数据的列表（每条含图片占位+文字），记录首次渲染耗时、快速滚动时是否出现白屏；
2. 加上 `getItemLayout`（假设固定高度场景），对比前后滚动流畅度的主观感受，条件允许用 Performance Monitor 记录 JS/UI 线程 FPS；
3.（可选，如果环境允许）换成 `FlashList` 跑同样数据量，对比两者实测差异，**把真实 FPS/内存数据写入 observations.md**，不要用本文提到的"降低50%"这类社区数字代替你的实测结果。

## 八、验收清单

- [ ] 能说清"虚拟化"的核心思路（只渲染可视区域+缓冲区）
- [ ] 能画出 ScrollView/VirtualizedList/FlatList/SectionList 的包装关系
- [ ] 能说出 `FlatList` 的核心限制（Create→Destroy→Create）和 `FlashList` 的核心思路（Cell Recycling）
- [ ] 完成实验并记录真实数据

## 九、Day 16 预告

Day16 学 Hermes 字节码分析方法论，以及通用的内存/掉帧排查思路——把 Day5 学的 Hermes 理论用到实际调试工具链上。

**预读问题**：如果你要排查一次"App 内存持续上涨不释放"的问题，你会先看什么信号？
