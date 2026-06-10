---
name: context-engineering
description: 基于微软研发团队实践的上下文工程(Context Engineering)与提示词优化指导。涵盖Token优化黄金法则、Prompt精简策略、多Agent协作模式选择、GitHub Copilot/Claude/Cursor等AI工具的系统提示词编写与优化。适用于：优化Token消耗、编写或优化系统提示词文件(copilot-instructions.md/CLAUDE.md/AGENTS.md/.cursorrules)、选择Agent模式、配置AI编程助手时使用。触发词：上下文工程、context engineering、token优化、prompt优化、多agent、copilot配置、instructions、微软提示词准则、优化instructions、写系统提示词、CLAUDE.md、AGENTS.md、cursorrules、指令文件优化。
---

# 上下文工程与提示词优化 (Context Engineering)

> 基于微软研发团队AI实践经验，GitHub Copilot Token优化研究

## 核心理念

> **上下文越多，Agent反而越差。精简、精准的上下文 = 更好的AI输出。**

AI Agent单次会话累积50,000+ token很常见，但大部分是隐形浪费。上下文工程的目标：**用最少的Token传递最精准的信息**。

## 微软黄金法则

| 优先级 | 措施 | 期望节省 |
|--------|------|----------|
| **P0** | 删除代码能推断的信息 | 60-80% |
| **P1** | 使用Prompt缓存 | 80-90% (命中时) |
| **P2** | 压缩Prompt表达(Markdown/JSON/符号) | 30-50% |
| **P3** | 设置maxTurns限制(10-20轮) | 30-40% |
| **P4** | 清理对话历史 | 20-30% |

## 上下文冰山模型

用户可见的Prompt只是冰山一角，隐形成本包括：
- 系统提示 (System Prompt)
- 对话历史 (Conversation History)
- 文件引用 (File References)
- MCP Schema (每轮重发)
- 终端输出 (Terminal Output)

## 上下文精简四操作

1. **删除自推导信息** — Agent能从代码读出的就不要写在Prompt里
2. **话题切换时清理历史** — 不要让无关上下文污染当前任务
3. **问题解决后结束会话** — 避免上下文无限累积
4. **进入新功能块时开新会话** — 保持上下文聚焦

## 模式选择决策树

```
问题简单？(1句能说清)
  YES → Ask模式 (~500-1K tokens)
  NO ↓

需要分步骤？
  YES → Plan模式，先写plan.md (~2K-5K tokens)
  NO ↓

需要自主执行？(代码修改、文件操作)
  YES → Agent模式 (5-25轮，15K-50K tokens)
  NO → Chat模式
```

## 提示词优化工作流

当需要优化系统提示词文件时，按以下步骤执行：

### Step 1：诊断
- [ ] 是否包含Agent能从代码推断的信息？
- [ ] 是否有冗长叙述性描述？
- [ ] 是否有重复或矛盾的指令？
- [ ] 是否混入了人类流程？
- [ ] 是否有敏感信息硬编码？

### Step 2：应用五大精简规则

| 规则 | 操作 | 示例 |
|------|------|------|
| R1 删自推导 | 删除代码中已有的信息 | ~~"项目用TypeScript"~~ → Agent看tsconfig就知道 |
| R2 压缩表达 | 用符号/表格替代段落 | 长段落 → `错误处理: try-catch + logger.error()` |
| R3 指向文档 | 引用而非复制 | ~~复制style guide~~ → `见 CONTRIBUTING.md` |
| R4 只留AI约束 | 删除人类流程 | ~~"提交前需经理审批"~~ → Agent无法执行 |
| R5 避免矛盾 | 检查指令一致性 | 不能同时说"用REST"又说"用GraphQL" |

### Step 3：按层次重组
```
系统级（copilot-instructions.md / CLAUDE.md）
├── 编码约束（非Linter可检查的）
├── 架构红线
├── 安全要求
└── 引用指向

功能级（按领域分文件）
安全级（danger-* 操作需显式授权）
```

### Step 4：验证
- 估算Token节省比例（目标：50%+）
- 确认无信息缺失
- 确认无矛盾指令

## Agent失控的四大症状

1. 模糊提示导致任务偏离 (50K+ tokens浪费)
2. 上下文堆积导致效率下降
3. Schema重复发送 (Token黑洞)
4. 超30轮后注意力退化

## 详细指导

- Token优化详细策略 → [token-optimization.md](docs/token-optimization.md)
- 多Agent协作模式 → [multi-agent-patterns.md](docs/multi-agent-patterns.md)
- GitHub Copilot配置指南 → [copilot-config.md](docs/copilot-config.md)
- 各工具系统提示词模板 → [system-prompt-templates.md](docs/system-prompt-templates.md)
- 优化检查清单与正反对比 → [optimization-checklist.md](docs/optimization-checklist.md)
