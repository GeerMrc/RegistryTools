# RegistryTools 项目开发规范化完善计划

**创建日期**: 2026-01-22
**计划类型**: 项目规范化建设
**当前版本**: v0.2.1
**项目状态**: Phase 37 已完成，PyPI 已发布

---

## 一、项目现状分析

### 1.1 已有的完善内容

RegistryTools 项目已经具备：

| 类别 | 状态 | 说明 |
|------|------|------|
| **核心代码** | ✅ 完整 | 965 行 server.py，完整的模块化架构 |
| **开发规范** | ✅ 完整 | CONTRIBUTING.md + DEVELOPMENT_WORKFLOW.md |
| **测试覆盖** | ✅ 完整 | 18 个测试文件，覆盖率 80%+ |
| **文档体系** | ✅ 完整 | 21 个 .md 文档，总计 13,743 行 |
| **CI/CD** | ✅ 完整 | PyPI 自动发布工作流 |
| **任务追踪** | ✅ 完整 | TASK.md 记录 Phase 0-37 完整历史 |

### 1.2 缺失的内容

根据用户要求，当前缺失：

| 缺失项 | 位置 | 说明 |
|--------|------|------|
| CLAUDE.md | 项目根目录 | Claude Code 开发指导文档 |
| .claude/plans/README.md 更新 | .claude/plans/ | 需要更新为"正在进行中"状态 |
| 规范化文档整合 | - | 需要整合现有规范到 CLAUDE.md |

---

## 二、开发流程规范摘要

### 2.1 核心原则（必须申明）

> **每推进下一阶段前必须：**
> 1. **明确申明开发流程** - 引用 `docs/DEVELOPMENT_WORKFLOW.md`
> 2. **制定 TODO 清单** - 基于 `docs/TASK.md` 任务追踪文档
> 3. **执行交叉验证** - 避免遗漏和技术债务累积

### 2.2 9 阶段开发流程

```
1. 需求分析 → 2. 方案设计 → 3. 任务拆解 → 4. 代码实现 →
5. 测试验证 → 6. 代码审查 → 7. Git 提交 → 8. 文档更新 → 9. 部署发布
```

### 2.3 禁止行为

| 禁止项 | 说明 | 替代方案 |
|--------|------|----------|
| **虚假审核** | 跳过验证或形式化检查 | 真实执行交叉验证清单 |
| **跨流程开发** | 跳过阶段直接提交 | 严格按 9 阶段流程执行 |
| **高危命令** | `rm -rf` 直接删除 | cd 到目录后逐一 rm 或用 `rm -r` |
| **批量提交** | 多个阶段合并提交 TASK.md | 每阶段独立提交 TASK.md |
| **盲目创建文档** | 不检查现有文档就创建 | 先查看目录，迭代式更新 |

### 2.4 Git 分支管理规范

```
main (生产环境)
  ├── develop (开发集成)
  │     ├── feature/* (功能分支)
  │     ├── fix/* (修复分支)
  │     └── hotfix/* (紧急修复)
  └── release/* (发布准备)
```

**提交规范（Conventional Commits）**:
```
type(scope): subject

body

footer
```

**提交内容摘要要求**:
- 相关计划/前置任务状态
- 当前阶段任务执行进度
- 下一阶段开发建议

---

## 三、Python 开发环境规范

### 3.1 环境配置

```bash
# 默认终端: conda base
# Python 版本: >= 3.10

# 创建虚拟环境（推荐）
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate  # Windows

# 安装依赖
pip install -e ".[dev]"
```

### 3.2 常用命令

| 命令 | 说明 |
|------|------|
| `pytest` | 运行所有测试 |
| `pytest tests/test_registry.py` | 运行单个测试文件 |
| `pytest --cov=registrytools --cov-report=html` | 查看测试覆盖率 |
| `black src/registrytools/ tests/` | 格式化代码 |
| `ruff check src/registrytools/ tests/` | 代码检查 |
| `mypy src/registrytools/` | 类型检查 |

### 3.3 代码质量标准

- **格式化**: Black (line-length=100)
- **类型检查**: Pyright/mypy
- **代码检查**: Ruff
- **测试覆盖率**: > 80%

---

## 四、任务执行计划

### Phase 1: 创建 CLAUDE.md 文档

**文件位置**: `/models/claude-glm/RegistryTools/CLAUDE.md`

**内容结构**:
```markdown
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 快速开始

### 开发环境
- Python: >= 3.10（默认 conda base）
- 安装: `pip install -e ".[dev]"`

### 常用命令
- 测试: `pytest`
- 格式化: `black src/registrytools/ tests/`
- 检查: `ruff check src/registrytools/`

## 开发流程规范

**核心原则**: 每阶段开始前必须明确申明规范，制定 TODO 清单，执行交叉验证。

详见: `docs/DEVELOPMENT_WORKFLOW.md`

### 9 阶段开发流程
1. 需求分析 → 2. 方案设计 → 3. 任务拆解 → 4. 代码实现 →
5. 测试验证 → 6. 代码审查 → 7. Git 提交 → 8. 文档更新 → 9. 部署发布

### 禁止行为
- 禁止虚假审核/跨流程开发
- 禁止 `rm -rf` 高危命令（使用 cd 后逐一 rm 或 `rm -r`）
- 禁止批量提交 TASK.md（每阶段独立提交）
- 禁止盲目创建文档（优先查看现有，迭代式更新）

## 项目架构

### 核心模块
```
src/registrytools/
├── __main__.py       # CLI 入口
├── server.py         # MCP 服务器核心（965 行）
├── registry/         # 工具注册表
│   ├── models.py     # 数据模型
│   └── registry.py   # ToolRegistry 核心类（624 行）
├── search/           # 搜索算法
│   ├── base.py       # SearchAlgorithm 抽象类
│   ├── regex_search.py
│   ├── bm25_search.py
│   └── embedding_search.py
├── storage/          # 存储层
│   ├── base.py       # ToolStorage 抽象类
│   ├── json_storage.py
│   └── sqlite_storage.py
└── auth/             # API Key 认证
```

### MCP 工具接口
- `search_tools` - 搜索可用工具
- `get_tool_definition` - 获取工具完整定义
- `list_tools_by_category` - 按类别列出
- `register_tool` - 动态注册
- `unregister_tool` - 注销工具
- `search_hot_tools` - 快速搜索热工具

## Git 规范

### 分支策略
```
main → develop → feature/* / fix/* / hotfix/*
```

### 提交规范（Conventional Commits）
```
type(scope): subject

提交摘要包含:
- 相关计划/前置任务状态
- 当前阶段任务执行进度
- 下一阶段开发建议
```

### TASK.md 同步提交规范
- 每阶段完成后必须更新 TASK.md
- TASK.md 更新必须立即 git commit
- 禁止批量延迟提交

## 测试规范

- 测试覆盖率要求: > 80%
- 所有公共方法必须有测试用例
- 运行测试: `pytest`

## 关键文档

- `docs/DEVELOPMENT_WORKFLOW.md` - 开发流程规范（重要）
- `docs/CONTRIBUTING.md` - 贡献指南
- `docs/TASK.md` - 任务追踪文档
- `docs/ARCHITECTURE.md` - 架构设计
- `docs/API.md` - API 文档
- `README.md` - 项目说明

## 当前状态

- 版本: v0.2.1（已发布 PyPI）
- 当前阶段: Phase 37 已完成
- 项目进度: 100%
```

### Phase 2: 更新 .claude/plans/README.md

**更新要点**:
- 标记为"正在进行中"状态
- 添加与当前计划的关联说明

### Phase 3: 交叉验证清单

执行以下验证：
```bash
# 1. 确认 git 状态
git status

# 2. 确认项目结构
ls -la .claude/plans/

# 3. 确认现有文档
ls -la docs/

# 4. 代码质量检查（如有代码变更）
# pytest tests/
# ruff check src/registrytools/
# black --check src/registrytools/
```

---

## 五、任务清单（TODO）

基于用户要求，以下是具体执行任务：

- [ ] **TASK-001**: 创建 CLAUDE.md 文档
  - [ ] 整合项目架构说明
  - [ ] 整合开发流程规范
  - [ ] 整合常用命令
  - [ ] 整合禁止行为说明
  - [ ] 整合 Git 规范

- [ ] **TASK-002**: 更新 .claude/plans/README.md
  - [ ] 标记为"正在进行中"状态
  - [ ] 添加与当前计划的关联

- [ ] **TASK-003**: 交叉验证
  - [ ] 验证 git 状态
  - [ ] 验证文档创建
  - [ ] 验证项目结构完整性

- [ ] **TASK-004**: 更新 docs/TASK.md
  - [ ] 记录本次规范化工作
  - [ ] 提交 TASK.md 更新

- [ ] **TASK-005**: Git 提交
  - [ ] 提交 CLAUDE.md
  - [ ] 提交 plans/README.md 更新
  - [ ] 提交 TASK.md 更新

---

## 六、验证确认清单

### 执行验证

| 验证项 | 命令 | 预期结果 |
|--------|------|----------|
| Git 状态 | `git status` | 新增 CLAUDE.md |
| 文档存在 | `ls -la CLAUDE.md` | 文件已创建 |
| Plans 状态 | `cat .claude/plans/README.md` | 显示"正在进行中" |
| TASK.md 更新 | `grep "Phase 38" docs/TASK.md` | 记录存在 |

### 质量检查

| 检查项 | 命令 | 标准 |
|--------|------|------|
| 文档格式 | Markdown 语法 | 无语法错误 |
| 内容完整性 | 对比规范要求 | 覆盖所有要点 |
| 交叉引用 | 文档内链接 | 链接有效 |

---

## 七、阶段性工作汇报模板

```
## 计划工作内容

完善项目开发规范化工作，创建 CLAUDE.md 文档，为后续有序迭代开发提供完整可利用遵循的开发指导。

## 具体阶段性工作执行进度情况汇报

1. 已完成项目现状分析（Phase 0-37 完成，v0.2.1 已发布）
2. 已整合开发流程规范（DEVELOPMENT_WORKFLOW.md）
3. 已整合禁止行为说明
4. 已整合项目架构和常用命令
5. 已创建任务清单（TODO）

## 下一阶段开发建议

1. 执行 TODO 清单中的任务（TASK-001 至 TASK-005）
2. 完成后进行交叉验证
3. 规范化 Git 提交（包含摘要）
4. 基于 TASK.md 追踪后续开发任务
```

---

## 八、关键文件路径

| 文件 | 路径 |
|------|------|
| CLAUDE.md（待创建） | `/models/claude-glm/RegistryTools/CLAUDE.md` |
| Plans README | `/models/claude-glm/RegistryTools/.claude/plans/README.md` |
| 开发流程规范 | `/models/claude-glm/RegistryTools/docs/DEVELOPMENT_WORKFLOW.md` |
| 贡献指南 | `/models/claude-glm/RegistryTools/docs/CONTRIBUTING.md` |
| 任务追踪 | `/models/claude-glm/RegistryTools/docs/TASK.md` |
| 架构文档 | `/models/claude-glm/RegistryTools/docs/ARCHITECTURE.md` |
| API 文档 | `/models/claude-glm/RegistryTools/docs/API.md` |
| 项目配置 | `/models/claude-glm/RegistryTools/pyproject.toml` |

---

**计划状态**: 待用户确认
**下一步**: 用户确认后开始执行 TODO 任务清单
