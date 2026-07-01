# Day 9 · Yoga 布局引擎：Flexbox 算法、核心数据结构、Measure/Layout 两阶段

> 类型：源码 | 源码依据：`reactnative.dev/docs/flexbox`（官方文档，RN 与 Web CSS 差异部分为官方原文）；Yoga 内部实现细节（`YGNode`/`yoga::Node`、算法流程）来自社区对 `facebook/yoga` 源码的解读整理，本教程标注清楚，具体行数/类结构建议后续动手实验时对照当前版本源码核实。

## 入场自测题

1. Web 的 `<div>` 默认横向排列还是纵向排列？RN 的 `<View>` 默认呢？
2. 父容器和子容器在布局计算时，怎么"互相协商"空间分配？

---

## 一、Yoga 是什么：一个不依赖任何 UI 框架的纯布局计算库

Yoga 是 Meta 开源的、用 **C++** 实现的独立 Flexbox 布局引擎。它的定位很干净：**只做一件事——根据节点的样式属性和层级关系，算出每个节点最终的位置和尺寸**，不管怎么画、不管用什么 UI 框架。这也是为什么 Yoga 能同时服务于 React Native、也能被其他非 RN 场景通过 C API 或语言绑定单独接入。

**为什么必须要有 Yoga（不能直接用宿主平台原生的布局系统）**：iOS 原生用 AutoLayout/Frame 计算，Android 原生用 Measure/Layout 过程（`LinearLayout`/`RelativeLayout` 等），Web 用 CSS Box Model——三套完全不同的布局模型。RN 要做到"一次编写，多端渲染一致"，就必须有一个**平台无关、独立计算**的布局引擎，用 Flexbox 规范统一表达，Yoga 就是这个"翻译官"角色。

## 二、Yoga 与 Fabric 渲染管线的接口位置（承接 Day6 Commit 阶段）

回顾 Day6：Commit 阶段的第一个子操作是 **Layout Calculation**，官方原文明确"这一步会调用 Yoga 计算布局"。具体分工：
- JS 侧把组件的 Flexbox 样式属性转换成 Yoga 能理解的属性设置到对应节点上；
- Yoga 在 C++ 层执行布局算法，算出每个节点的 `(x, y, width, height)`；
- 结果被写回 Shadow Node，供后续 Mount 阶段的 Tree Diffing 和 View Mounting 使用；
- 特殊组件（`Text`、`TextInput`）的测量依赖宿主平台文本渲染引擎，Yoga 会回调宿主平台定义的测量函数（比如文本要考虑字体度量，这类计算 Yoga 自己做不了，必须交还给平台）。

## 三、核心数据结构：每个视图对应一个布局节点

社区对源码结构的整理（`facebook/react-native` 仓库内嵌的 `ReactCommon/yoga` 目录）显示，Yoga 的核心是一棵由布局节点组成的树，每个节点持有：
- **样式属性**：`flexDirection`、`flexGrow`、`flexShrink`、`flexBasis`、`margin`、`padding` 等；
- **约束属性**：`minWidth`/`maxWidth`/`minHeight`/`maxHeight`；
- **子节点引用**：形成树状结构；
- **计算结果缓存**：算出来的 `computedWidth`/`computedHeight`/`computedLeft`/`computedTop`（避免重复计算）。

在 React Native 里，每个视图对应布局树里的一个节点，节点样式来自 JS 侧传下来的 style 对象。

**关于"性能优化手段"，社区文章中常提到的几点**（工程经验类描述，非本教程逐一验证）：
- **增量布局**：只对"脏"节点（样式或子节点发生变化的节点）重新计算，未变化的子树跳过；
- **缓存机制**：布局结果会被缓存，避免同一约束下重复计算；
- **零拷贝设计**：尽量减少布局过程中的数据复制开销。

## 四、Measure 与 Layout：父子之间的"协商"过程

Yoga 的核心工作可以概括成两个动作：
1. **Measure（测量）**：我（这个节点）到底需要多大空间？
2. **Layout（布局）**：我最终该被放在哪个位置？

这个过程本质是**父子节点之间的约束博弈**：
- 父容器给子节点传递一个"可用空间"的约束（比如"你最多只能用 300px 宽，别超"）；
- 子节点根据自己的样式（固定 `width`，还是 `flex: 1` 弹性占比，还是有 `minWidth`）决定自己"想要"多大空间；
- 如果子节点设置了固定 `width: 100`，它会"咬死"这个值不放；如果设置了 `flex: 1`，它会争取和其他 `flex` 兄弟节点按比例分配剩余空间。

**递归顺序**：布局计算通常按**后序遍历**进行——先递归算完所有子节点的布局，再根据子节点结果决定自己（父节点）的最终尺寸和位置。这是因为很多布局场景下，父节点的尺寸依赖子节点内容撑起来的尺寸（比如没设置固定高度的容器，高度由内容决定）。

**Flex-grow 的分配逻辑（示意，非逐行源码复述）**：假设父容器剩余可用空间是 `remainingSpace`，多个子节点各自有 `flexGrow` 权重，Yoga 会先把所有子节点的 `flexGrow` 权重求和，再按每个子节点权重占比分配剩余空间——这跟 Web CSS Flexbox 规范里 `flex-grow` 的语义是一致的算法思路。

## 五、RN 与 Web CSS Flexbox 的官方差异清单（这部分是官方文档原文，务必精确记忆）

`reactnative.dev/docs/flexbox` 明确列出的差异（**这是官方原文，不是社区总结**）：

| 属性 | Web CSS 默认值 | React Native 默认值 |
|---|---|---|
| `flexDirection` | `row` | **`column`** |
| `alignContent` | `stretch` | **`flex-start`** |
| `flexShrink` | `1` | **`0`** |
| `flex`（简写） | 支持三值（如 `flex: 1 1 auto`） | **只支持单个数字值**，需要拆开写 `flexGrow`/`flexShrink`/`flexBasis` |

**为什么 `flexDirection` 默认是 `column`**：手机屏幕是狭长的，用户上下滑动浏览内容是移动端最主流的交互习惯，把主轴默认设为纵向更符合直觉——这条设计动机是社区文章的合理推断，官方文档本身没有展开解释"为什么"，只陈述了"默认值不同"这个事实，记忆时把两者分开：**默认值不同是官方事实，"为了适配移动端阅读习惯"是推断性解释**。

**其他常被提及但需要谨慎对待的差异点**（社区资料，未逐一在本教程验证，供你后续查阅官方文档核实）：单位系统（RN 不支持 px/em 等单位，全部是逻辑像素）、样式继承（RN 默认不继承样式，`Text` 内嵌 `Text` 例外）、盒模型（`border-box` vs `content-box`）、`margin`/`padding` 简写属性不支持。这些点如果面试要用，建议先查阅你使用的 RN 版本的最新官方文档，因为随版本可能有调整（如 `gap`/`rowGap`/`columnGap` 已在 RN 0.71+ 加入支持）。

## 六、我之前以为…其实是…

1. **我之前以为** RN 的 Flexbox 和 Web CSS Flexbox 是完全一样的规范实现，**其实是**官方文档明确列出了至少 4 项默认值/语法差异（`flexDirection`、`alignContent`、`flexShrink`、`flex` 简写），迁移 Web 经验时不能想当然。
2. **我之前以为** `flexDirection` 默认值在两端应该一致，**其实是**官方就是把默认值定成了不同的值（RN 是 `column`，Web 是 `row`），这是刻意的设计选择，不是疏漏。
3. **我之前以为** Yoga 布局计算和文本测量是同一套逻辑，**其实是**遇到 `Text`/`TextInput` 这类依赖字体度量的组件，Yoga 会把测量工作**回调给宿主平台**完成，自己不直接算文本尺寸——这也解释了为什么"文字排版"相关的布局 bug 有时候是平台特定的。

## 七、验收清单

- [ ] 能说出 RN 与 Web CSS Flexbox 官方文档列出的至少 3 个默认值差异
- [ ] 能解释"为什么必须要有 Yoga"（平台布局系统三套不统一）
- [ ] 能说清 Measure 和 Layout 两个动作分别解决什么问题
- [ ] 能说出布局计算的递归顺序是后序遍历，并说出为什么

## 八、Day 10 预告

Day10 是新架构源码学习的最后一件：**TurboModules + Codegen**。重点是 spec 文件（`NativeXxx.ts`）的命名约定、Codegen 具体生成了哪些文件、懒加载的注册机制到底怎么实现"按需才初始化模块"。

**预读问题**：
1. 旧架构下 `NativeModules` 是启动时全量加载的，新架构怎么做到"用到才加载"？
2. Codegen 是在什么阶段跑的：写代码时、构建时、还是运行时？
