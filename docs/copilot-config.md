# GitHub Copilot 配置指南

## 核心文件体系

```
项目根目录/
├── .github/
│   └── copilot-instructions.md    ← 系统级指令(全局，对所有Copilot生效)
├── .vscode/
│   └── settings.json              ← IDE级配置
├── AGENTS.md                      ← Agent定义与约束
├── plan.md                        ← 任务计划模板
└── MCP配置                        ← 工具协议定义
```

## copilot-instructions.md 编写规范

### 应该包含的内容
- 编码风格核心约定（非IDE能检查的）
- 架构决策约束（如：优先组合而非继承）
- 安全红线（如：禁止明文存密钥）
- 指向详细文档的链接

### 不应该包含的内容
- IDE/Linter已经检查的规则
- Agent能从代码推断的信息
- 过于冗长的教程性内容

### 模板示例

```markdown
# Copilot Instructions

## 编码规范
- 遵循 CONTRIBUTING.md 中的代码风格
- 错误处理：使用自定义Error类，不要裸throw
- 日志：使用项目logger，格式为 logger.{level}(context, message)

## 架构约束
- 新增API必须有OpenAPI文档
- 数据库变更必须有migration文件
- 不允许跨模块直接依赖，通过接口层通信

## 安全要求
- 见 SECURITY.md
- 密钥通过环境变量注入，禁止硬编码
- 用户输入必须经过验证和清理

## 测试要求
- 新功能必须有单元测试
- API变更必须更新集成测试
- 覆盖率不低于80%
```

## AGENTS.md 编写五规范

1. **只保留AI需要的约束约定** — 人类流程不要写
2. **技术栈写在代码配置里** — "用Docker" → 写Dockerfile
3. **敏感信息不硬编码** — "调密钥"、"用VPN" 不能写
4. **避免自相矛盾** — 检查指令间是否冲突
5. **指向已有文档** — 引用CONTRIBUTING.md、SECURITY.md等

## VS Code 关键设置

```json
{
  // 启用后台TODO自动提取
  "github.copilot.chat.agent.backgroundTodoAgent.enabled": true,
  
  // 终端输出压缩（减少20-30% tokens）
  // git diff等长输出自动折叠
  
  // Agent环境变量感知
  // VSCODE_AGENT 让terminal感知Agent状态
}
```

## 指令层次体系

| 层次 | 作用域 | 典型内容 |
|------|--------|----------|
| 系统级 | 全局 | 合规要求、安全策略 |
| 个人级 | 用户 | 偏好语言、角色定义 |
| 功能级 | 模块 | 业务领域Agent定制 |
| 安全级 | 操作 | danger-* 前缀需显式授权 |

## 开放生态架构

### 多维度支持
- **多模型**：OpenAI、Anthropic Claude、Google Gemini
- **多IDE**：VS Code、JetBrains、GitHub.com、CLI
- **多Agent**：原生 + 第三方(OpenClaw、Open Code等)
- **开放SDK**：Copilot SDK + MCP协议

### MCP (Model Context Protocol)
- 标准协议，让AI访问数据源和工具
- 类似"AI的API"，定义AI与外部系统交互标准
- 减少重复Schema发送是Token优化关键

## 立即行动清单

1. **创建 `.github/copilot-instructions.md`** — 系统级指令
2. **配置 VS Code settings** — 启用Token优化特性
3. **建立 Skills库** — 挑选5个高频任务编码为Skills
4. **培训团队** — Ask/Plan/Agent三层使用模式
5. **追踪效果** — 记录Token消耗变化
