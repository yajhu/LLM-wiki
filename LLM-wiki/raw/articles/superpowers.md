# Superpowers Framework

> Source: https://github.com/obra/superpowers
> 微信公众号: https://mp.weixin.qq.com/s/F1g7QRySeAB9cbRwzvN9mw

## 基本信息
- **Stars**: 161,719
- **全名**: obra/superpowers
- **描述**: An agentic skills framework & software development methodology that works.
- **License**: MIT

## 核心定位
Superpowers 是一个 Agentic Skills 框架和软件开发方法论，让 AI 编码助手能够更高效、更准确地完成开发任务。

## 常用提示词（可直接复制使用）

### 1. 做新功能前：先梳理需求
```
"use brainstorming，帮先梳理这个需求，不要直接写代码。"
```
需求确认要点：
- 目标和使用流程
- 边界条件和成功标准
- 给出 2-3 种方案并推荐一个

### 2. 方案确认后：拆解实现计划
```
"use writing-plans，根据已经确认的方案，输出一份可执行的实现计划。"
```
要求：
- 按小步拆解
- 标出涉及文件
- 每步都写清楚验证方式
- 尽量按 TDD 思路组织

### 3. 开工前：创建隔离工作区
```
"use using-git-worktrees，为这个需求创建一个隔离的 worktree 和新分支，并确认项目基线可运行。"
```

### 4. 按计划执行：别跳步
```
"use executing-plans，按照这份计划逐步骤执行。"
每完成一个阶段，都告诉我：
- 做了什么
- 验证了什么
- 下一步是什么
```

### 5. 想加速：让多个 agent 分工
```
"use subagent-driven-development，按计划执行这个需求。"
```
把独立任务分给子 agent 处理，每项任务完成后都要做规范检查和代码质量检查。

多个独立问题时可以这样用：
```
"use dispatching-parallel-agents，这里有 3 个彼此独立的问题，请并行调查和处理：
- [问题 1]
- [问题 2]
- [问题 3]
"
```

### 6. 修 bug 时：先找根因
```
"use systematic-debugging，先帮我定位根因，不要直接给修复方案。"
```
问题现象：[把报错、日志或异常现象写在这里]
请先复现问题、收集证据、分析最近变更，再给修复建议。

### 7. 实现功能或修 bug：强制走 TDD
```
"use test-driven-development，按 TDD 方式实现这个需求。"
```
先写失败测试，确认失败，再写最小实现让测试通过，最后再重构。

修 bug 时也可以这样说：
```
"use test-driven-development，先为这个 bug 写一个稳定复现的失败测试，再做最小修复。"
```

### 8. 完成后：先 review，再验证，再收尾
**先做 review：**
```
"use requesting-code-review，对刚才的改动做一次严格的 review。"
```
重点检查：
- 是否符合原始需求
- 是否有行为回归
- 是否遗漏边界条件
- 测试是否充分

**再做验证：**
```
"use verification-before-completion，在你声称这项工作完成之前，先跑完整验证，并告诉我实际运行了哪些命令、结果是什么。"
```

**最后收尾：**
```
"use finishing-a-development-branch，这项开发已经完成，请带我完成收尾流程：
- 先确认测试通过
- 再给我 merge、PR、保留分支或丢弃分支的选项
"
```

## 最收藏的 4 条万能提示词

| 场景 | 提示词 |
|------|--------|
| 新功能 | "use brainstorming，帮先澄清这个需求并给出方案，不要直接写代码。" |
| 开始实现 | "use writing-plans，根据确认后 的方案输出实现计划，按小步拆解，标注文件、测试和完成标准。" |
| 修 bug | "use systematic-debugging，先定位根因，再给修复方案，不要直接猜。" |
| 宣布完成前 | "use verification-before-completion，先验证再下结论，把实际运行的验证命令和结果告诉我。" |

## 相关资源
- [[superpowers-workflow]]
- [[tdd]]
- [[prompt-engineering]]
- [[subagent-driven-development]]

## 来源
- GitHub: https://github.com/obra/superpowers
- 微信公众号实操手册: https://mp.weixin.qq.com/s/F1g7QRySeAB9cbRwzvN9mw
