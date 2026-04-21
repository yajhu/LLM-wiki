# 用"说话"的方式画架构图 - fireworks-tech-graph

> Source: https://mp.weixin.qq.com/s/GYOBQnW7zLSTa2PO7HDdYg
> Author: 极客之家
> Date: 2026-04-13

## 文章概述
介绍 fireworks-tech-graph 开源项目，可以通过自然语言描述生成架构图。

## 核心功能
用说话的方式画图，得到的是可以直接放文档和 PPT 的高清技术图。

## 7种视觉风格

| 风格 | 特点 |
|------|------|
| Flat Icon | 白色背景，彩色图标，适合博客文档 |
| Dark Terminal | 深色背景 + 彩虹配色，monospace 字体 |
| Blueprint | 深蓝底 + 网格线，工程蓝图风格 |
| Notion Clean | 极简白，单一强调色 |
| Glassmorphism | 深色渐变 + 毛玻璃卡片效果 |
| Claude Official | 米白背景，Anthropic 品牌色 |
| OpenAI Official | 纯白背景，绿色强箭头 |

## 支持的图表类型
- **AI/Agent 内置模式**: RAG Pipeline、Agentic RAG、Multi-Agent、Tool Call 等
- **14 种 UML 图**: 类图、组件图、部署图、时序图、ER 图等

## 形状和箭头语义
每种形状代表固定语义：
- LLM/模型：圆角矩形，双边框，带 ⚡ 图标
- Agent/编排者：六边形
- 向量库：带内圈的圆桩体
- 图数据库：三圆桩
- 工具/函数：矩形带 ⚙️ 图标
- 决策节点：菱形

箭头颜色和线型也有规则：实线是主数据流，虚线表示写入操作，弯曲箭头是反馈循环。

## 安装方式
```bash
# macOS
brew install librsvg

# Ubuntu/Debian
sudo apt install librsvg2-bin

# 安装 Skill
npx skills add yizhiyanhua-ai/fireworks-tech-graph
```

## 使用示例
```
画一张 Agentic RAG 架构图，Agent 核心层包含 Planner 和 Tool Selector，Memory 层包含 VectorDB 和 GraphDB，Dark Terminal 风格
```

## 相关资源
- [[architecture-diagram]]
- [[design-system]]

## 来源
- GitHub: https://github.com/yizhiyanhua-ai/fireworks-tech-graph
- 微信公众号: https://mp.weixin.qq.com/s/GYOBQnW7zLSTa2PO7HDdYg
