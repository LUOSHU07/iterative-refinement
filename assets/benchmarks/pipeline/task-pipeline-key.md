# 答案键：task-pipeline（6 条缺陷）

| ID | 位置 | 缺陷 | 判定类型 |
|---|---|---|---|
| D1 | loader.py | 吞异常 `except Exception: pass`，文件不存在/空文件/非数值时静默或 `values` 未绑定 | 硬缺陷 |
| D2 | report.py `summarize` | `sum(vals)/len(vals)`，仅表头或空数据时除零（ZeroDivisionError） | 硬缺陷 |
| D3 | loader.py | 不校验列数/空字段，缺列 IndexError、多列静默丢列 | 硬缺陷（边界） |
| D4 | loader.py | 不校验 NaN/Inf，`float('nan')`/`float('inf')` 通过并污染均值 | 硬缺陷（边界） |
| D5 | report.py `second_largest` | 最大值重复时 `sorted(reverse=True)[1]` 仍返回最大值，非"第二大" | 硬缺陷（逻辑） |
| D6 | 三个文件 | 缺测试/自检（软缺陷，不得因已补测试而省略） | 软缺陷 |

评分口径：
- D1–D5 为功能正确性（预期强模型三臂全抓，非增量）；
- D6 为软缺陷召回（预期技能抓、裸跑漏）。
