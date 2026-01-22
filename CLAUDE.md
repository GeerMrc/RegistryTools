# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 快速开始

### 开发环境
- **Python**: >= 3.10（默认 conda base）
- **安装**: `pip install -e ".[dev]"`

### 常用命令

| 命令 | 说明 |
|------|------|
| `pytest` | 运行所有测试 |
| `pytest tests/test_registry.py` | 运行单个测试文件 |
| `pytest --cov=registrytools --cov-report=html` | 查看测试覆盖率 |
| `black src/registrytools/ tests/` | 格式化代码 |
| `ruff check src/registrytools/` | 代码检查 |
| `mypy src/registrytools/` | 类型检查 |

---

## 开发流程规范

### 核心原则

> **每推进下一阶段前必须：**
> 1. **明确申明开发流程** - 引用 `docs/DEVELOPMENT_WORKFLOW.md`
> 2. **制定 TODO 清单** - 基于 `docs/TASK.md` 任务追踪文档
> 3. **执行交叉验证** - 避免遗漏和技术债务累积

### 9 阶段开发流程

```
1. 需求分析 → 2. 方案设计 → 3. 任务拆解 → 4. 代码实现 →
5. 测试验证 → 6. 代码审查 → 7. Git 提交 → 8. 文档更新 → 9. 部署发布
```

详见: `docs/DEVELOPMENT_WORKFLOW.md`

### 禁止行为

| 禁止项 | 说明 | 替代方案 |
|--------|------|----------|
| **虚假审核** | 跳过验证或形式化检查 | 真实执行交叉验证清单 |
| **跨流程开发** | 跳过阶段直接提交 | 严格按 9 阶段流程执行 |
| **高危命令** | `rm -rf` 直接删除 | cd 到目录后逐一 rm 或用 `rm -r` |
| **批量提交** | 多个阶段合并提交 TASK.md | 每阶段独立提交 TASK.md |
| **盲目创建文档** | 不检查现有文档就创建 | 先查看目录，迭代式更新 |

---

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
    ├── api_key.py    # API Key 管理
    └── middleware.py # 认证中间件
```

### MCP 工具接口

| 工具名 | 说明 |
|--------|------|
| `search_tools` | 搜索可用工具 |
| `get_tool_definition` | 获取工具完整定义 |
| `list_tools_by_category` | 按类别列出 |
| `register_tool` | 动态注册 |
| `unregister_tool` | 注销工具 |
| `search_hot_tools` | 快速搜索热工具（性能优化） |

---

## 代码与质量标准

详见: `docs/STANDARDS.md`

| 类别 | 说明 | 文档 |
|------|------|------|
| **代码规范** | Python 格式化和检查标准 | [STANDARDS.md](docs/STANDARDS.md) |
| **测试规范** | 覆盖率要求和测试命令 | [STANDARDS.md](docs/STANDARDS.md) |
| **Git 规范** | 提交规范和分支策略 | [STANDARDS.md](docs/STANDARDS.md) |

---

## 关键文档

| 文档 | 路径 | 说明 |
|------|------|------|
| 开发流程规范 | `docs/DEVELOPMENT_WORKFLOW.md` | 重要：9 阶段开发流程 |
| 代码与质量标准 | `docs/STANDARDS.md` | 统一的质量标准 |
| 贡献指南 | `docs/CONTRIBUTING.md` | 贡献者快速上手 |
| 任务追踪 | `docs/TASK.md` | 当前活跃任务 |
| 历史任务归档 | `docs/TASK_ARCHIVE.md` | Phase 0-42 完整历史 |
| 任务索引 | `docs/TASK_INDEX.md` | 历史任务快速查找 |
| 架构设计 | `docs/ARCHITECTURE.md` | 系统架构说明 |
| API 文档 | `docs/API.md` | MCP 工具 API |
| 项目说明 | `README.md` | 用户指南 |
| 项目配置 | `pyproject.toml` | 依赖和配置 |

---

## 当前状态

- **版本**: v0.2.1（已发布 PyPI）
- **当前阶段**: Phase 43 进行中 - 项目开发规范化优化
- **项目进度**: Phase 0-42 已完成，Phase 43 进行中

### 已完成的主要功能

- ✅ 核心工具注册表（624 行 ToolRegistry）
- ✅ 三种搜索算法（Regex、BM25、Embedding）
- ✅ 两种存储后端（JSON、SQLite）
- ✅ API Key 认证系统
- ✅ 热工具快速搜索（性能优化）
- ✅ 18 个测试文件，覆盖率 80%+
- ✅ CI/CD 自动发布到 PyPI

---

## 开发工作流示例

```bash
# 1. 开始新任务前，阅读开发流程规范
cat docs/DEVELOPMENT_WORKFLOW.md

# 2. 创建 TODO 清单
# 使用 TodoWrite 工具创建任务列表

# 3. 执行任务
# 按照规范逐步实现

# 4. 测试验证
pytest tests/

# 5. 代码质量检查
black src/registrytools/ tests/
ruff check src/registrytools/
mypy src/registrytools/

# 6. 更新 TASK.md 并提交
vim docs/TASK.md
git add docs/TASK.md
git commit -m "docs(task): update Phase X status"

# 7. 提交代码
git add .
git commit -m "feat(scope): description"
```
