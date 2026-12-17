# Agent 自装手册（agent-setup）

给智能体/Agent 看的接入手册：按顺序执行以下步骤，即可完成 金科 AxiomKit 的安装、接入与验证，无需人工干预。

## 第 0 步 · 确认环境

- Python ≥ 3.8
- 可选：`pip` 可用（用于安装）

```bash
python3 --version
```

## 第 1 步 · 安装

```bash
pip install axiomkit
```

或从源码运行（克隆本仓后进入目录即可）。

## 第 2 步 · 验证安装

按 `README.md` 的「快速开始」节运行演示；能正常输出即为接入成功。

## 第 3 步 · 接入使用

## 最小用法

```python
from axiomkit.invariants import InvariantPipeline

pipe = InvariantPipeline()

# 1. Propose a rule as a candidate invariant
cand = pipe.propose(
    layer="L3",
    category="circuit-breaker",
    statement="energy_draw(t2) <= energy_draw(t1) + quota for t2 > t1",
)

# 2. Verify it formally (requires z3-solver; falls back to symbolic check without it)
report = pipe.verify(cand)
print(report.status)        # "verified" | "refuted" | "manual-review"

# 3. Arbitrate: only approved invariants enter the locked rule set
pipe.arbitrate(cand.id, decision="approve", arbiter="human-admin")

# 4. The agent can now be checked against the locked set at runtime
print(pipe.locked_snapshot())
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 安装后找不到命令入口 | 确认 `python3` 在 PATH 中；或从源码运行 |
| 验证脚本报错 | 按报错信息检查依赖；组件本体零第三方依赖的仓直接重跑 |
