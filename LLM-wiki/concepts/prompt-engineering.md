# prompt-engineering

## 概述
提示词工程是设计和优化与 LLM 交互的提示词的技术，以获得更好的输出。

## Superpowers 框架中的提示词模式

### 关键提示词
| 场景 | 提示词 |
|------|--------|
| 梳理需求 | `"use brainstorming，帮我先梳理这个需求"` |
| 制定计划 | `"use writing-plans，根据已确认的方案输出实现计划"` |
| 执行计划 | `"use executing-plans，按照这份计划逐步执行"` |
| 调试 | `"use systematic-debugging，先定位根因"` |
| 验证完成 | `"use verification-before-completion，跑完整验证"` |

## 核心原则
1. **具体化**: 给出明确的上下文和约束
2. **分步**: 大任务拆分为小步骤
3. **验证**: 要求 AI 验证每个步骤的结果
4. **迭代**: 根据反馈不断优化

## 相关资源
- [[superpowers-framework]]
- [[claude-code]]

## 来源
- GitHub: https://github.com/obra/superpowers
