# RegistryTools 项目开发规范化优化计划

**目标**: 系统性审核并优化项目的任务追踪、开发流程、Git 规范和 CI/CD 自动化

**审核日期**: 2026-01-22

**当前版本**: v0.2.1

---

## 一、问题摘要

### 1.1 TASK.md 文档过度膨胀
- **3,931 行**，148KB
- 包含 Phase 0-42 的完整历史（50+ Phase，333 个任务）
- 单文件可读性和可维护性差

### 1.2 文档间高冗余度
- Git 提交规范在 3 个文档中重复（CLAUDE.md, DEVELOPMENT_WORKFLOW.md, CONTRIBUTING.md）
- 代码质量标准在 3 个文档中重复
- 开发流程在 3 个文档中重复

### 1.3 Git 规范执行不一致
- 分支策略未实际执行（只有 master 分支，规范定义了 Git Flow）
- 14.2% 的提交缺少 scope
- 缺少 pre-commit hooks

### 1.4 测试和质量基础设施缺失自动化
- 实际测试覆盖率 27.7%，远低于声称的 80%+
- 缺少 CI 测试工作流
- pre-commit 未配置
- 所有质量检查都是手动的

---

## 二、优化方案

### 2.1 TASK.md 优化方案

**新文档结构**:
```
docs/
├── TASK.md              # 活跃任务（<100 行）
├── TASK_ARCHIVE.md      # 历史归档（Phase 0-42 完整历史）
└── TASK_INDEX.md        # 历史索引（快速查找）
```

**操作步骤**:
1. 创建 `docs/TASK_ARCHIVE.md`，将 Phase 0-42 内容全部移入
2. 创建 `docs/TASK_INDEX.md`，建立历史任务索引表
3. 简化 `docs/TASK.md`，只保留当前活跃任务和快速链接

### 2.2 文档去重方案

**创建统一标准文档**: `docs/STANDARDS.md`
- Python 代码规范（Black, mypy, Ruff）
- 测试规范（覆盖率要求）
- Git 提交规范（引用 DEVELOPMENT_WORKFLOW.md）
- 发布前检查清单

**简化各文档**:
- `CLAUDE.md`: 保留快速参考，移除重复规范，添加引用
- `CONTRIBUTING.md`: 保留快速上手，移除重复规范，添加引用
- `DEVELOPMENT_WORKFLOW.md`: 保留为主规范文档

### 2.3 Git 规范优化

**务实化分支策略**:
```
master (生产环境)
  ├── fix/* (紧急修复)
  └── feature/* (新功能)
```

**创建 `.pre-commit-config.yaml`**:
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.12.0
    hooks:
      - id: black
        args: [--line-length=100]

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.9
    hooks:
      - id: ruff
        args: [--fix]

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.8.0
    hooks:
      - id: mypy

  - repo: https://github.com/compilerla/conventional-pre-commit
    rev: v2.3.0
    hooks:
      - id: conventional-pre-commit
```

**创建 `.gitmessage`** 提交模板

### 2.4 CI/CD 自动化增强

**创建 `.github/workflows/ci.yml`**:
- 多版本 Python 测试（3.10, 3.11, 3.12）
- 代码质量检查（Black, Ruff, mypy）
- 覆盖率报告和强制（80% 阈值）

**更新 `.github/workflows/publish.yml`**:
- 添加发布前验证步骤
- 依赖 verify 任务通过后才发布

**创建 `.github/dependabot.yml`**:
- 自动依赖更新

---

## 三、实施步骤

### Phase 43-1: 文档重构（TASK 拆分）
| 步骤 | 操作 |
|------|------|
| 1 | 创建 `docs/TASK_ARCHIVE.md`，迁移 Phase 0-42 内容 |
| 2 | 创建 `docs/TASK_INDEX.md`，建立索引表 |
| 3 | 简化 `docs/TASK.md` 为活跃任务格式 |
| 4 | 更新 `docs/DEVELOPMENT_WORKFLOW.md` 引用 |
| 5 | Git 提交 |

### Phase 43-2: 文档去重（STANDARDS.md + 引用简化）
| 步骤 | 操作 |
|------|------|
| 1 | 创建 `docs/STANDARDS.md` |
| 2 | 简化 `CLAUDE.md`，移除重复内容 |
| 3 | 简化 `CONTRIBUTING.md`，移除重复内容 |
| 4 | 更新文档间引用关系 |
| 5 | Git 提交 |

### Phase 43-3: Pre-commit 配置
| 步骤 | 操作 |
|------|------|
| 1 | 创建 `.pre-commit-config.yaml` |
| 2 | 创建 `.gitmessage` 提交模板 |
| 3 | 配置 Git 使用模板 |
| 4 | 安装 pre-commit hooks |
| 5 | Git 提交 |

### Phase 43-4: CI/CD 工作流添加
| 步骤 | 操作 |
|------|------|
| 1 | 创建 `.github/workflows/ci.yml` |
| 2 | 更新 `.github/workflows/publish.yml` |
| 3 | 创建 `.github/dependabot.yml` |
| 4 | 推送并验证 CI 工作流 |
| 5 | Git 提交 |

### Phase 43-5: 覆盖率评估与提升
| 步骤 | 操作 |
|------|------|
| 1 | 运行覆盖率评估 |
| 2 | 分析未覆盖代码 |
| 3 | 补充核心模块测试 |
| 4 | 验证覆盖率达标 |
| 5 | Git 提交 |

---

## 四、关键文件清单

### 需要创建的文件
| 文件 | 说明 |
|------|------|
| `docs/TASK_ARCHIVE.md` | 历史任务归档 |
| `docs/TASK_INDEX.md` | 历史任务索引 |
| `docs/STANDARDS.md` | 统一代码与质量标准 |
| `.pre-commit-config.yaml` | Pre-commit hooks 配置 |
| `.gitmessage` | Git 提交消息模板 |
| `.github/workflows/ci.yml` | CI 工作流 |
| `.github/dependabot.yml` | 依赖自动更新 |

### 需要修改的文件
| 文件 | 说明 |
|------|------|
| `docs/TASK.md` | 简化为活跃任务 |
| `CLAUDE.md` | 移除重复内容 |
| `docs/CONTRIBUTING.md` | 移除重复内容 |
| `docs/DEVELOPMENT_WORKFLOW.md` | 更新引用 |
| `.github/workflows/publish.yml` | 添加验证步骤 |
| `pyproject.toml` | 添加覆盖率强制配置 |

---

## 五、验证方式

### 5.1 文档验证
- [ ] TASK.md < 100 行
- [ ] 文档间无重复内容
- [ ] 引用关系正确

### 5.2 Git 验证
- [ ] pre-commit hooks 正常工作
- [ ] 提交模板生效
- [ ] 提交格式符合规范

### 5.3 CI/CD 验证
- [ ] CI 工作流正常运行
- [ ] 覆盖率报告生成
- [ ] 发布前验证通过

### 5.4 测试验证
- [ ] 覆盖率 >= 80%
- [ ] 所有测试通过
- [ ] 代码质量检查通过

---

## 六、执行命令参考

```bash
# 安装 pre-commit
pip install pre-commit
pre-commit install

# 配置 Git 提交模板
git config commit.template .gitmessage

# 运行覆盖率评估
pytest --cov=registrytools --cov-report=html --cov-report=term-missing

# 代码质量检查
black src/registrytools/ tests/
ruff check src/registrytools/
mypy src/registrytools/
```
