# Context Engineering Skill

基于微软研发团队AI实践经验与GitHub Copilot Token优化研究，提炼的上下文工程(Context Engineering)最佳实践技能包。

## 这是什么？

这是一个 [Qoder](https://qoder.ai) Agent Skill，安装后可以在以下场景自动触发：

- 需要优化 AI 编程助手的 Token 消耗时
- 编写或优化系统提示词文件（copilot-instructions.md / CLAUDE.md / .cursorrules / AGENTS.md）时
- 选择 Ask / Plan / Agent 模式时
- 配置多 Agent 协作策略时

## 核心能力

| 能力 | 说明 |
|------|------|
| Token优化 | 微软黄金法则，期望节省60-90% |
| 提示词优化 | 4步工作流 + 5大精简规则 |
| 模式选择 | Ask/Plan/Agent 决策树 |
| 多Agent协作 | 任务分解、模块隔离、失控防控 |
| 模板库 | Copilot/Claude/Cursor/Qoder 提示词模板 |

## 安装方式

### 方式一：项目级安装

将本仓库克隆到项目的 `.qoder/skills/` 目录下：

```bash
cd your-project
mkdir -p .qoder/skills
git clone https://github.com/your-username/github-copilot-context-engineering-skill.git .qoder/skills/context-engineering
```

### 方式二：个人级安装

将本仓库克隆到个人 Skill 目录，全局可用：

```bash
git clone https://github.com/your-username/github-copilot-context-engineering-skill.git ~/.qoder/skills/context-engineering
```

## 文件结构

```
├── SKILL.md                        ← 技能主文件（Qoder自动加载）
├── README.md                       ← 本文件
├── docs/
│   ├── token-optimization.md       ← Token优化详细策略
│   ├── multi-agent-patterns.md     ← 多Agent协作模式
│   ├── copilot-config.md           ← GitHub Copilot配置指南
│   ├── system-prompt-templates.md  ← 各工具系统提示词模板
│   ├── optimization-checklist.md   ← 优化检查清单与正反对比案例
│   └── FINAL_REPORT.md             ← 完整研究报告
└── references/                     ← 原始参考资料（PDF/图片）
```

## 触发词

以下关键词会自动触发本技能：

> 上下文工程、context engineering、token优化、prompt优化、多agent、copilot配置、instructions、微软提示词准则、优化instructions、写系统提示词、CLAUDE.md、AGENTS.md、cursorrules、指令文件优化

## 数据来源

- GitHub Copilot Token Optimization (2026.05)
- VS Code Copilot Token优化指南 (2026.05)
- 微软研发团队AI实践和思考

## License

MIT
