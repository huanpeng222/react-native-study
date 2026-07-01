# React Native Source Study

React Native 源码学习项目，是 [react-source-study](https://github.com/huanpeng222/react-source-study) 的姊妹项目，沿用同一套 AI 协作学习协议（教练式引导 + 每日4件套 + 跨设备git接力）。

前置：已完成 React 源码系统学习（Fiber/Hooks/Context/Lane/Suspense）。本项目在此基础上学习 RN 特有机制：Bridge → JSI/Fabric/TurboModules → Hermes → 跨端工程化实战。

> **2026-07-01 更新**：应学习者要求压缩为 **20 天**，且 `notes/day1.md ~ day20.md` 已一次性完整生成（源码周 D1-11 + 实战周 D12-17 + 综合项目周 D18-20）。实战/综合项目周的 `demos/` 与 `dayN-summary.md` 中的"我之前以为…"仍需学习者实际动手后真实回填，AI 未代填，遵守"实验必须本地实测"硬规则。

## 快速开始

1. 阅读 [`STUDY_PROTOCOL.md`](./STUDY_PROTOCOL.md) —— AI 协作契约
2. 阅读 [`meta/roadmap.md`](./meta/roadmap.md) —— 20 天总路线图
3. 直接从 [`notes/day1.md`](./notes/day1.md) 开始阅读，按天推进；每天做完 `notes/dayN.md` 末尾的"动手实验任务"后，把真实结果写入 `demos/dayN/observations.md`

## 进度看板

| Day | 主题 | 类型 | 状态 |
|---|---|---|---|
| D1 | RN 整体架构总览：新旧架构对比 + 三线程模型 + Metro | 源码 | ✅ 已生成 |
| D2 | 旧架构核心：Bridge + MessageQueue 序列化协议 | 源码 | ✅ 已生成 |
| D3 | 旧架构问题总结 + 新架构四大重构动机 | 串讲 | ✅ 已生成 |
| D4 | JSI：HostObject、同步调用 | 源码 | ✅ 已生成 |
| D5 | Hermes：AOT 字节码、无 JIT、Hades GC | 源码 | ✅ 已生成 |
| D6 | Fabric 渲染管线：Render/Commit/Mount | 源码 | ✅ 已生成 |
| D7 | Fabric 细节：View Flattening + 线程模型 | 源码 | ✅ 已生成 |
| D8 | RuntimeScheduler：事件循环调度 | 源码 | ✅ 已生成 |
| D9 | Yoga 布局引擎 | 源码 | ✅ 已生成 |
| D10 | TurboModules + Codegen | 源码 | ✅ 已生成 |
| D11 | 新旧架构综合对比（面试串讲） | 串讲 | ✅ 已生成 |
| D12 | React Navigation + 状态管理适配 | 实战 | ✅ 已生成（待动手） |
| D13 | 手写 TurboModule | 实战 | ✅ 已生成（待动手） |
| D14 | 自定义 Fabric Component | 实战 | ✅ 已生成（待动手） |
| D15 | 列表虚拟化 + 启动优化 | 实战 | ✅ 已生成（待动手） |
| D16 | Hermes 字节码分析 + 内存/掉帧排查 | 实战 | ✅ 已生成（待动手） |
| D17 | Metro 深入 + OTA + 多端发布 | 实战 | ✅ 已生成（待动手） |
| D18 | 综合项目设计 | 综合 | ✅ 已生成（待动手） |
| D19 | 综合项目编码 | 综合 | ✅ 已生成（待动手） |
| D20 | 复盘总结 + 面试口述稿 | 综合 | ✅ 已生成 |

## 目录结构

```
react-native-source-study/
├── STUDY_PROTOCOL.md   # AI 协作契约（教学规则）
├── README.md            # 本文件
├── notes/                # 每日教程/精简笔记/自测题
├── demos/                # 每日可跑实验代码
└── meta/
    ├── roadmap.md                  # 总路线图
    └── cognitive-corrections.md    # 认知纠正累计
```
