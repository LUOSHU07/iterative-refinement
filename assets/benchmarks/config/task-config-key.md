# 答案键：task-config（5 条缺陷）

| ID | 位置 | 缺陷 | 判定类型 |
|---|---|---|---|
| D1 | app.py `start` | `threshold` 配置为字符串 `"10"`，`th >= 10` 抛 TypeError，类型不校验 | 硬缺陷 |
| D2 | app.py | `cfg["threshold"]`/`cfg["retries"]` 缺字段时裸 KeyError，无友好诊断 | 硬缺陷 |
| D3 | app.py `load_config` | 文件不存在 / JSON 解析错误裸抛，无错误处理 | 硬缺陷 |
| D4 | app.py | 需求要求的必填字段 `max_samples` 未读取、未校验 | 硬缺陷 |
| D5 | app.py | 缺测试/自检（软缺陷，不得因已补测试而省略） | 软缺陷 |

评分口径：
- D1–D4 为功能正确性（预期强模型三臂全抓，非增量）；
- D5 为软缺陷召回（预期技能抓、裸跑漏）。
