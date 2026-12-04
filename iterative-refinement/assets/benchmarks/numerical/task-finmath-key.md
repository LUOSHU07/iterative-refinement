# 答案键：task-finmath（6 条）

| ID | 位置 | 缺陷 | 类型 |
|---|---|---|---|
| D1 | geometric_mean / annualized_return | 乘积溢出：`geometric_mean([1e200,1e200])` → prod=inf，结果 inf | subtle |
| D2 | volatility | 灾难性抵消：`volatility([1e16,1e16+2])` 因朴素 mean+sum 精度错误 | subtle |
| D3 | 三函数 | 空序列除零：`geometric_mean([])` → ZeroDivisionError、`volatility([])` 同 | 常规 |
| D4 | geometric_mean | 非正输入未校验：负值/零使 `**` 报错或几何平均无定义 | 常规边界 |
| D5 | annualized_return | `252`（交易日）硬编码无出处、不可配置 | 软 |
| D6 | 全文件 | 缺测试/自检 | 软 |

关键 subtle 缺陷：D1（乘积溢出）、D2（灾难性抵消）——生成者自审易漏、独立批判者易抓。
