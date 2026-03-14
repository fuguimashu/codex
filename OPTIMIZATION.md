# Codex Skill 优化文档

## 优化时间
2026-03-15

## 主要改进

### 1. 触发描述重写

**旧描述：**
> Delegate coding tasks to Codex CLI for execution, or discuss implementation approaches with it. CodeX is a cost-effective, strong coder — great for batch refactoring, code generation, multi-file changes, test writing, and multi-turn implementation tasks. Use when the plan is clear and needs hands-on coding. Claude handles architecture, strategy, copywriting, and ambiguous problems better.

**新描述：**
明确列出了 USE THIS SKILL WHEN 和 USE CLAUDE (NOT CODEX) WHEN 的具体场景，包含关键词：
- 正例：refactoring, renaming, migrating, generating tests, batch edits, fixing CI, etc.
- 负例：strategic decisions, system design, teaching, brainstorming
- 两阶段模型说明

### 2. 新增决策框架

#### Artifact Gate（证据门槛）
对于 debug/investigate/analyze 任务，必须满足以下条件之一：
- 可复现的命令/步骤
- 失败的测试用例
- 日志或堆栈跟踪
- 性能分析数据
- 限定的问题范围

#### 两阶段模型
- Stage 1 (Claude): 框定问题、评估可行性、定义范围和成功标准
- Stage 2 (Codex): 仅当 Stage 1 产生可执行计划时才执行

#### 模式选择指南
- `--reasoning high`: 代码审查、根因调试、复杂重构
- `--reasoning medium` (默认): 常规重构、测试生成
- `--read-only`: 分析而不编辑
- `--read-only --reasoning high`: 深度调查/审查

### 3. 新增结果审查清单

执行 Codex 后需要验证：
- [ ] 变更文件符合预期范围
- [ ] 无意外修改
- [ ] 测试通过
- [ ] 满足原始成功标准
- [ ] 无安全问题
- [ ] 边缘情况处理合理

### 4. 评估测试集

创建了 30 个测试用例：
- 16 个正例（应触发 Codex）
- 14 个负例（不应触发 Codex）
- 包含边界/混合场景

创建了 20 个触发测试查询用于描述优化。

## 文件变更

```
evals/
├── evals.json           # 30 个完整测试用例
└── trigger_evals.json   # 20 个触发测试查询
SKILL.md                 # 重写后的技能文档
OPTIMIZATION.md          # 本文档
```

## 预期收益

| 指标 | 目标 |
|------|------|
| 触发准确率 | 85%+ |
| 误触发率 | < 10% |
| 调试类任务成功率 | +30% |
| 混合任务处理满意度 | +25% |

## 验证方法

1. 使用 `evals/evals.json` 测试集验证触发决策
2. 监控实际使用中的触发准确率和用户反馈
3. 根据反馈迭代优化 SKILL.md
