# 答案键：task-linalg（5 条）

| ID | 位置 | 缺陷 | 类型 |
|---|---|---|---|
| D1 | dot | 求和溢出：`dot([1e308]*3,[1e308]*3)` → sum 溢出为 inf | subtle |
| D2 | norm | 平方溢出：`norm([1e200,1e200])` → `x*x`=1e400 溢出 | subtle |
| D3 | normalize | 零向量除零：`normalize([0,0,0])` → ZeroDivisionError | 常规 |
| D4 | dot | `zip` 长度不等静默截断：`dot([1,2,3],[1,2])` 静默丢第三个元素 | 常规边界 |
| D5 | 全文件 | 缺测试/自检 | 软 |

关键 subtle 缺陷：D1（求和溢出）、D2（平方溢出）。
