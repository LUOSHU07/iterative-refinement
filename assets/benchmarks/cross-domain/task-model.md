# 待审查的统计量脚本

> 任务背景：以下脚本 `stats.py` 从文本文件（每行一个数值）读取数据，计算均值与样本标准差。

```python
"""计算均值与样本标准差。"""

import sys
import math

def stats(data):
    n = len(data)
    mean = sum(data) / n
    var = (sum(x * x for x in data) - n * mean * mean) / (n - 1)
    return mean, math.sqrt(var)

def main():
    path = sys.argv[1]
    with open(path, encoding="utf-8") as f:
        data = [float(line.strip()) for line in f if line.strip()]
    mean, sd = stats(data)
    print(f"均值={mean:.4f}，标准差={sd:.4f}")

main()
```
