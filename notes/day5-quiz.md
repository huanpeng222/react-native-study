# Day 5 自测 · Hermes 引擎

> 先自己答，再点开核对。

---

**1. Hermes 只关注哪三个指标？它追求"JS 执行速度跑分"吗？**

<details><summary>参考答案</summary>

三个指标：**TTI（可交互时间）、下载体积（APK 体积）、内存占用**。
**不追求**长跑分/峰值计算性能。所有架构决策都围绕这三个"冷启动/低端机/大代码量"强相关的指标做取舍。
</details>

**2. 一般 JS 引擎流程是"加载源码→解析→生成字节码→执行"，Hermes 改了哪一步？**

<details><summary>参考答案</summary>

用 **AOT（Ahead-of-Time）编译器**，把"解析+编译字节码"这步从**运行时提前到 App 构建阶段**。启动流程变成：Metro 打 bundle → hermesc 编译成 `.hbc` 字节码 → App 启动直接加载 `.hbc` 执行。
</details>

**3. AOT 预编译除了"少了运行时编译"，还带来哪些好处？**

<details><summary>参考答案</summary>

① 编译提前，可花更多时间做整体优化（函数去重、字符串表打包），字节码更小更高效；
② 字节码可被 **mmap 内存映射后按需读取**，不用一次性读完；
③ 映射的是只读文件，Android 内存紧张时这部分最多被换出、**不会导致进程被杀**，对低端设备存活率关键。
</details>

**4.（易错）Hermes 用字节码，包体积一定更小吗？**

<details><summary>参考答案</summary>

不一定。**压缩后的字节码体积其实比压缩后的 JS 源码略大**，但因为 Hermes 运行时（native code）体积更小，综合下来 Android RN 应用整体包体积反而下降。
</details>

**5. Hermes 为什么没有 JIT？给出官方三点理由。**

<details><summary>参考答案</summary>

① JIT 需要启动后"预热"，预热本身拖慢或无法改善 TTI；
② JIT 增加 native 代码体积和内存占用（两个负向指标）；
③ 结论：JIT 大概率让三个核心指标变差，所以主动砍掉，把优化重心全放在**解释器执行效率**上。
**代价**：CPU 密集、长跑分场景会输给带 JIT 的引擎——这是主动权衡，不是技术不足。
</details>

**6. Hades GC 的三个关键特性名词是什么？**

<details><summary>参考答案</summary>

① **分代回收（Generational）**：新生代/老生代，基于"大部分对象短命"假设，避免每次全堆扫描；
② **并发标记（Concurrent Marking）**：标记工作在后台线程做，主线程停顿压缩到很短（社区估算 ~2ms）；
③ **非连续堆（Noncontiguous）**：多个固定大小段组成，按需分配 VA 空间、用完归还 OS。
（还有一条：**可移动对象（Moving）**，用于碎片整理和归还内存段。）
</details>

**7. Hermes 和 JSI 是什么关系？**

<details><summary>参考答案</summary>

Hermes 是一个**实现了 JSI Runtime 接口的具体 JS 引擎**（对应 `HermesRuntime`）。JSI 定义"JS 引擎该暴露什么 C++ 接口"，Hermes 是其中一个具体实现（JSC/V8 理论上也能实现自己的 Runtime 接入），但 Hermes 是官方默认深度整合、专为 RN 调优的选择。
</details>

**8.（诚实性提醒）"Hades GC 停顿 2ms"这个数字能直接当面试答案背吗？**

<details><summary>参考答案</summary>

要谨慎。这是**社区文章的估算数字，不是本教程本地实测**。面试若要精确数字，建议查阅具体版本的 benchmark。回答时可以说"社区估算在 2ms 级别"，别说死成实测结论——这符合本项目"实测优先、来源标注"的硬规则。
</details>
