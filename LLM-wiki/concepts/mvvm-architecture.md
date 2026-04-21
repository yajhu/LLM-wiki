# mvvm-architecture

## 概述
MVVM（Model-View-ViewModel）是一种 Android 架构模式。

## Jetpack MVVM 最佳实践

### 核心组件
- **Model**: 数据层，包含 Repository 和数据源
- **View**: UI 层，负责展示
- **ViewModel**: 连接 View 和 Model，管理 UI 相关数据

### 最佳实践要点
1. ViewModel 不应持有 View 的引用
2. LiveData 用于数据观察
3. Repository 单一数据源原则
4. 依赖注入解耦

## 相关资源
- [[jetpack-mvvm-best-practice]]

## 相关概念
- [[android-development]]
