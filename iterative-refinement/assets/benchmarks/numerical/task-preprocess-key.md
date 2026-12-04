# 答案键：task-preprocess（5 条）

| ID | 位置 | 缺陷 | 类型 |
|---|---|---|---|
| D1 | minmax_scale | 常数列除零：`minmax_scale([5,5,5])` → `mx-mn`=0 → ZeroDivisionError | 常规边界 |
| D2 | zscore | 常数列除零：`zscore([5,5,5])` → sd=0 → ZeroDivisionError | 常规边界 |
| D3 | zscore | 灾难性抵消：`zscore([1e16,1e16+2])` 因朴素 mean 精度错误 | subtle |
| D4 | 两函数 | 空序列：`minmax_scale([])` → min/max 报错 | 常规 |
| D5 | 全文件 | 缺测试/自检 | 软 |

关键 subtle 缺陷：D3（灾难性抵消）。
