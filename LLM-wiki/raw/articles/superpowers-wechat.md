# Superpowers 实操手册：8条常用提示词

> Source: https://mp.weixin.qq.com/s/F1g7QRySeAB9cbRwzvN9mw
> Author: 硬核科技屋
> Date: 2026-04-15

## 文章概述
详细介绍 Superpowers 框架的 8 条常用提示词，可直接复制使用。

## 8条常用提示词

### 1. 做新功能前：先梳理需求
```
"use brainstorming，帮先梳理这个需求，不要直接写代码。"
```
需求确认要点：目标和使用流程、边界条件和成功标准、给出 2-3 种方案并推荐一个。

### 2. 方案确认后：拆解实现计划
```
"use writing-plans，根据已经确认的方案，输出一份可执行的实现计划。"
```
要求：按小步拆解、标出涉及文件、每步写清验证方式、尽量按 TDD 思路组织。

### 3. 开工前：创建隔离工作区
```
"use using-git-worktrees，为这个需求创建一个隔离的 worktree 和新分支，并确认项目基线可运行。"
```

### 4. 按计划执行：别跳步
```
"use executing-plans，按照这份计划逐步执行。"
```
每完成一个阶段，都报告：做了什么、验证了什么、下一步是什么。

### 5. 想加速：让多个 agent 分工
```
"use subagent-driven-development，按计划执行这个需求。"
```

多个独立问题时：
```
"use dispatching-parallel-agents，这里有 3 个彼此独立的问题，请并行调查和处理"
```

### 6. 修 bug 时：先找根因
```
"use systematic-debugging，先帮我定位根因，不要直接给修复方案。"
```

### 7. 实现功能或修 bug：强制走 TDD
```
"use test-driven-development，按 TDD 方式实现这个需求。"
```

### 8. 完成后：先 review，再验证，再收尾
**先做 review：**
```
"use requesting-code-review，对刚才的改动做一次严格的 review。"
```

**再做验证：**
```
"use verification-before-completion，在你声称这项工作完成之前，先跑完整验证。"
```

**最后收尾：**
```
"use finishing-a-development-branch，这项开发已经完成，请带我完成收尾流程。"
```

## 相关资源
- [[superpowers-framework]]
- [[tdd]]
- [[prompt-engineering]]

## 来源
- 微信公众号: https://mp.weixin.qq.com/s/F1g7QRySeAB9cbRwzvN9mw
