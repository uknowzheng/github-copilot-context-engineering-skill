# 提示词优化检查清单

## 快速诊断（2分钟完成）

逐条检查，打勾表示"已优化"：

### 信息冗余检查
- [ ] 无技术栈描述（Agent看package.json/tsconfig就知道）
- [ ] 无项目结构描述（Agent看目录就知道）
- [ ] 无框架使用说明（Agent看import就知道）
- [ ] 无构建命令描述（Agent看scripts就知道）

### 表达精简检查
- [ ] 无超过3行的段落描述（改用表格或列表）
- [ ] 无重复说明同一规则
- [ ] 使用符号/缩写替代重复措辞
- [ ] 总行数 ≤ 100行（理想50行以内）

### 结构合理性检查
- [ ] 有明确的章节划分
- [ ] 关键约束在文件前半部分
- [ ] 引用外部文档而非复制内容
- [ ] 无人类流程（审批、会议等）

### 安全性检查
- [ ] 无硬编码密钥/token
- [ ] 无内网URL
- [ ] 无个人信息
- [ ] 危险操作有danger-*标记

---

## 正反对比案例

### 案例1：技术栈描述

**❌ 优化前（187 tokens）：**
```markdown
## 技术栈
我们的项目使用TypeScript作为主要编程语言，采用React 18框架进行前端开发，
使用Next.js 14作为全栈框架，数据库使用PostgreSQL，ORM使用Prisma，
状态管理使用Zustand，样式使用Tailwind CSS，测试框架使用Jest和
React Testing Library，代码格式化使用Prettier，代码检查使用ESLint。
部署在Vercel平台上，CI/CD使用GitHub Actions。
```

**✅ 优化后（0 tokens）：**
```
[删除整段 — Agent从 package.json、tsconfig.json、
next.config.js、prisma/schema.prisma 自动推断全部信息]
```

**节省：100%（187 tokens → 0）**

---

### 案例2：编码规范

**❌ 优化前（156 tokens）：**
```markdown
## 编码规范
在编写代码时，请确保遵循以下规范：
1. 所有变量使用camelCase命名
2. 所有类和接口使用PascalCase命名
3. 常量使用UPPER_SNAKE_CASE
4. 文件名使用kebab-case
5. 每行不超过100个字符
6. 使用2个空格缩进
7. 字符串使用单引号
8. 语句末尾加分号
9. 函数参数超过3个时换行
```

**✅ 优化后（23 tokens）：**
```markdown
## 命名
camelCase(变量) / PascalCase(类型) / UPPER_SNAKE(常量) / kebab-case(文件)

[其余格式规则由 .prettierrc + .eslintrc 处理，不重复]
```

**节省：85%（156 → 23 tokens）**

---

### 案例3：错误处理

**❌ 优化前（198 tokens）：**
```markdown
## 错误处理
在处理错误时，我们要求所有的函数都使用try-catch来捕获异常。
在catch块中，你需要：
1. 使用我们的自定义Logger记录错误，格式为logger.error(模块名, 错误消息, 错误对象)
2. 不要直接throw原始错误，要包装成我们的AppError类
3. AppError类接受三个参数：错误码(string)、错误消息(string)、原始错误(Error)
4. 在API层，错误要转换为标准响应格式：{ code: string, message: string, details?: any }
5. 在服务层，错误要向上传播，不要吞掉
6. 数据库错误要映射为业务错误码
```

**✅ 优化后（52 tokens）：**
```markdown
## 错误处理
- 捕获: try-catch → AppError(code, msg, cause)
- 日志: logger.error(module, msg, err)
- API层: → { code, message, details? }
- 规则: 服务层向上传播，DB错误映射业务码
```

**节省：74%（198 → 52 tokens）**

---

### 案例4：包含人类流程

**❌ 优化前：**
```markdown
## 开发流程
1. 从Jira获取任务卡
2. 创建feature分支
3. 每日站会汇报进度
4. 开发完成后提交PR
5. 至少需要2位同事review
6. QA团队在测试环境验证
7. 产品经理确认后合并到main
8. 由DevOps团队执行部署
```

**✅ 优化后：**
```markdown
## 分支约定
- feature/* 分支开发
- PR需通过CI检查
- 合并目标: main
```

**删除原因**：站会、Jira、QA验证、PM确认、DevOps部署 — 这些都是Agent无法执行的人类流程。

---

## 优化效果速查

| 文件类型 | 典型优化前 | 目标优化后 | 期望节省 |
|----------|-----------|-----------|----------|
| copilot-instructions.md | 200-500行 | 30-80行 | 60-85% |
| CLAUDE.md | 100-300行 | 20-50行 | 70-80% |
| .cursorrules | 50-150行 | 20-40行 | 50-70% |
| AGENTS.md | 100-200行 | 30-60行 | 60-70% |
