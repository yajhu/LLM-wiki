# subagent-driven-development

## 概述
子代理驱动开发是一种将大任务分解为小任务，分配给多个子代理并行处理的方法。

## Superpowers 框架的使用方式

### 单任务分叉
```
"use subagent-driven-development，按计划执行这个需求。"
```

### 多个独立问题并行
```
"use dispatching-parallel-agents，这里有 3 个彼此独立的问题，请并行调查和处理：
- [问题 1]
- [问题 2]
- [问题 3]
"
```

## 注意事项
- 每个子任务完成后都要做规范检查和代码质量检查
- 子代理只处理自己的问题域
- 最后汇总结果

## 相关资源
- [[superpowers-framework]]
- [[agentic-engineering]]

## 相关概念
- [[agentic-engineering]]
