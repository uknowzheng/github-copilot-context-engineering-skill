# 系统提示词模板库

## GitHub Copilot: copilot-instructions.md

```markdown
# Copilot Instructions

## 代码风格
- 错误处理: 自定义Error类 + context信息，禁止裸throw
- 日志格式: logger.{level}(module, message, context)
- 异步: 优先async/await，避免回调嵌套

## 架构约束
- API: RESTful，新接口需OpenAPI spec
- 数据库: 变更必须有migration，禁止直接DDL
- 模块通信: 通过接口层，禁止跨模块直接import内部实现

## 安全
- 密钥: 环境变量注入，禁止硬编码
- 输入: 所有外部输入必须验证+清理
- 认证: JWT，token过期时间见配置

## 测试
- 新功能: 必须有单元测试
- API变更: 必须更新集成测试
- 覆盖率: ≥80%

## 参考
- 完整风格指南: CONTRIBUTING.md
- 安全策略: SECURITY.md
- 架构决策记录: docs/adr/
```

---

## Claude Code: CLAUDE.md

```markdown
# CLAUDE.md

## 项目概述
[一句话描述项目核心功能]

## 关键命令
- 构建: `npm run build`
- 测试: `npm test`
- Lint: `npm run lint`
- 开发: `npm run dev`

## 代码规范
- 错误处理: Result<T, E> 模式，不用try-catch
- 命名: camelCase(变量/函数), PascalCase(类型/组件)
- 文件: kebab-case，组件除外

## 架构约束
- 禁止循环依赖
- 新模块必须有README说明职责和接口
- 数据流: 单向，禁止双向绑定

## 安全
- 不提交 .env 文件
- API密钥通过环境变量
- 用户输入必须sanitize

## 当前任务上下文
[如有特定任务，在此简述目标和约束]
```

---

## Cursor: .cursorrules

```markdown
# Cursor Rules

## 语言与框架
- TypeScript strict mode
- React 18+ (函数组件 + hooks)
- Tailwind CSS (不用inline styles)

## 代码生成偏好
- 优先组合而非继承
- 优先纯函数而非有副作用的函数
- 组件≤150行，超出则拆分
- 禁止any，必须显式类型

## 命名
- 组件: PascalCase
- hooks: use前缀
- 工具函数: camelCase
- 常量: UPPER_SNAKE_CASE

## 文件组织
- 组件: src/components/{feature}/{ComponentName}.tsx
- hooks: src/hooks/use{Name}.ts
- 工具: src/utils/{category}.ts
- 类型: src/types/{domain}.ts

## 禁止项
- ❌ console.log (用logger)
- ❌ 魔法数字 (用命名常量)
- ❌ 嵌套三元表达式
- ❌ 超过3层的条件嵌套
```

---

## Qoder Agent: AGENTS.md

```markdown
# AGENTS.md

## 全局约束
- 修改前必须理解现有架构
- 单次PR不超过500行变更
- 涉及数据库需生成migration
- API变更需更新OpenAPI文档

## Agent角色定义

### code-agent
- 职责: 功能实现与bug修复
- 约束: 遵循现有代码风格，不引入新依赖除非必要
- 完成标准: 代码编译通过 + 测试覆盖

### review-agent
- 职责: 代码审查
- 关注: 逻辑正确性 > 安全性 > 可维护性 > 性能
- 输出: Critical / Suggestion / Nice-to-have

### test-agent
- 职责: 测试编写
- 覆盖: 正常路径 + 边界条件 + 错误路径
- 框架: 见 package.json 中的test依赖

## 工具配置
- 环境: 见 .env.example
- Docker: 见 docker-compose.yml
- CI: 见 .github/workflows/
```

---

## plan.md 模板

```markdown
# [任务标题]

## 目标
[一句话描述要实现什么]

## 约束
- [不可违反的边界条件]
- [性能/兼容性要求]

## 步骤
1. [ ] [具体操作1]
2. [ ] [具体操作2]
3. [ ] [具体操作3]

## 验证标准
- [ ] [怎样算完成]
- [ ] [测试条件]

## 风险
- [已知风险和缓解方案]
```
