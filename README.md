# 🧠 Personal AI Infrastructure Wrapper

> 基于 [PAI v5.0.0](https://github.com/danielmiessler/Personal_AI_Infrastructure) 的 AI 基础设施封装 — "人生操作系统"，让 AI 真正了解你、帮助你达成目标。

##✨ 核心特性

- **Life Operating System** — 不是 AI 工具集合，是真正理解你、帮助你的人生操作系统
- **Pulse 生命仪表盘** — `localhost:31337` 实时查看你的状态、目标、进展
- **DA数字分身** — 有身份认同的 AI 助手，知道你是谁、你要去哪里
- **Algorithm v6.3.0** —7 阶段目标达成算法（当前状态 → 理想状态）
- **45 Skills / 171 Workflows / 37 Hooks** — 开箱即用的 AI 能力库
- **隐私隔离区** — 结构化隐私保护，数据完全可控

## 🚀 快速开始

### 一键安装

```bash
curl -sSL https://ourpai.ai/install.sh | bash
```

### 或手动安装

```bash
git clone https://github.com/danielmiessler/Personal_AI_Infrastructure.git
cd Personal_AI_Infrastructure
./install.sh
```

### 启动 Pulse仪表盘

```bash
pai pulse
# 访问 http://localhost:31337
```

## 📦 Python SDK

### 1. 初始化 PAI

```python
import subprocess

def init_pai():
    """初始化 PAI"""
    result = subprocess.run(["pai", "init"], capture_output=True, text=True)
    return result.stdout

def start_pulse():
    """启动生命仪表盘"""
    result = subprocess.run(["pai", "pulse"], capture_output=True, text=True)
    return result.stdout

def ask_da(question: str) -> str:
    """问数字分身"""
    result = subprocess.run(
        ["pai", "ask", question],
        capture_output=True, text=True
    )
    return result.stdout

print(init_pai())
print(start_pulse())
```

### 2. 目标管理

```python
def set_telos(goal: str, deadline: str = None):
    """设置人生目标（Telos）"""
    cmd = ["pai", "telos", "set", goal]
    if deadline:
        cmd.extend(["--deadline", deadline])
    result = subprocess.run(cmd, capture_output=True, text=True)
    return result.stdout

def get_current_state():
    """获取当前状态"""
    result = subprocess.run(
        ["pai", "algorithm", "state"],
        capture_output=True, text=True
    )
    return result.stdout

# 设置一个目标
print(set_telos("在3个月内学会机器学习", deadline="2026-09-01"))

# 查看当前状态
print(get_current_state())
```

### 3. 工作流执行

```python
def run_workflow(workflow_name: str, context: dict = None):
    """执行指定工作流"""
    cmd = ["pai", "workflow", "run", workflow_name]
    if context:
        import json
        cmd.extend(["--context", json.dumps(context)])
    result = subprocess.run(cmd, capture_output=True, text=True)
    return result.stdout

# 执行"研究"工作流
result = run_workflow("research", {"topic": "AI Agent 发展趋势"})
print(result)
```

### 4. 技能调用

```python
def use_skill(skill_name: str, params: dict = None):
    """使用指定技能"""
    cmd = ["pai", "skill", skill_name]
    if params:
        import json
        for k, v in params.items():
            cmd.extend([f"--{k}", str(v)])
    result = subprocess.run(cmd, capture_output=True, text=True)
    return result.stdout

# 使用"写作"技能
result = use_skill("write", {"topic": "AI未来展望", "style": "persuasive"})
print(result)
```

### 5. 记忆管理

```python
def remember(content: str, tags: list = None):
    """存储记忆"""
    cmd = ["pai", "memory", "add", content]
    if tags:
        for tag in tags:
            cmd.extend(["--tag", tag])
    result = subprocess.run(cmd, capture_output=True, text=True)
    return result.stdout

def recall(query: str, limit: int = 5):
    """检索记忆"""
    result = subprocess.run(
        ["pai", "memory", "search", query, "--limit", str(limit)],
        capture_output=True, text=True
    )
    return result.stdout

# 存储记忆
print(remember("我正在学习机器学习，目标是在3个月内掌握基础", tags=["learning", "ML"]))

# 检索记忆
print(recall("机器学习学习计划"))
```

## 🏗️ 架构

```
┌─────────────────────────────────────────────────────────┐
│                    PAI Life OS │
├─────────────────────────────────────────────────────────┤
│  DA（数字分身）←→ 你（身份 + Telos +记忆）             │
├─────────────────────────────────────────────────────────┤
│  Algorithm v6.3.0（7阶段目标达成）                      │
│  Pulse（生命仪表盘） │
│  Skills（45个）│ Workflows（171个）│ Hooks（37个）      │
├─────────────────────────────────────────────────────────┤
│  Memory（记忆层）│ Privacy Zones（隐私隔离） │
└─────────────────────────────────────────────────────────┘
```

## 📊 Algorithm v6.3.0 — 7 阶段目标达成

1. **Articulate** — 清晰表达你的理想状态
2. **Classify** — 分类当前状态
3. **Gap** — 识别差距
4. **Plan** — 制定计划
5. **Execute** — 执行
6. **Measure** — 测量进展
7. **Adapt** — 调整优化

## 🔒 隐私设计

- **Containment Zones** — 数据隔离存储
- **本地优先** — 所有数据本地处理
- **可审计** — 代码完全开源

## 📄 许可证

MIT — 商用友好。

## 🔗 链接

- 原始项目：https://github.com/danielmiessler/Personal_AI_Infrastructure
- 官方文档：https://github.com/danielmiessler/Personal_AI_Infrastructure#readme
-官网：https://ourpai.ai