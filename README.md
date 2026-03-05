# Meta-Prompt Generator

> 用来生成提示词的提示词 — A prompt that helps you create prompts

基于 [Dan Koe 的元提示词方法论](https://www.youtube.com/@DanKoe)，通过 **Claude Code 自定义命令** 实现。将你的专家知识转化为结构严谨、可复用的专业级 AI 提示词（500-2000 字），直接使用 Claude Max 订阅额度，零额外成本。

## 为什么需要元提示词？

大多数人不擅长从零编写复杂的提示词，往往需要数小时反复修改。元提示词解决这个问题：

- **它是一个"提示词工程师"** — 通过结构化采访收集你的需求和专业知识
- **它让 AI 先提问再动手** — 不再盲目猜测你的意图，而是像教练一样引导你
- **它输出一致的高质量结果** — 每次生成的提示词都遵循经过验证的 5 板块结构

## 工作原理

```
你的专家知识 + 元提示词 → Claude Code → 结构化的专业级提示词 → 保存到提示词库
```

### 三阶段工作流

1. **需求采集** — Claude 每次问你 1-2 个问题（不会信息过载），逐步了解你的角色、专家知识和目标
2. **生成提示词** — 基于收集的信息，按 5 个固定板块生成完整提示词
3. **保存到库** — 自动保存为 `.md` 文件，随时可查阅和复用

### 生成的提示词结构（5 板块）

| 板块 | 内容 |
|------|------|
| **角色与使命** | AI 的专家身份和核心任务 |
| **专家知识库** | 你的方法论、框架、步骤（保留原汁原味） |
| **阶段一：采访** | AI 先向用户提问收集背景信息 |
| **阶段二：执行** | 基于采集信息 + 专家知识产出成果 |
| **约束与护栏** | 质量标准和行为规则 |

## 安装

### 前提条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 已安装
- Claude Pro / Max 订阅（用于 OAuth 额度）

### 一键安装

```bash
# 复制命令文件到 Claude Code 命令目录
mkdir -p ~/.claude/commands
cp commands/meta-prompt.md ~/.claude/commands/
cp commands/prompt-library.md ~/.claude/commands/

# 创建提示词库目录
mkdir -p ~/prompt-library
```

### 手动安装

1. 将 `commands/meta-prompt.md` 复制到 `~/.claude/commands/`
2. 将 `commands/prompt-library.md` 复制到 `~/.claude/commands/`
3. 创建 `~/prompt-library/` 目录

## 使用方法

### 生成提示词

在 Claude Code 中输入：

```
/meta-prompt
```

Claude 会启动采访流程：

```
Claude: 你想创建一个什么主题或角色的提示词？

你:     我想创建一个高转化率落地页文案专家

Claude: 你是否有专家级指令要提供？比如书籍摘要、方法论...

你:     以下是《Breakthrough Advertising》的核心框架：
        1. 市场认知的 5 个阶段...
        2. 6 种标题类型...

Claude: 我已收集到足够的背景信息，现在进入提示词生成阶段。
        [生成 500-2000 字的结构化提示词]
        [自动保存到 ~/prompt-library/]
```

### 管理提示词库

```bash
# 浏览所有已保存的提示词
/prompt-library

# 搜索关键词
/prompt-library 文案
```

在提示词库中你可以：
- **查看** — 显示完整提示词内容
- **复制** — 获取纯文本（不含 frontmatter），直接粘贴到 AI 对话
- **编辑** — 修改已保存的提示词
- **删除** — 移除不需要的提示词

### 使用生成的提示词

1. 打开一个新的 AI 对话（Claude.ai、ChatGPT、Gemini 等）
2. 将提示词完整粘贴为第一条消息
3. AI 会先通过提问了解你的具体情况（阶段一）
4. 然后基于专家知识产出成果（阶段二）

## 专家指令的来源

元提示词的威力取决于你喂给它的专家知识。以下是获取高质量专家指令的方法：

| 来源 | 方法 |
|------|------|
| **书籍** | 让 AI 先总结一本专业书籍，提取核心框架和步骤 |
| **YouTube 视频** | 用 AI 总结专家的教学视频，提炼操作方法论 |
| **课程笔记** | 整理在线课程的关键知识点和实操步骤 |
| **个人经验** | 将你多年的专业经验结构化为可复用的流程 |
| **行业文档** | 汇总行业最佳实践、SOP、操作手册 |

## 文件结构

```
~/.claude/commands/
├── meta-prompt.md          # /meta-prompt 命令 — 生成提示词
└── prompt-library.md       # /prompt-library 命令 — 管理提示词库

~/prompt-library/           # 提示词库（自动创建）
├── 2026-03-05-landing-page-copywriter.md
├── 2026-03-06-youtube-script-writer.md
└── ...
```

## 提示词文件格式

每个生成的提示词保存为 `.md` 文件，带有 YAML frontmatter：

```markdown
---
title: "高转化率落地页文案专家"
task: "基于《Breakthrough Advertising》方法论，写高转化率的落地页文案"
tags: [文案, 营销, 落地页]
created: 2026-03-05
---

# 高转化率落地页文案专家

## 角色与使命
你是一位资深直效营销文案专家...

## 专家知识库
...

## 阶段一：背景信息采集
...

## 阶段二：执行
...

## 约束与护栏
...
```

## 灵感来源

- [Dan Koe](https://www.youtube.com/@DanKoe) — 元提示词方法论
- *Breakthrough Advertising* by Eugene Schwartz — 市场认知阶段理论
- *$100M Offers* by Alex Hormozi — 价值阶梯框架

## License

MIT
