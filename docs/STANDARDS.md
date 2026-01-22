# RegistryTools - 代码与质量标准

**版本**: v0.2.1
**更新日期**: 2026-01-22

---

## Python 代码规范

### 格式化规范

| 工具 | 配置 | 说明 |
|------|------|------|
| **Black** | `line-length=100` | 代码格式化 |
| **Ruff** | 默认配置 | 代码检查和修复 |
| **mypy** | `strict=False` | 类型检查 |

### 命令参考

```bash
# 格式化代码
black src/registrytools/ tests/

# 代码检查
ruff check src/registrytools/

# 类型检查
mypy src/registrytools/
```

---

## 测试规范

### 覆盖率要求

| 类型 | 要求 |
|------|------|
| **测试覆盖率** | > 80% |
| **公共方法** | 必须有测试用例 |
| **边界条件** | 必须覆盖 |
| **异常情况** | 必须覆盖 |

### 测试命令

```bash
# 运行所有测试
pytest

# 运行单个测试文件
pytest tests/test_registry.py

# 查看测试覆盖率
pytest --cov=registrytools --cov-report=html

# 查看 HTML 覆盖率报告
open htmlcov/index.html
```

---

## Git 提交规范

### Conventional Commits 格式

```
type(scope): subject

body

footer
```

### 提交类型（type）

| 类型 | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | 问题修复 |
| `docs` | 文档更新 |
| `test` | 测试相关 |
| `chore` | 构建工具或辅助工具的变动 |
| `refactor` | 代码重构 |
| `perf` | 性能优化 |
| `ci` | CI 配置文件和脚本的变动 |
| `style` | 代码格式调整 |

### 提交示例

```bash
# 新功能
git commit -m "feat(search): add BM25 search algorithm support"

# 问题修复
git commit -m "fix(auth): resolve API key validation bug"

# 文档更新
git commit -m "docs(api): update tool description examples"
```

### 提交内容摘要要求

- 相关计划/前置任务状态
- 当前阶段任务执行进度
- 下一阶段开发建议

---

## 分支策略

### 务实化分支策略

```
master (生产环境)
  ├── fix/* (紧急修复)
  └── feature/* (新功能)
```

### 分支命名

| 类型 | 命名格式 | 示例 |
|------|----------|------|
| 功能分支 | `feature/*` | `feature/bm25-search` |
| 修复分支 | `fix/*` | `fix/auth-validation` |

---

## 发布前检查清单

### 代码质量

- [ ] 所有测试通过
- [ ] 测试覆盖率 >= 80%
- [ ] Black 格式化通过
- [ ] Ruff 检查通过
- [ ] mypy 类型检查通过

### 文档更新

- [ ] API 文档已更新
- [ ] CHANGELOG 已记录
- [ ] TASK.md 已同步

### 验证

- [ ] 功能测试通过
- [ ] 性能基准达标
- [ ] 无已知严重问题

---

## 相关文档

| 文档 | 说明 |
|------|------|
| [DEVELOPMENT_WORKFLOW.md](./DEVELOPMENT_WORKFLOW.md) | 9 阶段开发流程详细规范 |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | 贡献者快速上手指南 |
| [CLAUDE.md](../CLAUDE.md) | Claude Code 开发指导 |

---

**维护者**: Maric
**最后更新**: 2026-01-22
