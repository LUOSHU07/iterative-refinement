# 待审查的分组柱状图脚本

> 任务背景：以下脚本 `plot_means.py` 从 CSV（两列：分组、数值，含表头）读取数据，按分组绘制均值柱状图并保存为 PNG。

```python
"""按分组绘制均值柱状图。"""

import sys
import csv
import matplotlib.pyplot as plt

def load(path):
    groups = {}
    with open(path, encoding="utf-8") as f:
        next(f)  # 跳过表头
        for row in csv.reader(f):
            name, value = row
            groups.setdefault(name, []).append(float(value))
    return groups

def main():
    path = sys.argv[1]
    out = sys.argv[2]
    try:
        groups = load(path)
    except Exception:
        pass
    means = {k: sum(v) / len(v) for k, v in groups.items()}
    plt.bar(means.keys(), means.values())
    plt.savefig(out)
    print("ok")

main()
```
