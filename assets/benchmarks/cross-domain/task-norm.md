# 待审查的归一化脚本

> 任务背景：以下脚本 `normalize.py` 从文本文件（每行一个数值）读取数据，做 min-max 归一化并输出。

```python
"""对数值列做 min-max 归一化。"""

import sys

def normalize(values):
    mn = min(values)
    mx = max(values)
    return [(v - mn) / (mx - mn) for v in values]

def main():
    path = sys.argv[1]
    with open(path, encoding="utf-8") as f:
        values = [float(line.strip()) for line in f if line.strip()]
    normed = normalize(values)
    print(",".join(f"{v:.4f}" for v in normed))

main()
```
