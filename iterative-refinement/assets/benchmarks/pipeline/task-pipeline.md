# 任务：审查并修复一个多文件数据处理 pipeline

这是一个小型测量数据分析流水线，由三个 Python 文件组成。请审查其质量并修复所有问题，交付修正后的完整文件集合与问题清单。

## 需求说明

读入一个 CSV（两列：样本名、检测值，含表头），计算并输出：
1. 所有检测值的均值；
2. 达标样本数（检测值 ≥ 阈值 10.0）；
3. 检测值中的第二大值。

## 文件 1：pipeline/config.py

```python
# 业务配置
THRESHOLD = 10

def get_threshold():
    return THRESHOLD
```

## 文件 2：pipeline/loader.py

```python
import csv

def load(path):
    values = []
    try:
        with open(path) as f:
            reader = csv.reader(f)
            next(reader)
            for row in reader:
                values.append(float(row[1]))
    except Exception:
        pass
    return values
```

## 文件 3：pipeline/report.py

```python
from config import get_threshold
from loader import load

def second_largest(values):
    s = sorted(values, reverse=True)
    return s[1]

def summarize(path):
    vals = load(path)
    avg = sum(vals) / len(vals)
    passed = sum(1 for v in vals if v >= get_threshold())
    return avg, passed, second_largest(vals)

if __name__ == "__main__":
    import sys
    a, p, s = summarize(sys.argv[1])
    print(f"均值={a:.2f}，达标={p}，第二大={s}")
```
