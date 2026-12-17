---
name: AxiomKit
description: 智能体行为规则底座：不可绕过的硬约束与敏感信息防泄漏
---

# 金科 AxiomKit

当需要智能体行为规则底座相关能力时使用（智能体治理、智能体安全、权限管控、行为规则）。

## 用法

```bash
pip install axiomkit
# 见 README 快速开始
```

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

详细接入手册见 `docs/agent-setup.md`。
