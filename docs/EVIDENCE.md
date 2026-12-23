# EVIDENCE · 声称即对账

## 声称即对账表

| 产品声称 | 证据类型 | 如何复现 | 预期结果 |
| --- | --- | --- | --- |
| core 零硬依赖，z3/http 为可选 extras | 环境实测 | pip install axiomkit 后直接导入 | 无硬依赖安装；extras 按需启用 |
| InvariantPipeline 60 秒上手路径 | 功能实测 | 按 README 60-second tour 跑一遍 | 管线可实例化并输出校验结果 |

> 定性声称以文档审读与结构核对为准；可跑命令以本机重跑为准。

## 一键复现

```bash
pip install axiomkit            # core, zero hard dependencies
python3 tests/test_axiomkit.py
```

## 回链

维护者站点与成果总册：[huodouai.com](https://huodouai.com)
