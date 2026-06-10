# Write a PRD

通过深入访谈、代码库核验和模块设计，将产品想法整理为清晰、可执行且持久有效的产品需求文档（PRD）。支持定义用户故事、技术决策、测试方案与范围边界，并输出为 GitHub Issue 或 Markdown 文件。

Create durable Product Requirements Documents through user interviews, codebase exploration, and module sketching, then publish them as GitHub issues or local Markdown files.

## 功能特点

- 深入访谈用户，逐步确认需求与关键决策
- 检查现有代码库，验证需求背景和当前行为
- 设计职责清晰、易于独立测试的模块
- 记录用户故事、技术决策、测试策略与范围边界
- 避免易失效的文件路径、行号和代码片段
- 优先发布为 GitHub Issue，无远程仓库时保存为本地 Markdown

## 工作流程

1. 收集详细的问题描述和候选解决方案。
2. 探索代码库并验证现状。
3. 逐项访谈并解决设计决策。
4. 规划主要模块与测试范围。
5. 生成并发布 PRD。

完整行为规范参见 [`SKILL.md`](./SKILL.md)。

## 安装到 Codex

使用 Codex skill 安装器，从此仓库根目录安装：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo Run077/write-a-prd \
  --path . \
  --name write-a-prd \
  --method git
```

也可以手动克隆到 Codex skills 目录：

```bash
git clone https://github.com/Run077/write-a-prd.git ~/.codex/skills/write-a-prd
```

安装后请重启 Codex，使新 skill 生效。

## 使用方式

向 Codex 描述需要整理为 PRD 的功能，例如：

```text
Use $write-a-prd to create a PRD for adding team invitations to this project.
```

或者：

```text
请使用 write-a-prd，为这个项目的团队邀请功能编写 PRD。
```

## PRD 输出结构

生成的 PRD 通常包含：

- Problem Statement
- Solution
- User Stories
- Implementation Decisions
- Testing Decisions
- Out of Scope
- Further Notes

## 仓库结构

```text
.
├── SKILL.md
├── README.md
├── LICENSE
└── agents/
    └── openai.yaml
```

## 来源

本 skill 基于 Matt Pocock 的 `write-a-prd` 思路，并参考了 [`cbzehner/skill-write-a-prd`](https://github.com/cbzehner/skill-write-a-prd) 的实现。

## License

本项目使用 [MIT License](./LICENSE)。
