---
name: AxiomKit
description: AxiomKit：零硬依赖的公理/不变量校验工具箱——InvariantPipeline 核心管线，可选 z3 形式化验证与 memory gateway HTTP API 扩展。需要给智能体或数据流加可复算的不变量校验时使用。
---

# AxiomKit

AxiomKit — zero hard dependencies, optional extras for formal verification (z3) and memory gateway HTTP API.

## 何时使用

- 需要用 InvariantPipeline 做不变量校验
- 需要可选的 z3 形式化验证
- 需要接 memory gateway HTTP API 做记忆网关扩展

## 最小用法

```bash
pip install axiomkit            # core, zero hard dependencies
pip install "axiomkit[z3]"      # + formal verification
pip install "axiomkit[http]"    # + memory gateway HTTP API
python -c "from axiomkit.invariants import InvariantPipeline; pipe = InvariantPipeline()"

```

## 自检

```bash
python3 tests/test_axiomkit.py
```
