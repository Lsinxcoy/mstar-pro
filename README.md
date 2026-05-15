# MSTAR Pro v3.0

> **MSTAR Pro** — Self-Evolution Engine for AI Agents | AI Agent 自进化引擎

**MSTAR Pro** 是一个无需外部依赖的自进化引擎，通过持续追踪 AI Agent 程序的适应度（Fitness），自动识别低性能程序并触发变异（Mutation）、归档（Archive）或删除（Delete）操作，实现 AI Agent 系统的自主进化。

---

## 核心特性

| 特性 | 说明 |
|------|------|
| **适应度追踪** | 多维度 EMA 评分：成功率、质量得分、延迟、Token 效率、置信度等 |
| **自动进化** | 低于阈值的程序自动触发变异，支持 4 种变异策略 |
| **遗忘管理** | 长期低性能程序自动归档或删除，防止资源浪费 |
| **血缘追踪** | 记录每个程序的进化链（Lineage），支持回溯分析 |
| **Dashboard** | Web UI 实时监控：`http://localhost:18792/dashboard.html` |
| **零外部依赖** | 纯 Python 标准库实现（除 Dashboard 可选 Flask） |

---

## 快速开始

### 环境要求

- Python 3.10+
- 推荐 Python 3.11/3.14 获得最佳性能

### 安装

```bash
# 克隆仓库
git clone https://github.com/Lsinxcoy/mstar-pro.git
cd mstar-pro

# 安装依赖（Dashboard 可选）
pip install flask  # 可选，仅 Dashboard Web UI 需要

# 验证安装
python -c "from mstar_core import MSTARCore; print('OK')"
```

### 启动 Dashboard

```bash
# 使用 Python 3.14
python mstar_core/observability/dashboard_server.py

# 或使用 Flask（需要安装 flask）
python -c "
from mstar_core.observability.dashboard_server import create_app
app = create_app()
app.run(host='127.0.0.1', port=18792)
"
```

访问 **http://localhost:18792/dashboard.html** 查看 Dashboard。

### 基本使用

```python
from mstar_core import MSTARCore
from mstar_core.evolution.fitness_tracker import FitnessTracker
from mstar_core.evolution.engine import EvolutionEngine
from mstar_core.evolution.mutator import MSTARMutator
from mstar_core.evolution.reflector import MSTARReflector
from mstar_core.observability.dashboard import get_dashboard

# 初始化
core = MSTARCore()

# 创建适应度追踪器
tracker = FitnessTracker(hermes_home="./data")

# 创建进化引擎
dashboard = get_dashboard(hermes_home="./data")
engine = EvolutionEngine(
    tracker,
    MSTARMutator(),
    MSTARReflector(),
    dashboard=dashboard
)

# 记录 session
tracker.record_session(
    program_id="my_agent",
    success=True,
    quality=0.85,
    latency=1.2,
    tokens_used=500
)

# 触发进化评估
result = engine.evaluate_session(session_id="sess_001", stats={})
print(result)
```

---

## 项目结构

```
mstar_pro/
├── mstar_core/
│   ├── evolution/          # 进化引擎核心
│   │   ├── engine.py       # 进化决策引擎
│   │   ├── fitness_tracker.py  # 适应度追踪器
│   │   ├── mutator.py     # 变异策略
│   │   └── reflector.py    # 反射/自省机制
│   ├── memory/             # 记忆与遗忘管理
│   │   ├── forgetting.py   # 遗忘决策
│   │   ├── program.py      # 程序状态
│   │   └── router.py       # 路由
│   ├── observability/      # 可观测性
│   │   ├── dashboard.py    # Dashboard 核心
│   │   └── dashboard_server.py  # HTTP 服务器
│   ├── config/             # 配置管理
│   │   ├── auto_tuner.py   # 自动调参
│   │   └── simplified.py   # 简化配置
│   ├── research/           # 研究工具
│   │   └── ablation.py     # 消融实验
│   └── bridge/             # 桥接层
│       └── self_improving.py
├── mstar_dashboard.html     # Dashboard Web UI
└── dashboard_server.py     # HTTP 服务入口
```

---

## 适应度评分机制

适应度分数 = 加权多维度 EMA（指数移动平均）：

| 维度 | 权重 | 说明 |
|------|------|------|
| 成功率 | 35% | session 成功率 |
| 质量得分 | 25% | 输出质量评分 |
| 延迟得分 | 20% | 响应延迟归一化 |
| Token 效率 | 15% | Token 使用效率 |
| 置信度 | 5% | 模型置信度 |

---

## 进化策略

当适应度低于阈值时，引擎选择以下策略之一：

| 策略 | 条件 | 操作 |
|------|------|------|
| `random_change` | 极低适应度 | 随机修改代码/配置 |
| `focused_improvement` | 低适应度+高质量token | 针对薄弱维度改进 |
| `archival` | 长期低性能 | 移至归档区 |
| `deletion` | 极低+无改进空间 | 彻底删除 |

---

## 配置参数

```python
# FitnessTracker 配置
threshold_low = 0.35      # 低适应度阈值
threshold_archive = 0.25   # 归档阈值  
threshold_delete = 0.15    # 删除阈值

# EvolutionEngine 配置
mutation_rate = 0.1        # 变异概率
max_lineage_depth = 10    # 最大血缘深度
```

---

## License

MIT License - 仅供个人研究使用。
