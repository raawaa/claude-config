# 用户偏好与经验

## Python 环境管理

### 使用 uv 管理 Python 环境

用户使用 [uv](https://docs.astral.sh/uv/) 管理电脑上的 Python 环境，这是用 Rust 编写的极速包和项目管理器，可替代 pip、pip-tools、pipx、poetry、pyenv、virtualenv 等工具。

#### 安装
```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
irm https://astral.sh/uv/install.ps1 | iex
```

---

## UV 使用规范

### 一、基础概念区分

#### 1. uv tool install

- **用途**：安装全局命令行工具（ruff / black / yt-dlp / jupyterlab 等）
- **特点**：每个工具独立隔离环境，全局终端可直接执行命令
- **适用**：只需要敲命令、不需要代码 import 的工具
- **禁止**：不要用来装项目业务依赖库

#### 2. uv pip install vs 原生 pip install

**原生 pip install**
- 默认安装到系统全局 Python
- 易污染系统环境、依赖冲突、权限报错
- 速度慢、依赖解析弱、无缓存优势

**uv pip install**
- 默认绝不装系统全局，自动使用当前目录 .venv 虚拟环境
- 速度比原生 pip 快数十倍，强缓存、依赖解析更智能
- 用法完全兼容原生 pip：install / uninstall / list / freeze / -r requirements.txt
- 如需强制装系统全局：必须加参数 --system（不推荐）
- **适用**：旧项目兼容、临时装包、沿用传统 pip 习惯

#### 3. uv pip install vs uv add

**uv pip install**
- 仅安装包到当前虚拟环境
- 不修改 pyproject.toml、不更新 uv.lock
- 只生效在本地环境，无项目版本记录
- **场景**：临时测试、一次性装包、不想改动项目配置

**uv add**
- 现代化项目依赖管理命令
- 自动做三件事：
  - 写入依赖到 pyproject.toml
  - 安装到 .venv 环境
  - 自动生成 / 更新 uv.lock 锁文件
- 支持开发依赖：`uv add --dev pytest ruff`
- **场景**：正式项目开发、团队协作、需要环境可复现

---

### 二、使用规范准则

- 命令行工具（ruff / black / pre-commit / yt-dlp）统一用：`uv tool install`
- 新项目、正规工程依赖优先用 `uv add`，不用 `uv pip install`
- 旧项目、临时调试、兼容老流程才用 `uv pip install`
- **禁止**直接裸用 `pip install` 全局装包，避免污染系统 Python
- 开发依赖（测试 / 格式化 / lint）统一用 `uv add --dev`
- 项目环境同步统一用 `uv sync`，依赖移除用 `uv remove`

---

### 三、最简记忆规则

| 场景 | 命令 |
|------|------|
| 要敲命令 | `uv tool install` |
| 做正式项目 | `uv add` |
| 临时装包 / 兼容旧版 | `uv pip install` |
| 永远别裸用原生 pip 装全局包 | - |

---

### 四、常用命令速查

**项目管理**
```bash
uv init example              # 创建新项目
uv add requests              # 添加依赖
uv add --dev pytest ruff     # 添加开发依赖
uv remove requests           # 移除依赖
uv sync                      # 根据锁文件同步依赖
uv lock                      # 更新锁文件
uv run python app.py         # 在项目环境中运行命令
```

**包操作（pip兼容）**
```bash
uv pip install requests      # 安装包
uv pip uninstall requests    # 卸载包
uv pip list                  # 列出已安装包
uv pip freeze                # 输出已安装包列表
```

**全局工具管理**
```bash
uv tool install ruff         # 全局安装工具
uv tool install 'httpie>0.1.0'  # 安装指定版本
uv tool upgrade ruff         # 升级工具
uv tool upgrade --all        # 升级所有工具
uv tool list                 # 列出已安装工具
uvx ruff                     # 临时运行工具（无需安装）
```

**Python版本管理**
```bash
uv python list               # 显示可用的Python版本
uv python install 3.12       # 安装指定版本
uv python find               # 查找Python解释器
uv venv --python 3.12        # 创建虚拟环境
```

**辅助功能**
```bash
uv tree                      # 显示依赖树
uv audit                     # 检查安全漏洞
uv build                     # 构建分发包
uv cache clean               # 清理缓存
```

#### 常用选项
- `-n, --no-cache`  跳过缓存
- `-q, --quiet`      静默输出
- `-v, --verbose`    详细输出
- `-p, --python`     指定Python版本
- `--frozen`         不更新锁文件
- `--offline`        离线工作

---

## GitHub 信息获取

获取 GitHub 上的仓库、Issue、PR、代码等信息，**统一使用 `gh` 命令**，而非 WebFetch。

### 常用 gh 命令

```bash
gh repo view owner/repo                    # 查看仓库信息
gh repo view owner/repo --json name,description  # 指定字段
gh issue list --repo owner/repo             # 列出 Issue
gh pr list --repo owner/repo               # 列出 PR
gh pr view 123 --repo owner/repo           # 查看 PR 详情
gh pr checkout 123                         # 检出 PR
gh api repos/owner/repo                    # 调用 GitHub API
```

### 为什么用 gh 而不是 WebFetch
- gh 是官方 CLI，已认证，无需处理认证问题
- 支持 JSON 输出 `--json`，方便解析
- 支持 `--jq` 过滤特定字段
- 速度更快，结果更可靠