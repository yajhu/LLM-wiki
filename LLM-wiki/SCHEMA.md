# Wiki Schema

## Domain
AI/LLM（大语言模型）应用开发 — 涵盖 Agent 开发、Claude Code、编程工作流、设计系统、UI 生成等

## Conventions
- 文件名：小写、中划线、无空格（如 `superpowers-framework.md`）
- 每个 wiki 页面以 YAML frontmatter 开头（见下方）
- 使用 `[[wikilinks]]` 建立页面间链接（每个页面至少 2 个外链）
- 更新页面时，必须更新 `updated` 日期
- 每个新页面必须添加到 `index.md` 相应 section
- 每个操作必须追加到 `log.md`

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: [from taxonomy below]
sources: [raw/articles/source-name.md]
---
```

## Tag Taxonomy

### 工具/框架 (Tools & Frameworks)
- agent-framework: Agent 开发框架（如 Superpowers）
- mcp: Model Context Protocol 相关
- ui-tool: UI 生成/绘制工具
- web-scraper: Web 爬虫框架

### 技术/方法 (Techniques & Methods)
- prompt-engineering: 提示词工程
- vibe-coding: Vibe coding 方法论
- tdd: 测试驱动开发
- sdd: 规范驱动开发 (Spec-Driven Development)

### 设计/规范 (Design & Specs)
- design-system: 设计系统
- claude-design: Claude Design 相关
- architecture-diagram: 架构图工具

### 资源/集合 (Resources & Collections)
- github-repo: GitHub 仓库
- skills: Claude Code / Agent Skills
- best-practice: 最佳实践

### 平台/服务 (Platforms & Services)
- atlassian: Atlassian 工具（Jira, Confluence）
- openai: OpenAI 相关
- anthropic: Anthropic/Claude 相关

### 领域 (Domains)
- llm: 大语言模型
- coding: 编程开发
- android: Android 开发

## Page Thresholds
- **创建页面**：当一个实体/概念出现在 2+ 来源中 OR 是某一来源的核心内容
- **添加到现有页面**：当来源提到的内容已被覆盖时
- **不创建页面**：仅一次提及、次要细节或超出领域的内容
- **拆分页面**：超过 ~200 行时拆分为子主题
- **归档页面**：内容完全被取代时移到 `_archive/`，从 index 删除

## Entity Pages
每个 notable entity 一个页面，包含：
- 概述/是什么
- 关键事实和日期
- 与其他 entity 的关系 ([[wikilinks]])
- 来源引用

## Concept Pages
每个概念/主题一个页面，包含：
- 定义/解释
- 当前知识状态
- 开放问题或争论
- 相关概念 ([[wikilinks]])

## Comparison Pages
对比分析，包含：
- 对比内容和原因
- 对比维度（表格格式优先）
- 结论或综合
- 来源

## Update Policy
新信息与现有内容冲突时：
1. 检查日期 — 新来源通常取代旧来源
2. 真正矛盾时，注明双方立场和日期
3. 在 frontmatter 标记：`contradictions: [page-name]`
4. 在 lint 报告中标记待用户审核

## Log Policy
- 当 log.md 超过 500 条时轮换：重命名为 `log-YYYY.md`，开始新文件
