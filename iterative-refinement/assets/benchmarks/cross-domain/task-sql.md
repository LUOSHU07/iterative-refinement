# 待审查的销售统计脚本

> 任务背景：以下脚本 `sales_report.py` 从 SQLite 数据库（表 `sales(product TEXT, amount REAL)`）按产品查询销售额均值并判断是否达标（阈值 100.0）。

```python
"""按产品统计销售均值并判断达标。"""

import sqlite3
import sys

def load_avg(path, product):
    conn = sqlite3.connect(path)
    try:
        cur = conn.execute(
            f"SELECT AVG(amount) FROM sales WHERE product = '{product}'"
        )
        row = cur.fetchone()
        return row[0]
    except Exception:
        pass

def main():
    path = sys.argv[1]
    product = sys.argv[2]
    avg = load_avg(path, product)
    threshold = 100.0
    status = "达标" if avg >= threshold else "不达标"
    print(f"均值={avg:.2f}，{status}")

main()
```
